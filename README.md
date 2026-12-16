# Wedding-Invitation
Digital Wedding Invitation - Prasanth &amp; Aruna
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Prasanth ♥ Aruna | Wedding Invitation</title>

<meta name="description" content="With the blessings of our families, Prasanth and Aruna invite you to celebrate their wedding on 12 February 2027 in Kanyakumari.">

<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Cinzel:wght@400;600&family=Marcellus&family=Noto+Serif+Tamil:wght@400;600&display=swap" rel="stylesheet">

<style>
:root {
--red: #811526;
--dark-red: #4e0d19;
--gold: #d6ad58;
--light-gold: #ffe6a5;
--cream: #fff4df;
--green: #315b39;
}

* {
box-sizing: border-box;
}

html {
scroll-behavior: smooth;
}

body {
margin: 0;
background: var(--cream);
color: #65472d;
font-family: 'Marcellus', serif;
text-align: center;
}

button, a {
-webkit-tap-highlight-color: transparent;
}

button {
font-family: inherit;
}

/* =========================
OPENING TEMPLE DOORS
========================= */

#intro {
position: fixed;
inset: 0;
z-index: 9999;
display: flex;
align-items: center;
justify-content: center;
overflow: hidden;
background: #4e0d19;
}

.door {
position: absolute;
top: 0;
height: 100%;
width: 50%;
background:
repeating-linear-gradient(
90deg,
#64101d,
#a52b38 12%,
#64101d 24%
);
border: 9px ridge #d7b05c;
transition: transform 2.4s cubic-bezier(.7,0,.2,1);
}

.door.left {
left: 0;
}

.door.right {
right: 0;
}

.door::before {
content: "✺";
position: absolute;
top: 40%;
width: 100%;
text-align: center;
font-size: clamp(45px, 10vw, 100px);
color: var(--light-gold);
text-shadow: 0 0 25px #f6d37c;
}

.door::after {
content: "";
position: absolute;
inset: 12% 12%;
border: 4px double #e8c778;
border-radius: 45%;
}

#intro.open .left {
transform: translateX(-100%);
}

#intro.open .right {
transform: translateX(100%);
}

.intro-content {
position: relative;
z-index: 10;
padding: 20px;
color: var(--light-gold);
animation: introGlow 2s infinite alternate;
}

@keyframes introGlow {
from { text-shadow: 0 0 5px #f6d37c; }
to { text-shadow: 0 0 25px #f6d37c; }
}

.intro-content h1 {
font-family: 'Great Vibes', cursive;
font-size: clamp(45px, 10vw, 85px);
margin: 15px 0;
}

.intro-content h2 {
font-family: 'Cinzel', serif;
letter-spacing: 3px;
}

.open-btn {
background: linear-gradient(135deg, #ffe9a9, #bd8733);
color: #64101d;
border: 2px solid #fff0c1;
padding: 16px 30px;
border-radius: 40px;
font-size: 15px;
margin-top: 25px;
cursor: pointer;
box-shadow: 0 0 25px #e5b85b;
animation: pulse 2s infinite;
}

@keyframes pulse {
50% { transform: scale(1.06); }
}

.intro-content p {
line-height: 1.8;
}

/* =========================
MAIN WEBSITE
========================= */

#main {
display: none;
animation: fadeIn 2s ease;
}

@keyframes fadeIn {
from { opacity: 0; }
to { opacity: 1; }
}

/* FLOATING FLOWERS */

.petal {
position: fixed;
top: -30px;
z-index: 100;
pointer-events: none;
animation: fall linear forwards;
}

@keyframes fall {
to {
transform: translateY(110vh) rotate(600deg);
opacity: 0;
}
}

/* =========================
HERO SECTION
========================= */

.hero {
position: relative;
min-height: 720px;
padding: 80px 20px;
display: flex;
align-items: center;
justify-content: center;
color: white;

background:
linear-gradient(#35100a88, #35100acc),
url("https://deecottage.in/public/media/02032025092637-900x700-Bhagavathy%20Amman%20Temple.jpg")
center / cover no-repeat;

background-color: #641b1b;
}

.hero::before {
content: "";
position: absolute;
inset: 14px;
border: 3px double var(--gold);
pointer-events: none;
}

.hero-content {
position: relative;
z-index: 2;
max-width: 700px;
padding: 25px;
background: #53151566;
border-radius: 15px;
}

.mantra {
font-family: 'Noto Serif Tamil', serif;
color: #ffe4a1;
font-size: 20px;
margin-bottom: 20px;
}

.hero h2 {
font-family: 'Cinzel', serif;
color: #ffdf96;
letter-spacing: 4px;
font-size: 18px;
}

.hero h1 {
font-family: 'Great Vibes', cursive;
color: #ffe1a0;
font-size: clamp(65px, 13vw, 110px);
margin: 10px 0;
text-shadow: 2px 4px 15px #27070a;
}

.amp {
font-size: 38px;
color: var(--gold);
font-style: italic;
}

.hero p {
line-height: 2;
}

.gold-line {
height: 2px;
width: 170px;
background: var(--gold);
margin: 22px auto;
}

.ornament {
font-size: 30px;
color: var(--gold);
margin: 20px;
}

/* =========================
SECTIONS
========================= */

.section {
padding: 65px 18px;
}

.section h2 {
font-family: 'Cinzel', serif;
color: var(--red);
font-size: clamp(23px, 5vw, 30px);
}

.subtitle {
color: #a47b3c;
font-style: italic;
line-height: 1.8;
}

.card {
max-width: 650px;
margin: 25px auto;
padding: 30px 20px;
background: #fffaf0;
border: 2px solid #d7b66f;
border-radius: 16px;
box-shadow: 0 8px 25px #8c64251c;
position: relative;
overflow: hidden;
}

.card::before {
content: "❀";
position: absolute;
top: 5px;
left: 10px;
font-size: 28px;
color: #d7b66f;
}

.card::after {
content: "❀";
position: absolute;
bottom: 5px;
right: 10px;
font-size: 28px;
color: #d7b66f;
}

.card h3 {
color: var(--red);
font-size: 23px;
}

.card p {
line-height: 2;
}

.event-date {
font-family: 'Cinzel', serif;
font-weight: bold;
color: var(--red);
font-size: 21px;
}

.map-btn {
display: inline-block;
margin-top: 15px;
padding: 14px 23px;
background: var(--green);
color: white;
text-decoration: none;
border-radius: 35px;
font-size: 14px;
transition: .3s;
}

.map-btn:hover {
background: #203c25;
transform: scale(1.04);
}

/* =========================
COUNTDOWN
========================= */

.countdown {
display: flex;
justify-content: center;
flex-wrap: wrap;
gap: 12px;
margin: 30px auto;
}

.time-box {
background: var(--red);
color: #ffe9b9;
border: 2px solid var(--gold);
border-radius: 12px;
min-width: 78px;
padding: 15px 10px;
}

.time-box strong {
display: block;
font-size: 28px;
}

.time-box span {
font-size: 11px;
letter-spacing: 1px;
}

/* =========================
TEMPLE PHOTO
========================= */

.temple-photo {
display: block;
width: 100%;
max-width: 750px;
height: 390px;
object-fit: cover;
margin: 25px auto;
border: 6px double var(--gold);
border-radius: 15px;
background: #ead9b4;
}

/* =========================
TOURIST PLACES
========================= */

.places {
display: grid;
grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
gap: 18px;
max-width: 1050px;
margin: 30px auto;
}

.place {
background: #fffaf0;
border: 1px solid #d6b36a;
border-radius: 15px;
padding: 23px 15px;
transition: .3s;
}

.place:hover {
transform: translateY(-7px);
box-shadow: 0 10px 25px #8c64252c;
}

.place .emoji {
font-size: 42px;
}

.place h3 {
color: var(--red);
font-size: 19px;
}

.place p {
font-size: 14px;
line-height: 1.8;
}

.place a {
display: inline-block;
color: var(--green);
font-weight: bold;
text-decoration: none;
margin-top: 10px;
}

/* =========================
FAMILY / FOOTER
========================= */

.family-card {
max-width: 650px;
margin: auto;
padding: 30px 15px;
border: 2px solid var(--gold);
background: #fffaf0;
border-radius: 15px;
line-height: 2;
}

footer {
background: var(--dark-red);
color: #ffe8b5;
padding: 45px 15px;
line-height: 2;
}

footer h2 {
font-family: 'Great Vibes', cursive;
font-size: 48px;
}

footer .ornament {
color: var(--gold);
}

/* WHATSAPP BUTTON */

.floating {
position: fixed;
z-index: 200;
right: 17px;
bottom: 18px;
background: #168b49;
color: white;
text-decoration: none;
padding: 14px 20px;
border-radius: 40px;
box-shadow: 0 5px 18px #0004;
font-size: 14px;
}

@media(max-width:600px) {
.hero {
min-height: 650px;
padding: 55px 15px;
}

.hero-content {
padding: 15px;
}

.section {
padding: 45px 14px;
}

.temple-photo {
height: 260px;
}
}
</style>
</head>

<body>

<!-- =========================
TEMPLE DOOR OPENING
========================= -->

<div id="intro">

<div class="door left"></div>
<div class="door right"></div>

<div class="intro-content">

<div style="font-size:40px">🪔 🌺 🪔</div>

<h2>A SACRED BEGINNING</h2>

<h1>Prasanth & Aruna</h1>

<p>With the blessings of our families</p>

<button class="open-btn" onclick="openInvitation()">
✨ OPEN WEDDING INVITATION ✨
</button>

<p style="font-size:12px">
Tap to open our special invitation
</p>

</div>
</div>

<!-- =========================
MAIN INVITATION
========================= -->

<div id="main">

<!-- HERO -->

<header class="hero">

<div class="hero-content">

<div class="mantra">
॥ ஸ்ரீ விநாயகாய நமः ॥
</div>

<div class="ornament">❋ ❖ ❋</div>

<h2>WEDDING INVITATION</h2>

<p>With the blessings of our beloved families</p>

<h1>Prasanth</h1>

<div class="amp">&</div>

<h1>Aruna</h1>

<div class="gold-line"></div>

<p>
Two beautiful souls, one divine journey.<br>
We cordially invite you to celebrate<br>
the beginning of our married life.
</p>

<p style="color:#ffe0a0;letter-spacing:3px">
KANYAKUMARI · TAMIL NADU
</p>

<div class="ornament">🌺 ❋ 🌺</div>

</div>

</header>

<!-- COUNTDOWN -->

<section class="section">

<h2>Our Wedding Countdown</h2>

<p class="subtitle">The beginning of forever ❤️</p>

<div class="countdown">

<div class="time-box">
<strong id="days">00</strong>
<span>DAYS</span>
</div>

<div class="time-box">
<strong id="hours">00</strong>
<span>HOURS</span>
</div>

<div class="time-box">
<strong id="minutes">00</strong>
<span>MINUTES</span>
</div>

<div class="time-box">
<strong id="seconds">00</strong>
<span>SECONDS</span>
</div>

</div>

<p id="countdown-note" class="subtitle">
Counting down to our special day!
</p>

</section>

<!-- MARRIAGE CEREMONY -->

<section class="section" style="background:#f6e7c9">

<h2>💍 Wedding Ceremony</h2>

<p class="subtitle">
Join us for our sacred union
</p>

<div class="card">

<div class="ornament">🪷 🪔 🪷</div>

<h3>திருமண விழா</h3>

<p class="event-date">
Friday, 12 February 2027
</p>

<p>
<strong>Muhurtham Time</strong><br>
9:30 AM – 10:30 AM
</p>

<div class="gold-line"></div>

<h3>Marriage Venue</h3>

<p>
<strong>Amala Auditorium</strong><br>
Nithiravilai,<br>
Kanyakumari, Tamil Nadu
</p>

<a class="map-btn"
href="https://maps.app.goo.gl/d5xCcLrmWvvPaUUWA?g_st=ic"
target="_blank">
📍 Navigate to Marriage Venue
</a>

</div>

</section>

<!-- RECEPTION -->

<section class="section">

<h2>🌸 Reception Celebration</h2>

<p class="subtitle">
Celebrate our beautiful beginning with us
</p>

<div class="card">

<div class="ornament">🌺 🪔 🌺</div>

<h3>வரவேற்பு விழா</h3>

<p class="event-date">
Friday, 12 February 2027
</p>

<p>
<strong>Reception Time</strong><br>
5:00 PM onwards
</p>

<div class="gold-line"></div>

<h3>Reception Venue</h3>

<p>
<strong>Sri Krishna Arangam</strong><br>
Karavilagam, Nalloor,<br>
Marthandam, Kanyakumari,<br>
Tamil Nadu
</p>

<a class="map-btn"
href="https://maps.app.goo.gl/i5eBTwHpS5LFjFmm8?g_st=ic"
target="_blank">
📍 Navigate to Reception
</a>

</div>

</section>

<!-- DIVINE BLESSINGS -->

<section class="section" style="background:#f6e7c9">

<h2>Divine Blessings</h2>

<p class="subtitle">
May the Almighty bless our new journey
</p>

<img
class="temple-photo"
src="https://deecottage.in/public/media/02032025092637-900x700-Bhagavathy%20Amman%20Temple.jpg"
alt="Bhagavathy Amman Temple, Kanyakumari"
loading="lazy"
onerror="this.style.display='none'"
>

<h3 style="color:#8b1726">
Arulmigu Bhagavathy Amman Temple
</h3>

<p>Kanyakumari, Tamil Nadu</p>

</section>

<!-- KANYAKUMARI TOURIST PLACES -->

<section class="section">

<h2>Explore Beautiful Kanyakumari</h2>

<p class="subtitle">
Make your wedding visit a memorable holiday!
</p>

<div class="places">

<div class="place">
<div class="emoji">🛕</div>
<h3>Bhagavathy Amman Temple</h3>
<p>Visit the famous temple of Goddess Bhagavathy.</p>
<a href="https://www.google.com/maps/search/?api=1&query=Bhagavathy+Amman+Temple+Kanyakumari" target="_blank">
📍 View Location
</a>
</div>

<div class="place">
<div class="emoji">🌊</div>
<h3>Vivekananda Rock Memorial</h3>
<p>Experience the iconic memorial surrounded by the ocean.</p>
<a href="https://www.google.com/maps/search/?api=1&query=Vivekananda+Rock+Memorial+Kanyakumari" target="_blank">
📍 View Location
</a>
</div>

<div class="place">
<div class="emoji">🗿</div>
<h3>Thiruvalluvar Statue</h3>
<p>Discover the famous statue of the Tamil poet.</p>
<a href="https://www.google.com/maps/search/?api=1&query=Thiruvalluvar+Statue+Kanyakumari" target="_blank">
📍 View Location
</a>
</div>

<div class="place">
<div class="emoji">🏰</div>
<h3>Padmanabhapuram Palace</h3>
<p>Explore the historic palace of the Travancore kingdom.</p>
<a href="https://www.google.com/maps/search/?api=1&query=Padmanabhapuram+Palace" target="_blank">
📍 View Location
</a>
</div>

<div class="place">
<div class="emoji">🌴</div>
<h3>Vattakottai Fort</h3>
<p>Enjoy coastal views and a beautiful historic fort.</p>
<a href="https://www.google.com/maps/search/?api=1&query=Vattakottai+Fort+Kanyakumari" target="_blank">
📍 View Location
</a>
</div>

<div class="place">
<div class="emoji">💦</div>
<h3>Thirparappu Waterfalls</h3>
<p>Enjoy a refreshing visit to the scenic waterfalls.</p>
<a href="https://www.google.com/maps/search/?api=1&query=Thirparappu+Waterfalls" target="_blank">
📍 View Location
</a>
</div>

<div class="place">
<div class="emoji">🌉</div>
<h3>Mathoor Aqueduct</h3>
<p>Explore the famous elevated aqueduct and green surroundings.</p>
<a href="https://www.google.com/maps/search/?api=1&query=Mathoor+Aqueduct" target="_blank">
📍 View Location
</a>
</div>

<div class="place">
<div class="emoji">🌅</div>
<h3>Sunrise Point</h3>
<p>Witness a beautiful sunrise at India's southern tip.</p>
<a href="https://www.google.com/maps/search/?api=1&query=Sunrise+Point+Kanyakumari" target="_blank">
📍 View Location
</a>
</div>

</div>

</section>

<!-- FAMILY INVITATION -->

<section class="section" style="background:#f6e7c9">

<div class="family-card">

<div class="ornament">🌺 🪔 🌺</div>

<h2>With Love & Blessings</h2>

<p>
We warmly welcome you and your family<br>
to share our happiness and bless our new beginning.
</p>

<div class="gold-line"></div>

<h3 style="color:#8b1726">
Prasanth & Aruna
</h3>

<p class="subtitle">
Your presence is our greatest gift.
</p>

</div>

</section>

<!-- FOOTER -->

<footer>

<div class="ornament">❋ ❖ ❋</div>

<h2>Prasanth & Aruna</h2>

With love, happiness and blessings ❤️

<p>
12 February 2027<br>
Kanyakumari, Tamil Nadu
</p>

<div class="ornament">🌺 🪔 🌺</div>

Thank you for being part of our celebration.

</footer>

<!-- WHATSAPP SHARE -->

<a class="floating"
href="https://wa.me/?text=With%20the%20blessings%20of%20our%20families%2C%20we%20warmly%20invite%20you%20to%20the%20wedding%20of%20Prasanth%20%26%20Aruna%20on%2012%20February%202027.%20Please%20join%20us%20and%20bless%20our%20new%20beginning."
target="_blank">
💬 Share Invitation
</a>

</div>

<!-- =========================
JAVASCRIPT
========================= -->

<script>

/* OPEN TEMPLE DOORS */

function openInvitation() {

const intro = document.getElementById("intro");

intro.classList.add("open");

setTimeout(function() {

intro.style.display = "none";

document.getElementById("main").style.display = "block";

window.scrollTo(0,0);

startFlowers();

}, 2400);

}

/* WEDDING COUNTDOWN */

const weddingDate = new Date("2027-02-12T09:30:00+05:30").getTime();

function updateCountdown() {

const now = new Date().getTime();

const distance = weddingDate - now;

if (distance <= 0) {

document.getElementById("countdown-note").innerText =
"Our beautiful journey has begun! ❤️";

["days","hours","minutes","seconds"].forEach(function(id) {
document.getElementById(id).innerText = "00";
});

return;

}

const days = Math.floor(distance / (1000*60*60*24));

const hours = Math.floor(
(distance % (1000*60*60*24)) / (1000*60*60)
);

const minutes = Math.floor(
(distance % (1000*60*60)) / (1000*60)
);

const seconds = Math.floor(
(distance % (1000*60)) / 1000
);

document.getElementById("days").innerText = days;
document.getElementById("hours").innerText = hours;
document.getElementById("minutes").innerText = minutes;
document.getElementById("seconds").innerText = seconds;

}

updateCountdown();

setInterval(updateCountdown,1000);

/* FALLING FLOWER PETALS */

function startFlowers() {

setInterval(function() {

const flower = document.createElement("div");

flower.className = "petal";

flower.innerHTML = Math.random() > 0.5 ? "🌸" : "🌺";

flower.style.left = Math.random() * 100 + "vw";

flower.style.fontSize =
(12 + Math.random() * 15) + "px";

const duration = 5 + Math.random() * 5;

flower.style.animationDuration = duration + "s";

document.body.appendChild(flower);

setTimeout(function() {
flower.remove();
}, duration * 1000);

}, 650);

}

</script>

</body>
</html>
