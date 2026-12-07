<script setup>
import { ref, watch } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const menuOpen = ref(false)

const closeMenu = () => {
  menuOpen.value = false
}

watch(() => route.fullPath, closeMenu)
</script>

<template>
  <div id="app">
    <header class="site-header">
      <div class="site-header-inner">
        <RouterLink class="site-brand" to="/" aria-label="Anthony Luebbe home">
          Anthony Luebbe<span class="brand-mark">.</span>
        </RouterLink>

        <button
          class="menu-toggle"
          type="button"
          :aria-expanded="menuOpen"
          aria-controls="primary-navigation"
          :aria-label="menuOpen ? 'Close navigation menu' : 'Open navigation menu'"
          @click="menuOpen = !menuOpen"
          @keydown.esc="closeMenu"
        >
          <span></span>
          <span></span>
          <span></span>
        </button>

        <nav
          id="primary-navigation"
          class="nav-menu"
          :class="{ 'is-open': menuOpen }"
          aria-label="Main navigation"
          @keydown.esc="closeMenu"
        >
          <RouterLink to="/" active-class="is-active" exact-active-class="is-active" @click="closeMenu">
            Home
          </RouterLink>
          <RouterLink to="/about" active-class="is-active" @click="closeMenu">
            About
          </RouterLink>
          <RouterLink to="/portfolio" active-class="is-active" @click="closeMenu">
            Portfolio
          </RouterLink>
        </nav>
      </div>
    </header>

    <main class="main-content">
      <RouterView />
    </main>

    <footer class="site-footer">
      <p>&copy; 2026 Anthony Luebbe. All rights reserved.</p>
    </footer>
  </div>
</template>
