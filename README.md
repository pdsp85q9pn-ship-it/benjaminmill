<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>YourSite — Fun Links & Stuff</title>
<meta name="description" content="A playful link hub — replace this with your site description." />

<!-- Favicon placeholder: swap with your favicon -->
<link rel="icon" href="data:;base64,iVBORw0KGgo=">

<!-- Basic styles (feel free to extract to styles.css) -->
<style>
:root{
--bg:#0f1724; /* page background */
--card:#0b1220; /* card background */
--muted:#9aa4b2;
--accent:#ff6b6b; /* main accent color */
--accent-2:#6b8cff; /* secondary accent */
--glass: rgba(255,255,255,0.04);
--radius:14px;
--max-width:1000px;
--fw-semibold:600;
color-scheme: dark;
}
*{box-sizing:border-box}
html,body{height:100%}
body{
margin:0;
font-family: Inter, ui-sans-serif, system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
background: radial-gradient(1200px 600px at 10% 10%, rgba(107,140,255,0.06), transparent 8%),
radial-gradient(900px 400px at 90% 85%, rgba(255,107,107,0.03), transparent 6%),
var(--bg);
color:#e6eef6;
-webkit-font-smoothing:antialiased;
-moz-osx-font-smoothing:grayscale;
padding:40px 20px;
display:flex;
justify-content:center;
}

.wrap{
width:100%;
max-width:var(--max-width);
}

header{
display:flex;
gap:16px;
align-items:center;
justify-content:space-between;
margin-bottom:28px;
}

.brand{
display:flex;
gap:12px;
align-items:center;
text-decoration:none;
color:inherit;
}
.logo{
width:56px;
height:56px;
border-radius:12px;
background:linear-gradient(135deg,var(--accent),var(--accent-2));
display:inline-grid;
place-items:center;
font-weight:700;
font-size:20px;
box-shadow: 0 6px 20px rgba(0,0,0,0.5), inset 0 -6px 18px rgba(255,255,255,0.02);
}
.brand h1{margin:0;font-size:18px;letter-spacing:-0.2px}
.brand p{margin:0;font-size:12px;color:var(--muted)}

nav{display:flex;gap:8px;align-items:center}
.btn{
background:transparent;
border:1px solid rgba(255,255,255,0.06);
padding:10px 12px;
border-radius:10px;
color:inherit;
font-weight:600;
cursor:pointer;
transition:all .18s ease;
text-decoration:none;
}
.btn:hover{transform:translateY(-3px); box-shadow:0 6px 18px rgba(0,0,0,0.45)}
.cta{
background:linear-gradient(90deg,var(--accent),var(--accent-2));
border: none;
color:white;
padding:10px 14px;
}

/* Hero */
.hero{
background: linear-gradient(180deg, rgba(255,255,255,0.02), transparent);
padding:22px;
border-radius:var(--radius);
display:flex;
gap:20px;
align-items:center;
margin-bottom:18px;
box-shadow: 0 6px 30px rgba(2,8,23,0.6);
border:1px solid rgba(255,255,255,0.02);
backdrop-filter: blur(6px);
}
.hero-left{flex:1}
.kicker{display:inline-block;padding:6px 10px;border-radius:999px;background:var(--glass);color:var(--muted);font-size:12px;margin-bottom:10px}
h2{margin:6px 0 8px;font-size:28px;line-height:1.08}
p.lead{margin:0;color:var(--muted)}
.hero-actions{margin-top:14px;display:flex;gap:10px;flex-wrap:wrap}
.hero-preview{
width:220px;
min-width:180px;
height:120px;
border-radius:12px;
background:linear-gradient(135deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
display:flex;
align-items:center;
justify-content:center;
font-size:13px;
color:var(--muted);
border:1px solid rgba(255,255,255,0.02);
}

/* Links grid */
.grid{
display:grid;
grid-template-columns: repeat(3, 1fr);
gap:14px;
margin-top:18px;
}
.card{
background:var(--card);
border-radius:12px;
padding:12px;
min-height:84px;
display:flex;
gap:12px;
align-items:center;
transition:transform .16s ease, box-shadow .16s ease;
border:1px solid rgba(255,255,255,0.02);
}
.card:hover{transform:translateY(-6px); box-shadow: 0 18px 40px rgba(2,8,23,0.6)}
.card .thumb{
width:66px;
height:66px;
border-radius:10px;
background:linear-gradient(135deg, rgba(255,255,255,0.02), rgba(255,255,255,0.01));
display:flex;
flex-direction:column;
justify-content:center;
align-items:center;
font-weight:700;
font-size:20px;
color:var(--muted);
border:1px solid rgba(255,255,255,0.02);
flex-shrink:0;
}
.card h3{margin:0;font-size:15px}
.card p{margin:4px 0 0;color:var(--muted);font-size:13px}

/* Actions row & footer */
.actions-row{display:flex;gap:10px;flex-wrap:wrap;margin:18px 0}
footer{
margin-top:12px;
color:var(--muted);
font-size:13px;
display:flex;
justify-content:space-between;
align-items:center;
gap:10px;
flex-wrap:wrap;
}

/* Responsive */
@media (max-width:980px){
.grid{grid-template-columns:repeat(2,1fr)}
.hero{flex-direction:column;align-items:stretch}
.hero-preview{width:100%;height:140px}
}
@media (max-width:560px){
header{flex-direction:column;align-items:stretch;gap:12px}
.grid{grid-template-columns:1fr}
.logo{width:48px;height:48px;font-size:18px}
h2{font-size:22px}
}

/* small utility */
.muted{color:var(--muted)}
.pill{padding:6px 10px;border-radius:999px;background:var(--glass);font-size:13px;color:var(--muted)}
</style>
</head>
<body>
<div class="wrap" role="main">
<!-- Header -->
<header>
<a href="#" class="brand" aria-label="Homepage">
<div class="logo" aria-hidden="true">YS</div>
<div>
<h1>YourSite</h1>
<p class="muted">fun links, quick access</p>
</div>
</a>

<nav aria-label="Top navigation">
<a class="btn" href="#links">Links</a>
<a class="btn" href="#about">About</a>
<a class="btn" href="#contact">Contact</a>
<a class="btn cta" href="#subscribe">Subscribe</a>
</nav>
</header>

<!-- Hero -->
<section class="hero" aria-labelledby="hero-title">
<div class="hero-left">
<div class="kicker">Welcome — curated by you</div>
<h2 id="hero-title">Your personalised link hub.<br><span class="muted">All your favorites in one place.</span></h2>
<p class="lead">Pin links, share collections, and make it yours. Perfect as a link-in-bio, personal homepage, or starter linkboard for your community.</p>

<div class="hero-actions">
<a href="#links" class="btn">Browse Links</a>
<a href="#create" class="btn">Create New</a>
<button class="btn" id="shuffleBtn" title="Shuffle example links">Surprise me</button>
</div>

<div style="margin-top:12px;color:var(--muted);font-size:13px">Tip: replace the "YourSite" logo and colors in the top of this file.</div>
</div>

<div class="hero-preview" aria-hidden="true">
<!-- small preview area — change to an image if desired -->
<div>
<strong>Preview</strong>
<div class="muted" style="font-size:12px;margin-top:6px">Cards, social, contact</div>
</div>
</div>
</section>

<!-- Links / Cards -->
<section id="links" aria-label="Links">
<div class="actions-row">
<span class="pill">Category: Favorites</span>
<span class="pill">Theme: Playful</span>
<div style="flex:1"></div>
<button class="btn" id="addSample">Add sample link</button>
</div>

<div class="grid" id="cardGrid">
<!-- Example cards: change title, description, and href -->
<article class="card" role="article" tabindex="0">
<div class="thumb" aria-hidden="true">A</div>
<div>
<h3><a href="https://example.com" target="_blank" rel="noopener" style="color:inherit;text-decoration:none">Awesome Project</a></h3>
<p>Quick demo and notes for a fun project. Click to explore.</p>
</div>
</article>

<article class="card" role="article" tabindex="0">
<div class="thumb" aria-hidden="true">B</div>
<div>
<h3><a href="https://example.com/blog" target="_blank" rel="noopener" style="color:inherit;text-decoration:none">My Blog</a></h3>
<p>Latest thoughts, tutorials, and sketches.</p>
</div>
</article>

<article class="card" role="article" tabindex="0">
<div class="thumb" aria-hidden="true">C</div>
<div>
<h3><a href="https://twitter.com" target="_blank" rel="noopener" style="color:inherit;text-decoration:none">Social</a></h3>
<p>Follow me on socials for daily updates.</p>
</div>
</article>
</div>
</section>

<!-- About -->
<section id="about" style="margin-top:20px;">
<div style="background:var(--card);border-radius:12px;padding:14px;border:1px solid rgba(255,255,255,0.02)">
<h3 style="margin-top:0">About</h3>
<p class="muted">This starter page is built as a single-file template. Use it as your personal link hub, customize branding, or port into a CMS or static host (Netlify, Vercel, GitHub Pages).</p>
<div style="margin-top:12px;display:flex;gap:10px;flex-wrap:wrap">
<a class="btn" href="mailto:you@example.com" id="contactLink">Email me</a>
<a class="btn" href="#contact">Contact form</a>
</div>
</div>
</section>

<!-- Contact -->
<section id="contact" style="margin-top:20px;">
<div style="background:linear-gradient(180deg, rgba(255,255,255,0.01), transparent);border-radius:12px;padding:14px;border:1px solid rgba(255,255,255,0.02)">
<h3 style="margin-top:0">Contact</h3>
<form id="contactForm" action="#" method="post" onsubmit="handleContact(event)" aria-label="Contact form">
<div style="display:flex;gap:10px;flex-wrap:wrap">
<input name="name" placeholder="Your name" required style="flex:1;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit">
<input name="email" placeholder="Email" type="email" required style="flex:1;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit">
</div>
<textarea name="message" placeholder="Message" required rows="4" style="width:100%;margin-top:10px;padding:10px;border-radius:8px;border:1px solid rgba(255,255,255,0.04);background:transparent;color:inherit"></textarea>
<div style="margin-top:10px;display:flex;gap:8px;align-items:center">
<button class="btn cta" type="submit">Send message</button>
<div id="contactNotice" class="muted" style="font-size:13px">Or email <a href="mailto:you@example.com" style="color:inherit;text-decoration:underline">you@example.com</a></div>
</div>
</form>
</div>
</section>

<footer>
<div>© <span id="year"></span> YourSite — made with ❤️</div>
<div class="muted">Built with a simple HTML template — edit freely.</div>
</footer>
</div>

<!-- JS: interactions. Pull out to main.js if you prefer -->
<script>
// small helpers
const yearEl = document.getElementById('year');
yearEl.textContent = new Date().getFullYear();

// Shuffle sample titles (demo)
const sampleTitles = [
{t:'Cool Tools', d:'Handy tools I use every day', url:'https://example.com/tools'},
{t:'Daily Sketches', d:'Mini creative experiments', url:'https://example.com/sketches'},
{t:'Notion Hub', d:'My public templates and notes', url:'https://example.com/notion'},
{t:'Shop', d:'My designs and prints', url:'https://example.com/shop'},
{t:'Streams', d:'Live coding and chats', url:'https://example.com/streams'}
];

function createCard(item){
const card = document.createElement('article');
card.className = 'card';
card.tabIndex = 0;
card.innerHTML = `
<div class="thumb">${item.t.slice(0,1)}</div>
<div>
<h3><a href="${item.url}" target="_blank" rel="noopener" style="color:inherit;text-decoration:none">${item.t}</a></h3>
<p>${item.d}</p>
</div>
`;
return card;
}

document.getElementById('shuffleBtn').addEventListener('click', ()=>{
const grid = document.getElementById('cardGrid');
// remove first child and add a random sample at the top
const sample = sampleTitles[Math.floor(Math.random()*sampleTitles.length)];
grid.prepend(createCard(sample));
// optional: keep grid length <= 9
while(grid.children.length > 9) grid.removeChild(grid.lastChild);
});

document.getElementById('addSample').addEventListener('click', ()=>{
const grid = document.getElementById('cardGrid');
const sample = sampleTitles[Math.floor(Math.random()*sampleTitles.length)];
grid.appendChild(createCard(sample));
});

// Contact form handler (demo). Replace with fetch to your form endpoint.
function handleContact(e){
e.preventDefault();
const form = e.target;
const data = new FormData(form);
const name = data.get('name');
// For demo: just show note
const notice = document.getElementById('contactNotice');
notice.textContent = `Thanks ${name}! (This demo form doesn't send — replace handleContact with your API call.)`;
form.reset();
setTimeout(()=> notice.textContent = 'Or email you@example.com', 6000);
}

// Accessibility: keyboard focus style (visible only when using keyboard)
(function(){let usingMouse=false;
window.addEventListener('mousedown', ()=> usingMouse=true);
window.addEventListener('keydown', e=>{ if(e.key==='Tab') usingMouse=false; document.body.classList.toggle('show-focus', !usingMouse); });
})();

// Optional: progressive enhancement for images or social embed insertion
</script>
</body>
</html>
