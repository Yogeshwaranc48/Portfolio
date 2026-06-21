<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Yogeshwaran C | Portfolio</title>

<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

html{
    scroll-behavior:smooth;
}

body{
    background:#f5f7fb;
    color:#333;
    line-height:1.6;
}

/* Header */

header{
    position:fixed;
    top:0;
    width:100%;
    background:white;
    box-shadow:0 2px 10px rgba(0,0,0,.1);
    z-index:1000;
}

nav{
    max-width:1200px;
    margin:auto;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:15px 20px;
}

.logo{
    font-size:1.5rem;
    font-weight:bold;
    color:#2563eb;
}

.nav-links{
    display:flex;
    list-style:none;
    gap:25px;
}

.nav-links a{
    text-decoration:none;
    color:#333;
    font-weight:500;
}

.nav-links a:hover{
    color:#2563eb;
}

.menu{
    display:none;
    font-size:1.5rem;
    cursor:pointer;
}

/* Hero */

.hero{
    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:center;
    padding:120px 20px 50px;
    background:linear-gradient(135deg,#2563eb,#4f46e5);
    color:white;
}

.hero-content{
    max-width:800px;
    text-align:center;
}

.hero h1{
    font-size:3.5rem;
}

.hero h2{
    margin:10px 0;
    font-weight:400;
}

.hero p{
    margin:20px 0;
    font-size:1.1rem;
}

.btn{
    display:inline-block;
    background:white;
    color:#2563eb;
    padding:12px 25px;
    border-radius:30px;
    text-decoration:none;
    font-weight:bold;
    transition:.3s;
}

.btn:hover{
    transform:translateY(-3px);
}

/* Sections */

section{
    max-width:1200px;
    margin:auto;
    padding:80px 20px;
}

.section-title{
    text-align:center;
    margin-bottom:40px;
    font-size:2.2rem;
    color:#2563eb;
}

/* About */

.about{
    text-align:center;
}

/* Skills */

.skills-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
    gap:20px;
}

.skill-card{
    background:white;
    padding:25px;
    border-radius:15px;
    text-align:center;
    box-shadow:0 5px 15px rgba(0,0,0,.08);
}

.skill-card i{
    font-size:2rem;
    color:#2563eb;
    margin-bottom:10px;
}

/* Projects */

.projects-grid{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(320px,1fr));
    gap:25px;
}

.project{
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 5px 15px rgba(0,0,0,.08);
}

.project-content{
    padding:20px;
}

.project h3{
    margin-bottom:10px;
}

.project a{
    text-decoration:none;
    color:#2563eb;
    font-weight:bold;
}

/* Education */

.timeline{
    display:grid;
    gap:20px;
}

.timeline-item{
    background:white;
    padding:20px;
    border-left:5px solid #2563eb;
    border-radius:10px;
}

/* Achievements */

.achievements ul{
    max-width:800px;
    margin:auto;
}

.achievements li{
    margin:12px 0;
}

/* Contact */

.contact{
    text-align:center;
}

.contact a{
    color:#2563eb;
    text-decoration:none;
    font-weight:bold;
}

footer{
    background:#111827;
    color:white;
    text-align:center;
    padding:20px;
}

/* Mobile */

@media(max-width:768px){

    .hero h1{
        font-size:2.5rem;
    }

    .nav-links{
        display:none;
        position:absolute;
        top:70px;
        right:20px;
        background:white;
        flex-direction:column;
        padding:20px;
        border-radius:10px;
        box-shadow:0 5px 15px rgba(0,0,0,.1);
    }

    .nav-links.show{
        display:flex;
    }

    .menu{
        display:block;
    }
}
</style>
</head>
<body>

<header>
<nav>
<div class="logo">Yogeshwaran C</div>

<ul class="nav-links" id="navLinks">
<li><a href="#about">About</a></li>
<li><a href="#skills">Skills</a></li>
<li><a href="#projects">Projects</a></li>
<li><a href="#education">Education</a></li>
<li><a href="#contact">Contact</a></li>
</ul>

<div class="menu" onclick="toggleMenu()">
<i class="fas fa-bars"></i>
</div>
</nav>
</header>

<section class="hero">
<div class="hero-content">
<h1>YOGESHWARAN C</h1>
<h2>CSE ASPIRANT</h2>
<p>
Aspiring Computer Science Engineering student passionate about
software development, problem-solving, AI automation, and
building innovative digital solutions.
</p>

<a href="#projects" class="btn">View Projects</a>
</div>
</section>

<section id="about">
<h2 class="section-title">About Me</h2>

<div class="about">
<p>
Aspiring Computer Science Engineering student at Panimalar
Engineering College with a strong interest in software
development, innovation, and real-world problem solving.
Passionate about learning modern technologies and contributing
to impactful projects while continuously improving technical
and analytical skills.
</p>
</div>
</section>

<section id="skills">
<h2 class="section-title">Skills</h2>

<div class="skills-grid">

<div class="skill-card">
<i class="fab fa-java"></i>
<h3>Java</h3>
<p>Good Working Proficiency</p>
</div>

<div class="skill-card">
<i class="fas fa-code"></i>
<h3>C / C++</h3>
<p>Programming Fundamentals</p>
</div>

<div class="skill-card">
<i class="fab fa-python"></i>
<h3>Python</h3>
<p>Basic Knowledge</p>
</div>

<div class="skill-card">
<i class="fas fa-globe"></i>
<h3>Web Development</h3>
<p>Frontend & Backend</p>
</div>

<div class="skill-card">
<i class="fas fa-brain"></i>
<h3>Problem Solving</h3>
<p>Analytical Thinking</p>
</div>

<div class="skill-card">
<i class="fas fa-robot"></i>
<h3>AI Automation</h3>
<p>Automation Concepts</p>
</div>

</div>
</section>

<section id="projects">
<h2 class="section-title">Projects</h2>

<div class="projects-grid">

<div class="project">
<div class="project-content">
<h3>Tic-Tac-Toe Web Application</h3>
<p>
Interactive two-player game that automatically detects
winners, declares draws, and allows instant restart.
</p>
<br>
<a href="https://github.com/VKAY123/tic-tac-toe" target="_blank">
View Project →
</a>
</div>
</div>

<div class="project">
<div class="project-content">
<h3>OmniHealth Design System</h3>
<p>
Healthcare UI design system focused on medical records,
prescriptions, reports, and appointment booking workflows.
</p>
<br>
<a href="https://www.figma.com/make/B4sWomJNPckm2vMwmOWaYY/OmniHealth-Design-System?p=f" target="_blank">
View Design →
</a>
</div>
</div>

</div>
</section>

<section id="education">
<h2 class="section-title">Education</h2>

<div class="timeline">

<div class="timeline-item">
<h3>B.E Computer Science & Engineering</h3>
<p>Panimalar Engineering College</p>
<p>2024 - 2028 | CGPA: 8.9</p>
</div>

<div class="timeline-item">
<h3>Higher Secondary (HSC)</h3>
<p>2023 - 2024 | 88%</p>
</div>

<div class="timeline-item">
<h3>SSLC</h3>
<p>2021 - 2022 | 89%</p>
</div>

</div>
</section>

<section class="achievements">
<h2 class="section-title">Achievements</h2>

<ul>
<li>🏆 Secured 5th Place in the 8th International Conference at Panimalar Engineering College.</li>
<li>🏆 Secured 3rd Place in PromptVerse at Sairam Engineering College.</li>
<li>🏆 Completed Virtual Internship at MicroIT.</li>
<li>🏆 NPTEL Programming in Java – Elite Gold (97%).</li>
<li>🏆 Completed On-site Internship at Agnie.</li>
</ul>
</section>

<section id="contact" class="contact">
<h2 class="section-title">Contact</h2>

<p>Connect with me on LinkedIn</p>
<br>

<a href="https://www.linkedin.com/in/yogeshwaran-c-a17484329" target="_blank">
<i class="fab fa-linkedin"></i>
 LinkedIn Profile
</a>
</section>

<footer>
<p>© 2026 Yogeshwaran C | Portfolio Website</p>
</footer>

<script>
function toggleMenu(){
    document.getElementById("navLinks")
    .classList.toggle("show");
}
</script>

</body>
</html>
