<template>
  <div id="app">
    <!-- Navigation Menu -->
    <header class="site-header">
      <nav class="nav-menu">
        <RouterLink to="/">Home</RouterLink>
        <RouterLink to="/about">About</RouterLink>
        <RouterLink to="/portfolio">Portfolio</RouterLink>
      </nav>
    </header>

    <!-- This dynamically displays whichever page you click on -->
    <main class="main-content">
      <RouterView />
    </main>

    <footer class="site-footer">
      <p>&copy; 2026 Anthony Luebbe. All rights reserved.</p>
    </footer>
  </div>
</template>

<style>
/* Navigation Styling to match your professional design */
.nav-menu {
  display: flex;
  gap: 2rem;
  padding: 1rem 2rem;
  background-color: #f8f9fa;
  border-bottom: 1px solid #dee2e6;
  margin-bottom: 2rem;
}
.nav-menu a {
  text-decoration: none;
  font-weight: 600;
  color: #333;
}
.nav-menu a:hover {
  color: #0066cc;
}
.nav-menu a.router-link-exact-active {
  color: #0066cc;
  border-bottom: 2px solid #0066cc;
  padding-bottom: 0.25rem;
}
</style>
