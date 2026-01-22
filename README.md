<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>N-POP Nigeria | Music Idols & Artists</title>
  <meta name="description" content="N-POP Nigeria — the home of Nigerian pop idols, artists, groups, news, debuts, and fan culture." />
  <style>
    :root{
      --bg:#0b0b0f;
      --card:#141420;
      --accent:#8b1d2c; /* oxblood */
      --text:#f5f5f7;
      --muted:#b8b8c2;
    }
    *{box-sizing:border-box}
    body{
      margin:0; font-family:system-ui,-apple-system,Segoe UI,Roboto,Ubuntu; background:var(--bg); color:var(--text);
    }
    a{color:inherit; text-decoration:none}
    header{
      position:sticky; top:0; z-index:50; backdrop-filter: blur(10px);
      background:linear-gradient(180deg, rgba(11,11,15,.85), rgba(11,11,15,.55));
      border-bottom:1px solid rgba(255,255,255,.06)
    }
    .nav{max-width:1200px; margin:auto; padding:14px 16px; display:flex; align-items:center; justify-content:space-between}
    .brand{font-weight:800; letter-spacing:.5px}
    .brand span{color:var(--accent)}
    .links a{margin-left:16px; color:var(--muted)}
    .links a:hover{color:var(--text)}.hero{max-width:1200px; margin:40px auto; padding:0 16px; display:grid; gap:28px}
.hero-card{
  background: radial-gradient(1200px 400px at 10% -10%, rgba(139,29,44,.25), transparent), var(--card);
  border:1px solid rgba(255,255,255,.06); border-radius:24px; padding:32px
}
.tag{display:inline-block; padding:6px 12px; border-radius:999px; background:rgba(139,29,44,.15); color:#ffb3be}
h1{font-size:clamp(32px,6vw,56px); margin:16px 0}
p{color:var(--muted); max-width:700px}
.cta{display:flex; gap:12px; margin-top:18px}
.btn{
  padding:12px 18px; border-radius:14px; border:1px solid rgba(255,255,255,.1); background:#1b1b2a; cursor:pointer
}
.btn.primary{background:var(--accent)}

.grid{max-width:1200px; margin:20px auto 60px; padding:0 16px; display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:16px}
.card{background:var(--card); border:1px solid rgba(255,255,255,.06); border-radius:20px; padding:20px}
.card h3{margin:10px 0}

footer{border-top:1px solid rgba(255,255,255,.06); padding:24px 16px; color:var(--muted)}

  </style>
</head>
<body>
  <header>
    <div class="nav">
      <div class="brand">N<span>-</span>POP Nigeria</div>
      <nav class="links">
        <a href="#artists">Artists</a>
        <a href="#groups">Groups</a>
        <a href="#news">News</a>
        <a href="#debuts">Debuts</a>
        <a href="#submit">Submit Artist</a>
      </nav>
    </div>
  </header>  <main>
    <section class="hero">
      <div class="hero-card">
        <span class="tag">Nigeria • Global • Idol Culture</span>
        <h1>The Home of N‑POP Idols & Artists</h1>
        <p>Discover Nigerian pop idols, girl groups, boy groups, solo artists, debuts, visuals, and fan culture — all in one global-ready platform.</p>
        <div class="cta">
          <button class="btn primary">Explore Artists</button>
          <button class="btn">Submit an Artist</button>
        </div>
      </div>
    </section><section class="grid" id="artists">
  <div class="card">
    <h3>🎤 Solo Artists</h3>
    <p>Profiles, discography, visuals, and socials.</p>
  </div>
  <div class="card" id="groups">
    <h3>💎 Idol Groups</h3>
    <p>Girl groups, boy groups, members, roles.</p>
  </div>
  <div class="card" id="debuts">
    <h3>🔥 Debuts & Comebacks</h3>
    <p>Track new releases and eras.</p>
  </div>
  <div class="card" id="news">
    <h3>📰 N‑POP News</h3>
    <p>Updates, interviews, and trends.</p>
  </div>
</section>

  </main>  <footer>
    <div style="max-width:1200px;margin:auto">
      © 2026 N‑POP Nigeria • Built for the culture
    </div>
  </footer>
</body>
</html>
