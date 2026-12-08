<template>
  <main class="about-page" aria-labelledby="about-title">
    <div class="about-container">
      <section class="about-intro" aria-labelledby="about-title">
        <div class="about-intro__copy">
          <p class="about-eyebrow">Background &amp; direction</p>
          <h1 id="about-title">My technical foundation spans software and IT.</h1>
          <p>
            I'm building a career foundation through academic study and hands-on work—from web
            application projects to network simulation and computer hardware.
          </p>
        </div>

        <aside class="about-education" aria-labelledby="about-education-title">
          <div class="about-education__icon" aria-hidden="true">
            <svg viewBox="0 0 24 24" fill="none">
              <path d="m3 9 9-5 9 5-9 5-9-5Z" />
              <path d="M7 11v5c3 2 7 2 10 0v-5m4-2v5" />
            </svg>
          </div>
          <p class="about-education__label">Education · Currently pursuing</p>
          <h2 id="about-education-title">Associate of Applied Science</h2>
          <p class="about-education__program">Information Technology &amp; Systems</p>
          <p class="about-education__institution">
            Central Community College
            <span aria-hidden="true">·</span>
            Grand Island, Nebraska
          </p>
        </aside>
      </section>

      <section class="about-capabilities" aria-labelledby="about-capabilities-title">
        <div class="about-section-heading">
          <p class="about-eyebrow">Skills &amp; technologies</p>
          <h2 id="about-capabilities-title">Two complementary technical tracks</h2>
          <p>
            The areas and tools I’m developing through coursework, projects, and independent
            hands-on experience.
          </p>
        </div>

        <div class="about-track-grid">
          <article class="about-track about-track--software">
            <header class="about-track__heading">
              <span class="about-track__icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none">
                  <path d="m8 8-4 4 4 4m8-8 4 4-4 4m-2-12-4 16" />
                </svg>
              </span>
              <div>
                <p class="about-track__index">01 / SOFTWARE</p>
                <h3>Software development</h3>
              </div>
            </header>
            <p class="about-track__summary">
              Programming and web technologies I use in my studies and academic application
              projects.
            </p>
            <div class="about-tag-group">
              <h4>Languages &amp; web technologies</h4>
              <ul class="about-tags" aria-label="Software development technologies">
                <li>Python</li>
                <li>Java</li>
                <li>JavaScript</li>
                <li>C#</li>
                <li>HTML</li>
                <li>CSS</li>
                <li>SQL</li>
                <li>Vue 3</li>
                <li>Vite</li>
                <li>Vue Router</li>
                <li>REST APIs</li>
              </ul>
            </div>
          </article>

          <article class="about-track about-track--infrastructure">
            <header class="about-track__heading">
              <span class="about-track__icon" aria-hidden="true">
                <svg viewBox="0 0 24 24" fill="none">
                  <rect x="4" y="4" width="16" height="6" rx="1.5" />
                  <rect x="4" y="14" width="16" height="6" rx="1.5" />
                  <path d="M8 7h.01M8 17h.01M12 7h5m-5 10h5" />
                </svg>
              </span>
              <div>
                <p class="about-track__index">02 / INFRASTRUCTURE</p>
                <h3>Networking &amp; IT systems</h3>
              </div>
            </header>
            <p class="about-track__summary">
              Network configuration, computer hardware, and practical troubleshooting across
              systems.
            </p>
            <div class="about-tag-group">
              <h4>Networking &amp; systems</h4>
              <ul class="about-tags" aria-label="Networking and IT infrastructure skills">
                <li>Cisco Packet Tracer</li>
                <li>Routers &amp; switches</li>
                <li>VLANs &amp; trunking</li>
                <li>Static routing</li>
                <li>DHCP</li>
                <li>IPv4 &amp; IPv6</li>
                <li>Network troubleshooting</li>
                <li>System configuration</li>
                <li>Computer hardware</li>
              </ul>
            </div>
          </article>
        </div>
      </section>

      <section class="about-experience" aria-labelledby="about-experience-title">
        <div class="about-section-heading about-section-heading--compact">
          <p class="about-eyebrow">Applied learning</p>
          <h2 id="about-experience-title">Experience in practice</h2>
          <p>
            Examples of coursework and independent work that let me apply what I’m learning.
          </p>
        </div>

        <div class="about-experience-grid">
          <article class="about-experience-item about-experience-item--coursework">
            <p class="about-experience-item__context">Academic coursework</p>
            <h3>Cisco networking &amp; simulation</h3>
            <p>
              In Cisco networking coursework, I have extensive hands-on experience using Packet
              Tracer to configure routers and switches, VLANs and trunking, static routes, DHCP,
              and IPv4/IPv6 addressing, then troubleshoot network connectivity.
            </p>
          </article>

          <article class="about-experience-item about-experience-item--independent">
            <p class="about-experience-item__context">Independent experience</p>
            <h3>Custom desktop &amp; troubleshooting</h3>
            <p>
              I assembled a custom desktop, configured its hardware, performed system diagnostics,
              and troubleshot hardware and software issues. I also work with Windows, Linux, and
              macOS.
            </p>
          </article>

          <article class="about-experience-item about-experience-item--coursework">
            <p class="about-experience-item__context">Academic projects</p>
            <h3>Web application development</h3>
            <p>
              I’ve developed multiple web applications with Vue 3, Vite, JavaScript, HTML, and CSS.
              Project work has included Vue Router, REST API integration, GitHub version control,
              and Netlify deployment. I also use GitHub Copilot to assist with development, review,
              troubleshooting, and improving applications.
            </p>
          </article>
        </div>
      </section>

      <section class="about-toolkit" aria-labelledby="about-toolkit-title">
        <div class="about-toolkit__heading">
          <p class="about-eyebrow">Supporting toolkit</p>
          <h2 id="about-toolkit-title">Environments &amp; development tools</h2>
        </div>

        <div class="about-toolkit__groups">
          <div class="about-toolkit__group">
            <h3>Operating systems</h3>
            <ul class="about-tags" aria-label="Operating systems">
              <li>Windows</li>
              <li>Linux</li>
              <li>macOS</li>
            </ul>
          </div>

          <div class="about-toolkit__group">
            <h3>Development tools</h3>
            <ul class="about-tags" aria-label="Development tools">
              <li>Git</li>
              <li>GitHub</li>
              <li>GitHub Desktop</li>
              <li>Visual Studio Code</li>
              <li>Netlify</li>
              <li>Command-line tools</li>
              <li>GitHub Copilot</li>
            </ul>
          </div>
        </div>
      </section>

      <section class="about-career" aria-labelledby="about-career-title">
        <div>
          <p class="about-eyebrow">Career direction</p>
          <h2 id="about-career-title">Growing across software and IT.</h2>
        </div>
        <p>
          My goal is to build a career in technology where I can keep learning, contribute
          meaningfully, and apply my interests in software development and IT systems.
        </p>
      </section>
    </div>
  </main>
</template>