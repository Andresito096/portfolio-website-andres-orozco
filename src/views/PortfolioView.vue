<script setup>
import { computed, onMounted, ref } from 'vue'

const repositories = ref([])
const loading = ref(true)
const error = ref('')
const searchQuery = ref('')
const selectedLanguage = ref('all')
const sortOrder = ref('recently-updated')

const githubUsername = 'Andresito096'
const featuredRepositoryName = 'random-meal-generator'
const allLanguagesOption = 'all'
const unspecifiedLanguageOption = 'unspecified'

const languageOptions = computed(() => {
  const languages = new Set(
    repositories.value
      .map((repository) => repository.language)
      .filter((language) => typeof language === 'string' && language.trim())
  )

  const options = [...languages].sort((a, b) => a.localeCompare(b))

  if (repositories.value.some((repository) => !repository.language)) {
    options.push(unspecifiedLanguageOption)
  }

  return options
})

const filteredRepositories = computed(() => {
  const query = searchQuery.value.trim().toLocaleLowerCase()

  return repositories.value
    .filter((repository) => {
      const matchesSearch =
        !query ||
        repository.name.toLocaleLowerCase().includes(query) ||
        (repository.description || '').toLocaleLowerCase().includes(query)

      const matchesLanguage =
        selectedLanguage.value === allLanguagesOption ||
        (selectedLanguage.value === unspecifiedLanguageOption
          ? !repository.language
          : repository.language === selectedLanguage.value)

      return matchesSearch && matchesLanguage
    })
    .sort((a, b) => {
      const updatedA = Date.parse(a.updated_at) || 0
      const updatedB = Date.parse(b.updated_at) || 0

      switch (sortOrder.value) {
        case 'oldest-updated':
          return updatedA - updatedB
        case 'name-ascending':
          return a.name.localeCompare(b.name, undefined, { sensitivity: 'base' })
        case 'name-descending':
          return b.name.localeCompare(a.name, undefined, { sensitivity: 'base' })
        case 'recently-updated':
        default:
          return updatedB - updatedA
      }
    })
})

const hasActiveControls = computed(
  () =>
    Boolean(searchQuery.value.trim()) ||
    selectedLanguage.value !== allLanguagesOption ||
    sortOrder.value !== 'recently-updated'
)

async function fetchRepositories() {
  loading.value = true
  error.value = ''

  try {
    const response = await fetch(
      `https://api.github.com/users/${githubUsername}/repos?per_page=100&sort=updated`
    )

    if (!response.ok) {
      throw new Error('Unable to retrieve repositories.')
    }

    const data = await response.json()

    if (!Array.isArray(data)) {
      throw new Error('GitHub returned an unexpected repository response.')
    }

    repositories.value = data
  } catch (err) {
    error.value = 'Sorry, my GitHub projects could not be retrieved. Please try again later.'
    console.error('GitHub API error:', err)
  } finally {
    loading.value = false
  }
}

function clearControls() {
  searchQuery.value = ''
  selectedLanguage.value = allLanguagesOption
  sortOrder.value = 'recently-updated'
}

function isFeaturedRepository(repository) {
  return repository.name.toLocaleLowerCase() === featuredRepositoryName
}

function formatUpdatedDate(updatedAt) {
  const date = new Date(updatedAt)

  if (Number.isNaN(date.getTime())) {
    return 'Date unavailable'
  }

  return new Intl.DateTimeFormat(undefined, {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  }).format(date)
}

onMounted(() => {
  fetchRepositories()
})
</script>

<template>
  <main class="portfolio-page" aria-labelledby="portfolio-title" :aria-busy="loading">
    <div class="portfolio-container">
      <section class="portfolio-intro" aria-labelledby="portfolio-title">
        <p class="portfolio-eyebrow">GitHub projects</p>
        <h1 id="portfolio-title">Projects &amp; experiments</h1>
        <p>
          Explore my public repositories, from web application projects to coursework and
          technical experiments. Repository details are retrieved directly from GitHub.
        </p>
      </section>

      <p
        v-if="loading"
        class="portfolio-state portfolio-state--loading"
        role="status"
        aria-live="polite"
      >
        Loading public repositories from GitHub...
      </p>

      <section v-else-if="error" class="portfolio-state portfolio-state--error" role="alert">
        <p class="portfolio-state__eyebrow">GitHub unavailable</p>
        <h2>Repositories couldn't be loaded</h2>
        <p>{{ error }}</p>
        <button class="portfolio-button" type="button" @click="fetchRepositories">
          Try again
        </button>
      </section>

      <section
        v-else-if="repositories.length === 0"
        class="portfolio-state"
        role="status"
        aria-live="polite"
      >
        <p class="portfolio-state__eyebrow">No projects yet</p>
        <h2>No public repositories were found</h2>
        <p>There are no public repositories available to display right now.</p>
        <button class="portfolio-button" type="button" @click="fetchRepositories">
          Refresh repositories
        </button>
      </section>

      <div v-else class="portfolio-results">
        <section class="portfolio-controls" aria-label="Search, filter, and sort repositories">
          <label class="portfolio-control portfolio-control--search" for="repository-search">
            <span>Search repositories</span>
            <input
              id="repository-search"
              v-model="searchQuery"
              type="search"
              placeholder="Search names or descriptions"
              autocomplete="off"
              aria-controls="repository-results"
            >
          </label>

          <label class="portfolio-control" for="repository-language">
            <span>Language</span>
            <select
              id="repository-language"
              v-model="selectedLanguage"
              aria-controls="repository-results"
            >
              <option :value="allLanguagesOption">All languages</option>
              <option
                v-for="language in languageOptions"
                :key="language"
                :value="language"
              >
                {{ language === unspecifiedLanguageOption ? 'Not specified' : language }}
              </option>
            </select>
          </label>

          <label class="portfolio-control" for="repository-sort">
            <span>Sort by</span>
            <select id="repository-sort" v-model="sortOrder" aria-controls="repository-results">
              <option value="recently-updated">Recently updated</option>
              <option value="oldest-updated">Oldest updated</option>
              <option value="name-ascending">Name A-Z</option>
              <option value="name-descending">Name Z-A</option>
            </select>
          </label>

          <button
            v-if="hasActiveControls"
            class="portfolio-button portfolio-button--reset"
            type="button"
            @click="clearControls"
          >
            Reset
          </button>
        </section>

        <div id="repository-results">
          <div
            class="portfolio-results__summary"
            role="status"
            aria-live="polite"
            aria-atomic="true"
          >
            Showing {{ filteredRepositories.length }} of {{ repositories.length }} repositories
          </div>

          <section
            v-if="filteredRepositories.length > 0"
            class="repository-grid"
            aria-label="GitHub repositories"
          >
            <article
              v-for="repository in filteredRepositories"
              :key="repository.id"
              class="repository-card"
              :class="{ 'repository-card--featured': isFeaturedRepository(repository) }"
            >
              <div v-if="isFeaturedRepository(repository)" class="repository-card__featured-label">
                <span class="repository-card__featured-icon" aria-hidden="true">
                  <svg viewBox="0 0 20 20" fill="none">
                    <path d="m10 2 2.1 5.9L18 10l-5.9 2.1L10 18l-2.1-5.9L2 10l5.9-2.1L10 2Z" />
                  </svg>
                </span>
                Featured course project built with GitHub Copilot
              </div>

              <div class="repository-card__heading">
                <h2>{{ repository.name }}</h2>
              </div>

              <p class="repository-card__description">
                {{ repository.description || 'No description available.' }}
              </p>

              <div class="repository-card__footer">
                <div class="repository-card__metadata">
                  <span class="repository-language">
                    <span class="repository-language__dot" aria-hidden="true"></span>
                    {{ repository.language || 'Not specified' }}
                  </span>
                  <span class="repository-updated">
                    Updated
                    <time :datetime="repository.updated_at">
                      {{ formatUpdatedDate(repository.updated_at) }}
                    </time>
                  </span>
                </div>

                <a
                  class="repository-link"
                  :href="repository.html_url"
                  target="_blank"
                  rel="noopener noreferrer"
                  :aria-label="`View ${repository.name} on GitHub (opens in a new tab)`"
                >
                  View on GitHub
                  <svg aria-hidden="true" focusable="false" viewBox="0 0 20 20" fill="none">
                    <path d="M11.5 4.5h4v4m-.5-3.5-6 6" />
                    <path d="M14 10.5v4A1.5 1.5 0 0 1 12.5 16h-7A1.5 1.5 0 0 1 4 14.5v-7A1.5 1.5 0 0 1 5.5 6H10" />
                  </svg>
                </a>
              </div>
            </article>
          </section>

          <section
            v-else
            class="portfolio-state portfolio-state--no-results"
            role="status"
            aria-live="polite"
          >
            <p class="portfolio-state__eyebrow">No matching projects</p>
            <h2>Try a different search or filter</h2>
            <p>Clear your current search and filters to see all public repositories.</p>
            <button class="portfolio-button" type="button" @click="clearControls">
              Clear search and filters
            </button>
          </section>
        </div>
      </div>
    </div>
  </main>
</template>
