Shodora<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SHODARA | Future Technology</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{background:#060B18;color:white;font-family:Arial,sans-serif}
header{display:flex;justify-content:space-between;align-items:center;padding:22px 7%;border-bottom:1px solid #1D3150}
.logo{font-size:26px;font-weight:bold;letter-spacing:3px;color:#55A5FF}
nav{display:flex;gap:18px;align-items:center}
nav a{color:#B8C9E5;text-decoration:none;font-size:13px}
.lang{background:#152744;color:white;border:1px solid #3268A5;padding:9px;border-radius:8px}
.hero{min-height:510px;display:flex;flex-direction:column;justify-content:center;align-items:center;text-align:center;padding:70px 20px;background:radial-gradient(ellipse at center,#16366B 0%,#060B18 65%)}
.tag{color:#65B2FF;letter-spacing:3px;font-size:12px}
h1{font-size:clamp(40px,9vw,68px);margin:25px 0;line-height:1.1}
h1 span{color:#54A4FF}
.hero p{color:#B6C5DE;line-height:1.8;max-width:550px}
.btn{margin-top:30px;padding:15px 27px;background:#247BFF;color:white;border:0;border-radius:10px;font-size:16px;cursor:pointer}
section{padding:65px 7%;text-align:center}
section h2{font-size:30px;margin-bottom:14px}
.sub{color:#9EACC5;margin-bottom:35px}
.cards{display:grid;grid-template-columns:repeat(2,1fr);gap:18px}
.card{background:linear-gradient(145deg,#142744,#0B1428);border:1px solid #29466E;border-radius:16px;padding:28px 20px;text-align:left}
.card h3{color:#64AEFF;margin-bottom:12px}
.card p{color:#AABBD5;line-height:1.7;font-size:14px}
.card b{display:block;margin-bottom:15px;font-size:25px}
.about{background:#0B1428}
footer{padding:35px;text-align:center;color:#8193B1;border-top:1px solid #1D3150}
@media(max-width:600px){nav a{display:none}.cards{grid-template-columns:1fr}}
</style>
</head>
<body>
<header>
<div class="logo">SHODARA.</div>
<nav>
<a href="#home">Home</a>
<a href="#services">Services</a>
<a href="#about">About</a>
<select class="lang" onchange="changeLang(this.value)">
<option value="uz">UZ</option>
<option value="en">EN</option>
<option value="ru">RU</option>
</select>
</nav>
</header>
<div class="hero" id="home">
<div class="tag">THE FUTURE STARTS HERE</div>
<h1>BUILDING<br><span>THE FUTURE.</span></h1>
<p id="description">SHODARA — texnologiya, sun'iy intellekt va yangi imkoniyatlar birlashadigan platforma.</p>
<button class="btn" onclick="explore()">Explore SHODARA →</button>
</div>
<section id="services">
<h2>Our Ecosystem</h2>
<p class="sub">One vision. Infinite possibilities.</p>
<div class="cards">
<div class="card"><b>✦</b><h3>SHODARA AI</h3><p>Sun'iy intellekt va aqlli texnologiyalar.</p></div>
<div class="card"><b>◇</b><h3>SHODARA LEARN</h3><p>Bilim, ta'lim va yangi ko'nikmalar.</p></div>
<div class="card"><b>↗</b><h3>SHODARA BUSINESS</h3><p>Startup, biznes va innovatsiyalar.</p></div>
<div class="card"><b>◎</b><h3>SHODARA WORLD</h3><p>Global hamjamiyat va imkoniyatlar.</p></div>
</div>
</section>
<section class="about" id="about">
<h2>Our Vision</h2>
<p class="sub">Innovating Tomorrow Together.<br>We create possibilities for a better future.</p>
</section>
<footer>© 2026 SHODARA Technology Group<br><br>Dream. Build. Innovate.</footer>
<script>
function explore(){
document.getElementById("services").scrollIntoView({behavior:"smooth"});
}
function changeLang(lang){
const text={
uz:"SHODARA — texnologiya, sun'iy intellekt va yangi imkoniyatlar birlashadigan platforma.",
en:"SHODARA — a platform connecting technology, artificial intelligence and new opportunities.",
ru:"SHODARA — платформа, объединяющая технологии, искусственный интеллект и новые возможности."
};
document.getElementById("description").textContent=text[lang];
}
</script>
</body>
</html>
# Shodara