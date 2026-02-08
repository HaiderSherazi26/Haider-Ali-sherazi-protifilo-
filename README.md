# Haider-Ali-sherazi-protifilo-
Sherazi the king of vehari 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Haider Ali - Personal Portfolio Website">
<meta name="author" content="Haider Ali">
<title>Haider Ali Portfolio</title>
<link rel="stylesheet" href="style.css">
</head>
<body>

<!-- Navigation -->
<nav>
  <div class="logo">Haider Ali</div>
  <ul>
    <li><a href="#home">Home</a></li>
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- Hero Section -->
<section class="hero" id="home">
  <h1>Haider Ali</h1>
  <p>Web Developer & Designer</p>
  <button>Contact Me</button>
</section>

<!-- About Section -->
<section id="about">
  <h2>About Me</h2>
  <div class="about">
    <img src="images/profile.jpg" alt="Haider Ali">
    <div class="bio">
      <p>Hello! I am Haider Ali, a passionate web developer and designer. I create modern and responsive websites using HTML, CSS, and JavaScript.</p>
    </div>
  </div>
</section>

<!-- Skills Section -->
<section id="skills">
  <h2>Skills</h2>
  <div class="skills">
    <div class="skill"><div class="skill-name">HTML</div><div class="skill-bar"><div style="width:90%;">90%</div></div></div>
    <div class="skill"><div class="skill-name">CSS</div><div class="skill-bar"><div style="width:85%;">85%</div></div></div>
    <div class="skill"><div class="skill-name">JavaScript</div><div class="skill-bar"><div style="width:70%;">70%</div></div></div>
  </div>
</section>

<!-- Projects Section -->
<section id="projects">
  <h2>Projects</h2>
  <div class="projects">
    <div class="project-card">
      <h3>Project One</h3>
      <p>Modern portfolio website built with HTML and CSS.</p>
      <a href="#">View Project</a>
    </div>
    <div class="project-card">
      <h3>Project Two</h3>
      <p>Responsive landing page design using pure CSS.</p>
      <a href="#">View Project</a>
    </div>
    <div class="project-card">
      <h3>Project Three</h3>
      <p>Interactive JavaScript web app for learning purposes.</p>
      <a href="#">View Project</a>
    </div>
  </div>
</section>

<!-- Contact Section -->
<section id="contact">
  <h2>Contact Me</h2>
  <div class="contact">
    <form>
      <input type="text" placeholder="Your Name" required>
      <input type="email" placeholder="Your Email" required>
      <textarea placeholder="Your Message" rows="5" required></textarea>
      <button type="submit">Send Message</button>
    </form>
  </div>
</section>

<!-- Footer -->
<footer>
  <p>&copy; 2026 Haider Ali | Follow me: 
    <a href="#">Facebook</a> | 
    <a href="#">Twitter</a> | 
    <a href="#">Instagram</a>
  </p>
</footer>

</body>
</html>/* Reset & Base */
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif;}
body{line-height:1.6;background-color:#f4f4f4;color:#333;}
a{text-decoration:none;color:inherit;}

/* Navigation */
nav{background-color:#1e1e1e;color:#fff;display:flex;justify-content:space-between;align-items:center;padding:1rem 2rem;position:sticky;top:0;z-index:100;}
nav .logo{font-size:1.5rem;font-weight:bold;}
nav ul{display:flex;list-style:none;}
nav ul li{margin-left:1.5rem;}
nav ul li a{color:#fff;transition:0.3s;}
nav ul li a:hover{color:#00bcd4;}

/* Hero Section */
.hero{display:flex;flex-direction:column;justify-content:center;align-items:center;height:100vh;text-align:center;background:linear-gradient(rgba(0,0,0,0.5),rgba(0,0,0,0.5)),url('https://via.placeholder.com/1920x1080') no-repeat center center/cover;color:#fff;}
.hero h1{font-size:3rem;margin-bottom:1rem;}
.hero p{font-size:1.2rem;margin-bottom:2rem;}
.hero button{padding:0.8rem 1.5rem;border:none;background-color:#00bcd4;color:#fff;cursor:pointer;font-size:1rem;transition:0.3s;}
.hero button:hover{background-color:#0097a7;}

/* Sections */
section{padding:5rem 2rem;max-width:1200px;margin:auto;}
h2{text-align:center;margin-bottom:3rem;font-size:2.5rem;color:#1e1e1e;}

/* About */
.about{display:flex;flex-wrap:wrap;align-items:center;justify-content:center;gap:2rem;}
.about img{width:300px;border-radius:50%;}
.about .bio{max-width:600px;font-size:1.1rem;}

/* Skills */
.skills{display:flex;flex-direction:column;gap:1.5rem;max-width:600px;margin:auto;}
.skill{margin-bottom:1rem;}
.skill-name{margin-bottom:0.5rem;}
.skill-bar{height:20px;background-color:#ddd;border-radius:10px;overflow:hidden;}
.skill-bar div{height:100%;width:0;background-color:#00bcd4;text-align:right;padding-right:0.5rem;color:#fff;border-radius:10px;animation: fillSkill 2s forwards;}
@keyframes fillSkill{to{width:100%;}}

/* Projects */
.projects{display:grid;grid-template-columns:repeat(auto-fit,minmax(250px,1fr));gap:2rem;}
.project-card{background-color:#fff;padding:1.5rem;border-radius:10px;box-shadow:0 4px 6px rgba(0,0,0,0.1);transition:0.3s;}
.project-card:hover{transform:translateY(-5px);}
.project-card h3{margin-bottom:1rem;}
.project-card a{color:#00bcd4;}

/* Contact */
.contact form{max-width:600px;margin:auto;display:flex;flex-direction:column;gap:1rem;}
.contact input,.contact textarea{padding:0.8rem;border-radius:5px;border:1px solid #ccc;font-size:1rem;}
.contact button{padding:0.8rem;background-color:#00bcd4;color:#fff;border:none;cursor:pointer;font-size:1rem;}
.contact button:hover{background-color:#0097a7;}

/* Footer */
footer{background-color:#1e1e1e;color:#fff;text-align:center;padding:2rem;}
footer a{margin:0 0.5rem;color:#00bcd4;}

/* Responsive */
@media(max-width:768px){.about{flex-direction:column;}nav ul{flex-direction:column;margin-top:1rem;}nav ul li{margin:0.5rem 0;}}
