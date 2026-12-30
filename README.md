


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>My Portfolio</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
font-family:Arial,sans-serif;
background:#0f172a;
color:white;
text-align:center;
}
nav{padding:25px;font-size:22px;color:#38bdf8}
.hero{padding:100px 20px}
h1{font-size:42px;margin-bottom:15px}
h1 span{color:#38bdf8}
p{color:#cbd5e1;line-height:1.8}
button{
margin-top:25px;padding:13px 25px;
background:#38bdf8;border:0;
border-radius:8px;font-weight:bold;
cursor:pointer;
}
section{padding:35px 20px}
.card{
background:#1e293b;margin:15px auto;
padding:25px;border-radius:12px;
max-width:500px;
}
footer{padding:25px;color:#94a3b8}
</style>
</head>
<body>
<nav>MY PORTFOLIO</nav>

<div class="hero">
<h1>Hello, I'm <span>Nawfal</span></h1>
<h2>First Year CSE Student</h2>
<p>Learning Programming | Exploring Technology | Building My Future</p>
<button onclick="document.getElementById('about').scrollIntoView({behavior:'smooth'})">
Explore More
</button>
</div>

<section id="about">
<div class="card">
<h2>About Me</h2>
<p>I am a Computer Science Engineering student passionate about technology, coding and learning new skills.</p>
</div>
</section>

<section>
<div class="card">
<h2>My Skills</h2>
<p>HTML • CSS • Python • GitHub • Problem Solving</p>
</div>
</section>

<section>
<div class="card">
<h2>My Goals</h2>
<p>Become a skilled software developer and build useful projects.</p>
</div>
</section>

<footer>© 2026 Nawfal | Built with HTML & CSS</footer>
</body>
</html>
