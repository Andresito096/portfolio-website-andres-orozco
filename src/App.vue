<template>
  <div class="portfolio">
    <header class="site-header">
      <div class="site-header__inner">
        <router-link class="site-brand" to="/" aria-label="AO. Portfolio home">
          AO. Portfolio
        </router-link>

        <nav class="primary-nav" aria-label="Primary navigation">
          <router-link class="nav-link" to="/" active-class="is-active" exact-active-class="is-current">
            Home
          </router-link>
          <router-link class="nav-link" to="/about" active-class="is-active" exact-active-class="is-current">
            About
          </router-link>
          <router-link class="nav-link" to="/portfolio" active-class="is-active" exact-active-class="is-current">
            Portfolio
          </router-link>
        </nav>
      </div>
    </header>

    <router-view />

    <footer class="site-footer">
      <div class="site-footer__inner">
        <p>© 2026 Andres Orozco</p>
        <p>Built with Vue 3 + Vite</p>
      </div>
    </footer>
  </div>
</template>
