<script setup>
import profilePhoto from '../assets/profile.webp'
</script>

<template>
  <main id="home" class="home-page" aria-labelledby="home-title">
    <div class="home-page__inner">
      <section class="home-hero" aria-labelledby="home-title">
        <div class="home-hero__copy">
          <p class="home-hero__identity">Andres Orozco</p>
          <p class="home-hero__eyebrow">
            <span class="home-hero__status-dot" aria-hidden="true"></span>
            Aspiring Developer &amp; IT Professional
          </p>

          <h1 id="home-title">
            Curious about code.
            <span>Interested in the systems behind it.</span>
          </h1>

          <p class="home-hero__description">
            I enjoy exploring how software and the systems behind it can work together to solve
            real-world problems. Through my studies and hands-on projects, I'm building a
            foundation across both.
          </p>

          <div class="home-hero__actions">
            <RouterLink class="home-button home-button--primary" to="/portfolio">
              Explore my portfolio
              <svg aria-hidden="true" focusable="false" viewBox="0 0 20 20" fill="none">
                <path d="M4.25 10h11.5m-5-5 5 5-5 5" />
              </svg>
            </RouterLink>

            <RouterLink class="home-button home-button--secondary" to="/about">
              About me
            </RouterLink>

            <a
              class="home-github-link"
              href="https://github.com/Andresito096"
              target="_blank"
              rel="noopener noreferrer"
              aria-label="Visit my GitHub profile (opens in a new tab)"
            >
              GitHub profile
              <svg aria-hidden="true" focusable="false" viewBox="0 0 20 20" fill="none">
                <path d="M11.5 4.5h4v4m-.5-3.5-6 6" />
                <path d="M14 10.5v4A1.5 1.5 0 0 1 12.5 16h-7A1.5 1.5 0 0 1 4 14.5v-7A1.5 1.5 0 0 1 5.5 6H10" />
              </svg>
            </a>
          </div>
        </div>

        <div class="home-hero__visual">
          <div class="home-hero__portrait-frame">
            <img
              :src="profilePhoto"
              alt="Professional portrait of Andres Orozco"
              fetchpriority="high"
              decoding="async"
            >
          </div>
          <div class="home-hero__visual-caption">
            <span class="home-hero__caption-dot" aria-hidden="true"></span>
            Learning through hands-on projects
          </div>
        </div>
      </section>

      <section class="home-focus" aria-labelledby="home-focus-title">
        <div class="home-focus__heading">
          <p class="home-section-label">Areas of interest</p>
          <h2 id="home-focus-title">Two sides of my tech curiosity</h2>
        </div>

        <div class="home-focus__grid">
          <article class="home-focus-card home-focus-card--software">
            <div class="home-focus-card__icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none">
                <path d="m8 8-4 4 4 4m8-8 4 4-4 4m-2-12-4 16" />
              </svg>
            </div>
            <div class="home-focus-card__content">
              <p class="home-focus-card__label">Software development</p>
              <h3>Creating with code</h3>
              <p>
                I'm building my foundation in programming and web development through coursework
                and hands-on projects.
              </p>
            </div>
          </article>

          <article class="home-focus-card home-focus-card--infrastructure">
            <div class="home-focus-card__icon" aria-hidden="true">
              <svg viewBox="0 0 24 24" fill="none">
                <rect x="4" y="4" width="16" height="6" rx="1.5" />
                <rect x="4" y="14" width="16" height="6" rx="1.5" />
                <path d="M8 7h.01M8 17h.01M12 7h5m-5 10h5" />
              </svg>
            </div>
            <div class="home-focus-card__content">
              <p class="home-focus-card__label">IT infrastructure</p>
              <h3>Understanding what keeps it running</h3>
              <p>
                I'm interested in networking, hardware, system configuration, and the
                troubleshooting behind reliable technology.
              </p>
            </div>
          </article>
        </div>
      </section>

      <section class="home-education" aria-labelledby="home-education-title">
        <div class="home-education__icon" aria-hidden="true">
          <svg viewBox="0 0 24 24" fill="none">
            <path d="m3 9 9-5 9 5-9 5-9-5Z" />
            <path d="M7 11v5c3 2 7 2 10 0v-5m4-2v5" />
          </svg>
        </div>
        <div class="home-education__content">
          <p class="home-section-label">Currently studying</p>
          <h2 id="home-education-title">Information Technology &amp; Systems</h2>
          <p>
            Associate of Applied Science
            <span aria-hidden="true">·</span>
            Central Community College, Grand Island, Nebraska
          </p>
        </div>
      </section>
    </div>
  </main>
</template>
