# Porn-hub-Plus
For free Porn Plus
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Porn Plus™ — Get it for free!</title>
<meta name="description" content="Porn Plus™ - Premium adult entertainment. Get it for free! Girls 23-Years Free!">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
:root{--orange:#FF5A00;--orange-dark:#E04E00;--black:#0A0A0A;--dark:#121212;--gray:#1E1E1E;--text:#F5F5F5;--text-muted:#A0A0A0;--white:#FFFFFF}
html{scroll-behavior:smooth}
body{font-family:'Inter',-apple-system,BlinkMacSystemFont,sans-serif;background:var(--black);color:var(--text);line-height:1.6;overflow-x:hidden}
.container{width:100%;max-width:1200px;margin:0 auto;padding:0 24px}
.hidden{display:none!important}

/* Buttons */
.btn{display:inline-flex;align-items:center;justify-content:center;padding:12px 28px;font-size:15px;font-weight:600;border-radius:8px;border:none;cursor:pointer;text-decoration:none;transition:all .2s ease}
.btn-primary{background:var(--orange);color:var(--white)}
.btn-primary:hover{background:var(--orange-dark);transform:translateY(-1px);box-shadow:0 8px 24px rgba(255,90,0,.35)}
.btn-secondary{background:transparent;color:var(--text-muted);border:1px solid #333}
.btn-secondary:hover{border-color:var(--text-muted);color:var(--text)}
.btn-outline{background:transparent;color:var(--white);border:2px solid rgba(255,255,255,.3)}
.btn-outline:hover{border-color:var(--orange);color:var(--orange)}
.btn-large{padding:16px 36px;font-size:16px}
.btn-full{width:100%}
.btn-nav{background:var(--orange);color:#fff;padding:10px 20px;font-size:14px}

/* Age Gate */
.age-gate{position:fixed;inset:0;background:var(--orange);display:flex;align-items:center;justify-content:center;z-index:9999}
.age-gate-content{text-align:center;padding:40px;max-width:480px}
.logo-mark{font-size:96px;font-weight:800;color:var(--black);line-height:1;margin-bottom:8px;transform:rotate(-8deg);display:inline-block}
.age-gate-content h1{font-size:42px;font-weight:800;color:var(--black);margin-bottom:24px}
.age-gate-content h1 span{font-size:18px;vertical-align:super}
.age-question{font-size:20px;color:var(--black);font-weight:600;margin-bottom:28px}
.age-buttons{display:flex;gap:16px;justify-content:center;margin-bottom:24px}
.age-buttons .btn-primary{background:var(--black);color:var(--white)}
.age-buttons .btn-primary:hover{background:#222;box-shadow:none}
.age-buttons .btn-secondary{border-color:rgba(0,0,0,.3);color:var(--black)}
.age-disclaimer{font-size:12px;color:rgba(0,0,0,.6);max-width:360px;margin:0 auto}

/* Navbar */
.navbar{position:sticky;top:0;background:rgba(10,10,10,.9);backdrop-filter:blur(12px);border-bottom:1px solid rgba(255,255,255,.06);z-index:100;padding:14px 0}
.nav-container{display:flex;align-items:center;justify-content:space-between}
.nav-logo{display:flex;align-items:center;gap:8px;text-decoration:none;color:var(--white);font-weight:700;font-size:20px}
.logo-p{display:inline-flex;align-items:center;justify-content:center;width:36px;height:36px;background:var(--orange);color:var(--black);font-weight:800;font-size:22px;border-radius:6px;transform:rotate(-8deg)}
.logo-text .tm{font-size:10px;vertical-align:super}
.nav-links{display:flex;list-style:none;gap:32px}
.nav-links a{color:var(--text-muted);text-decoration:none;font-size:14px;font-weight:500;transition:color .2s}
.nav-links a:hover{color:var(--white)}

/* Hero */
.hero{background:linear-gradient(180deg,var(--orange) 0%,#FF3D00 40%,var(--black) 100%);padding:60px 0 100px;text-align:center}
.hero-logo-img{max-width:420px;width:100%;height:auto;margin-bottom:32px;border-radius:12px;box-shadow:0 20px 60px rgba(0,0,0,.3)}
.hero-title{font-size:clamp(32px,5vw,52px);font-weight:800;color:var(--white);margin-bottom:12px;letter-spacing:-.02em}
.hero-subtitle{font-size:clamp(20px,3vw,28px);font-weight:600;color:rgba(255,255,255,.95);margin-bottom:16px}
.hero-desc{font-size:17px;color:rgba(255,255,255,.8);max-width:560px;margin:0 auto 36px}
.hero-cta{display:flex;gap:16px;justify-content:center;flex-wrap:wrap;margin-bottom:40px}
.trust-badges{display:flex;gap:28px;justify-content:center;flex-wrap:wrap;font-size:14px;color:rgba(255,255,255,.7)}

/* Features */
.features{padding:100px 0;background:var(--dark)}
.section-title{font-size:clamp(28px,4vw,40px);font-weight:800;text-align:center;margin-bottom:12px;letter-spacing:-.02em}
.section-subtitle{text-align:center;color:var(--text-muted);font-size:17px;margin-bottom:56px}
.features-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:24px}
.feature-card{background:var(--gray);border:1px solid rgba(255,255,255,.05);border-radius:16px;padding:32px 28px;transition:transform .2s,border-color .2s}
.feature-card:hover{transform:translateY(-4px);border-color:rgba(255,90,0,.3)}
.feature-icon{font-size:36px;margin-bottom:16px}
.feature-card h3{font-size:18px;font-weight:700;margin-bottom:10px}
.feature-card p{color:var(--text-muted);font-size:15px}

/* Categories */
.categories{padding:100px 0;background:var(--black)}
.categories-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:16px}
.category-card{aspect-ratio:3/4;border-radius:12px;background:linear-gradient(135deg,#2a2a2a,#1a1a1a);position:relative;overflow:hidden;cursor:pointer;transition:transform .2s}
.category-card:nth-child(1){background:linear-gradient(135deg,#3a2a1a,#1a120a)}
.category-card:nth-child(2){background:linear-gradient(135deg,#2a1a3a,#120a1a)}
.category-card:nth-child(3){background:linear-gradient(135deg,#1a2a3a,#0a121a)}
.category-card:nth-child(4){background:linear-gradient(135deg,#3a1a2a,#1a0a12)}
.category-card:nth-child(5){background:linear-gradient(135deg,#2a3a1a,#121a0a)}
.category-card:nth-child(6){background:linear-gradient(135deg,#1a3a2a,#0a1a12)}
.category-card:hover{transform:scale(1.03)}
.category-overlay{position:absolute;inset:0;background:linear-gradient(to top,rgba(0,0,0,.85) 0%,transparent 60%);display:flex;flex-direction:column;justify-content:flex-end;padding:20px}
.category-overlay h3{font-size:18px;font-weight:700;margin-bottom:4px}
.category-overlay span{font-size:13px;color:var(--text-muted)}

/* Pricing */
.pricing{padding:100px 0;background:var(--dark)}
.pricing-card{max-width:440px;margin:0 auto;background:var(--gray);border:1px solid rgba(255,90,0,.3);border-radius:20px;padding:40px 36px;text-align:center;position:relative}
.pricing-badge{position:absolute;top:-12px;left:50%;transform:translateX(-50%);background:var(--orange);color:#fff;font-size:12px;font-weight:700;padding:6px 16px;border-radius:20px;letter-spacing:.05em}
.pricing-card h3{font-size:22px;margin-bottom:20px}
.price{margin-bottom:8px}
.old-price{text-decoration:line-through;color:var(--text-muted);font-size:18px;margin-right:12px}
.current-price{font-size:48px;font-weight:800;color:var(--orange)}
.price-note{color:var(--text-muted);font-size:14px;margin-bottom:28px}
.pricing-features{list-style:none;text-align:left;margin-bottom:32px}
.pricing-features li{padding:10px 0;border-bottom:1px solid rgba(255,255,255,.05);font-size:15px}
.pricing-features li:last-child{border-bottom:none}

/* FAQ */
.faq{padding:100px 0;background:var(--black)}
.faq-list{max-width:720px;margin:0 auto}
.faq-item{border-bottom:1px solid rgba(255,255,255,.08)}
.faq-question{width:100%;background:none;border:none;color:var(--text);font-size:17px;font-weight:600;text-align:left;padding:22px 0;cursor:pointer;display:flex;justify-content:space-between;align-items:center;font-family:inherit}
.faq-question::after{content:'+';font-size:22px;color:var(--orange)}
.faq-item.active .faq-question::after{content:'−'}
.faq-answer{max-height:0;overflow:hidden;transition:max-height .3s ease,padding .3s ease}
.faq-item.active .faq-answer{max-height:200px;padding-bottom:20px}
.faq-answer p{color:var(--text-muted);font-size:15px}

/* Final CTA */
.final-cta{padding:100px 0;background:linear-gradient(180deg,var(--dark) 0%,#1a0a00 100%);text-align:center}
.final-cta h2{font-size:clamp(28px,4vw,40px);font-weight:800;margin-bottom:12px}
.final-cta>.container>p{color:var(--text-muted);margin-bottom:36px;font-size:17px}
.signup-form{display:flex;gap:12px;max-width:480px;margin:0 auto 16px;flex-wrap:wrap;justify-content:center}
.signup-form input{flex:1;min-width:240px;padding:16px 20px;border-radius:8px;border:1px solid rgba(255,255,255,.15);background:var(--gray);color:var(--white);font-size:16px;font-family:inherit;outline:none;transition:border-color .2s}
.signup-form input:focus{border-color:var(--orange)}
.signup-form input::placeholder{color:var(--text-muted)}
.form-note{font-size:13px;color:var(--text-muted)}

/* Footer */
.footer{background:var(--black);border-top:1px solid rgba(255,255,255,.06);padding:48px 0 32px}
.footer-top{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:24px;margin-bottom:32px}
.footer-brand{display:flex;align-items:center;gap:10px;font-weight:700;font-size:18px}
.footer-links{display:flex;gap:24px;flex-wrap:wrap}
.footer-links a{color:var(--text-muted);text-decoration:none;font-size:14px;transition:color .2s}
.footer-links a:hover{color:var(--orange)}
.footer-bottom{text-align:center;padding-top:24px;border-top:1px solid rgba(255,255,255,.05)}
.footer-bottom p{font-size:13px;color:var(--text-muted)}

/* Responsive */
@media(max-width:768px){
.nav-links{display:none}
.hero{padding:40px 0 70px}
.hero-logo-img{max-width:300px}
.features,.categories,.pricing,.faq,.final-cta{padding:70px 0}
.age-buttons{flex-direction:column}
}
</style>
</head>
<body>

<!-- Age Gate -->
<div id="age-gate" class="age-gate">
  <div class="age-gate-content">
    <div class="logo-mark">P</div>
    <h1>Porn Plus<span>™</span></h1>
    <p class="age-question">Are you 18 years of age or older?</p>
    <div class="age-buttons">
      <button id="enter-site" class="btn btn-primary">Yes, Enter</button>
      <button id="exit-site" class="btn btn-secondary">No, Exit</button>
    </div>
    <p class="age-disclaimer">This website contains adult content. By entering you confirm you are of legal age in your jurisdiction.</p>
  </div>
</div>

<!-- Main Site -->
<div id="main-site" class="main-site hidden">

  <nav class="navbar">
    <div class="container nav-container">
      <a href="#" class="nav-logo"><span class="logo-p">P</span><span class="logo-text">Porn Plus<span class="tm">™</span></span></a>
      <ul class="nav-links">
        <li><a href="#features">Features</a></li>
        <li><a href="#categories">Categories</a></li>
        <li><a href="#pricing">Pricing</a></li>
        <li><a href="#faq">FAQ</a></li>
      </ul>
      <a href="#cta" class="btn btn-nav">Get Free Access</a>
    </div>
  </nav>

  <header class="hero">
    <div class="container hero-content">
      <div class="hero-logo"><img src="logo.jpg" alt="Porn Plus Logo" class="hero-logo-img"></div>
      <h1 class="hero-title">Unlimited Premium Content</h1>
      <p class="hero-subtitle">Get it for free! Girls 23-Years Free!</p>
      <p class="hero-desc">Join millions of members enjoying the highest quality adult entertainment with zero restrictions and unlimited streaming.</p>
      <div class="hero-cta">
        <a href="#cta" class="btn btn-primary btn-large">Start Free Now</a>
        <a href="#features" class="btn btn-outline btn-large">See Features</a>
      </div>
      <div class="trust-badges">
        <span>🔒 Secure &amp; Private</span>
        <span>⚡ Instant Access</span>
        <span>📱 Any Device</span>
      </div>
    </div>
  </header>

  <section id="features" class="features">
    <div class="container">
      <h2 class="section-title">Why Choose Porn Plus™?</h2>
      <p class="section-subtitle">Everything you need for the ultimate adult experience</p>
      <div class="features-grid">
        <div class="feature-card"><div class="feature-icon">🎬</div><h3>4K Ultra HD</h3><p>Crystal clear streaming in the highest resolution available. Every detail, perfectly captured.</p></div>
        <div class="feature-card"><div class="feature-icon">∞</div><h3>Unlimited Access</h3><p>No limits, no caps. Watch as much as you want, whenever you want, from anywhere.</p></div>
        <div class="feature-card"><div class="feature-icon">🆕</div><h3>Daily Updates</h3><p>Fresh content added every single day. Always something new to explore.</p></div>
        <div class="feature-card"><div class="feature-icon">🔐</div><h3>100% Private</h3><p>Discrete billing, secure connections, and complete anonymity. Your privacy is our priority.</p></div>
        <div class="feature-card"><div class="feature-icon">📱</div><h3>Multi-Device</h3><p>Watch on phone, tablet, smart TV, or desktop. Seamless experience across all devices.</p></div>
        <div class="feature-card"><div class="feature-icon">🎁</div><h3>23 Years Free</h3><p>Special promotion: Get full access completely free. No credit card required to start.</p></div>
      </div>
    </div>
  </section>

  <section id="categories" class="categories">
    <div class="container">
      <h2 class="section-title">Explore Categories</h2>
      <p class="section-subtitle">Thousands of videos across every genre</p>
      <div class="categories-grid">
        <div class="category-card"><div class="category-overlay"><h3>Amateur</h3><span>12,400+ videos</span></div></div>
        <div class="category-card"><div class="category-overlay"><h3>Professional</h3><span>8,900+ videos</span></div></div>
        <div class="category-card"><div class="category-overlay"><h3>Lesbian</h3><span>6,200+ videos</span></div></div>
        <div class="category-card"><div class="category-overlay"><h3>Anal</h3><span>9,100+ videos</span></div></div>
        <div class="category-card"><div class="category-overlay"><h3>MILF</h3><span>7,800+ videos</span></div></div>
        <div class="category-card"><div class="category-overlay"><h3>Teen 18+</h3><span>11,300+ videos</span></div></div>
      </div>
    </div>
  </section>

  <section id="pricing" class="pricing">
    <div class="container">
      <h2 class="section-title">Simple Pricing</h2>
      <p class="section-subtitle">One plan. Everything included. Completely free right now.</p>
      <div class="pricing-card">
        <div class="pricing-badge">LIMITED OFFER</div>
        <h3>Porn Plus Premium</h3>
        <div class="price"><span class="old-price">$29.99</span><span class="current-price">FREE</span></div>
        <p class="price-note">23-Years Free Promotion — No credit card needed</p>
        <ul class="pricing-features">
          <li>✓ Unlimited 4K streaming</li>
          <li>✓ Full catalog access</li>
          <li>✓ Download for offline</li>
          <li>✓ Ad-free experience</li>
          <li>✓ Priority support</li>
          <li>✓ Cancel anytime</li>
        </ul>
        <a href="#cta" class="btn btn-primary btn-large btn-full">Claim Free Access</a>
      </div>
    </div>
  </section>

  <section id="faq" class="faq">
    <div class="container">
      <h2 class="section-title">Frequently Asked Questions</h2>
      <div class="faq-list">
        <div class="faq-item"><button class="faq-question">Is it really free?</button><div class="faq-answer"><p>Yes! Under our special 23-Years Free promotion, you get full premium access at no cost. No hidden fees, no credit card required to get started.</p></div></div>
        <div class="faq-item"><button class="faq-question">Is my information private?</button><div class="faq-answer"><p>Absolutely. We use bank-level encryption, discrete billing descriptions, and never share your data with third parties. Your privacy is guaranteed.</p></div></div>
        <div class="faq-item"><button class="faq-question">What devices can I use?</button><div class="faq-answer"><p>Porn Plus works on all modern browsers, iOS, Android, smart TVs, and streaming devices. Watch anywhere, anytime.</p></div></div>
        <div class="faq-item"><button class="faq-question">How often is new content added?</button><div class="faq-answer"><p>We add hundreds of new videos every day across all categories. The library is constantly growing.</p></div></div>
      </div>
    </div>
  </section>

  <section id="cta" class="final-cta">
    <div class="container">
      <h2>Ready to get started?</h2>
      <p>Join now and unlock unlimited free access instantly.</p>
      <form class="signup-form" onsubmit="return handleSignup(event)">
        <input type="email" placeholder="Enter your email" required>
        <button type="submit" class="btn btn-primary btn-large">Get Free Access</button>
      </form>
      <p class="form-note">No credit card required • Instant access • Cancel anytime</p>
    </div>
  </section>

  <footer class="footer">
    <div class="container">
      <div class="footer-top">
        <div class="footer-brand"><span class="logo-p">P</span><span>Porn Plus™</span></div>
        <div class="footer-links">
          <a href="#">Terms of Service</a>
          <a href="#">Privacy Policy</a>
          <a href="#">DMCA</a>
          <a href="#">Support</a>
          <a href="#">2257 Statement</a>
        </div>
      </div>
      <div class="footer-bottom">
        <p>© 2026 Porn Plus™. All rights reserved. All models appearing on this website are 18 years or older.</p>
      </div>
    </div>
  </footer>
</div>

<script>
// Age Gate
const ageGate = document.getElementById('age-gate');
const mainSite = document.getElementById('main-site');
document.getElementById('enter-site').addEventListener('click', () => {
  ageGate.classList.add('hidden');
  mainSite.classList.remove('hidden');
  document.body.style.overflow = 'auto';
});
document.getElementById('exit-site').addEventListener('click', () => {
  window.location.href = 'https://www.google.com';
});

// FAQ Accordion
document.querySelectorAll('.faq-question').forEach(button => {
  button.addEventListener('click', () => {
    const item = button.parentElement;
    const isActive = item.classList.contains('active');
    document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('active'));
    if (!isActive) item.classList.add('active');
  });
});

// Signup form (demo)
function handleSignup(event) {
  event.preventDefault();
  const email = event.target.querySelector('input').value;
  alert(`Welcome to Porn Plus™!\n\nFree access activated for: ${email}\n\n(This is a demo website — no real account was created.)`);
  event.target.reset();
  return false;
}

// Smooth scroll for nav links
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
  anchor.addEventListener('click', function (e) {
    e.preventDefault();
    const target = document.querySelector(this.getAttribute('href'));
    if (target) target.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
});
</script>
</body>
</html>
