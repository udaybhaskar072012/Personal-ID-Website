<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Uday Bhaskar Rout</title>
<meta name="description" content="Personal website of Uday Bhaskar Rout, based in Hyderabad, India.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700&family=Figtree:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0b1326;
    --bg2: #101b36;
    --line: #22325a;
    --ink: #e9eef8;
    --muted: #9badc9;
    --accent: #7f9bff;
    --accent-ink: #0b1326;
    --warm: #f2c879;
    color-scheme: dark;
  }
  @media (prefers-color-scheme: light) {
    :root {
      --bg: #f5f7fb;
      --bg2: #e9eef8;
      --line: #d0d9ea;
      --ink: #0f1a33;
      --muted: #4d5d7c;
      --accent: #2f54e0;
      --accent-ink: #ffffff;
      --warm: #a35d0a;
      color-scheme: light;
    }
  }
  * { box-sizing: border-box; }
  html { scroll-behavior: smooth; scroll-padding-top: 4.5rem; }
  body {
    margin: 0;
    background: var(--bg);
    color: var(--ink);
    font-family: "Figtree", "Helvetica Neue", Arial, sans-serif;
    font-size: 1.0625rem;
    line-height: 1.65;
  }
  a { color: inherit; }
  a:focus-visible, button:focus-visible { outline: 3px solid var(--accent); outline-offset: 3px; border-radius: 4px; }
  .wrap { max-width: 68rem; margin: 0 auto; padding: 0 clamp(1.25rem, 5vw, 2.5rem); }
  h1, h2, h3, dt { font-family: "Bricolage Grotesque", "Helvetica Neue", Arial, sans-serif; margin: 0; }

  /* Top bar */
  .top {
    position: sticky; top: 0; z-index: 10;
    background: color-mix(in srgb, var(--bg) 88%, transparent);
    backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--line);
  }
  .top .wrap { display: flex; align-items: center; justify-content: space-between; height: 3.5rem; }
  .brand { font-family: "Bricolage Grotesque", sans-serif; font-weight: 700; text-decoration: none; font-size: 1.15rem; }
  .top nav { display: flex; gap: 1.6rem; }
  .top nav a { text-decoration: none; color: var(--muted); font-weight: 500; font-size: 0.95rem; }
  .top nav a:hover { color: var(--ink); }

  /* Hero */
  .hero {
    padding: clamp(3.5rem, 9vw, 7rem) 0 clamp(3rem, 7vw, 5rem);
    background-image: radial-gradient(var(--line) 1px, transparent 1px);
    background-size: 26px 26px;
    background-position: 0 0;
  }
  h1 { font-size: clamp(3rem, 12vw, 8rem); font-weight: 700; line-height: 0.95; letter-spacing: -0.04em; }
  h1 span { display: block; }
  .role { margin: 1.5rem 0 0; font-size: clamp(1.15rem, 2.4vw, 1.5rem); color: var(--muted); }
  .meta { display: flex; flex-wrap: wrap; gap: 0.75rem; margin-top: 2rem; }
  .meta div { border: 1px solid var(--line); background: var(--bg); border-radius: 8px; padding: 0.45rem 0.9rem; font-size: 0.95rem; }
  .meta b { color: var(--warm); font-weight: 600; }
  .actions { display: flex; flex-wrap: wrap; gap: 0.75rem; margin-top: 2rem; }
  .btn { display: inline-block; padding: 0.75rem 1.4rem; border-radius: 8px; font-weight: 600; text-decoration: none; border: 1px solid var(--accent); }
  .btn.primary { background: var(--accent); color: var(--accent-ink); }
  .btn.ghost { color: var(--ink); border-color: var(--line); }
  .btn:hover { border-color: var(--ink); }

  /* Sections */
  .sec { display: grid; grid-template-columns: 12rem 1fr; gap: 1rem 3rem; padding: 3.5rem 0; border-top: 1px solid var(--line); }
  .sec h2 { font-size: 1.25rem; font-weight: 700; color: var(--accent); }
  .sec p { margin: 0; max-width: 60ch; }
  .placeholder { color: var(--muted); font-style: italic; }

  .projects { display: grid; grid-template-columns: repeat(2, 1fr); gap: 1.25rem; }
  .project { background: var(--bg2); border: 1px solid var(--line); border-radius: 12px; padding: 1.6rem; transition: border-color 0.2s; }
  .project:hover { border-color: var(--accent); }
  .project h3 { font-size: 1.6rem; letter-spacing: -0.02em; }
  .project p { margin-top: 0.6rem; color: var(--muted); }

  .rows { margin: 0; }
  .rows > div { display: grid; grid-template-columns: 9rem 1fr; gap: 0.25rem 1.5rem; padding: 1.1rem 0; border-top: 1px solid var(--line); }
  .rows > div:first-child { border-top: 0; padding-top: 0; }
  dt { font-size: 1.15rem; font-weight: 700; }
  dd { margin: 0; color: var(--muted); }

  .learn { margin: 0 0 1.25rem; }
  .chips { list-style: none; margin: 0; padding: 0; display: flex; flex-wrap: wrap; gap: 0.6rem; }
  .chips li { border: 1px solid var(--line); background: var(--bg2); border-radius: 8px; padding: 0.35rem 0.9rem; font-weight: 500; }
  .more > div + div { margin-top: 2rem; }
  .more h3 { font-size: 1.15rem; margin-bottom: 0.7rem; }

  .mail { font-family: "Bricolage Grotesque", sans-serif; font-weight: 700; font-size: clamp(1.4rem, 4.4vw, 2.6rem); letter-spacing: -0.02em; text-decoration-color: var(--accent); text-decoration-thickness: 3px; text-underline-offset: 6px; overflow-wrap: anywhere; }
  .gmail { margin-top: 1.25rem; }
  .contact-list { margin-top: 1.75rem; }
  .contact-list a { color: var(--accent); }

  footer { border-top: 1px solid var(--line); padding: 1.75rem 0 2.5rem; color: var(--muted); font-size: 0.95rem; }

  @media (max-width: 760px) {
    .top nav a:not(.keep) { display: none; }
    .sec { grid-template-columns: 1fr; padding: 2.5rem 0; }
    .projects { grid-template-columns: 1fr; }
    .rows > div { grid-template-columns: 1fr; }
  }
  @media (prefers-reduced-motion: reduce) {
    html { scroll-behavior: auto; }
    .project { transition: none; }
  }
</style>
</head>
<body>

<header class="top">
  <div class="wrap">
    <a class="brand" href="#top">Uday Bhaskar Rout</a>
    <nav aria-label="Main">
      <a href="#projects">Projects</a>
      <a href="#hobbies">Hobbies</a>
      <a href="#more">More</a>
      <a class="keep" href="#contact">7989976004</a>
    </nav>
  </div>
</header>

<main id="top">
  <section class="hero">
    <div class="wrap">
      <h1><span>Uday</span><span>Bhaskar Rout</span></h1>
      <p class="role">Class 9 Student</p>
      <div class="meta">
        <div>Hyderabad, Telangana-500008, India</div>
        <div>Local time <b id="clock">--:--</b></div>
      </div>
      <div class="actions">
        <a class="btn ghost" href="#projects">See my projects</a>
      </div>
    </div>
  </section>

  <div class="wrap">
    <section class="sec" id="about">
      <h2>About me</h2>
      <p>I am student of Class 9. I can build Websites, test Applications websites and Debug it.</p>
    </section>

    <section class="sec" id="projects">
      <h2>Things I have made</h2>
      <div class="projects">
        <article class="project">
          <h3>Student Marks calculator</h3>
          <p>A website that can calculate total CGPA.</p>
        </article>
        <article class="project">
          <h3>IndieAI</h3>
          <p>An AI chatbot website you can talk to, can solve major calculations and can mostly run any task using AI API.</p>
        </article>
      </div>
    </section>

    <section class="sec" id="hobbies">
      <h2>Hobbies</h2>
      <dl class="rows">
        <div><dt>Chess</dt><dd>I play chess in my free time to cure my boredom.</dd></div>
        <div><dt>Reading</dt><dd>I like reading novels about Business, Programming, etc...</dd></div>
        <div><dt>Learning</dt><dd>I like learning new skills related to Tech and Entrepreneurship.</dd></div>
      </dl>
    </section>

    <section class="sec" id="more">
      <h2>A few more things</h2>
      <div class="more">
        <div>
          <h3>Languages</h3>
          <ul class="chips">
            <li>English</li>
            <li>Hindi</li>
            <li>Odia</li>
          </ul>
        </div>
        <div>
          <h3>Currently learning</h3>
          <p class="learn">I am currently learning</p>
          <ul class="chips">
            <li>Full-stack Development</li>
            <li>Entrepreneurship</li>
            <li>Artificial Intelligence</li>
            <li>Neural Networks</li>
            <li>Cybersecurity</li>
          </ul>
        </div>
      </div>
    </section>

    <section class="sec" id="contact">
      <h2>Contact</h2>
      <div>
        <a class="mail" href="mailto:udaybr7912@gmail.com?subject=Hello%20Uday&amp;body=Hi%20Uday%2C%0A%0A">udaybr7912@gmail.com</a>
        <div class="actions gmail"><a class="btn ghost" href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=udaybr7912@gmail.com&amp;su=Hello%20Uday&amp;body=Hi%20Uday%2C%0A%0A" target="_blank" rel="noopener">Open in Gmail</a></div>
        <dl class="rows contact-list">
          <div><dt>Location</dt><dd>Hyderabad, Telangana-500008, India</dd></div>
        </dl>
      </div>
    </section>
  </div>
</main>

<footer>
  <div class="wrap">&copy; <span id="year">2027</span> Uday Bhaskar Rout</div>
</footer>

<script>
  document.getElementById("year").textContent = new Date().getFullYear();
  var clock = document.getElementById("clock");
  function tick() {
    clock.textContent = new Intl.DateTimeFormat("en-IN", {
      hour: "numeric", minute: "2-digit", timeZone: "Asia/Kolkata"
    }).format(new Date());
  }
  tick();
  setInterval(tick, 30000);
</script>
</body>
</html>
