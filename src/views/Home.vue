<template>
  <div class="home-page">
    <section class="hero-section">
      <img 
        src="/headshot.png" 
        alt="Anthony Luebbe Headshot" 
        class="profile-pic"
      />
      <div class="hero-content">
        <h1>Anthony Luebbe</h1>
        <h2 class="subtitle">Future Systems & Software Developer</h2>
        <p>
          Welcome to my portfolio! I am currently pursuing an Associate of Applied Science in 
          Information Technology & Systems Development at Central Community College.
        </p>
        <p>
          With extensive practical experience in operations, quality control, and technical problem-solving, 
          I bring a detail-oriented, pragmatic approach to modern web application development and system logic.
        </p>
      </div>
    </section>

    <section class="focus-section">
      <h2>Future Developer Focus</h2>
      <div class="focus-grid">
        <div class="focus-card">
          <h3>Frontend Web Development</h3>
          <p>Creating dynamic, accessible interfaces using Vue 3, Vite, JavaScript, HTML5, and modern CSS layout techniques.</p>
        </div>
        <div class="focus-card">
          <h3>Backend & Database Systems</h3>
          <p>Developing structured server logic and relational data stores using Python, Java, C#, Flask, and SQL Server.</p>
        </div>
        <div class="focus-card">
          <h3>Version Control & Cloud Deployment</h3>
          <p>Maintaining clean codebase management and continuous deployment workflows with Git, GitHub, and Netlify.</p>
        </div>
      </div>
    </section>
  </div>
</template>

<style scoped>
.home-page {
  max-width: 1000px;
  margin: 0 auto;
  padding: 0 1rem;
}
.hero-section {
  display: flex;
  align-items: center;
  gap: 2.5rem;
  padding: 2rem 0;
}
.profile-pic {
  width: 220px;
  height: 220px;
  border-radius: 50%;
  object-fit: cover;
  border: 4px solid #0066cc;
  box-shadow: 0 4px 10px rgba(0,0,0,0.15);
  flex-shrink: 0;
}
.hero-content h1 {
  font-size: 2.5rem;
  color: #2c3e50;
  margin-bottom: 0.5rem;
}
.subtitle {
  font-size: 1.25rem;
  color: #0066cc;
  margin-bottom: 1.5rem;
}
.focus-section {
  margin-top: 2rem;
}
.focus-section h2 {
  margin-bottom: 1.5rem;
  color: #2c3e50;
}
.focus-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
  gap: 1.5rem;
}
.focus-card {
  border: 1px solid #e1e4e8;
  border-radius: 8px;
  padding: 1.5rem;
  background: #fff;
  box-shadow: 0 2px 4px rgba(0,0,0,0.05);
}
.focus-card h3 {
  color: #0066cc;
  margin-bottom: 0.75rem;
}

@media (max-width: 768px) {
  .hero-section {
    flex-direction: column;
    text-align: center;
  }
}
</style>