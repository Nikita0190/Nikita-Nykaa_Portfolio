<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nykaa × Nikita Joshi - Product Page</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=DM+Sans:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
  :root {
    --nykaa-pink: #e91e8c;
    --nykaa-dark-pink: #c4156f;
    --nykaa-orange: #f97316;
    --nykaa-light: #fff0f7;
    --nykaa-cream: #fff8fb;
    --text-dark: #1a0a10;
    --text-mid: #6b3050;
    --text-light: #a86080;
    --border: #f0d0e0;
    --white: #ffffff;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--nykaa-cream);
    color: var(--text-dark);
    overflow-x: hidden;
  }

  /* ── TOP BANNER ── */
  .top-banner {
    background: var(--nykaa-pink);
    color: white;
    text-align: center;
    padding: 8px 16px;
    font-size: 12px;
    font-weight: 500;
    letter-spacing: 0.5px;
    animation: slidein 0.6s ease;
  }
  .top-banner span { font-weight: 700; }

  /* ── NAVBAR ── */
  nav {
    background: white;
    border-bottom: 1px solid var(--border);
    padding: 0 32px;
    position: sticky;
    top: 0;
    z-index: 100;
    box-shadow: 0 2px 12px rgba(233,30,140,0.07);
  }
  .nav-inner {
    max-width: 1200px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    height: 60px;
  }
  .nav-logo {
    font-family: 'Playfair Display', serif;
    font-size: 26px;
    font-weight: 700;
    color: var(--nykaa-pink);
    letter-spacing: -0.5px;
  }
  .nav-logo span { color: var(--nykaa-dark-pink); font-style: italic; }
  .nav-links {
    display: flex;
    gap: 28px;
    list-style: none;
    font-size: 13px;
    color: var(--text-mid);
    font-weight: 500;
  }
  .nav-links li { cursor: pointer; transition: color 0.2s; }
  .nav-links li:hover { color: var(--nykaa-pink); }
  .nav-right {
    display: flex;
    align-items: center;
    gap: 16px;
    font-size: 13px;
  }
  .hire-btn {
    background: var(--nykaa-pink);
    color: white;
    border: none;
    padding: 9px 22px;
    border-radius: 4px;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
    transition: background 0.2s, transform 0.15s;
    font-family: 'DM Sans', sans-serif;
  }
  .hire-btn:hover { background: var(--nykaa-dark-pink); transform: translateY(-1px); }

  /* ── BREADCRUMB ── */
  .breadcrumb {
    max-width: 1200px;
    margin: 14px auto 0;
    padding: 0 24px;
    font-size: 12px;
    color: var(--text-light);
  }
  .breadcrumb span { color: var(--nykaa-pink); font-weight: 500; }

  /* ── MAIN PRODUCT LAYOUT ── */
  .product-main {
    max-width: 1200px;
    margin: 18px auto 0;
    padding: 0 24px;
    display: grid;
    grid-template-columns: 420px 1fr;
    gap: 40px;
    align-items: start;
  }

  /* ── LEFT: IMAGE / PROFILE PANEL ── */
  .product-gallery {
    position: sticky;
    top: 76px;
  }
  .main-image-box {
    background: linear-gradient(135deg, #fff0f7 0%, #ffe4f1 50%, #ffd6e8 100%);
    border: 1px solid var(--border);
    border-radius: 12px;
    height: 420px;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
  }
  .main-image-box::before {
    content: '';
    position: absolute;
    width: 300px; height: 300px;
    border-radius: 50%;
    background: radial-gradient(circle, rgba(233,30,140,0.12) 0%, transparent 70%);
    top: -60px; right: -60px;
  }
  .profile-emoji {
    font-size: 90px;
    margin-bottom: 12px;
    filter: drop-shadow(0 8px 24px rgba(233,30,140,0.2));
  }
  .profile-name-big {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    font-weight: 700;
    color: var(--text-dark);
    text-align: center;
  }
  .profile-role-tag {
    background: var(--nykaa-pink);
    color: white;
    font-size: 11px;
    font-weight: 600;
    padding: 4px 14px;
    border-radius: 20px;
    margin-top: 8px;
    letter-spacing: 0.5px;
  }
  .availability-dot {
    display: flex;
    align-items: center;
    gap: 6px;
    margin-top: 12px;
    font-size: 12px;
    color: #16a34a;
    font-weight: 500;
  }
  .dot { width: 7px; height: 7px; background: #16a34a; border-radius: 50%; animation: pulse 1.5s infinite; }
  @keyframes pulse { 0%,100%{opacity:1;transform:scale(1)} 50%{opacity:0.5;transform:scale(1.3)} }

  .thumbnail-row {
    display: flex;
    gap: 8px;
    margin-top: 12px;
  }
  .thumb {
    flex: 1;
    background: white;
    border: 1.5px solid var(--border);
    border-radius: 8px;
    padding: 10px 6px;
    text-align: center;
    font-size: 11px;
    color: var(--text-mid);
    cursor: pointer;
    transition: border-color 0.2s;
    font-weight: 500;
  }
  .thumb:hover, .thumb.active { border-color: var(--nykaa-pink); color: var(--nykaa-pink); }
  .thumb .t-icon { font-size: 20px; display: block; margin-bottom: 3px; }

  /* ── RIGHT: PRODUCT DETAILS ── */
  .product-details { padding-top: 4px; }

  .brand-tag {
    font-size: 11px;
    font-weight: 700;
    color: var(--nykaa-pink);
    letter-spacing: 1px;
    text-transform: uppercase;
    margin-bottom: 6px;
  }
  .product-title {
    font-family: 'Playfair Display', serif;
    font-size: 30px;
    font-weight: 700;
    color: var(--text-dark);
    line-height: 1.25;
    margin-bottom: 4px;
  }
  .product-subtitle {
    font-size: 15px;
    color: var(--text-mid);
    margin-bottom: 14px;
    font-weight: 400;
  }

  /* RATING */
  .rating-row {
    display: flex;
    align-items: center;
    gap: 10px;
    margin-bottom: 16px;
    padding-bottom: 16px;
    border-bottom: 1px solid var(--border);
  }
  .stars { color: #f59e0b; font-size: 15px; }
  .rating-num { font-size: 13px; font-weight: 700; color: var(--text-dark); }
  .rating-count { font-size: 12px; color: var(--text-light); }
  .verified-badge {
    background: #f0fdf4;
    color: #16a34a;
    border: 1px solid #bbf7d0;
    border-radius: 4px;
    font-size: 10px;
    font-weight: 600;
    padding: 2px 8px;
  }

  /* PRICE SECTION → EXPERIENCE */
  .price-section {
    background: var(--nykaa-light);
    border-radius: 10px;
    padding: 16px 20px;
    margin-bottom: 18px;
    border: 1px solid var(--border);
  }
  .price-main {
    font-size: 28px;
    font-weight: 700;
    color: var(--text-dark);
    font-family: 'Playfair Display', serif;
  }
  .price-main span { font-size: 15px; font-weight: 400; color: var(--text-light); text-decoration: line-through; margin-left: 8px; }
  .price-badge {
    display: inline-block;
    background: #fef3c7;
    color: #92400e;
    font-size: 11px;
    font-weight: 700;
    padding: 3px 10px;
    border-radius: 4px;
    margin-left: 10px;
  }
  .exp-row {
    display: flex;
    gap: 16px;
    margin-top: 10px;
    flex-wrap: wrap;
  }
  .exp-chip {
    display: flex;
    align-items: center;
    gap: 5px;
    background: white;
    border: 1px solid var(--border);
    border-radius: 20px;
    padding: 5px 12px;
    font-size: 12px;
    color: var(--text-mid);
    font-weight: 500;
  }
  .exp-chip .ic { font-size: 14px; }

  /* SIZE/VARIANT → SKILLS */
  .section-label {
    font-size: 12px;
    font-weight: 700;
    color: var(--text-dark);
    text-transform: uppercase;
    letter-spacing: 0.8px;
    margin-bottom: 10px;
  }
  .skills-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 20px;
  }
  .skill-pill {
    padding: 7px 16px;
    border-radius: 20px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
    border: 1.5px solid var(--border);
    background: white;
    color: var(--text-mid);
  }
  .skill-pill:hover, .skill-pill.selected {
    background: var(--nykaa-pink);
    color: white;
    border-color: var(--nykaa-pink);
  }
  .skill-pill.selected { box-shadow: 0 2px 12px rgba(233,30,140,0.3); }

  /* CTA BUTTONS */
  .cta-section { margin-bottom: 20px; }
  .cta-row { display: flex; gap: 12px; margin-bottom: 10px; }
  .btn-hire {
    flex: 1;
    background: var(--nykaa-pink);
    color: white;
    border: none;
    padding: 15px 24px;
    border-radius: 6px;
    font-size: 15px;
    font-weight: 700;
    cursor: pointer;
    transition: all 0.2s;
    font-family: 'DM Sans', sans-serif;
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 8px;
  }
  .btn-hire:hover { background: var(--nykaa-dark-pink); transform: translateY(-2px); box-shadow: 0 6px 20px rgba(233,30,140,0.3); }
  .btn-wishlist {
    padding: 15px 20px;
    border: 2px solid var(--nykaa-pink);
    background: white;
    color: var(--nykaa-pink);
    border-radius: 6px;
    font-size: 20px;
    cursor: pointer;
    transition: all 0.2s;
  }
  .btn-wishlist:hover { background: var(--nykaa-light); transform: scale(1.05); }
  .btn-linkedin {
    width: 100%;
    background: white;
    color: #0a66c2;
    border: 2px solid #0a66c2;
    padding: 12px 24px;
    border-radius: 6px;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    font-family: 'DM Sans', sans-serif;
    transition: all 0.2s;
    display: flex; align-items: center; justify-content: center; gap: 6px;
  }
  .btn-linkedin:hover { background: #0a66c2; color: white; }

  /* OFFERS SECTION */
  .offers-box {
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 14px 18px;
    margin-bottom: 18px;
    background: white;
  }
  .offers-title {
    font-size: 13px;
    font-weight: 700;
    color: var(--text-dark);
    margin-bottom: 10px;
    display: flex;
    align-items: center;
    gap: 6px;
  }
  .offer-item {
    display: flex;
    gap: 10px;
    align-items: flex-start;
    margin-bottom: 8px;
    font-size: 12.5px;
    color: var(--text-mid);
  }
  .offer-icon { font-size: 15px; flex-shrink: 0; margin-top: 1px; }
  .offer-item strong { color: var(--text-dark); }

  /* DELIVERY INFO → AVAILABILITY */
  .delivery-row {
    display: flex;
    gap: 6px;
    margin-bottom: 18px;
    flex-wrap: wrap;
  }
  .del-chip {
    flex: 1;
    min-width: 120px;
    background: white;
    border: 1px solid var(--border);
    border-radius: 8px;
    padding: 10px 12px;
    text-align: center;
    font-size: 11px;
    color: var(--text-mid);
  }
  .del-chip .d-icon { font-size: 20px; display: block; margin-bottom: 3px; }
  .del-chip strong { display: block; font-size: 12px; color: var(--text-dark); margin-bottom: 1px; }

  /* ── TABS / DETAILS SECTION ── */
  .details-section {
    max-width: 1200px;
    margin: 40px auto 0;
    padding: 0 24px 60px;
  }
  .tabs {
    display: flex;
    gap: 0;
    border-bottom: 2px solid var(--border);
    margin-bottom: 28px;
  }
  .tab {
    padding: 12px 24px;
    font-size: 13px;
    font-weight: 600;
    color: var(--text-light);
    cursor: pointer;
    border-bottom: 2px solid transparent;
    margin-bottom: -2px;
    transition: all 0.2s;
  }
  .tab.active {
    color: var(--nykaa-pink);
    border-bottom-color: var(--nykaa-pink);
  }
  .tab:hover { color: var(--nykaa-pink); }

  .tab-content { display: none; }
  .tab-content.active { display: block; animation: fadein 0.3s ease; }
  @keyframes fadein { from{opacity:0;transform:translateY(6px)} to{opacity:1;transform:translateY(0)} }
  @keyframes slidein { from{opacity:0;transform:translateY(-10px)} to{opacity:1;transform:translateY(0)} }

  /* DESCRIPTION TAB */
  .desc-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
  }
  .desc-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 20px;
  }
  .desc-card h4 {
    font-family: 'Playfair Display', serif;
    font-size: 16px;
    color: var(--text-dark);
    margin-bottom: 12px;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .desc-card p, .desc-card li {
    font-size: 13px;
    color: var(--text-mid);
    line-height: 1.7;
    list-style: none;
    padding: 4px 0;
    border-bottom: 1px solid #fdf0f6;
    display: flex;
    align-items: flex-start;
    gap: 6px;
  }
  .desc-card li::before { content: '✦'; color: var(--nykaa-pink); font-size: 9px; margin-top: 5px; flex-shrink: 0; }
  .desc-card p { border: none; }

  /* INGREDIENTS = SKILLS DETAIL */
  .ingredients-table {
    width: 100%;
    border-collapse: collapse;
  }
  .ingredients-table th {
    text-align: left;
    font-size: 11px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.8px;
    color: var(--text-light);
    padding: 8px 12px;
    background: var(--nykaa-light);
    border-bottom: 1px solid var(--border);
  }
  .ingredients-table td {
    font-size: 13px;
    color: var(--text-mid);
    padding: 11px 12px;
    border-bottom: 1px solid #fdf0f6;
    vertical-align: top;
  }
  .ingredients-table tr:hover td { background: var(--nykaa-cream); }
  .skill-bar-wrap { height: 6px; background: var(--border); border-radius: 3px; overflow: hidden; min-width: 80px; }
  .skill-bar { height: 100%; background: linear-gradient(90deg, var(--nykaa-pink), var(--nykaa-orange)); border-radius: 3px; }

  /* REVIEWS TAB */
  .reviews-summary {
    display: flex;
    gap: 30px;
    align-items: center;
    background: white;
    border: 1px solid var(--border);
    border-radius: 12px;
    padding: 24px;
    margin-bottom: 24px;
  }
  .big-rating {
    text-align: center;
    min-width: 100px;
  }
  .big-num {
    font-family: 'Playfair Display', serif;
    font-size: 52px;
    font-weight: 700;
    color: var(--nykaa-pink);
    line-height: 1;
  }
  .big-stars { font-size: 18px; color: #f59e0b; margin: 4px 0; }
  .big-label { font-size: 11px; color: var(--text-light); }
  .rating-bars { flex: 1; }
  .r-bar-row { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; font-size: 12px; color: var(--text-mid); }
  .r-bar-outer { flex: 1; height: 8px; background: var(--border); border-radius: 4px; overflow: hidden; }
  .r-bar-inner { height: 100%; background: #f59e0b; border-radius: 4px; }

  .review-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 10px;
    padding: 18px 20px;
    margin-bottom: 14px;
  }
  .reviewer-row { display: flex; justify-content: space-between; align-items: flex-start; margin-bottom: 8px; }
  .reviewer-name { font-size: 14px; font-weight: 700; color: var(--text-dark); }
  .review-org { font-size: 12px; color: var(--text-light); margin-top: 1px; }
  .review-stars { color: #f59e0b; font-size: 13px; }
  .review-title { font-size: 13px; font-weight: 600; color: var(--text-dark); margin-bottom: 5px; }
  .review-body { font-size: 13px; color: var(--text-mid); line-height: 1.6; }
  .helpful-row { margin-top: 10px; display: flex; gap: 8px; font-size: 11px; color: var(--text-light); }
  .helpful-btn { border: 1px solid var(--border); background: none; border-radius: 4px; padding: 3px 10px; cursor: pointer; font-size: 11px; color: var(--text-light); }
  .helpful-btn:hover { border-color: var(--nykaa-pink); color: var(--nykaa-pink); }
  .verified-tag { background: #f0fdf4; color: #16a34a; border: 1px solid #bbf7d0; border-radius: 4px; font-size: 10px; padding: 2px 6px; font-weight: 600; }

  /* COMBOS TAB = PROJECTS */
  .combo-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }
  .combo-card {
    background: white;
    border: 1px solid var(--border);
    border-radius: 10px;
    overflow: hidden;
    transition: transform 0.2s, box-shadow 0.2s;
    cursor: pointer;
  }
  .combo-card:hover { transform: translateY(-4px); box-shadow: 0 12px 32px rgba(233,30,140,0.12); }
  .combo-img {
    height: 120px;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 48px;
  }
  .combo-body { padding: 14px; }
  .combo-brand { font-size: 10px; font-weight: 700; color: var(--nykaa-pink); letter-spacing: 0.8px; text-transform: uppercase; margin-bottom: 3px; }
  .combo-name { font-size: 14px; font-weight: 700; color: var(--text-dark); margin-bottom: 4px; }
  .combo-desc { font-size: 12px; color: var(--text-mid); line-height: 1.5; margin-bottom: 10px; }
  .combo-price { font-size: 13px; font-weight: 700; color: var(--text-dark); }
  .combo-price span { font-size: 11px; font-weight: 400; color: var(--nykaa-pink); margin-left: 6px; }

  /* FOOTER */
  footer {
    background: var(--text-dark);
    color: #a86080;
    text-align: center;
    padding: 20px;
    font-size: 12px;
    margin-top: 40px;
  }
  footer strong { color: var(--nykaa-pink); }

  /* TOAST */
  .toast {
    position: fixed;
    bottom: 24px;
    right: 24px;
    background: var(--text-dark);
    color: white;
    padding: 12px 20px;
    border-radius: 8px;
    font-size: 13px;
    font-weight: 500;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.3s;
    z-index: 999;
    display: flex;
    align-items: center;
    gap: 8px;
  }
  .toast.show { opacity: 1; }

  /* RESPONSIVE */
  @media(max-width: 900px) {
    .product-main { grid-template-columns: 1fr; }
    .product-gallery { position: static; }
    .desc-grid { grid-template-columns: 1fr; }
    .combo-grid { grid-template-columns: 1fr 1fr; }
    .nav-links { display: none; }
  }
  @media(max-width: 600px) {
    .combo-grid { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- TOP BANNER -->
<div class="top-banner">
  🌟 <span>FRESHERS SALE 2026</span> — A BTech grad who markets like a pro. Limited hiring window. Don't miss out.
</div>

<!-- NAVBAR -->
<nav>
  <div class="nav-inner">
    <div class="nav-logo">nykaa <span>× hire</span></div>
    <ul class="nav-links">
      <li>Experience</li>
      <li>Skills</li>
      <li>Projects</li>
      <li>Reviews</li>
      <li>Contact</li>
    </ul>
    <div class="nav-right">
    <button class="hire-btn" onclick="copyNumber()">
  📞 Contact Me
</button>

<script>
function copyNumber() {
  const number = "+919877980951";

  navigator.clipboard.writeText(number)
    .then(() => {
      alert("📞 Phone number copied: " + number);
    })
    .catch(err => {
      console.error("Failed to copy: ", err);
    });
}
</script>

<script>
function copyEmail() {
  navigator.clipboard.writeText("nikitajoshi.716@gmail.com");
  showToast('📬 Email copied! Drop me a line.');
}
</script>
    </div>
  </div>
</nav>

<!-- BREADCRUMB -->
<div class="breadcrumb">
  Home &rsaquo; Marketing Talent &rsaquo; B2B & Brand &rsaquo; <span>[Nikita Joshi]</span>
</div>

<!-- MAIN PRODUCT GRID -->
<div class="product-main">

  <!-- LEFT GALLERY -->
  <div class="product-gallery">
    <div class="main-image-box">
      <div class="profile-emoji">👨‍💼</div>
      <div class="profile-name-big">[Nikita Joshi]</div>
      <div class="profile-role-tag">Marketing Associate · June 2026</div>
      <div class="availability-dot"><span class="dot"></span> Available from July 2026</div>
    </div>
    <div class="thumbnail-row">
      <div class="thumb active"><span class="t-icon">🎓</span>BTech</div>
      <div class="thumb"><span class="t-icon">🏢</span>Acko</div>
      <div class="thumb"><span class="t-icon">📊</span>B2B</div>
      <div class="thumb"><span class="t-icon">✍️</span>Brand</div>
    </div>
  </div>

  <!-- RIGHT DETAILS -->
  <div class="product-details">

    <div class="brand-tag">🌸 Nykaa × Talent Collection 2026</div>
    <div class="product-title">[Nikita Joshi]</div>
    <div class="product-subtitle">Marketing Associate · B2B Strategy · Brand Management · Product Marketing</div>

    <!-- RATING -->
    <div class="rating-row">
      <span class="stars">★★★★★</span>
      <span class="rating-num">4.9</span>
      <span class="rating-count">(3 recommendations)</span>
      <span class="verified-badge">✓ Verified Fresher</span>
    </div>

    <!-- PRICE = OFFER POSITIONING -->
    <div class="price-section">
      <div>
        <span class="price-main">Full-Time Role</span>
        <span class="price-badge">🔥 JUST GRADUATED</span>
      </div>
      <div class="exp-row">
        <div class="exp-chip"><span class="ic">🏢</span> Acko Insurance Intern</div>
        <div class="exp-chip"><span class="ic">🎓</span> BTech 2026</div>
        <div class="exp-chip"><span class="ic">📍</span> Bengaluru</div>
        <div class="exp-chip"><span class="ic">📅</span> 6 months exp.</div>
      </div>
    </div>

    <!-- SKILLS = SIZE SELECTOR -->
    <div class="section-label">🛍 Add Skills to Cart</div>
    <div class="skills-grid" id="skillsGrid">
      <div class="skill-pill selected" onclick="toggleSkill(this)">B2B Marketing</div>
      <div class="skill-pill" onclick="toggleSkill(this)">Brand Strategy</div>
      <div class="skill-pill" onclick="toggleSkill(this)">GTM Planning</div>
      <div class="skill-pill" onclick="toggleSkill(this)">Market Research</div>
      <div class="skill-pill" onclick="toggleSkill(this)">Content Strategy</div>
      <div class="skill-pill" onclick="toggleSkill(this)">Competitor Analysis</div>
      <div class="skill-pill" onclick="toggleSkill(this)">Product Thinking</div>
      <div class="skill-pill" onclick="toggleSkill(this)">Data Analysis</div>
      <div class="skill-pill" onclick="toggleSkill(this)">Presentation Design</div>
      <div class="skill-pill" onclick="toggleSkill(this)">Stakeholder Comms</div>
    </div>

    <!-- CTA -->
    <div class="cta-section">
      <div class="cta-row">
        <button class="btn-hire" onclick="showToast('🎉 Added to your team! Check your inbox.')">
          🛒 ADD TO TEAM
        </button>
        <button class="btn-wishlist" onclick="showToast('💾 Saved to shortlist!')">♡</button>
      </div>
      <button class="btn-linkedin" onclick="showToast('🔗 LinkedIn link copied!')">
        <svg width="16" height="16" fill="currentColor" viewBox="0 0 24 24"><path d="https://www.linkedin.com/in/nikita-joshi-2b5ba71b8/"/></svg>
        VIEW LINKEDIN PROFILE
      </button>
    </div>

    <!-- OFFERS = WHAT YOU BRING -->
    <div class="offers-box">
      <div class="offers-title">🎁 Exclusive Offers with this Hire</div>
      <div class="offer-item">
        <span class="offer-icon">⚡</span>
        <div><strong>Instant Onboarding:</strong> No ramp-up needed for B2B workflows — already working in insurance marketing at Acko.</div>
      </div>
      <div class="offer-item">
        <span class="offer-icon">🔬</span>
        <div><strong>BTech Bonus:</strong> Brings product + data thinking that most marketing freshers don't have.</div>
      </div>
      <div class="offer-item">
        <span class="offer-icon">🤝</span>
        <div><strong>Free Brand Audit:</strong> Already did one for Nykaa. Happy to present it in your first interview.</div>
      </div>
      <div class="offer-item">
        <span class="offer-icon">📦</span>
        <div><strong>Portfolio Included:</strong> Comes with extra energy, fun, and with a learning mindset. No blank slate.</div>
      </div>
    </div>

    <!-- DELIVERY = AVAILABILITY -->
    <div class="delivery-row">
      <div class="del-chip">
        <span class="d-icon">📅</span>
        <strong>Start Date</strong>
        June/July 2026
      </div>
      <div class="del-chip">
        <span class="d-icon">📍</span>
        <strong>Location</strong>
        Bengaluru / Remote
      </div>
      <div class="del-chip">
        <span class="d-icon">🕐</span>
        <strong>Notice Period</strong>
        Immediate
      </div>
      <div class="del-chip">
        <span class="d-icon">✈️</span>
        <strong>Relocation</strong>
        Open to it
      </div>
    </div>

  </div>
</div>

<!-- TABS SECTION -->
<div class="details-section">
  <div class="tabs">
    <div class="tab active" onclick="switchTab('desc', this)">About Me</div>
    <div class="tab" onclick="switchTab('ingredients', this)">Skills Breakdown</div>
    <div class="tab" onclick="switchTab('reviews', this)">Recommendations</div>
    <div class="tab" onclick="switchTab('combos', this)">Portfolio Projects</div>
  </div>

  <!-- ABOUT ME -->
  <div class="tab-content active" id="desc">
    <div class="desc-grid">
      <div class="desc-card">
        <h4>📖 My Story</h4>
        <p>I'm a BTech final year student graduating in June 2026, currently interning at Acko in Business, Product & Marketing. I stumbled into marketing and realised I'm actually good at making people care about things they'd rather ignore — insurance today, beauty tomorrow.</p>
        <p style="margin-top:10px;">My BTech brain thinks in systems and data. My Acko internship taught me how to market to real people, not personas.</p>
      </div>
      <div class="desc-card">
        <h4>🏢 Experience</h4>
        <ul>
          <li>B2B Insurance Consultant · Acko Insurance · 8 Jan'26 – 8 July'26</li>
          <li>BTech [Electronics and Computers] · [Thapar Institute of Engineering and Technology] · 2022–2026</li>
        </ul>
        <h4 style="margin-top:16px;">🎯 Target Roles</h4>
        <ul>
          <li>Brand Management</li>
          <li>Product Marketing</li>
          <li>Partnerships & Alliances</li>
          <li>Business/ Data Analyst </li>
        </ul>
      </div>
      <div class="desc-card">
        <h4>⚡ What Makes Me Different</h4>
        <ul>
          <li>Only fresher who audited your brand before applying</li>
          <li>Thinks like a product manager, writes like a marketer</li>
          <li>Experience in India's hardest-to-market category (insurance)</li>
          <li>Built a full pitch deck & portfolio before day one</li>
        </ul>
      </div>
      <div class="desc-card">
        <h4>📚 Currently Learning</h4>
        <ul>
          <li>B2B demand generation and ABM strategy</li>
          <li>Consumer brand positioning frameworks</li>
          <li>Marketing analytics (Google Analytics, Mixpanel)</li>
          <li>Partnership and co-marketing deal structures</li>
        </ul>
      </div>
    </div>
  </div> 
</script>
</body>
</html>
