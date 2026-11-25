<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>NS LORD | Future Starts Here</title>

<style>
@import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;600;700;800&family=Poppins:wght@300;400;500;600;700;800&display=swap');

:root{
 --purple:#9b4dff;
 --gold:#ffd36b;
 --black:#080610;
 --panel:#151020;
 --white:#fff;
}

*{margin:0;padding:0;box-sizing:border-box;scroll-behavior:smooth}

body{
 background:var(--black);
 color:white;
 font-family:Poppins,sans-serif;
 overflow-x:hidden;
}

body:before{
 content:"";
 position:fixed;
 width:500px;height:500px;
 background:#7b2cff;
 filter:blur(160px);
 opacity:.18;
 top:-200px;left:-150px;
 pointer-events:none;
 z-index:-1;
}

body:after{
 content:"";
 position:fixed;
 width:400px;height:400px;
 background:#d99b25;
 filter:blur(160px);
 opacity:.13;
 bottom:-200px;right:-150px;
 pointer-events:none;
 z-index:-1;
}

header{
 position:sticky;top:0;z-index:10;
 display:flex;align-items:center;
 justify-content:space-between;
 padding:17px 7%;
 background:#0b0815dd;
 backdrop-filter:blur(18px);
 border-bottom:1px solid #ffffff15;
}

.logo{
 font-family:Orbitron,sans-serif;
 font-size:23px;font-weight:800;
 color:var(--gold);
 letter-spacing:2px;
 text-shadow:0 0 18px #ffc65b80;
}

.logo span{color:var(--purple)}

nav{display:flex;gap:24px;align-items:center}

nav a{
 color:#ddd;text-decoration:none;
 font-size:13px;transition:.3s;
}
nav a:hover{color:var(--gold)}

.menu{
 display:none;background:none;
 color:white;border:0;font-size:25px;
}

.btn{
 display:inline-block;
 padding:12px 23px;
 border:0;border-radius:9px;
 background:linear-gradient(110deg,#8139ed,#b46aff,#f3c45e);
 color:white;font-weight:700;
 cursor:pointer;text-decoration:none;
 box-shadow:0 0 24px #9b4dff40;
 transition:.3s;
}
.btn:hover{transform:translateY(-4px);box-shadow:0 0 30px #b46aff90}

.hero{
 min-height:650px;
 display:flex;align-items:center;
 justify-content:space-between;
 padding:70px 9%;
 gap:40px;
}

.hero-text{max-width:590px}

.tag{
 display:inline-block;
 padding:8px 15px;
 border:1px solid #a45aff77;
 color:#d5aaff;
 border-radius:30px;
 font-size:12px;
 margin-bottom:22px;
 background:#8d40ff14;
}

h1{
 font-size:clamp(43px,7vw,76px);
 line-height:1.12;
 font-weight:800;
}
.gradient{
 background:linear-gradient(90deg,#b66cff,#fbd36d);
 -webkit-background-clip:text;
 color:transparent;
}

.hero p{
 color:#b9b3c7;
 line-height:1.9;
 margin:22px 0 30px;
 font-size:15px;
}

.hero-art{
 width:340px;height:340px;
 position:relative;flex-shrink:0;
 display:grid;place-items:center;
 perspective:900px;
}

.core{
 width:190px;height:190px;
 border-radius:50%;
 background:radial-gradient(circle at 30% 25%,#e6c1ff,#8c36f3 35%,#17052c 75%);
 box-shadow:0 0 45px #a44dff,0 0 100px #7d27d7;
 display:grid;place-items:center;
 font-family:Orbitron;
 font-size:35px;font-weight:800;
 color:#fff;
 animation:float 4s ease-in-out infinite;
}

.ring{
 position:absolute;
 width:290px;height:100px;
 border:2px solid #e6b85e;
 border-radius:50%;
 transform:rotate(-30deg);
 box-shadow:0 0 15px #d8a94e;
 animation:spin 8s linear infinite;
}

.ring.two{
 width:300px;height:300px;
 border:1px solid #a24dff;
 transform:rotateX(65deg);
 animation:spin2 12s linear infinite;
}

@keyframes spin{to{transform:rotate(330deg)}}
@keyframes spin2{to{transform:rotateX(65deg) rotateZ(360deg)}}
@keyframes float{50%{transform:translateY(-18px) rotateY(10deg)}}

.section{padding:80px 8%;}

.section-title{text-align:center;margin-bottom:45px}
.section-title h2{
 font-size:clamp(27px,4vw,42px);
 font-family:Orbitron;
}
.section-title p{color:#aaa;margin-top:12px;font-size:14px}

.cards{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:20px;
}

.card{
 background:linear-gradient(145deg,#1d142b,#100d18);
 border:1px solid #a65cff35;
 padding:27px;
 border-radius:17px;
 transition:.35s;
 position:relative;
 overflow:hidden;
}
.card:hover{
 transform:translateY(-9px);
 border-color:#e8bb5c;
 box-shadow:0 15px 45px #8c36f32a;
}
.card .emoji{font-size:35px;margin-bottom:18px}
.card h3{color:var(--gold);margin-bottom:10px}
.card p{color:#aaa;font-size:13px;line-height:1.8}

.about{
 display:grid;
 grid-template-columns:1fr 1fr;
 align-items:center;gap:45px;
}
.about-art{
 min-height:270px;
 border:1px solid #a85aff55;
 border-radius:20px;
 display:grid;place-items:center;
 background:radial-gradient(circle,#44206e,#100b1b 70%);
}
.about-art div{
 font-family:Orbitron;font-size:48px;
 color:var(--gold);
 text-shadow:0 0 30px #a45aff;
}
.about p{color:#aaa;line-height:2;margin:18px 0}

.toolbox{
 background:#100c19;
 border:1px solid #a45aff44;
 border-radius:20px;
 padding:25px;
 max-width:800px;margin:auto;
}
input,textarea{
 width:100%;padding:14px;
 margin:9px 0 17px;
 background:#090710;color:white;
 border:1px solid #6d4196;
 border-radius:9px;
 font:inherit;
}
textarea{min-height:110px;resize:vertical}
label{font-size:13px;color:#d7b8ff}
.output{
 min-height:70px;padding:15px;
 background:#080610;border-radius:9px;
 color:#eee;white-space:pre-wrap;
 line-height:1.8;
}

.stats{
 display:grid;
 grid-template-columns:repeat(3,1fr);
 gap:15px;margin-top:30px;
}
.stat{
 text-align:center;padding:20px;
 border:1px solid #a45aff35;
 border-radius:12px;background:#151020;
}
.stat strong{display:block;color:var(--gold);font-size:27px}
.stat span{font-size:12px;color:#aaa}

footer{
 border-top:1px solid #ffffff15;
 padding:30px 7%;text-align:center;
 color:#888;font-size:13px;
}
footer strong{color:var(--gold)}

@media(max-width:700px){
 header{padding:15px 5%}
 .menu{display:block}
 nav{
  display:none;position:absolute;
  top:65px;left:0;width:100%;
  background:#100b1b;
  padding:20px;flex-direction:column;
  border-bottom:1px solid #a45aff55;
 }
 nav.open{display:flex}
 .hero{
  flex-direction:column;text-align:center;
  padding:65px 7%;min-height:auto;
 }
 .hero-art{width:280px;height:280px}
 .core{width:155px;height:155px;font-size:29px}
 .ring{width:240px;height:85px}
 .ring.two{width:250px;height:250px}
 .about{grid-template-columns:1fr}
 .section{padding:60px 6%}
 .stats{grid-template-columns:1fr}
}
</style>
</head>

<body>

<header>
 <div class="logo">NS <span>LORD.</span></div>
 <button class="menu" onclick="toggleMenu()">☰</button>
 <nav id="nav">
  <a href="#home" onclick="closeMenu()">Home</a>
  <a href="#services" onclick="closeMenu()">Services</a>
  <a href="#about" onclick="closeMenu()">About</a>
  <a href="#ai" onclick="closeMenu()">AI Studio</a>
  <a href="#contact" onclick="closeMenu()">Contact</a>
 </nav>
</header>

<main>

<section class="hero" id="home">
 <div class="hero-text">
  <span class="tag">✦ THE NEXT GENERATION EXPERIENCE</span>
  <h1>WELCOME TO<br><span class="gradient">NS LORD</span></h1>
  <p>
   Think Beyond Limits. Create Beyond Imagination.
   Discover a futuristic digital experience with creativity,
   technology and artificial intelligence.
  </p>
  <a class="btn" href="#services">EXPLORE NOW ↗</a>
 </div>

 <div class="hero-art">
  <div class="ring"></div>
  <div class="ring two"></div>
  <div class="core">NS</div>
 </div>
</section>

<section class="section" id="services">
 <div class="section-title">
  <h2>OUR <span class="gradient">UNIVERSE</span></h2>
  <p>Explore the world of modern technology</p>
 </div>

 <div class="cards">
  <div class="card">
   <div class="emoji">🤖</div>
   <h3>AI Technology</h3>
   <p>Explore smart AI experiences and intelligent digital tools.</p>
  </div>
  <div class="card">
   <div class="emoji">🎨</div>
   <h3>Creative Studio</h3>
   <p>Bring your ideas to life with modern creative experiences.</p>
  </div>
  <div class="card">
   <div class="emoji">🚀</div>
   <h3>Future Projects</h3>
   <p>Discover innovative ideas, projects and new possibilities.</p>
  </div>
  <div class="card">
   <div class="emoji">🌐</div>
   <h3>Digital World</h3>
   <p>A new space for learning, innovation and digital growth.</p>
  </div>
 </div>
</section>

<section class="section" id="about">
 <div class="about">
  <div class="about-art">
   <div>NS LORD</div>
  </div>
  <div>
   <span class="tag">ABOUT OUR BRAND</span>
   <h2>BUILT FOR THE <span class="gradient">FUTURE.</span></h2>
   <p>
    NS LORD is a modern digital platform concept designed
    around innovation, creativity and technology.
    Our vision is to make the digital world more exciting,
    useful and accessible.
   </p>
   <a href="#ai" class="btn">DISCOVER MORE</a>
  </div>
 </div>
</section>

<section class="section" id="ai">
 <div class="section-title">
  <h2>NS LORD <span class="gradient">AI STUDIO</span></h2>
  <p>Your personal mini writing assistant</p>
 </div>

 <div class="toolbox">
  <label>Enter your topic or idea</label>
  <textarea id="idea" placeholder="Write your idea here..."></textarea>
  <button class="btn" onclick="generateIdea()">GENERATE IDEA ✨</button>
  <div class="output" id="output">Your generated idea will appear here.</div>
  <small style="color:#888">
   This is an offline demo writing tool, not a connected AI model.
  </small>
 </div>
</section>

<section class="section" id="contact">
 <div class="section-title">
  <h2>CONNECT WITH <span class="gradient">US</span></h2>
  <p>Have an idea? Let's make something amazing.</p>
 </div>
 <div class="toolbox">
  <label>Your Name</label>
  <input id="name" placeholder="Enter your name">
  <label>Your Message</label>
  <textarea id="message" placeholder="Write your message..."></textarea>
  <button class="btn" onclick="sendMessage()">SEND MESSAGE ↗</button>
  <div class="output" id="contactOutput">Your message will be prepared here.</div>
 </div>
</section>

</main>

<footer>
 <strong>NS LORD</strong> © 2026 | Designed for the Future.
 <br><br> PURPLE • GOLDEN • BLACK
</footer>

<script>
function toggleMenu(){
 document.getElementById("nav").classList.toggle("open");
}
function closeMenu(){
 document.getElementById("nav").classList.remove("open");
}

function generateIdea(){
 const text=document.getElementById("idea").value.trim();
 const output=document.getElementById("output");

 if(!text){
  output.textContent="Please enter a topic first.";
  return;
 }

 const ideas=[
  "Create a modern project around: "+text,
  "Build a creative digital experience focused on: "+text,
  "Explore three possibilities for: "+text,
  "Turn this concept into a practical project: "+text
 ];
 const result=ideas[Math.floor(Math.random()*ideas.length)];
 output.textContent="✨ NS LORD IDEA\n\n"+result+
 "\n\nNext step: Write a simple plan, identify your audience and build a prototype.";
}

function sendMessage(){
 const name=document.getElementById("name").value.trim();
 const message=document.getElementById("message").value.trim();
 const output=document.getElementById("contactOutput");

 if(!name||!message){
  output.textContent="Please fill in both fields.";
  return;
 }

 const text="Name: "+name+"\nMessage: "+message;
 output.textContent="Your message is ready:\n\n"+text;
}
</script>

</body>
</html>
