<template>
    <div class="portfolio-page">
        <h1>My GitHub Repositories</h1>
        <p class="subtitle">Automatically fetched from my public GitHub profile.</p>

        <!-- Loading State -->
        <div v-if="loading" class="loading-state">
            <p>Loading repositories from GitHub...</p>
        </div>

        <!-- Error State -->
        <div v-if="error" class="error-state">
            <p>{{ error }}</p>
        </div>

        <!-- Repositories Grid -->
        <div v-if="!loading && !error" class="repo-grid">
            <div v-for="repo in repos" :key="repo.id" class="repo-card">
                <h3>
                    <a :href="repo.html_url" target="_blank" rel="noopener noreferrer">
                        {{ repo.name }}
                    </a>
                </h3>
                <p class="repo-desc">{{ repo.description || 'No description provided.' }}</p>
                <div class="repo-meta">
                    <span v-if="repo.language" class="repo-lang">Lang: {{ repo.language }}</span>
                    <span class="repo-date">Updated: {{ formatDate(repo.updated_at) }}</span>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
import { ref, onMounted } from 'vue'

export default {
  name: 'Portfolio',
  setup() {
    const repos = ref([])
    const loading = ref(true)
    const error = ref(null)

    const githubUsername = 'Aluebbe1'

    const fetchRepos = async () => {
      try {
        const response = await fetch(`https://api.github.com/users/${githubUsername}/repos?sort=updated`)
        if (!response.ok) {
          throw new Error('Failed to fetch repositories from GitHub. Please try again later.')
        }
        repos.value = await response.json()
      } catch (err) {
        error.value = err.message
      } finally {
        loading.value = false
      }
    }

    const formatDate = (dateString) => {
      const options = { year: 'numeric', month: 'short', day: 'numeric' }
      return new Date(dateString).toLocaleDateString(undefined, options)
    }

    onMounted(() => {
      fetchRepos()
    })

    return {
      repos,
      loading,
      error,
      formatDate
    }
  }
}
</script>

<style scoped>
.portfolio-page {
  max-width: 1000px;
  margin: 2rem auto;
  padding: 0 1rem;
}

.subtitle {
  color: #666;
  margin-bottom: 1.5rem;
}

.loading-state, .error-state {
  text-align: center;
  padding: 2rem;
  font-size: 1.1rem;
}

.error-state {
  color: #dc3545;
}

.repo-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
}

.repo-card {
  border: 1px solid #e1e4e8;
  border-radius: 8px;
  padding: 1.25rem;
  background: #fff;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.repo-card h3 a {
  color: #0366d6;
  text-decoration: none;
}

.repo-card h3 a:hover {
  text-decoration: underline;
}

.repo-desc {
  color: #586069;
  font-size: 0.95rem;
  margin: 0.75rem 0;
  flex-grow: 1;
}

.repo-meta {
  font-size: 0.85rem;
  color: #6a737d;
  display: flex;
  justify-content: space-between;
  border-top: 1px solid #eaecef;
  padding-top: 0.75rem;
  margin-top: 1rem;
}
</style>