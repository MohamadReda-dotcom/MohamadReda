<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Mohamed Reda — Flutter & Dart Developer</title>
  <meta name="description" content="Mohamed Reda — Flutter & Dart developer. Portfolio, projects, skills, contact. Built for GitHub Pages." />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#ffffff; /* white background */
      --muted:#6b7280;
      --navy:#0b2545; /* deep navy */
      --blue:#1e66ff; /* bright blue accent */
      --green:#18C84B; /* accent if needed */
      --card:#f7fafc;
      --glass: rgba(11,37,69,0.05);
      --maxw:1100px;
      --ff: 'Inter', system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:var(--ff);background:var(--bg);color:var(--navy);-webkit-font-smoothing:antialiased}
    a{color:inherit;text-decoration:none}
    .container{max-width:var(--maxw);margin:40px auto;padding:20px}

    /* Header */
    header{display:flex;align-items:center;justify-content:space-between;gap:16px}
    .brand{display:flex;align-items:center;gap:14px}
    .avatar{width:68px;height:68px;border-radius:12px;overflow:hidden;flex:0 0 68px;background:#e6eefc;display:grid;place-items:center;font-weight:700;color:var(--navy)}
    .name{line-height:1}
    .name h1{margin:0;font-size:20px;color:var(--navy)}
    .name p{margin:0;color:var(--muted);font-size:13px}

    /* CTA */
    .actions{display:flex;gap:10px}
    .btn{display:inline-flex;align-items:center;gap:8px;border-radius:10px;padding:10px 14px;font-weight:600;border:1px solid transparent}
    .btn-primary{background:var(--blue);color:white}
    .btn-outline{background:transparent;border:1px solid var(--navy);color:var(--navy)}

    main{margin-top:28px;display:grid;grid-template-columns:1fr 360px;gap:28px}

    /* Left column */
    .hero{background:linear-gradient(180deg,var(--card),transparent);padding:22px;border-radius:14px;border:1px solid var(--glass)}
    .hero h2{margin:0 0 8px 0;font-size:20px}
    .hero p{margin:0 0 12px;color:var(--muted)}
    .links{display:flex;gap:8px;flex-wrap:wrap}
    .pill{padding:6px 10px;border-radius:999px;background:#fff;border:1px solid rgba(11,37,69,0.06);font-weight:600;font-size:13px}

    /* Projects grid */
    .projects{margin-top:18px;display:grid;grid-template-columns:repeat(2,1fr);gap:12px}
    .card{background:white;border-radius:12px;padding:12px;border:1px solid rgba(11,37,69,0.04);box-shadow:0 6px 18px rgba(11,37,69,0.02)}
    .card h3{margin:0 0 6px 0;font-size:15px}
    .card p{margin:0;color:var(--muted);font-size:13px}
    .techs{margin-top:10px;display:flex;gap:8px;flex-wrap:wrap}
    .tech{font-size:12px;padding:6px 8px;border-radius:8px;border:1px solid rgba(11,37,69,0.04)}

    /* Right column */
    aside{position:relative}
    .panel{position:sticky;top:28px;background:white;border-radius:12px;padding:14px;border:1px solid rgba(11,37,69,0.04)}
    .skills{display:flex;flex-direction:column;gap:8px}
    .skill{display:flex;justify-content:space-between;align-items:center}
    .meter{height:8px;background:#f1f5f9;border-radius:999px;overflow:hidden;margin-left:8px;flex:1}
    .meter > span{display:block;height:100%;background:linear-gradient(90deg,var(--blue),var(--navy));}

    footer{margin-top:26px;text-align:center;color:var(--muted);font-size:13px}

    /* Responsive */
    @media (max-width:900px){main{grid-template-columns:1fr}aside{position:static}.projects{grid-template-columns:1fr}.avatar{width:56px;height:56px}}

    /* small utilities */
    .socials{display:flex;gap:10px;align-items:center}
    .small{font-size:13px;color:var(--muted)}

    /* code block */
    pre{background:#0b2545;color:white;padding:12px;border-radius:8px;overflow:auto}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="avatar">MR</div>
        <div class="name">
          <h1>Mohamed Reda</h1>
          <p>Flutter & Dart Developer — Computer Science Instructor</p>
        </div>
      </div>
      <div class="actions">
        <a class="btn btn-outline" href="#projects" aria-label="View projects">Projects</a>
        <a class="btn btn-primary" href="#contact" aria-label="Contact">Contact / Hire</a>
      </div>
    </header>

    <main>
      <section>
        <div class="hero">
          <h2>Hi, I’m Mohamed — I build mobile apps with Flutter</h2>
          <p>Experienced in Flutter, Dart, Firebase. I teach Computer Science and build production-ready apps. Below are selected projects and links to code, downloads, and live demos.</p>

          <div class="links" style="margin-top:12px">
            <a class="pill" href="#skills">Skills</a>
            <a class="pill" href="#projects">Selected Projects</a>
            <a class="pill" href="#contact">Contact</a>
            <a class="pill" href="resume.pdf" download>Download CV</a>
          </div>

          <div id="projects" class="projects">
            <article class="card">
              <h3>Movies App — Clean Architecture</h3>
              <p>Flutter app with modular architecture, remote caching, and animations.</p>
              <div class="techs"><span class="tech">Flutter</span><span class="tech">Dart</span><span class="tech">Bloc</span><span class="tech">TMDB API</span></div>
            </article>
            <article class="card">
              <h3>WhatsApp UI Clone</h3>
              <p>Pixel-perfect UI based on Figma; custom widgets and responsive layout.</p>
              <div class="techs"><span class="tech">Flutter</span><span class="tech">UI</span><span class="tech">Figma</span></div>
            </article>
            <article class="card">
              <h3>Learning Platform</h3>
              <p>Course management, authentication, and progress tracking using Firebase.</p>
              <div class="techs"><span class="tech">Firebase</span><span class="tech">Auth</span><span class="tech">Firestore</span></div>
            </article>
            <article class="card">
              <h3>Portfolio Website</h3>
              <p>Static portfolio with dark/light theme and GitHub Pages deployment.</p>
              <div class="techs"><span class="tech">HTML</span><span class="tech">CSS</span><span class="tech">GitHub Pages</span></div>
            </article>
          </div>

          <h3 style="margin-top:14px">Featured Gists</h3>
          <pre>// Example: How to structure a Flutter module
// Replace these links with your real gists or code snippets
// gist.github.com/yourusername/abcd1234

void main() {
  runApp(MyApp());
}
</pre>
        </div>

        <!-- Optional: Add more sections like blog, talks, or publications -->
      </section>

      <aside>
        <div class="panel">
          <h4 id="skills">Skills</h4>
          <div class="skills">
            <div class="skill"><div class="small">Flutter & Dart</div><div class="meter" aria-hidden><span style="width:95%"></span></div></div>
            <div class="skill"><div class="small">Firebase</div><div class="meter" aria-hidden><span style="width:85%"></span></div></div>
            <div class="skill"><div class="small">Clean Architecture</div><div class="meter" aria-hidden><span style="width:88%"></span></div></div>
            <div class="skill"><div class="small">Teaching / Mentoring</div><div class="meter" aria-hidden><span style="width:92%"></span></div></div>
          </div>

          <hr style="margin:14px 0;border:none;border-top:1px solid rgba(11,37,69,0.04)">

          <div style="display:flex;justify-content:space-between;align-items:center;gap:12px">
            <div>
              <div style="font-weight:700">Open for collaboration</div>
              <div class="small">Available for freelance & teaching</div>
            </div>
            <div class="socials">
              <!-- GitHub SVG -->
              <a href="https://github.com/yourusername" aria-label="GitHub profile" target="_blank" rel="noopener">
                <svg width="28" height="28" viewBox="0 0 16 16" fill="none" xmlns="http://www.w3.org/2000/svg"><path fill-rule="evenodd" clip-rule="evenodd" d="M8 .198a8 8 0 0 0-2.53 15.59c.4.073.547-.173.547-.385 0-.19-.007-.693-.01-1.36-2.226.483-2.695-1.073-2.695-1.073-.364-.924-.89-1.171-.89-1.171-.727-.497.055-.487.055-.487.803.057 1.226.825 1.226.825.715 1.225 1.875.872 2.33.667.072-.518.279-.872.507-1.073-1.777-.202-3.644-.888-3.644-3.95 0-.872.312-1.585.824-2.146-.083-.203-.357-1.017.078-2.12 0 0 .672-.215 2.2.82a7.66 7.66 0 0 1 2.004-.269c.68.003 1.366.092 2.004.27 1.528-1.035 2.198-.82 2.198-.82.437 1.103.163 1.917.08 2.12.513.56.823 1.274.823 2.146 0 3.07-1.87 3.745-3.652 3.943.287.247.543.735.543 1.48 0 1.067-.01 1.929-.01 2.19 0 .214.146.462.55.384A8 8 0 0 0 8 .198z" fill="currentColor"/></svg>
              </a>
            </div>
          </div>

          <div style="margin-top:12px;display:flex;gap:8px;flex-direction:column">
            <a class="btn btn-outline" href="mailto:your.email@example.com" id="contact">Email me</a>
            <a class="btn" style="background:transparent;border:1px dashed rgba(11,37,69,0.06)" href="#projects">See more repos</a>
          </div>
        </div>
      </aside>
    </main>

    <footer>
      Built with ❤️ — Follow me on GitHub: <a href="https://github.com/yourusername">@yourusername</a>
    </footer>
  </div>
</body>
</html>
