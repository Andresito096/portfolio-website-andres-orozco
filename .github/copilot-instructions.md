
# Professional Portfolio Development Instructions

## Project Overview

This project is a personal professional portfolio website built using Vue 3,
Vite, JavaScript, CSS, Vue Router, and the GitHub REST API. The website is
maintained through GitHub and automatically deployed using Netlify.

The purpose of this portfolio is to showcase my education, technical skills,
professional interests, and projects to potential employers in both software
development and IT infrastructure.

## Technologies and Coding Standards

- Use Vue 3 and the Composition API with `<script setup>` when appropriate.
- Continue using JavaScript, HTML, and CSS rather than introducing a new
  programming language or framework.
- Follow consistent naming conventions, indentation, and code formatting.
- Write clean, readable, and maintainable code appropriate for a college-level
  web development project.
- Reuse existing components and styles when practical.
- Avoid unnecessary dependencies and overly complicated solutions.
- Add meaningful comments where they help explain important functionality.

## Design and User Experience

- Maintain the existing Midnight Purple design identity while modernizing
  the website's overall appearance.
- Use the existing dark backgrounds and purple accents as the foundation
  for an improved and consistent color palette.
- Prioritize a professional, modern, and visually engaging design suitable
  for potential employers.
- Maintain consistent typography, spacing, colors, and visual hierarchy
  across all pages.
- Ensure all pages remain responsive on desktop, tablet, and mobile devices.
- Follow accessibility best practices, including readable contrast,
  keyboard navigation, semantic HTML, and descriptive alternative text.
- Use animations and visual effects purposefully without making the
  website distracting or negatively affecting performance.

## Preserve Existing Functionality

- Preserve the existing Home, About, and Portfolio pages.
- Maintain Vue Router navigation using RouterLink and RouterView.
- Preserve the GitHub REST API integration and dynamically retrieve
  public repositories rather than hardcoding project information.
- Maintain repository names, descriptions, programming languages,
  last updated dates, and functional GitHub links.
- Preserve loading and error handling for external API requests.
- Avoid unnecessary or repeated GitHub API requests.
- Do not introduce API keys, authentication, or a backend unless
  explicitly requested.
- Preserve the Netlify deployment configuration, including the
  public/_redirects file.
- Preserve existing professional information and do not invent
  qualifications, experience, certifications, or accomplishments.

## AI-Assisted Development Workflow

- Review the existing project structure and code before proposing changes.
- Explain significant proposed changes and their purpose before
  modifying files.
- Wait for my approval before implementing significant changes.
- Implement approved improvements incrementally so each change can
  be reviewed and tested independently.
- Avoid modifying unrelated files or removing existing functionality.
- Explain which files were changed and summarize the changes after
  each implementation.
- Identify potential issues, limitations, or trade-offs introduced
  by proposed changes.
- Do not automatically commit, push, or deploy changes without
  my explicit approval.

## Testing and Verification

- Verify that all existing pages and navigation links continue to work.
- Verify that GitHub repositories are retrieved and displayed correctly.
- Test new functionality, including loading, error, and empty states
  when applicable.
- Verify responsive layouts at desktop, tablet, and mobile screen sizes.
- Check for browser console errors and resolve issues introduced
  by the changes.
- Run npm run build after each significant implementation.
- Report which tests were performed, their results, and any tests
  that still require manual verification.

## Version Control and Documentation

- Maintain the existing GitHub repository and Netlify deployment.
- Ensure node_modules and generated build files remain excluded
  from version control.
- Recommend meaningful commit messages for completed improvements.
- Update the README when significant features or functionality change.
