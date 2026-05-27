<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Pryas Maurya Portfolio</title>

  <style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #0f172a;
  color: white;
}

header {
  background: #1e293b;
  padding: 20px 50px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
}

.logo {
  font-size: 28px;
  font-weight: bold;
  color: #38bdf8;
}

nav a {
  color: white;
  text-decoration: none;
  margin-left: 20px;
  transition: 0.3s;
}

nav a:hover {
  color: #38bdf8;
}

.hero {
  height: 90vh;
  display: flex;
  justify-content: center;
  align-items: center;
  flex-direction: column;
  text-align: center;
  padding: 20px;
}

.hero h1 {
  font-size: 60px;
  margin-bottom: 20px;
}

.hero span {
  color: #38bdf8;
}

.hero p {
  font-size: 20px;
  max-width: 700px;
  line-height: 1.6;
}

.btn {
  margin-top: 30px;
  padding: 12px 25px;
  background: #38bdf8;
  color: black;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  font-size: 18px;
  transition: 0.3s;
  text-decoration: none;
  font-weight: bold;
}

.btn:hover {
  background: white;
  transform: scale(1.05);
}

section {
  padding: 80px 50px;
}

.section-title {
  text-align: center;
  font-size: 40px;
  margin-bottom: 50px;
  color: #38bdf8;
}

.skills {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.skill-card {
  background: #1e293b;
  padding: 30px;
  border-radius: 15px;
  text-align: center;
  transition: 0.3s;
}

.skill-card:hover {
  transform: translateY(-10px);
  background: #334155;
}

.projects {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
  gap: 30px;
}

.project-card {
  background: #1e293b;
  padding: 25px;
  border-radius: 15px;
  transition: 0.3s;
}

.project-card:hover {
  transform: scale(1.03);
}

.project-card h3 {
  color: #38bdf8;
  margin-bottom: 15px;
}

footer {
  background: #1e293b;
  text-align: center;
  padding: 20px;
  margin-top: 40px;
}

.contact p {
  margin-bottom: 15px;
  font-size: 18px;
}

.github-link {
  color: #38bdf8;
  text-decoration: none;
}

.github-link:hover {
  text-decoration: underline;
}

@media(max-width:768px) {
  .hero h1 {
    font-size: 40px;
  }

  nav {
    display: none;
  }
}
</style>
</head>

<body>

  <header>
    <div class="logo">Pryas Maurya</div>

    <nav>
      <a href="#home">Home</a>
      <a href="#skills">Skills</a>
      <a href="#projects">Projects</a>
      <a href="#contact">Contact</a>
    </nav>
  </header>

  <section class="hero" id="home">
    <h1>Hello, I'm <span>Pryas Maurya</span></h1>

    <p>
      Java Developer | DSA Learner | BCA Student
      passionate about programming, web development,
      and building attractive software projects.
    </p>

    <a href="#projects" class="btn">View Projects</a>
  </section>

  <section id="skills">
    <h2 class="section-title">My Skills</h2>

    <div class="skills">
      <div class="skill-card">
        <h3>Java</h3>
        <p>OOP, DSA, Console Projects</p>
      </div>

      <div class="skill-card">
        <h3>HTML</h3>
        <p>Responsive Website Design</p>
      </div>

      <div class="skill-card">
        <h3>CSS</h3>
        <p>Modern UI & Animation</p>
      </div>

      <div class="skill-card">
        <h3>GitHub</h3>
        <p>Version Control & Projects</p>
      </div>
    </div>
  </section>

  <section id="projects">
    <h2 class="section-title">Projects</h2>

    <div class="projects">

      <div class="project-card">
        <h3>Smart Student Management System</h3>

        <p>
          Java DSA project with searching, sorting,
          ArrayList, animated console UI and OOP concepts.
        </p>

        <br>

        <a class="github-link"
          href="https://github.com/prayasmaurya98/Initial-Java-DSA-Project"
          target="_blank">
          View on GitHub
        </a>
      </div>

      <div class="project-card">
        <h3>Portfolio Website</h3>

        <p>
          Responsive personal portfolio website using
          HTML and CSS with modern design.
        </p>
      </div>

    </div>
  </section>

  <section id="contact" class="contact">
    <h2 class="section-title">Contact Me</h2>

    <p>📧 Email: mauryaprayas.5@gmail.com</p>

    <p>📱 Phone: 9554742039</p>

    <p>
      🔗 GitHub:
      <a class="github-link"
        href="https://github.com/prayasmaurya98"
        target="_blank">
        github.com/prayasmaurya98
      </a>
    </p>
  </section>

  <footer>
    <p>© 2026 Pryas Maurya | All Rights Reserved</p>
  </footer>

</body>
</html>



