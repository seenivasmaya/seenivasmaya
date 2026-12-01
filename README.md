<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Seenivasa Maya K · ECE · Embedded Systems</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Fira+Code:wght@400;500&family=Poppins:wght@400;600;700&display=swap">
<style>
:root{--bg:#F4F7EC;--card:#FBFCF7;--ink:#1F3D2F;--green:#2F6B4F;--copper:#C77B30;--line:#C9D4BC;--muted:#5B6B5F;--red:#E5533D;--mono:'Fira Code','Courier New',monospace;--sans:'Poppins',system-ui,sans-serif}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:var(--sans);color:var(--ink);background:var(--bg);background-image:linear-gradient(var(--line) 1px,transparent 1px),linear-gradient(90deg,var(--line) 1px,transparent 1px);background-size:32px 32px;background-attachment:fixed;line-height:1.6}
body::before{content:"";position:fixed;inset:0;background:var(--bg);opacity:.82;z-index:-1}
a{color:inherit;text-decoration:none}
section{max-width:1000px;margin:0 auto;padding:72px 20px 24px}
h2{font-family:var(--mono);font-size:1.5rem;color:var(--green);margin-bottom:28px;display:flex;align-items:center;gap:10px}
h2::before{content:"";width:12px;height:12px;border-radius:50%;border:3px solid var(--copper);background:var(--bg)}
h2::after{content:"";flex:1;height:3px;background:var(--copper);opacity:.35;border-radius:2px}
nav{position:sticky;top:0;z-index:20;background:rgba(244,247,236,.92);backdrop-filter:blur(8px);border-bottom:2px solid var(--line);display:flex;justify-content:center;gap:6px;flex-wrap:wrap;padding:10px;font-family:var(--mono);font-size:.82rem}
nav a{padding:4px 12px;border-radius:20px;color:var(--muted);transition:.2s}
nav a:hover{background:var(--green);color:#fff}
/* hero */
.hero{position:relative;min-height:88vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:40px 20px;overflow:hidden}
.hero svg{position:absolute;inset:0;width:100%;height:100%;z-index:0}
.trace{fill:none;stroke:var(--copper);stroke-width:3;stroke-linecap:round;stroke-linejoin:round;opacity:.35}
.pulse{fill:none;stroke:var(--green);stroke-width:3;stroke-linecap:round;stroke-linejoin:round;stroke-dasharray:14 520;animation:flow 5s linear infinite}
.pulse:nth-of-type(2n){animation-duration:7s;stroke:var(--copper)}
@keyframes flow{to{stroke-dashoffset:-534}}
.pad{fill:var(--bg);stroke:var(--copper);stroke-width:3}
.hero>*:not(svg){position:relative;z-index:1}
.led{width:16px;height:16px;border-radius:50%;background:var(--red);box-shadow:0 0 0 0 rgba(229,83,61,.5);animation:blink 1.6s infinite;margin-bottom:18px}
@keyframes blink{0%,100%{opacity:1;box-shadow:0 0 0 0 rgba(229,83,61,.5)}50%{opacity:.35;box-shadow:0 0 0 14px rgba(229,83,61,0)}}
.hi{font-family:var(--mono);color:var(--copper);letter-spacing:2px}
h1{font-size:clamp(2.2rem,7vw,4.2rem);line-height:1.1;margin:6px 0 10px;font-weight:700}
.role{font-family:var(--mono);font-size:clamp(1rem,2.6vw,1.35rem);color:var(--green);min-height:2em}
.role::after{content:"▌";animation:cur 1s steps(1) infinite;color:var(--copper)}
@keyframes cur{50%{opacity:0}}
.btns{display:flex;gap:12px;flex-wrap:wrap;justify-content:center;margin-top:22px}
.btn{padding:10px 22px;border-radius:30px;border:2px solid var(--green);font-weight:600;font-size:.9rem;transition:.25s}
.btn.fill{background:var(--green);color:#fff}
.btn:hover{transform:translateY(-3px);box-shadow:0 8px 18px rgba(47,107,79,.25);background:var(--copper);border-color:var(--copper);color:#fff}
.wave{margin-top:26px;width:min(420px,80vw);height:34px}
.wave path{fill:none;stroke:var(--green);stroke-width:2.5;stroke-dasharray:8 6;animation:dash 1.2s linear infinite}
@keyframes dash{to{stroke-dashoffset:-28}}
/* cards */
.card{background:var(--card);border:2px solid var(--line);border-radius:16px;padding:22px;transition:.3s}
.card:hover{transform:translateY(-6px);border-color:var(--copper);box-shadow:0 14px 28px rgba(31,61,47,.12)}
.grid{display:grid;gap:18px}
.g2{grid-template-columns:repeat(auto-fit,minmax(300px,1fr))}
.g3{grid-template-columns:repeat(auto-fit,minmax(250px,1fr))}
.tag{display:inline-block;font-family:var(--mono);font-size:.75rem;padding:3px 10px;border-radius:14px;background:#E6EEDB;color:var(--green);margin:3px 3px 0 0;border:1px solid var(--line);transition:.2s}
.tag:hover{background:var(--copper);color:#fff;border-color:var(--copper);transform:scale(1.08)}
.tag.c{background:#F7E9D6;color:#8A5320}
/* about */
.sum{font-size:1.05rem;max-width:720px;margin-bottom:30px}
.flow{display:flex;align-items:center;justify-content:center;flex-wrap:wrap;gap:0;margin-top:10px}
.node{background:var(--card);border:2px solid var(--green);border-radius:12px;padding:12px 16px;font-family:var(--mono);font-size:.82rem;text-align:center;min-width:104px}
.node b{display:block;color:var(--copper)}
.link{width:56px;height:4px;background:var(--line);position:relative;border-radius:2px;overflow:hidden}
.link::after{content:"";position:absolute;top:0;left:-14px;width:14px;height:4px;background:var(--copper);animation:move 1.4s linear infinite}
@keyframes move{to{left:100%}}
/* skills */
.sk h3{font-family:var(--mono);font-size:.9rem;color:var(--copper);margin-bottom:8px}
/* projects */
.proj h3{font-size:1.1rem;margin:8px 0}
.proj ul{list-style:none;margin:10px 0}
.proj li{padding-left:20px;position:relative;font-size:.92rem;margin:4px 0}
.proj li::before{content:"";position:absolute;left:0;top:.6em;width:10px;height:3px;background:var(--copper);border-radius:2px}
.ico{font-size:1.8rem;display:inline-block;animation:bob 3s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(-6px)}}
.soon{font-family:var(--mono);font-size:.75rem;color:var(--muted);margin-top:8px}
/* timeline */
.tl{border-left:3px dashed var(--copper);margin-left:8px;padding-left:24px}
.tl .card{margin-bottom:18px;position:relative}
.tl .card::before{content:"";position:absolute;left:-36px;top:26px;width:14px;height:14px;border-radius:50%;background:var(--green);border:3px solid var(--bg)}
.yr{font-family:var(--mono);color:var(--copper);font-size:.85rem}
.score{display:inline-block;font-family:var(--mono);font-weight:500;color:var(--green);font-size:1.6rem}
/* certs */
.cert .by{font-family:var(--mono);font-size:.75rem;color:var(--muted)}
.cert h3{font-size:.95rem;margin:6px 0}
.badge{display:inline-block;font-family:var(--mono);font-size:.72rem;background:var(--green);color:#fff;border-radius:6px;padding:2px 8px}
/* marquee */
.mq{overflow:hidden;border-top:2px solid var(--line);border-bottom:2px solid var(--line);padding:14px 0;margin-top:10px}
.mq div{display:flex;gap:40px;width:max-content;font-family:var(--mono);color:var(--green);animation:mq 22s linear infinite}
.mq span::before{content:"◆ ";color:var(--copper)}
@keyframes mq{to{transform:translateX(-50%)}}
/* contact */
.contact a.card{display:block;text-align:center}
.contact .l{font-family:var(--mono);font-size:.78rem;color:var(--copper)}
footer{text-align:center;font-family:var(--mono);font-size:.8rem;color:var(--muted);padding:50px 20px 40px}
.rv{opacity:0;transform:translateY(28px);transition:opacity .7s,transform .7s}
.rv.in{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}.rv{opacity:1;transform:none}}
</style>
</head>
<body>
<nav>
  <a href="#home">home</a><a href="#about">about</a><a href="#skills">skills</a><a href="#projects">projects</a><a href="#education">education</a><a href="#certs">certs</a><a href="#contact">contact</a>
</nav>

<header class="hero" id="home">
  <svg viewBox="0 0 1000 600" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
    <g>
      <path class="trace" d="M0 90H160L200 130H360"/><path class="pulse" d="M0 90H160L200 130H360"/>
      <path class="trace" d="M0 520H220L260 480H400"/><path class="pulse" d="M0 520H220L260 480H400"/>
      <path class="trace" d="M1000 110H820L780 150H640"/><path class="pulse" d="M1000 110H820L780 150H640"/>
      <path class="trace" d="M1000 500H760L720 460H600"/><path class="pulse" d="M1000 500H760L720 460H600"/>
      <circle class="pad" cx="360" cy="130" r="7"/><circle class="pad" cx="400" cy="480" r="7"/>
      <circle class="pad" cx="640" cy="150" r="7"/><circle class="pad" cx="600" cy="460" r="7"/>
    </g>
  </svg>
  <div class="led"></div>
  <p class="hi">&lt;hello world/&gt; I’m</p>
  <h1>Seenivasa Maya K</h1>
  <p class="role" id="role"></p>
  <div class="btns">
    <a class="btn fill" href="#projects">See projects</a>
    <a class="btn" href="#contact">Contact</a>
  </div>
  <svg class="wave" viewBox="0 0 420 34" style="position:relative;inset:auto" aria-hidden="true"><path d="M0 17 q15 -30 30 0 t30 0 t30 0 t30 0 t30 0 t30 0 t30 0 t30 0 t30 0 t30 0 t30 0 t30 0 t30 0 t30 0"/></svg>
</header>

<section id="about" class="rv">
  <h2>about()</h2>
  <p class="sum">B.E. Electronics &amp; Communication Engineering student with hands-on exposure to microcontrollers, embedded programming, IoT, wireless communication, and PCB design. Building practical hardware solutions and a career in core electronics and embedded systems.</p>
  <div class="flow">
    <div class="node"><b>SENSOR</b>IMU · HR · GPS</div><div class="link"></div>
    <div class="node"><b>MCU</b>STM32 · ESP32</div><div class="link"></div>
    <div class="node"><b>RADIO</b>LoRa · BLE · Wi-Fi</div><div class="link"></div>
    <div class="node"><b>OUTPUT</b>OLED · Relays</div>
  </div>
</section>

<section id="skills" class="rv">
  <h2>skills[]</h2>
  <div class="grid g3 sk">
    <div class="card"><h3>// programming</h3><span class="tag">C</span><span class="tag">Embedded C</span></div>
    <div class="card"><h3>// microcontrollers</h3><span class="tag">Arduino</span><span class="tag">ESP32</span><span class="tag">STM32</span></div>
    <div class="card"><h3>// pcb design</h3><span class="tag c">Altium Designer</span><span class="tag c">KiCad</span></div>
    <div class="card"><h3>// engineering tools</h3><span class="tag">MATLAB</span><span class="tag">Arduino IDE</span></div>
    <div class="card"><h3>// technical areas</h3><span class="tag">Embedded Systems</span><span class="tag">IoT</span><span class="tag">Wireless Communication</span><span class="tag">Sensor Interfacing</span></div>
  </div>
</section>

<section id="projects" class="rv">
  <h2>projects{}</h2>
  <div class="grid g2">
    <article class="card proj">
      <span class="ico">🛰️</span>
      <h3>LoRa-Based Soldier Health and Position Monitoring System</h3>
      <ul>
        <li>Monitors health-related sensor data and geographical position</li>
        <li>Biomedical + motion sensors, GPS, microcontrollers</li>
        <li>Data sent over LoRa wireless communication</li>
      </ul>
      <span class="tag c">STM32</span><span class="tag c">ESP32</span><span class="tag c">LoRa SX1278 (433 MHz)</span><span class="tag c">MPU6050</span><span class="tag c">MAX30102</span><span class="tag c">NEO-6M GPS</span>
      <p class="soon">// repo: coming soon</p>
    </article>
    <article class="card proj">
      <span class="ico">🏠</span>
      <h3>ESP32 Smart Controller with Wireless Relay Hubs</h3>
      <ul>
        <li>OLED-menu controller for appliances and media devices</li>
        <li>BLE HID remote, IR code learning, Wi-Fi</li>
        <li>ESP-NOW relay hubs: up to 15 relays each, room-based naming</li>
      </ul>
      <span class="tag c">ESP32</span><span class="tag c">ESP-NOW</span><span class="tag c">BLE HID</span><span class="tag c">IRremote</span><span class="tag c">Wi-Fi</span><span class="tag c">OLED</span>
      <p class="soon">// repo: coming soon</p>
    </article>
  </div>
</section>

<section id="education" class="rv">
  <h2>education</h2>
  <div class="tl">
    <div class="card"><span class="yr">2024 – 2028</span>
      <h3>B.E. Electronics &amp; Communication Engineering</h3>
      <p>Sri Shakthi Institute of Engineering and Technology</p>
      <span class="score">CGPA 7.75</span></div>
    <div class="card"><span class="yr">2023 – 2024</span>
      <h3>Higher Secondary · Computer Science</h3>
      <p>PM Shri Kendriya Vidyalaya</p>
      <span class="score">66.8%</span></div>
  </div>
</section>

<section id="certs" class="rv">
  <h2>certifications</h2>
  <div class="grid g3">
    <div class="card cert"><span class="by">NPTEL · IIT Madras · Jul–Oct 2026</span><h3>Electronic Systems Design: Hands-on Circuits and PCB Design with CAD Software</h3><span class="badge">Elite · 71%</span></div>
    <div class="card cert"><span class="by">NPTEL · IIT Kharagpur · Jul–Oct 2026</span><h3>Introduction to Internet of Things</h3><span class="badge">Elite · 75%</span></div>
    <div class="card cert"><span class="by">Altium · 26 Oct 2026</span><h3>Basic Embedded Systems Design</h3><span class="badge">ID q2jp0vaqyp</span></div>
    <div class="card cert"><span class="by">Altium · 22 Oct 2026</span><h3>Basic Printed Circuit Board Design</h3><span class="badge">ID fawgw2ijcr</span></div>
    <div class="card cert"><span class="by">Altium Education · 24 Sep 2026</span><h3>PCB Basic Design Course</h3><span class="badge">ID cert_cfhv9dl3</span></div>
  </div>
</section>

<section id="interests" class="rv">
  <h2>interests</h2>
  <div class="mq"><div>
    <span>Core Electronics</span><span>Embedded Systems</span><span>IoT</span><span>PCB Design</span><span>Hardware Development</span><span>Wireless Communication</span>
    <span>Core Electronics</span><span>Embedded Systems</span><span>IoT</span><span>PCB Design</span><span>Hardware Development</span><span>Wireless Communication</span>
  </div></div>
</section>

<section id="contact" class="rv contact">
  <h2>contact</h2>
  <div class="grid g3">
    <a class="card" href="mailto:seenivasmaya@gmail.com"><span class="l">// email</span><p>seenivasmaya@gmail.com</p></a>
    <a class="card" href="https://www.linkedin.com/in/seenivasa-maya-k-813217355" target="_blank" rel="noopener"><span class="l">// linkedin</span><p>seenivasa-maya-k</p></a>
    <a class="card" href="https://github.com/seenivasmaya" target="_blank" rel="noopener"><span class="l">// github</span><p>seenivasmaya</p></a>
    <div class="card" style="text-align:center"><span class="l">// location</span><p>Tirunelveli, Tamil Nadu</p></div>
  </div>
</section>

<footer>Engineering ideas into practical solutions. · © 2026 Seenivasa Maya K</footer>

<script>
(function(){
  var roles=["ECE Undergraduate","Embedded Systems","IoT & Wireless","PCB Design","Open to internships"],
      el=document.getElementById('role'),r=0,c=0,del=false;
  function tick(){
    var w=roles[r];
    el.textContent=w.slice(0,c);
    if(!del&&c<w.length){c++;setTimeout(tick,85)}
    else if(!del){del=true;setTimeout(tick,1300)}
    else if(c>0){c--;setTimeout(tick,40)}
    else{del=false;r=(r+1)%roles.length;setTimeout(tick,250)}
  }
  tick();
  var io=new IntersectionObserver(function(es){es.forEach(function(e){if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}})},{threshold:.12});
  document.querySelectorAll('.rv').forEach(function(n){io.observe(n)});
})();
</script>
</body>
</html>
