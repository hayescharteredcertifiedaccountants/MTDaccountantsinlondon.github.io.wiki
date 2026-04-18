<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
  <title>Hayes Accountants | Chartered Certified Tax Consultants London</title>
  <!-- Font Awesome 6 -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;400;500;600;700;800&family=Poppins:wght@500;600;700;800&display=swap" rel="stylesheet">
  <!-- AOS Animation Library -->
  <link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }
    body {
      font-family: 'Inter', sans-serif;
      background: #ffffff;
      color: #1e1e2f;
      line-height: 1.5;
      overflow-x: hidden;
    }
    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 24px;
    }
    /* RED brand color scheme */
    :root {
      --primary: #b91c1c;      /* bold red */
      --primary-dark: #991b1b;
      --primary-light: #fee2e2;
      --secondary: #eab308;
      --gray-light: #faf9fb;
      --gray-border: #e9e9ef;
      --text-dark: #111827;
    }
    /* animations */
    @keyframes fadeUp {
      0% { opacity: 0; transform: translateY(20px); }
      100% { opacity: 1; transform: translateY(0); }
    }
    .fade-up {
      animation: fadeUp 0.6s ease forwards;
    }
    .hover-grow {
      transition: all 0.3s cubic-bezier(0.2, 0.9, 0.4, 1.1);
    }
    .hover-grow:hover {
      transform: scale(1.02);
      box-shadow: 0 20px 25px -12px rgba(0,0,0,0.1);
    }
    /* top bar */
    .top-bar {
      background: #2d2a2e;
      color: white;
      padding: 10px 0;
      font-size: 0.85rem;
    }
    .top-bar .container {
      display: flex;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
    }
    .top-contact a, .top-social a {
      color: white;
      margin-right: 20px;
      text-decoration: none;
      font-weight: 500;
      transition: 0.2s;
    }
    .top-contact a:hover, .top-social a:hover { opacity: 0.8; color: var(--secondary); }
    /* navbar */
    .navbar {
      background: white;
      box-shadow: 0 6px 20px rgba(0,0,0,0.03);
      position: sticky;
      top: 0;
      z-index: 100;
    }
    .nav-flex {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      padding: 16px 0;
    }
    .logo h1 {
      font-size: 1.7rem;
      font-weight: 800;
      font-family: 'Poppins', sans-serif;
      color: var(--primary);
    }
    .logo p {
      font-size: 0.7rem;
      letter-spacing: 0.3px;
      color: #4b5563;
    }
    .nav-links {
      display: flex;
      gap: 28px;
      align-items: center;
      flex-wrap: wrap;
    }
    .nav-links a {
      text-decoration: none;
      font-weight: 600;
      color: #1f2937;
      transition: 0.2s;
    }
    .nav-links a:hover { color: var(--primary); }
    .btn-nav {
      background: var(--primary);
      color: white !important;
      padding: 8px 24px;
      border-radius: 40px;
    }
    .btn-nav:hover { background: var(--primary-dark); transform: translateY(-2px); }
    /* hero */
    .hero {
      background: linear-gradient(105deg, #fff7f0 0%, #ffffff 100%);
      padding: 70px 0 60px;
    }
    .hero-content h2 {
      font-size: 3rem;
      font-weight: 800;
      color: var(--primary-dark);
    }
    .btn-hero {
      background: var(--primary);
      color: white;
      padding: 12px 32px;
      border-radius: 40px;
      display: inline-block;
      font-weight: 600;
      transition: 0.2s;
    }
    .btn-hero:hover { background: var(--primary-dark); transform: translateY(-3px); box-shadow: 0 8px 20px rgba(185,28,28,0.3); }
    .service-tag {
      background: #fff0f0;
      padding: 8px 18px;
      border-radius: 60px;
      font-weight: 500;
      transition: all 0.2s;
      display: inline-block;
    }
    .service-tag a { text-decoration: none; color: var(--primary-dark); font-weight: 600; }
    .service-tag:hover { background: var(--primary); transform: translateY(-2px); }
    .service-tag:hover a { color: white; }
    .review-card, .service-item, .benefit, .step-card, .mtd-item {
      transition: all 0.25s ease;
    }
    .review-card:hover, .service-item:hover, .benefit:hover, .step-card:hover, .mtd-item:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 30px -15px rgba(0,0,0,0.1);
    }
    footer a { color: #facc15; text-decoration: none; }
    footer a:hover { text-decoration: underline; }
    @media (max-width: 800px) {
      .hero-content h2 { font-size: 2.2rem; }
      .nav-flex { flex-direction: column; gap: 16px; }
    }
  </style>
</head>
<body>

<div class="top-bar">
  <div class="container">
    <div class="top-contact">
      <a href="tel:02086460800"><i class="fas fa-phone-alt"></i> 020 8646 0800</a>
      <a href="https://wa.me/447429584191" target="_blank"><i class="fab fa-whatsapp"></i> WhatsApp</a>
      <a href="mailto:info@hayes-accountants.co.uk"><i class="fas fa-envelope"></i> info@hayes-accountants.co.uk</a>
    </div>
    <div class="top-social">
      <a href="https://www.linkedin.com/company/hayes-accountants" target="_blank" rel="noopener"><i class="fab fa-linkedin-in"></i></a>
      <a href="https://twitter.com/hayesaccount" target="_blank" rel="noopener"><i class="fab fa-twitter"></i></a>
      <a href="https://facebook.com/hayesaccountants" target="_blank" rel="noopener"><i class="fab fa-facebook-f"></i></a>
    </div>
  </div>
</div>

<div class="navbar">
  <div class="container nav-flex">
    <div class="logo">
      <h1>HAYES <span style="color:var(--secondary);">ACCOUNTANTS</span></h1>
      <p><a href="https://hayes-accountants.co.uk" style="text-decoration:none; color:#4b5563;">Chartered Certified Accountants & Tax Consultants</a></p>
    </div>
    <div class="nav-links">
      <a href="#">Home</a>
      <a href="#services">Services</a>
      <a href="#about">About</a>
      <a href="#contact" class="btn-nav">Contact Us</a>
    </div>
  </div>
</div>

<!-- Hero section with do-follow links -->
<section class="hero">
  <div class="container hero-grid" style="display: flex; flex-wrap: wrap; gap: 40px; align-items: center;">
    <div class="hero-content" style="flex:1">
      <h2>Less Tax Stress, <br>More Business Success.</h2>
      <div class="tagline" style="font-size:1.3rem; font-weight:600; color:var(--primary); margin:15px 0 10px;">
        <a href="https://hayes-accountants.co.uk" style="color: var(--primary); text-decoration: none; border-bottom: 2px solid var(--secondary);">Chartered Certified Accountants and Tax Consultants</a> 
        | <a href="https://hayes-accountants.co.uk" style="color: var(--primary-dark); text-decoration: none;">Cheap Accountants in London</a>
      </div>
      <p>From compliance to consultancy, taxation to tech — we offer the full spectrum of financial services. Partner with a catalyst for business prosperity.</p>
      <a href="#contact" class="btn-hero">Free Consultation <i class="fas fa-arrow-right"></i></a>
      <div class="hero-stars" style="margin-top:25px;"><i class="fas fa-star" style="color: #fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i> <span>5 Star Google Reviews · Trusted Accountants</span></div>
    </div>
    <div style="flex:1"><img src="https://placehold.co/550x400/fef2f2/b91c1c?text=Hayes+Accountants+London" alt="Hayes accountants" style="width:100%; border-radius: 32px; box-shadow: 0 12px 28px rgba(0,0,0,0.05);"></div>
  </div>
</section>

<!-- Google reviews -->
<section class="reviews" style="background: var(--gray-light); padding: 60px 0;">
  <div class="container">
    <div class="section-title" style="text-align:center; font-size:2rem; font-weight:700;">⭐ 5 STAR GOOGLE REVIEWS</div>
    <div class="review-grid" style="display: flex; flex-wrap: wrap; gap: 30px; justify-content: center; margin-top: 30px;">
      <div class="review-card" style="background:white; border-radius:24px; padding:24px; width:260px; box-shadow:0 4px 12px rgba(0,0,0,0.02);"><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><p>"Great reputation and excellent service."</p><div class="review-name">- Muhammad Hassan</div></div>
      <div class="review-card" style="background:white; border-radius:24px; padding:24px; width:260px;"><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><p>"Professional, knowledgeable, accommodating."</p><div class="review-name">- Paramjit Singh</div></div>
      <div class="review-card" style="background:white; border-radius:24px; padding:24px; width:260px;"><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><i class="fas fa-star" style="color:#fbbf24;"></i><p>"Outstanding experience! Highly recommend."</p><div class="review-name">- Marwa Shehata</div></div>
    </div>
  </div>
</section>

<!-- Services with clickable links to actual service pages -->
<section id="services" style="padding: 70px 0;">
  <div class="container">
    <div class="section-title" style="text-align:center; font-size:2rem; font-weight:700;">Affordable Accountancy in London</div>
    <div class="service-grid" style="display:flex; flex-wrap:wrap; gap:24px; justify-content:center; margin-top:40px;">
      <div class="service-item" style="background:#fff5f5; border-radius:28px; padding:30px 20px; text-align:center; flex:1 1 200px;"><i class="fas fa-user-tie" style="font-size:2.5rem; color:var(--primary);"></i><h4>Self-employed</h4><p><a href="https://hayes-accountants.co.uk/accounting-services/self-assessment-tax-return/" target="_blank" style="color:var(--primary-dark);">Tax & bookkeeping →</a></p></div>
      <div class="service-item" style="background:#fff5f5; border-radius:28px; padding:30px 20px; text-align:center; flex:1 1 200px;"><i class="fas fa-building" style="font-size:2.5rem; color:var(--primary);"></i><h4>Limited Companies</h4><p><a href="https://hayes-accountants.co.uk/accounting-services/year-end-accounts/" target="_blank">Year-end & Corp Tax →</a></p></div>
      <div class="service-item" style="background:#fff5f5; border-radius:28px; padding:30px 20px; text-align:center; flex:1 1 200px;"><i class="fas fa-home" style="font-size:2.5rem; color:var(--primary);"></i><h4>Landlord Taxation</h4><p><a href="https://hayes-accountants.co.uk/accounting-services/landlord-accountants/" target="_blank">MTD & rental accounts →</a></p></div>
      <div class="service-item" style="background:#fff5f5; border-radius:28px; padding:30px 20px; text-align:center; flex:1 1 200px;"><i class="fas fa-chart-line" style="font-size:2.5rem; color:var(--primary);"></i><h4>High Net Worth</h4><p><a href="https://hayes-accountants.co.uk/accounting-services/tax-advisory/" target="_blank">Tax planning →</a></p></div>
    </div>
  </div>
</section>

<!-- MTD section with specific service link -->
<section style="background: #fff3f0; padding: 70px 0;">
  <div class="container">
    <div class="section-title" style="text-align:center;">Complete Making Tax Digital Services</div>
    <p style="text-align:center; max-width:700px; margin:0 auto 30px;">End-to-end MTD support for sole traders, landlords, partnerships and businesses.</p>
    <div class="mtd-list" style="display: grid; grid-template-columns: repeat(auto-fill, minmax(270px,1fr)); gap: 20px;">
      <div class="mtd-item" style="background:white; border-radius: 20px; padding: 18px; display:flex; align-items:center; gap:12px;"><span style="background:var(--primary); color:white; width:36px; height:36px; display:inline-flex; align-items:center; justify-content:center; border-radius:50%;">01</span> <a href="https://hayes-accountants.co.uk/accounting-services/making-tax-digital-mtd-accountants/" target="_blank" style="text-decoration:none; font-weight:500; color:black;">MTD Eligibility & Registration →</a></div>
      <div class="mtd-item" style="background:white; border-radius: 20px; padding: 18px;"><span style="background:var(--primary); color:white; width:36px; height:36px; display:inline-flex; align-items:center; justify-content:center; border-radius:50%;">02</span> <a href="https://hayes-accountants.co.uk/accounting-services/making-tax-digital-mtd-accountants/" target="_blank">MTD for VAT →</a></div>
      <div class="mtd-item" style="background:white; border-radius: 20px; padding: 18px;"><span>03</span> <a href="https://hayes-accountants.co.uk/accounting-services/making-tax-digital-mtd-accountants/" target="_blank">MTD for Income Tax (ITSA)</a></div>
      <div class="mtd-item" style="background:white; border-radius: 20px; padding: 18px;"><span>04</span> <a href="https://hayes-accountants.co.uk/accounting-services/making-tax-digital-mtd-accountants/" target="_blank">Software Setup & Training</a></div>
      <div class="mtd-item" style="background:white; border-radius: 20px; padding: 18px;"><span>05</span> <a href="https://hayes-accountants.co.uk/accounting-services/making-tax-digital-mtd-accountants/" target="_blank">Quarterly Updates</a></div>
      <div class="mtd-item" style="background:white; border-radius: 20px; padding: 18px;"><span>06</span> <a href="https://hayes-accountants.co.uk/accounting-services/making-tax-digital-mtd-accountants/" target="_blank">Bookkeeping & Digital Records</a></div>
    </div>
  </div>
</section>

<!-- Stats section with animation -->
<section class="stats" style="background: var(--primary); color: white; padding: 55px 0;">
  <div class="container stats-grid" style="display: flex; justify-content: space-between; flex-wrap: wrap; text-align:center;">
    <div class="stat" data-aos="zoom-in"><div class="stat-number" style="font-size:3rem; font-weight:800;">100+</div><div>Professional Staff</div></div>
    <div class="stat" data-aos="zoom-in" data-aos-delay="100"><div class="stat-number" style="font-size:3rem; font-weight:800;">30%</div><div>Tax Savings</div></div>
    <div class="stat" data-aos="zoom-in" data-aos-delay="200"><div class="stat-number" style="font-size:3rem; font-weight:800;">15 Y</div><div>Avg Experience</div></div>
    <div class="stat" data-aos="zoom-in" data-aos-delay="300"><div class="stat-number" style="font-size:3rem; font-weight:800;">2K+</div><div>Businesses Served</div></div>
  </div>
</section>

<!-- about and partner categories -->
<section id="about" style="padding: 70px 0;">
  <div class="container">
    <div class="section-title" style="text-align:center;">About Hayes Accountants</div>
    <div style="max-width:800px; margin:0 auto; text-align:center;"><p>What sets us apart is commitment to excellence and integrity. We provide reliable, transparent accounting solutions. <strong>Your gateway to financial clarity.</strong></p>
      <div style="display:flex; gap:16px; justify-content:center; flex-wrap:wrap; margin-top:30px;">
        <span class="service-tag"><a href="https://hayes-accountants.co.uk/accountants-for-architects/">🏛️ Accountants for Architects</a></span>
        <span class="service-tag"><a href="https://hayes-accountants.co.uk/accountants-for-charities/">❤️ Charities & Welfare</a></span>
        <span class="service-tag"><a href="https://hayes-accountants.co.uk/accountants-for-entrepreneurs/">🚀 Entrepreneurs</a></span>
        <span class="service-tag"><a href="https://hayes-accountants.co.uk/public-figures/">👤 Public Figures</a></span>
      </div>
    </div>
  </div>
</section>

<!-- all other services links grid (comprehensive) -->
<section style="background: #fef9f5; padding: 60px 0;">
  <div class="container">
    <div class="section-title" style="text-align:center;">Full range of accounting & tax services</div>
    <div style="display: flex; flex-wrap: wrap; gap: 12px; justify-content: center;">
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/bookkeeping-accounting/" target="_blank">📚 Bookkeeping</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/vat-return-services/" target="_blank">🧾 VAT Returns</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/payroll-services/" target="_blank">💰 Payroll & Auto Enrolment</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/year-end-accounts/" target="_blank">📅 Year-end Accounts</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/budgeting-forecasting/" target="_blank">📊 Budgeting & Forecasting</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/cashflow-management/" target="_blank">💵 Cashflow Management</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/management-accounts/" target="_blank">📈 Management Accounts</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/self-assessment-tax-return/" target="_blank">📑 Self Assessment</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/cis-tax-refund/" target="_blank">🔨 CIS Refund</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/corporation-tax/" target="_blank">🏦 Corporation Tax</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/landlord-accountants/" target="_blank">🏡 Landlord Taxation</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/tax-advisory/" target="_blank">⚖️ Tax Advisory</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/company-formation/" target="_blank">🏢 Company Formation</a></span>
      <span class="service-tag"><a href="https://hayes-accountants.co.uk/accounting-services/company-secretarial/" target="_blank">📜 Company Secretarial</a></span>
    </div>
  </div>
</section>

<!-- why choose with red branding -->
<section style="padding: 70px 0;">
  <div class="container">
    <div class="section-title" style="text-align:center;">Why Choose Hayes Accountants</div>
    <div class="benefits-grid" style="display:grid; grid-template-columns:repeat(auto-fill,minmax(260px,1fr)); gap:30px;">
      <div class="benefit" style="background: #fff0f0; border-radius:28px; padding:24px;"><i class="fas fa-smile" style="color:var(--primary);"></i> <strong>100% Customer Satisfaction</strong><br>Tailored solutions</div>
      <div class="benefit" style="background: #fff0f0; border-radius:28px; padding:24px;"><i class="fas fa-user-graduate"></i> <strong>Expert Certified Staff</strong><br>Chartered Accountants</div>
      <div class="benefit" style="background: #fff0f0; border-radius:28px; padding:24px;"><i class="fas fa-pound-sign"></i> <strong>No Hidden Costs</strong><br>Fixed fees</div>
      <div class="benefit" style="background: #fff0f0; border-radius:28px; padding:24px;"><i class="fas fa-chart-simple"></i> <strong>Budget Friendly</strong><br>Low price accountants</div>
    </div>
  </div>
</section>

<!-- contact & footer -->
<section id="contact" style="background: var(--gray-light); padding: 70px 0;">
  <div class="container">
    <div class="section-title">Get in touch with expert Chartered Accountants in London</div>
    <div style="display: flex; flex-wrap: wrap; gap: 40px;">
      <div style="flex:1"><h3><i class="fas fa-map-marker-alt"></i> Hayes Accountants London</h3><p>📍 London UK – Fully online & in-person support</p><p><i class="fas fa-phone"></i> <a href="tel:02086460800">020 8646 0800</a></p><p><i class="fab fa-whatsapp"></i> <a href="https://wa.me/447429584191">07429 584191</a></p><p><i class="fas fa-envelope"></i> info@hayes-accountants.co.uk</p><hr style="margin:20px 0;"><h4>FAQs</h4><p><strong>Online accounting?</strong> Yes, Xero/QuickBooks, virtual consultations. <a href="https://hayes-accountants.co.uk/faqs/" target="_blank">Read more →</a></p></div>
      <div style="flex:1; background:white; padding:30px; border-radius:32px;"><h3>Send a message</h3><form><input type="text" placeholder="Full Name" style="width:100%; padding:12px; margin:10px 0; border-radius:30px; border:1px solid #ddd;"><input type="email" placeholder="Email"><textarea rows="3" placeholder="Service needed..."></textarea><button type="submit" style="background:var(--primary); color:white; border:none; padding:12px 28px; border-radius:40px;">Submit</button></form></div>
    </div>
  </div>
</section>

<footer style="background: #1f1a1c; color: #ccc; padding: 40px 0 25px;">
  <div class="container">
    <div style="display: flex; flex-wrap: wrap; gap: 24px; justify-content: center; margin-bottom: 30px;">
      <a href="https://hayes-accountants.co.uk">Home</a>
      <a href="https://hayes-accountants.co.uk/accounting-services/">Services</a>
      <a href="https://hayes-accountants.co.uk/about/">About</a>
      <a href="https://hayes-accountants.co.uk/contact/">Contact</a>
      <a href="https://hayes-accountants.co.uk/privacy-policy/">Privacy</a>
    </div>
    <p style="text-align:center;">© 2025 Hayes Chartered Certified Accountants — Less Tax Stress, More Business Success.<br>📞 020 8646 0800 | ✉️ info@hayes-accountants.co.uk</p>
    <div class="copyright" style="text-align:center; margin-top:20px;"><small>Trusted accountants for startups, SMEs & landlords.</small></div>
  </div>
</footer>

<script src="https://unpkg.com/aos@2.3.1/dist/aos.js"></script>
<script>
  AOS.init({ duration: 800, once: true });
  // add hover animations for service-tag
  document.querySelectorAll('.service-tag, .btn-hero, .btn-nav, .mtd-item a, .benefit').forEach(el => {
    if(el) el.classList.add('hover-grow');
  });
</script>
</body>
</html>