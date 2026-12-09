# Andres Orozco | Professional Portfolio

This is my professional portfolio website, created to introduce my education, projects, and developing interests in both software development and IT infrastructure. I am pursuing an Associate of Applied Science in Information Technology & Systems at Central Community College.

The site uses a Midnight Purple visual theme and is built with Vue 3 and Vite.

## Pages

- **Home:** An introduction to my interests in software development and IT infrastructure, with links to my About page, Portfolio, and GitHub profile.
- **About:** My education, developing technical skills, academic and hands-on experience, and career direction.
- **Portfolio:** Public repositories retrieved from GitHub, with project descriptions, primary languages, update dates, and links to the repositories.

## Portfolio Features

The Portfolio page requests up to 100 public repositories from the GitHub REST API. After the initial request, visitors can explore the results without making additional API requests:

- Search repository names and descriptions.
- Filter by programming language, with options based on the repositories returned.
- Sort by recently updated, oldest updated, name A–Z, or name Z–A.
- See a results count and reset controls to restore the default listing.
- Use loading, error with retry, empty-repository, and no-matching-results states.

The featured **random-meal-generator** is a course project developed with GitHub Copilot. The application uses TheMealDB API; the Portfolio page continues to retrieve its repository details dynamically from GitHub.

## Phase III Improvements

- Established a consistent Midnight Purple design system and shared responsive navigation and footer, including an active-route indicator.
- Redesigned the Home and About pages to present my interests, education, and technical background more clearly.
- Added interactive repository search, language filtering, sorting, result counts, and clear status messages to the Portfolio page.
- Improved keyboard focus visibility, semantic structure, and reduced-motion support.
- Optimized the Home page portrait as WebP. The image was reduced from 1,814,033 bytes to 133,332 bytes while retaining its dimensions and appearance.
- Updated the browser title and description and created a custom “AO” favicon.

## Technologies and Tools

- **Application:** Vue 3, Vue Router, JavaScript, HTML5, CSS3, and Vite.
- **Integration and deployment:** GitHub REST API, Git, GitHub, and Netlify.
- **Development tools:** Visual Studio Code, GitHub Desktop, and GitHub Copilot.

## AI-Assisted Development

I used GitHub Copilot under my direction to review the existing project, propose improvements, implement approved changes, and help test and refine the results. I reviewed and tested each stage before approving the next one. Copilot assisted my work; I remained responsible for the project decisions and final review.

## Run Locally

You will need Node.js and npm installed.

```sh
git clone https://github.com/Andresito096/portfolio-website-andres-orozco.git
cd portfolio-website-andres-orozco
npm ci
npm run dev
```

To create and preview a production build:

```sh
npm run build
npm run preview
```

## Project Links

- **GitHub repository:** [Andresito096/portfolio-website-andres-orozco](https://github.com/Andresito096/portfolio-website-andres-orozco)
- **Netlify deployment URL:** [portfolio-website-andres-orozco.netlify.app](https://portfolio-website-andres-orozco.netlify.app) — the final deployment has not yet been verified.
- **Original design documentation:** [Portfolio_Website_Design_Plan.docx](docs/Portfolio_Website_Design_Plan.docx)
