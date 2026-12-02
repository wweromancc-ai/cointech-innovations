<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cointech Innovations – IT Technology Division</title>
  <style>
    :root {
      --bg: #0b1020;
      --surface: #121930;
      --card: #18223f;
      --text: #f3f6fc;
      --muted: #a6b2cc;
      --accent: #3b82f6;
      --accent-2: #06b6d4;
      --border: rgba(255, 255, 255, 0.1);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    a {
      color: inherit;
      text-decoration: none;
    }

    .container {
      width: min(1160px, 92%);
      margin: 0 auto;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 50;
      background: rgba(11, 16, 32, 0.88);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
    }

    .nav-wrap {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 16px 0;
      gap: 16px;
    }

    .brand {
      font-size: 1.15rem;
      font-weight: 700;
      letter-spacing: 0.3px;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .brand-dot {
      width: 11px;
      height: 11px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      flex-shrink: 0;
    }

    nav ul {
      list-style: none;
      display: flex;
      gap: 24px;
      font-size: 0.95rem;
      color: var(--muted);
    }

    nav a:hover {
      color: var(--text);
    }

    .btn {
      display: inline-block;
      padding: 10px 18px;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.92rem;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #fff;
      border: none;
      cursor: pointer;
    }

    .hero {
      padding: 84px 0 64px;
      text-align: center;
    }

    .hero h1 {
      font-size: clamp(2rem, 4.5vw, 3.1rem);
      line-height: 1.18;
      margin-bottom: 18px;
    }

    .hero p {
      max-width: 680px;
      margin: 0 auto 28px;
      color: var(--muted);
      font-size: 1.05rem;
    }

    section {
      padding: 64px 0;
    }

    .section-header {
      text-align: center;
      margin-bottom: 40px;
    }

    .section-header h2 {
      font-size: clamp(1.5rem, 3vw, 2.2rem);
      margin-bottom: 10px;
    }

    .section-header p {
      color: var(--muted);
      max-width: 620px;
      margin: 0 auto;
    }

    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 24px;
    }

    .card h3 {
      margin-bottom: 10px;
      font-size: 1.15rem;
    }

    .card p {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .companies-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 16px;
    }

    .company-card {
      background: #ffffff;
      color: #111827;
      border-radius: 12px;
      padding: 18px 16px;
      min-height: 86px;
      display: flex;
      align-items: center;
      justify-content: center;
      text-align: center;
      border: 1px solid rgba(17, 24, 39, 0.12);
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.16);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .company-card:hover {
      transform: translateY(-3px);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.25);
    }

    .logo-text {
      font-weight: 800;
      letter-spacing: 0.4px;
      font-size: 1.05rem;
    }

    .logo-rakuten { color: #bf0000; font-style: italic; font-size: 1.2rem; }
    .logo-toyota { color: #111827; }
    .logo-sony { color: #000000; letter-spacing: 2px; font-size: 1.25rem; }
    .logo-softbank { color: #1f2937; font-weight: 600; font-size: 1.2rem; }
    .logo-apple { color: #000000; font-size: 1.15rem; }
    .logo-jpmorgan { color: #0b5cab; font-size: 0.98rem; }
    .logo-boeing { color: #0033a0; font-style: italic; font-size: 1.2rem; }
    .logo-samsung { color: #1428a0; letter-spacing: 1px; font-size: 1.15rem; }
    .logo-skhynix { color: #ea1d24; font-size: 1.05rem; }
    .logo-kaspersky { color: #006d5b; letter-spacing: 0.8px; font-size: 1.02rem; }
    .logo-sberbank { color: #21a038; font-size: 1.08rem; }
    .logo-bhp { color: #e65c00; font-size: 1.3rem; }
    .logo-commbank { color: #111827; font-size: 0.92rem; }
    .logo-atlassian { color: #0052cc; font-size: 1.08rem; }
    .logo-telstra { color: #0d47a1; font-size: 1.2rem; }

    form {
      max-width: 620px;
      margin: 0 auto;
      background: var(--surface);
      padding: 28px;
      border-radius: 14px;
      border: 1px solid var(--border);
      display: grid;
      gap: 14px;
    }

    input, textarea {
      width: 100%;
      padding: 12px 14px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      font-family: inherit;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 28px 0;
      text-align: center;
      color: var(--muted);
      font-size: 0.9rem;
    }

    @media (max-width: 720px) {
      nav ul {
        display: none;
      }
    }
  </style>
</head>
<body>

  <header>
    <div class="container nav-wrap">
      <a href="#" class="brand">
        <span class="brand-dot"></span>
        <span>Cointech Innovations – IT Technology Division</span>
      </a>
      <nav>
        <ul>
          <li><a href="#services">Services</a></li>
          <li><a href="#partners">Partners &amp; Enterprises</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </nav>
      <a href="#contact" class="btn">Get in Touch</a>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container">
        <h1>Cointech Innovations – IT Technology Division</h1>
        <p>
          Delivering structured research, data analysis, digital workflows, and scalable support
          for modern organizations worldwide.
        </p>
        <a href="#partners" class="btn">Explore Featured Enterprises</a>
      </div>
    </section>

    <section id="services">
      <div class="container">
        <div class="section-header">
          <h2>Core Capabilities</h2>
          <p>Reliable execution across research, operations, and digital systems.</p>
        </div>
        <div class="grid-3">
          <div class="card">
            <h3>Data &amp; Market Research</h3>
            <p>Accurate information gathering, verification, and structured reporting for informed decisions.</p>
          </div>
          <div class="card">
            <h3>Support &amp; Operations</h3>
            <p>Responsive client support, quality checks, and organized remote team workflows.</p>
          </div>
          <div class="card">
            <h3>Web &amp; Digital Media</h3>
            <p>Clean web interfaces, visual assets, and streamlined digital content production.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="partners">
      <div class="container">
        <div class="section-header">
          <h2>Featured Global Companies</h2>
          <p>Reference showcase of the organizations included in your provided list.</p>
        </div>

        <div class="companies-grid">
          <div class="company-card"><span class="logo-text logo-rakuten">Rakuten</span></div>
          <div class="company-card"><span class="logo-text logo-toyota">TOYOTA</span></div>
          <div class="company-card"><span class="logo-text logo-sony">SONY</span></div>
          <div class="company-card"><span class="logo-text logo-softbank">SoftBank</span></div>
          <div class="company-card"><span class="logo-text logo-apple"> Apple</span></div>
          <div class="company-card"><span class="logo-text logo-jpmorgan">JPMorganChase</span></div>
          <div class="company-card"><span class="logo-text logo-boeing">BOEING</span></div>
          <div class="company-card"><span class="logo-text logo-samsung">SAMSUNG</span></div>
          <div class="company-card"><span class="logo-text logo-skhynix">SK hynix</span></div>
          <div class="company-card"><span class="logo-text logo-kaspersky">KASPERSKY</span></div>
          <div class="company-card"><span class="logo-text logo-sberbank">SBERBANK</span></div>
          <div class="company-card"><span class="logo-text logo-bhp">BHP</span></div>
          <div class="company-card"><span class="logo-text logo-commbank">Commonwealth Bank</span></div>
          <div class="company-card"><span class="logo-text logo-atlassian">ATLASSIAN</span></div>
          <div class="company-card"><span class="logo-text logo-telstra">Telstra</span></div>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="container">
        <div class="section-header">
          <h2>Contact Us</h2>
          <p>Send a message for project inquiries, partnerships, or support.</p>
        </div>
        <form id="contactForm">
          <input type="text" name="name" placeholder="Your Name" required />
          <input type="email" name="email" placeholder="Your Email" required />
          <textarea name="message" rows="4" placeholder="Your Message" required></textarea>
          <button type="submit" class="btn">Send Message</button>
          <p id="formStatus" style="color: var(--accent-2); font-size: 0.9rem;"></p>
        </form>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p>&copy; <span id="year"></span> Cointech Innovations – IT Technology Division. All rights reserved.</p>
    </div>
  </footer>

  <script>
    document.getElementById("year").textContent = new Date().getFullYear();

    const form = document.getElementById("contactForm");
    const statusEl = document.getElementById("formStatus");

    form.addEventListener("submit", (e) => {
      e.preventDefault();
      statusEl.textContent = "Thank you! Your inquiry has been recorded locally.";
      form.reset();
    });
  </script>
</body>
</html>
