<script setup>
import { computed, onMounted, ref } from 'vue'

const repos = ref([])
const loading = ref(true)
const error = ref('')
const searchQuery = ref('')

const githubUsername = 'Aluebbe1'

const isFeatured = (repo) => repo.name.toLowerCase() === 'vue-habit-tracker'

const visibleRepos = computed(() => {
  const query = searchQuery.value.trim().toLowerCase()

  return repos.value
    .filter((repo) => {
      if (!query) return true

      return [repo.name, repo.description, repo.language]
        .some((value) => value?.toLowerCase().includes(query))
    })
    .slice()
    .sort((a, b) => Number(isFeatured(b)) - Number(isFeatured(a)))
})

const fetchRepos = async () => {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch(
      `https://api.github.com/users/${githubUsername}/repos?sort=updated&per_page=100`
    )
    if (!response.ok) {
      throw new Error(`GitHub returned an error (HTTP ${response.status}). Please try again.`)
    }

    const data = await response.json()
    if (!Array.isArray(data)) {
      throw new Error('GitHub returned an unexpected repository list. Please try again.')
    }

    repos.value = data
  } catch (err) {
    error.value = err instanceof Error
      ? err.message
      : 'Unable to load repositories from GitHub. Please try again.'
  } finally {
    loading.value = false
  }
}

const formatDate = (dateString) => {
  const options = { year: 'numeric', month: 'short', day: 'numeric' }
  return new Date(dateString).toLocaleDateString(undefined, options)
}

onMounted(fetchRepos)
</script>

<template>
  <section class="portfolio-page" aria-labelledby="portfolio-title">
    <h1 id="portfolio-title">My GitHub Repositories</h1>
    <p class="portfolio-intro">Automatically fetched from my public GitHub profile.</p>

    <div v-if="loading" class="loading-state" role="status" aria-live="polite">
      <p>Loading repositories from GitHub...</p>
    </div>

    <div v-else-if="error" class="error-state" role="alert">
      <p>{{ error }}</p>
      <button class="retry-button" type="button" @click="fetchRepos">Try again</button>
    </div>

    <template v-else>
      <label class="repo-search">
        <span>Search repositories</span>
        <input
          v-model="searchQuery"
          type="search"
          placeholder="Search by name, description, or language"
          autocomplete="off"
        />
      </label>

      <p v-if="visibleRepos.length" class="results-count" aria-live="polite">
        Showing {{ visibleRepos.length }} {{ visibleRepos.length === 1 ? 'repository' : 'repositories' }}
      </p>

      <div v-if="visibleRepos.length" class="repo-grid">
        <article
          v-for="repo in visibleRepos"
          :key="repo.id"
          class="repo-card"
          :class="{ 'repo-card--featured': isFeatured(repo) }"
        >
          <span v-if="isFeatured(repo)" class="featured-label">Featured project</span>
          <h2>
            <a :href="repo.html_url" target="_blank" rel="noopener noreferrer">
              {{ repo.name }}
            </a>
          </h2>
          <p class="repo-desc">{{ repo.description || 'No description provided.' }}</p>
          <div class="repo-meta">
            <span v-if="repo.language" class="repo-lang">{{ repo.language }}</span>
            <span class="repo-date">Updated {{ formatDate(repo.updated_at) }}</span>
          </div>
        </article>
      </div>

      <p v-else-if="repos.length" class="empty-state" role="status">
        No repositories match “{{ searchQuery }}”. Try another search.
      </p>
      <p v-else class="empty-state" role="status">
        No public repositories were found for this GitHub profile.
      </p>
    </template>
  </section>
</template>
