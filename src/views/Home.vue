<template>
  <div class="home-page">
    <section class="hero-section" aria-labelledby="home-title">
      <img
        src="/headshot.png"
        alt="Anthony Luebbe Headshot"
        class="profile-pic"
      />
      <div class="hero-content">
        <h1 id="home-title">Anthony Luebbe</h1>
        <h2 class="subtitle">Future Systems &amp; Software Developer</h2>
        <p>
          Welcome to my portfolio! I am currently pursuing an Associate of Applied Science in
          Information Technology &amp; Systems Development at Central Community College.
        </p>
        <p>
          With extensive practical experience in operations, quality control, and technical problem-solving,
          I bring a detail-oriented, pragmatic approach to modern web application development and system logic.
        </p>
        <RouterLink class="text-link" to="/portfolio">Explore my projects <span aria-hidden="true">&rarr;</span></RouterLink>
      </div>
    </section>

    <section class="focus-section" aria-labelledby="focus-title">
      <h2 id="focus-title" class="section-heading">Future Developer Focus</h2>
      <div class="focus-grid">
        <article class="focus-card">
          <h3>Frontend Web Development</h3>
          <p>Creating dynamic, accessible interfaces using Vue 3, Vite, JavaScript, HTML5, and modern CSS layout techniques.</p>
        </article>
        <article class="focus-card">
          <h3>Backend &amp; Database Systems</h3>
          <p>Developing structured server logic and relational data stores using Python, Java, C#, Flask, and SQL Server.</p>
        </article>
        <article class="focus-card">
          <h3>Version Control &amp; Cloud Deployment</h3>
          <p>Maintaining clean codebase management and continuous deployment workflows with Git, GitHub, and Netlify.</p>
        </article>
      </div>
    </section>
  </div>
</template>
