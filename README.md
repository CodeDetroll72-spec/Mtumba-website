# Mtumba-website
website[mtumba-store.html](https://github.com/user-attachments/files/26871197/mtumba-store.html)<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>DRIP PLUG | Premium Mtumba — Nairobi</title>
<meta name="description" content="Shop Grade-A, hand-picked mtumba clothes for men and women in Nairobi. Affordable office wear, jackets, and streetwear. Fast delivery & secure M-Pesa checkout."/>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin/>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;0,900;1,700&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet"/>
<style>
*{margin:0;padding:0;box-sizing:border-box;}
:root{
  --black:#0A0A0A;
  --white:#F9F7F2;
  --gold:#C8963E;
  --gold-light:#E8C87A;
  --dark:#1A1A1A;
  --muted:#6B6B6B;
  --border:#E0DDD6;
  --mpesa:#4CAF50;
}
html{scroll-behavior:smooth;}
body{font-family:'Outfit',sans-serif;background:var(--white);color:var(--black);overflow-x:hidden;}
a{text-decoration:none;color:inherit;}
img{max-width:100%;}

/* ANNOUNCEMENT BAR */
.announce{background:var(--black);color:var(--white);text-align:center;padding:10px 20px;font-size:13px;letter-spacing:.5px;}
.announce span{color:var(--gold-light);}

/* NAV */
nav{position:sticky;top:0;z-index:100;background:var(--white);border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;padding:0 5%;height:68px;}
.nav-logo{font-family:'Playfair Display',serif;font-size:24px;font-weight:900;letter-spacing:-1px;}
.nav-logo span{color:var(--gold);}
.nav-links{display:flex;gap:32px;font-size:14px;font-weight:500;letter-spacing:.5px;}
.nav-links a{color:var(--muted);transition:color .2s;}
.nav-links a:hover{color:var(--black);}
.nav-actions{display:flex;align-items:center;gap:20px;}
.cart-btn{background:var(--black);color:var(--white);border:none;cursor:pointer;padding:10px 20px;font-family:'Outfit',sans-serif;font-size:14px;font-weight:500;letter-spacing:.5px;display:flex;align-items:center;gap:8px;transition:background .2s;}
.cart-btn:hover{background:var(--dark);}
.cart-count{background:var(--gold);color:var(--black);border-radius:50%;width:20px;height:20px;display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;}

/* HERO */
.hero{min-height:88vh;display:grid;grid-template-columns:1fr 1fr;align-items:center;padding:0 5%;gap:60px;border-bottom:1px solid var(--border);}
.hero-left{}
.hero-tag{display:inline-block;background:var(--gold);color:var(--black);font-size:11px;font-weight:600;letter-spacing:2px;padding:6px 14px;margin-bottom:24px;}
.hero-h1{font-family:'Playfair Display',serif;font-size:clamp(44px,6vw,80px);font-weight:900;line-height:1.02;margin-bottom:24px;}
.hero-h1 em{color:var(--gold);font-style:italic;}
.hero-sub{font-size:16px;color:var(--muted);line-height:1.7;max-width:420px;margin-bottom:36px;}
.hero-cta{display:flex;gap:16px;align-items:center;flex-wrap:wrap;}
.btn-primary{background:var(--black);color:var(--white);border:2px solid var(--black);padding:14px 32px;font-family:'Outfit',sans-serif;font-size:14px;font-weight:600;letter-spacing:1px;cursor:pointer;transition:all .2s;}
.btn-primary:hover{background:transparent;color:var(--black);}
.btn-outline{background:transparent;color:var(--black);border:2px solid var(--black);padding:14px 32px;font-family:'Outfit',sans-serif;font-size:14px;font-weight:600;letter-spacing:1px;cursor:pointer;transition:all .2s;}
.btn-outline:hover{background:var(--black);color:var(--white);}
.hero-stats{display:flex;gap:32px;margin-top:48px;padding-top:32px;border-top:1px solid var(--border);}
.hero-stat-num{font-family:'Playfair Display',serif;font-size:32px;font-weight:900;}
.hero-stat-label{font-size:12px;color:var(--muted);letter-spacing:.5px;margin-top:2px;}
.hero-right{position:relative;}
.hero-img-wrap{position:relative;background:linear-gradient(135deg,#1a1a1a 0%,#2d2d2d 100%);aspect-ratio:3/4;display:flex;align-items:center;justify-content:center;overflow:hidden;}
.hero-img-bg{width:100%;height:100%;object-fit:cover;opacity:.85;}
.hero-badge{position:absolute;bottom:24px;left:-20px;background:var(--white);border:1px solid var(--border);padding:16px 20px;box-shadow:0 8px 32px rgba(0,0,0,.12);}
.hero-badge-title{font-size:11px;color:var(--muted);letter-spacing:1px;margin-bottom:4px;}
.hero-badge-val{font-family:'Playfair Display',serif;font-size:22px;font-weight:900;}
.hero-badge-val span{color:var(--gold);}
.hero-img-placeholder{display:flex;flex-direction:column;align-items:center;justify-content:center;height:100%;color:var(--white);padding:40px;}
.hero-img-icon{font-size:80px;margin-bottom:16px;opacity:.6;}
.hero-img-text{font-family:'Playfair Display',serif;font-size:28px;font-weight:700;text-align:center;opacity:.8;}
.hero-rotating{display:inline;position:relative;}
.hero-word{display:none;color:var(--gold);font-style:italic;}
.hero-word.active{display:inline;}

/* TICKER */
.ticker{background:var(--black);color:var(--white);padding:14px 0;overflow:hidden;border-bottom:3px solid var(--gold);}
.ticker-inner{display:flex;gap:60px;animation:ticker 20s linear infinite;white-space:nowrap;width:max-content;}
.ticker-item{font-size:12px;letter-spacing:2px;font-weight:500;}
.ticker-dot{color:var(--gold);margin-right:10px;}
@keyframes ticker{from{transform:translateX(0)}to{transform:translateX(-50%)}}

/* CATEGORIES */
.section{padding:80px 5%;}
.section-header{display:flex;align-items:flex-end;justify-content:space-between;margin-bottom:48px;}
.section-title{font-family:'Playfair Display',serif;font-size:clamp(28px,4vw,44px);font-weight:900;line-height:1.1;}
.section-title em{color:var(--gold);font-style:italic;}
.section-link{font-size:13px;font-weight:600;letter-spacing:1px;border-bottom:1px solid var(--black);padding-bottom:2px;color:var(--black);}
.cats-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;}
.cat-card{position:relative;overflow:hidden;cursor:pointer;aspect-ratio:3/4;background:var(--dark);}
.cat-card:first-child{grid-row:span 2;aspect-ratio:auto;}
.cat-overlay{position:absolute;inset:0;background:linear-gradient(to top,rgba(0,0,0,.8) 0%,rgba(0,0,0,.1) 60%);transition:opacity .3s;}
.cat-card:hover .cat-overlay{opacity:.7;}
.cat-info{position:absolute;bottom:0;left:0;right:0;padding:24px;}
.cat-label{font-size:11px;letter-spacing:2px;color:var(--gold);margin-bottom:6px;}
.cat-name{font-family:'Playfair Display',serif;font-size:26px;font-weight:900;color:var(--white);line-height:1.1;}
.cat-count{font-size:13px;color:rgba(255,255,255,.6);margin-top:4px;}
.cat-bg{width:100%;height:100%;display:flex;align-items:center;justify-content:center;font-size:100px;transition:transform .4s;}
.cat-card:hover .cat-bg{transform:scale(1.05);}

/* PRODUCTS */
.products-section{background:#F4F2EC;padding:80px 5%;}
.filters{display:flex;gap:12px;margin-bottom:36px;flex-wrap:wrap;}
.filter-btn{padding:8px 20px;border:1px solid var(--border);background:transparent;font-family:'Outfit',sans-serif;font-size:13px;font-weight:500;cursor:pointer;transition:all .2s;letter-spacing:.5px;}
.filter-btn.active,.filter-btn:hover{background:var(--black);color:var(--white);border-color:var(--black);}
.products-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:24px;}
.product-card{background:var(--white);cursor:pointer;transition:transform .2s;}
.product-card:hover{transform:translateY(-4px);}
.product-img{aspect-ratio:3/4;background:var(--dark);display:flex;align-items:center;justify-content:center;font-size:80px;position:relative;overflow:hidden;}
.product-badge{position:absolute;top:12px;left:12px;background:var(--gold);color:var(--black);font-size:10px;font-weight:700;letter-spacing:1px;padding:4px 10px;}
.product-badge.red{background:#C0392B;color:var(--white);}
.product-badge.green{background:#27AE60;color:var(--white);}
.product-viewers{position:absolute;bottom:12px;right:12px;background:rgba(0,0,0,.7);color:var(--white);font-size:11px;padding:4px 10px;display:flex;align-items:center;gap:4px;}
.viewers-dot{width:6px;height:6px;background:#4CAF50;border-radius:50%;animation:pulse 2s infinite;}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.3}}
.product-info{padding:16px;}
.product-name{font-size:15px;font-weight:600;margin-bottom:4px;}
.product-condition{font-size:12px;color:var(--muted);margin-bottom:10px;}
.product-condition span{color:var(--gold);font-weight:600;}
.product-bottom{display:flex;align-items:center;justify-content:space-between;}
.product-price{font-family:'Playfair Display',serif;font-size:22px;font-weight:900;}
.product-price .orig{font-size:13px;color:var(--muted);text-decoration:line-through;font-family:'Outfit',sans-serif;font-weight:400;margin-left:6px;}
.add-cart{background:var(--black);color:var(--white);border:none;padding:8px 16px;font-family:'Outfit',sans-serif;font-size:12px;font-weight:600;letter-spacing:.5px;cursor:pointer;transition:background .2s;}
.add-cart:hover{background:var(--gold);color:var(--black);}
.scarcity{display:flex;align-items:center;gap:6px;margin-top:8px;font-size:11px;color:#C0392B;font-weight:600;}
.scarcity-bar{flex:1;height:3px;background:#EEE;border-radius:2px;overflow:hidden;}
.scarcity-fill{height:100%;background:#C0392B;border-radius:2px;}

/* TRUST */
.trust-section{padding:80px 5%;border-top:1px solid var(--border);}
.trust-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:32px;}
.trust-card{text-align:center;padding:40px 24px;border:1px solid var(--border);}
.trust-icon{font-size:40px;margin-bottom:16px;}
.trust-title{font-family:'Playfair Display',serif;font-size:20px;font-weight:700;margin-bottom:10px;}
.trust-desc{font-size:14px;color:var(--muted);line-height:1.7;}

/* PROCESS */
.process-section{background:var(--black);color:var(--white);padding:80px 5%;}
.process-section .section-title{color:var(--white);}
.process-steps{display:grid;grid-template-columns:repeat(4,1fr);gap:40px;margin-top:48px;}
.process-step{position:relative;}
.step-num{font-family:'Playfair Display',serif;font-size:60px;font-weight:900;color:var(--gold);opacity:.3;line-height:1;margin-bottom:16px;}
.step-title{font-size:16px;font-weight:600;margin-bottom:8px;}
.step-desc{font-size:13px;color:rgba(255,255,255,.5);line-height:1.7;}
.step-line{position:absolute;top:30px;right:-20px;width:40px;height:1px;background:var(--gold);opacity:.4;}

/* TESTIMONIALS */
.testimonials{padding:80px 5%;background:#F4F2EC;}
.testimonials-grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(280px,1fr));gap:24px;}
.testi-card{background:var(--white);padding:28px;border-left:3px solid var(--gold);}
.testi-stars{color:var(--gold);font-size:14px;margin-bottom:12px;letter-spacing:2px;}
.testi-text{font-size:14px;line-height:1.8;color:var(--muted);margin-bottom:16px;}
.testi-author{font-weight:600;font-size:13px;}
.testi-role{font-size:12px;color:var(--muted);}

/* NEWSLETTER / WHATSAPP */
.whatsapp-section{background:var(--gold);padding:60px 5%;text-align:center;}
.whatsapp-title{font-family:'Playfair Display',serif;font-size:clamp(28px,4vw,48px);font-weight:900;margin-bottom:16px;color:var(--black);}
.whatsapp-sub{font-size:16px;color:var(--dark);opacity:.8;margin-bottom:32px;}
.whatsapp-form{display:flex;gap:12px;max-width:480px;margin:0 auto;}
.whatsapp-input{flex:1;padding:14px 20px;border:2px solid var(--black);background:transparent;font-family:'Outfit',sans-serif;font-size:14px;outline:none;}
.whatsapp-input::placeholder{color:rgba(10,10,10,.5);}
.btn-dark{background:var(--black);color:var(--white);border:2px solid var(--black);padding:14px 28px;font-family:'Outfit',sans-serif;font-size:14px;font-weight:600;letter-spacing:.5px;cursor:pointer;transition:all .2s;white-space:nowrap;}
.btn-dark:hover{background:transparent;color:var(--black);}

/* FOOTER */
footer{background:var(--black);color:var(--white);padding:60px 5% 30px;}
.footer-grid{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:40px;margin-bottom:48px;}
.footer-logo{font-family:'Playfair Display',serif;font-size:28px;font-weight:900;margin-bottom:16px;}
.footer-logo span{color:var(--gold);}
.footer-about{font-size:13px;color:rgba(255,255,255,.5);line-height:1.8;max-width:260px;}
.footer-col-title{font-size:12px;letter-spacing:2px;color:var(--gold);margin-bottom:20px;font-weight:600;}
.footer-links{list-style:none;display:flex;flex-direction:column;gap:10px;}
.footer-links a{font-size:13px;color:rgba(255,255,255,.5);transition:color .2s;}
.footer-links a:hover{color:var(--white);}
.footer-bottom{border-top:1px solid rgba(255,255,255,.1);padding-top:24px;display:flex;justify-content:space-between;align-items:center;font-size:12px;color:rgba(255,255,255,.3);}

/* CART SIDEBAR */
.cart-overlay{position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:200;display:none;opacity:0;transition:opacity .3s;}
.cart-overlay.open{display:block;opacity:1;}
.cart-sidebar{position:fixed;top:0;right:-420px;width:420px;max-width:90vw;height:100vh;background:var(--white);z-index:201;transition:right .35s cubic-bezier(.4,0,.2,1);display:flex;flex-direction:column;box-shadow:-8px 0 40px rgba(0,0,0,.12);}
.cart-sidebar.open{right:0;}
.cart-head{padding:24px;border-bottom:1px solid var(--border);display:flex;align-items:center;justify-content:space-between;}
.cart-head-title{font-family:'Playfair Display',serif;font-size:22px;font-weight:900;}
.close-btn{background:none;border:none;cursor:pointer;font-size:24px;color:var(--muted);}
.cart-items{flex:1;overflow-y:auto;padding:24px;}
.cart-item{display:flex;gap:16px;margin-bottom:20px;padding-bottom:20px;border-bottom:1px solid var(--border);}
.cart-item-img{width:80px;height:100px;background:var(--dark);display:flex;align-items:center;justify-content:center;font-size:36px;flex-shrink:0;}
.cart-item-info{flex:1;}
.cart-item-name{font-weight:600;font-size:14px;margin-bottom:4px;}
.cart-item-size{font-size:12px;color:var(--muted);}
.cart-item-price{font-family:'Playfair Display',serif;font-size:18px;font-weight:900;margin-top:8px;}
.cart-item-timer{font-size:11px;color:#C0392B;font-weight:600;margin-top:4px;}
.remove-item{background:none;border:none;color:var(--muted);cursor:pointer;font-size:18px;align-self:flex-start;}
.cart-footer{padding:24px;border-top:1px solid var(--border);}
.cart-total-row{display:flex;justify-content:space-between;margin-bottom:8px;font-size:14px;}
.cart-total-row.big{font-family:'Playfair Display',serif;font-size:22px;font-weight:900;margin-top:16px;margin-bottom:20px;}
.cart-empty{text-align:center;padding:60px 20px;color:var(--muted);}
.cart-empty-icon{font-size:60px;margin-bottom:16px;}
.checkout-btn{width:100%;background:var(--mpesa);color:var(--white);border:none;padding:16px;font-family:'Outfit',sans-serif;font-size:15px;font-weight:700;letter-spacing:1px;cursor:pointer;display:flex;align-items:center;justify-content:center;gap:10px;transition:opacity .2s;}
.checkout-btn:hover{opacity:.9;}
.mpesa-logo{font-weight:900;background:rgba(255,255,255,.2);padding:2px 8px;border-radius:4px;font-size:13px;}

/* CHECKOUT MODAL */
.modal-overlay{position:fixed;inset:0;background:rgba(0,0,0,.7);z-index:300;display:none;align-items:center;justify-content:center;}
.modal-overlay.open{display:flex;}
.modal{background:var(--white);width:480px;max-width:94vw;padding:40px;position:relative;max-height:90vh;overflow-y:auto;}
.modal-close{position:absolute;top:16px;right:16px;background:none;border:none;font-size:24px;cursor:pointer;color:var(--muted);}
.modal-title{font-family:'Playfair Display',serif;font-size:28px;font-weight:900;margin-bottom:8px;}
.modal-sub{font-size:14px;color:var(--muted);margin-bottom:28px;}
.form-group{margin-bottom:20px;}
.form-label{font-size:12px;font-weight:600;letter-spacing:1px;color:var(--muted);display:block;margin-bottom:8px;}
.form-input{width:100%;padding:14px 16px;border:1px solid var(--border);font-family:'Outfit',sans-serif;font-size:14px;outline:none;transition:border-color .2s;background:var(--white);}
.form-input:focus{border-color:var(--black);}
.form-select{width:100%;padding:14px 16px;border:1px solid var(--border);font-family:'Outfit',sans-serif;font-size:14px;outline:none;background:var(--white);cursor:pointer;}
.delivery-info{background:#F4F2EC;padding:14px 16px;font-size:13px;margin-bottom:20px;border-left:3px solid var(--gold);}
.delivery-info strong{color:var(--black);}
.mpesa-btn{width:100%;background:var(--mpesa);color:var(--white);border:none;padding:18px;font-family:'Outfit',sans-serif;font-size:16px;font-weight:700;cursor:pointer;letter-spacing:.5px;margin-top:8px;transition:opacity .2s;}
.mpesa-btn:hover{opacity:.9;}
.modal-step{display:none;}
.modal-step.active{display:block;}
.success-icon{font-size:80px;text-align:center;margin-bottom:24px;}
.success-title{font-family:'Playfair Display',serif;font-size:32px;font-weight:900;text-align:center;margin-bottom:12px;}
.success-msg{font-size:14px;color:var(--muted);text-align:center;line-height:1.8;}
.track-steps{margin-top:28px;}
.track-step{display:flex;align-items:center;gap:16px;padding:12px 0;border-bottom:1px solid var(--border);}
.track-dot{width:12px;height:12px;border-radius:50%;flex-shrink:0;}
.track-dot.done{background:var(--mpesa);}
.track-dot.pending{background:var(--gold);}
.track-dot.waiting{background:var(--border);}
.track-text{font-size:13px;}
.track-time{font-size:11px;color:var(--muted);}
.stk-push-msg{background:#E8F5E9;border:1px solid #A5D6A7;padding:20px;margin:20px 0;text-align:center;border-radius:4px;}
.stk-push-msg .big{font-size:18px;font-weight:700;color:#1B5E20;margin-bottom:4px;}
.stk-push-msg .sm{font-size:13px;color:#388E3C;}
.loading-ring{display:inline-block;width:40px;height:40px;border:4px solid rgba(0,0,0,.1);border-top-color:var(--mpesa);border-radius:50%;animation:spin 1s linear infinite;margin:16px auto;display:block;}
@keyframes spin{to{transform:rotate(360deg)}}

/* WHATSAPP FLOAT */
.wa-float{position:fixed;bottom:28px;right:28px;z-index:150;background:#25D366;color:var(--white);width:56px;height:56px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:26px;box-shadow:0 4px 20px rgba(37,211,102,.4);cursor:pointer;text-decoration:none;transition:transform .2s;}
.wa-float:hover{transform:scale(1.1);}

/* RESPONSIVE */
@media(max-width:900px){
  .hero{grid-template-columns:1fr;padding:60px 5%;}
  .hero-right{display:none;}
  .cats-grid{grid-template-columns:1fr 1fr;}
  .cat-card:first-child{grid-column:span 2;grid-row:auto;}
  .process-steps{grid-template-columns:1fr 1fr;gap:24px;}
  .footer-grid{grid-template-columns:1fr 1fr;}
  .nav-links{display:none;}
}
@media(max-width:600px){
  .hero-cta{flex-direction:column;align-items:flex-start;}
  .cats-grid{grid-template-columns:1fr;}
  .cat-card:first-child{grid-column:auto;}
  .whatsapp-form{flex-direction:column;}
  .footer-grid{grid-template-columns:1fr;}
  .process-steps{grid-template-columns:1fr;}
}
</style>
</head>
<body>

<!-- ANNOUNCEMENT BAR -->
<div class="announce">
  🚀 New bale drop this <span>Saturday 10 AM</span> — Follow us for early access &nbsp;|&nbsp; FREE delivery on first order with code <span>FREERIDER</span>
</div>

<!-- NAV -->
<nav>
  <div class="nav-logo">DRIP<span>PLUG</span></div>
  <div class="nav-links">
    <a href="#new-arrivals">New Arrivals</a>
    <a href="#categories">Categories</a>
    <a href="#why-us">Why Us</a>
    <a href="#contact">Contact</a>
  </div>
  <div class="nav-actions">
    <button class="cart-btn" onclick="openCart()">
      🛍 Cart <span class="cart-count" id="cartCount">0</span>
    </button>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="hero-left">
    <div class="hero-tag">NAIROBI'S CURATED PLUG</div>
    <h1 class="hero-h1">
      Grade-A<br/>
      <em id="heroWord">Camera</em><br/>
      Drip.
    </h1>
    <p class="hero-sub">Hand-picked mtumba pieces from Gikomba's finest bales. Steam-ironed, quality-checked, and delivered to your door. Looking fiti was never this affordable.</p>
    <div class="hero-cta">
      <button class="btn-primary" onclick="document.getElementById('new-arrivals').scrollIntoView({behavior:'smooth'})">SHOP NEW DROPS</button>
      <button class="btn-outline" onclick="document.getElementById('why-us').scrollIntoView({behavior:'smooth'})">HOW IT WORKS</button>
    </div>
    <div class="hero-stats">
      <div>
        <div class="hero-stat-num">4.8★</div>
        <div class="hero-stat-label">CUSTOMER RATING</div>
      </div>
      <div>
        <div class="hero-stat-num">500+</div>
        <div class="hero-stat-label">HAPPY CLIENTS</div>
      </div>
      <div>
        <div class="hero-stat-num">2hr</div>
        <div class="hero-stat-label">CBD DELIVERY</div>
      </div>
    </div>
  </div>
  <div class="hero-right">
    <div class="hero-img-wrap">
      <div class="hero-img-placeholder">
        <div class="hero-img-icon">👔</div>
        <div class="hero-img-text">This Week's Bale Dump</div>
      </div>
    </div>
    <div class="hero-badge">
      <div class="hero-badge-title">STARTING FROM</div>
      <div class="hero-badge-val">KES <span>350</span></div>
    </div>
  </div>
</section>

<!-- TICKER -->
<div class="ticker">
  <div class="ticker-inner" id="ticker">
    <span class="ticker-item"><span class="ticker-dot">◆</span> GRADE-A CONDITION ONLY</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> STEAM-IRONED & READY TO WEAR</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> M-PESA SECURE CHECKOUT</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> NAIROBI METRO DELIVERY</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> 24HR RETURN POLICY</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> NEW BALE EVERY SATURDAY</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> GRADE-A CONDITION ONLY</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> STEAM-IRONED & READY TO WEAR</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> M-PESA SECURE CHECKOUT</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> NAIROBI METRO DELIVERY</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> 24HR RETURN POLICY</span>
    <span class="ticker-item"><span class="ticker-dot">◆</span> NEW BALE EVERY SATURDAY</span>
  </div>
</div>

<!-- CATEGORIES -->
<section class="section" id="categories">
  <div class="section-header">
    <h2 class="section-title">Shop by<br/><em>Category</em></h2>
    <a class="section-link" href="#">VIEW ALL →</a>
  </div>
  <div class="cats-grid">
    <div class="cat-card" onclick="filterProducts('corporate')">
      <div class="cat-bg">👔</div>
      <div class="cat-overlay"></div>
      <div class="cat-info">
        <div class="cat-label">OFFICE READY</div>
        <div class="cat-name">Corporate Drip</div>
        <div class="cat-count">24 pieces available</div>
      </div>
    </div>
    <div class="cat-card" onclick="filterProducts('casual')">
      <div class="cat-bg">👕</div>
      <div class="cat-overlay"></div>
      <div class="cat-info">
        <div class="cat-label">WEEKEND FORM</div>
        <div class="cat-name">Casual & Street</div>
        <div class="cat-count">38 pieces available</div>
      </div>
    </div>
    <div class="cat-card" onclick="filterProducts('winter')">
      <div class="cat-bg">🧥</div>
      <div class="cat-overlay"></div>
      <div class="cat-info">
        <div class="cat-label">STAY WARM</div>
        <div class="cat-name">The Winter Edit</div>
        <div class="cat-count">15 pieces available</div>
      </div>
    </div>
  </div>
</section>

<!-- NEW ARRIVALS -->
<section class="products-section" id="new-arrivals">
  <div class="section-header">
    <h2 class="section-title">New <em>Arrivals</em></h2>
    <a class="section-link" href="#">ALL DROPS →</a>
  </div>
  <div class="filters">
    <button class="filter-btn active" onclick="filterProducts('all',this)">All Pieces</button>
    <button class="filter-btn" onclick="filterProducts('corporate',this)">Corporate Drip</button>
    <button class="filter-btn" onclick="filterProducts('casual',this)">Casual & Street</button>
    <button class="filter-btn" onclick="filterProducts('winter',this)">Winter Edit</button>
  </div>
  <div class="products-grid" id="productsGrid"></div>
</section>

<!-- TRUST / WHY US -->
<section class="trust-section" id="why-us">
  <div class="section-header">
    <h2 class="section-title">Why Choose<br/><em>DripPlug?</em></h2>
  </div>
  <div class="trust-grid">
    <div class="trust-card">
      <div class="trust-icon">🔍</div>
      <div class="trust-title">Hand-Picked Quality</div>
      <div class="trust-desc">Every piece is personally selected from Gikomba and Toi market bales at 5 AM. Zero faded items. Zero missing buttons. Grade-A or nothing.</div>
    </div>
    <div class="trust-card">
      <div class="trust-icon">✨</div>
      <div class="trust-title">Steam-Ironed & Ready</div>
      <div class="trust-desc">Every item is professionally washed, steam-ironed, and packaged. Pull it out of the bag and walk straight into the office looking fresh.</div>
    </div>
    <div class="trust-card">
      <div class="trust-icon">🔄</div>
      <div class="trust-title">24-Hour Returns</div>
      <div class="trust-desc">Not your size? Didn't look like the picture? Zero questions asked. Return within 24 hours for a full refund or exchange.</div>
    </div>
    <div class="trust-card">
      <div class="trust-icon">⚡</div>
      <div class="trust-title">Same-Day Delivery</div>
      <div class="trust-desc">Order by 10 AM, get it by 4 PM within Nairobi Metro (CBD, Westlands, Kasarani, Thika Road, Ruiru). Tracked riders. Real-time WhatsApp updates.</div>
    </div>
  </div>
</section>

<!-- HOW IT WORKS -->
<section class="process-section">
  <h2 class="section-title" style="color:var(--white)">From <em style="color:var(--gold)">Gikomba</em><br/>To Your Wardrobe</h2>
  <div class="process-steps">
    <div class="process-step">
      <div class="step-num">01</div>
      <div class="step-title">The 5 AM Hunt</div>
      <div class="step-desc">We're at Gikomba before sunrise, digging through fresh bales to find only the best Grade-A camera pieces.</div>
      <div class="step-line"></div>
    </div>
    <div class="process-step">
      <div class="step-num">02</div>
      <div class="step-title">Quality Check</div>
      <div class="step-desc">Every item is inspected for condition, authenticity, and size accuracy. Only 9/10+ pieces make the cut.</div>
      <div class="step-line"></div>
    </div>
    <div class="process-step">
      <div class="step-num">03</div>
      <div class="step-title">Wash & Press</div>
      <div class="step-desc">Professional wash, steam-iron, and packaging. When it arrives, it looks like it just came off a boutique rack.</div>
      <div class="step-line"></div>
    </div>
    <div class="process-step">
      <div class="step-num">04</div>
      <div class="step-title">M-Pesa & Deliver</div>
      <div class="step-desc">Tap, enter your PIN, and our rider is on the way. No back-and-forth. No waiting. Just fast Nairobi delivery.</div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section class="testimonials" id="contact">
  <div class="section-header">
    <h2 class="section-title">What They're<br/><em>Saying</em></h2>
  </div>
  <div class="testimonials-grid">
    <div class="testi-card">
      <div class="testi-stars">★★★★★</div>
      <div class="testi-text">"Nilipata blazer ya Zara kwa KES 650. My coworkers thought I bought it from the mall. DripPlug ni the real deal, hii ni genuine camera quality."</div>
      <div class="testi-author">Brian M.</div>
      <div class="testi-role">Software Engineer, Westlands</div>
    </div>
    <div class="testi-card">
      <div class="testi-stars">★★★★★</div>
      <div class="testi-text">"Ordered at 9 AM and it was at my office by 2 PM. The packaging was so clean I almost thought it was a boutique brand. Na ilikuwa ironed kabisa!"</div>
      <div class="testi-author">Sharon K.</div>
      <div class="testi-role">Marketing Manager, CBD</div>
    </div>
    <div class="testi-card">
      <div class="testi-stars">★★★★★</div>
      <div class="testi-text">"The M-Pesa checkout is seamless. STK push ilikuja haraka sana. No need to send screenshots or anything. These guys are running a tight operation."</div>
      <div class="testi-author">Alex O.</div>
      <div class="testi-role">Accountant, Upperhill</div>
    </div>
  </div>
</section>

<!-- WHATSAPP CTA -->
<section class="whatsapp-section">
  <div class="whatsapp-title">Get First Access<br/>To Every Drop</div>
  <div class="whatsapp-sub">Join our WhatsApp community — get drop alerts, promo codes & free first delivery.</div>
  <div class="whatsapp-form">
    <input class="whatsapp-input" type="tel" placeholder="Your WhatsApp number (07XX XXX XXX)" id="waInput"/>
    <button class="btn-dark" onclick="joinWhatsapp()">JOIN FOR FREE DELIVERY</button>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="footer-grid">
    <div>
      <div class="footer-logo">DRIP<span>PLUG</span></div>
      <div class="footer-about">Nairobi's most trusted source for Grade-A mtumba clothing. We bring the best of Gikomba straight to your wardrobe, ironed and ready to wear.</div>
    </div>
    <div>
      <div class="footer-col-title">SHOP</div>
      <ul class="footer-links">
        <li><a href="#">New Arrivals</a></li>
        <li><a href="#">Corporate Drip</a></li>
        <li><a href="#">Casual & Street</a></li>
        <li><a href="#">Winter Edit</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-col-title">HELP</div>
      <ul class="footer-links">
        <li><a href="#">Size Guide</a></li>
        <li><a href="#">Returns Policy</a></li>
        <li><a href="#">Delivery Zones</a></li>
        <li><a href="#">Contact Us</a></li>
      </ul>
    </div>
    <div>
      <div class="footer-col-title">FIND US</div>
      <ul class="footer-links">
        <li><a href="#">TikTok @DripPlug</a></li>
        <li><a href="#">Instagram @DripPlug</a></li>
        <li><a href="#">WhatsApp Chat</a></li>
        <li><a href="#">07XX XXX XXX</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <span>© 2025 DripPlug Nairobi. All rights reserved.</span>
    <span>🇰🇪 Made in Nairobi with love</span>
  </div>
</footer>

<!-- WHATSAPP FLOAT -->
<a class="wa-float" href="https://wa.me/254700000000" target="_blank" title="Chat on WhatsApp">💬</a>

<!-- CART SIDEBAR -->
<div class="cart-overlay" id="cartOverlay" onclick="closeCart()"></div>
<div class="cart-sidebar" id="cartSidebar">
  <div class="cart-head">
    <div class="cart-head-title">Your Cart 🛍</div>
    <button class="close-btn" onclick="closeCart()">✕</button>
  </div>
  <div class="cart-items" id="cartItemsEl"></div>
  <div class="cart-footer" id="cartFooter" style="display:none">
    <div class="cart-total-row"><span>Subtotal</span><span id="cartSubtotal">KES 0</span></div>
    <div class="cart-total-row"><span>Delivery (CBD)</span><span>KES 150</span></div>
    <div class="cart-total-row big"><span>Total</span><span id="cartTotal">KES 150</span></div>
    <button class="checkout-btn" onclick="openCheckout()">PAY WITH <span class="mpesa-logo">M-PESA</span></button>
  </div>
</div>

<!-- CHECKOUT MODAL -->
<div class="modal-overlay" id="checkoutModal">
  <div class="modal">
    <button class="modal-close" onclick="closeCheckout()">✕</button>
    
    <div class="modal-step active" id="step1">
      <div class="modal-title">Checkout</div>
      <div class="modal-sub">Secure M-Pesa payment. Order by 10 AM for same-day delivery.</div>
      <div class="form-group">
        <label class="form-label">FULL NAME</label>
        <input class="form-input" type="text" placeholder="e.g. Brian Mwangi" id="chkName"/>
      </div>
      <div class="form-group">
        <label class="form-label">DELIVERY ZONE</label>
        <select class="form-select" id="chkZone" onchange="updateDelivery()">
          <option value="150">CBD / City Centre — KES 150</option>
          <option value="200">Westlands / Parklands — KES 200</option>
          <option value="250">Kasarani / Roysambu — KES 250</option>
          <option value="300">Thika Road / Ruiru — KES 300</option>
          <option value="350">Syokimau / Athi River — KES 350</option>
        </select>
      </div>
      <div class="delivery-info">⚡ <strong>Order by 10 AM</strong> for same-day delivery. Your rider will call when 10 mins away.</div>
      <div class="form-group">
        <label class="form-label">SAFARICOM M-PESA NUMBER</label>
        <input class="form-input" type="tel" placeholder="07XX XXX XXX" id="chkPhone"/>
      </div>
      <button class="mpesa-btn" onclick="triggerSTK()">CONFIRM & PAY WITH M-PESA →</button>
    </div>

    <div class="modal-step" id="step2">
      <div style="text-align:center;padding:20px 0;">
        <div class="loading-ring"></div>
        <div class="modal-title" style="margin-bottom:8px">STK Push Sent!</div>
        <div class="modal-sub">Check your phone for the M-Pesa prompt.</div>
        <div class="stk-push-msg">
          <div class="big">📱 Enter Your M-Pesa PIN</div>
          <div class="sm">A payment request of <strong id="payAmount">KES 0</strong> has been sent to your Safaricom number. This expires in 60 seconds.</div>
        </div>
        <div id="stkTimer" style="font-size:32px;font-weight:900;color:var(--gold);margin:16px 0">60</div>
        <div style="font-size:13px;color:var(--muted)">Waiting for PIN confirmation...</div>
      </div>
    </div>

    <div class="modal-step" id="step3">
      <div class="success-icon">🎉</div>
      <div class="success-title">Order Confirmed!</div>
      <div class="success-msg">Payment received. Your camera drip is packed and on its way.<br/>Your rider will contact you shortly.</div>
      <div class="track-steps">
        <div class="track-step">
          <div class="track-dot done"></div>
          <div>
            <div class="track-text">Payment confirmed ✓</div>
            <div class="track-time">Just now</div>
          </div>
        </div>
        <div class="track-step">
          <div class="track-dot done"></div>
          <div>
            <div class="track-text">Order packed ✓</div>
            <div class="track-time">In progress</div>
          </div>
        </div>
        <div class="track-step">
          <div class="track-dot pending"></div>
          <div>
            <div class="track-text">Rider assigned 🏍</div>
            <div class="track-time">~15 minutes</div>
          </div>
        </div>
        <div class="track-step">
          <div class="track-dot waiting"></div>
          <div>
            <div class="track-text">Out for delivery</div>
            <div class="track-time">Estimated 2-4 hrs</div>
          </div>
        </div>
      </div>
      <button class="mpesa-btn" style="margin-top:24px" onclick="closeCheckout();clearCart()">DONE — BACK TO SHOPPING</button>
    </div>
  </div>
</div>

<script>
const products = [
  {id:1,name:"Ralph Lauren Oxford Shirt",cat:"corporate",emoji:"👔",price:850,orig:3500,size:"L",viewers:4,stock:8,maxStock:10,condition:"9.5/10"},
  {id:2,name:"Zara Slim-Fit Blazer",cat:"corporate",emoji:"🧥",price:1200,orig:6000,size:"M",viewers:7,stock:1,maxStock:5,condition:"9/10"},
  {id:3,name:"Tommy Hilfiger Chinos",cat:"corporate",emoji:"👖",price:650,orig:2800,size:"32",viewers:2,stock:3,maxStock:8,condition:"9.5/10"},
  {id:4,name:"Nike Tech Fleece Hoodie",cat:"casual",emoji:"👕",price:900,orig:5500,size:"L",viewers:9,stock:2,maxStock:6,condition:"9/10"},
  {id:5,name:"Vintage Levi's 501 Jeans",cat:"casual",emoji:"👖",price:750,orig:4000,size:"30",viewers:5,stock:4,maxStock:7,condition:"9/10"},
  {id:6,name:"Adidas Track Jacket",cat:"casual",emoji:"🎽",price:600,orig:3200,size:"M",viewers:3,stock:5,maxStock:8,condition:"9.5/10"},
  {id:7,name:"Woolrich Field Jacket",cat:"winter",emoji:"🧥",price:1800,orig:9000,size:"L",viewers:6,stock:1,maxStock:4,condition:"9/10"},
  {id:8,name:"North Face Puffer Vest",cat:"winter",emoji:"🦺",price:1400,orig:7500,size:"M",viewers:4,stock:2,maxStock:5,condition:"9.5/10"},
];

let cart = [];
let currentFilter = 'all';

function renderProducts(filter='all'){
  const grid = document.getElementById('productsGrid');
  const filtered = filter==='all' ? products : products.filter(p=>p.cat===filter);
  grid.innerHTML = filtered.map(p=>{
    const pct = Math.round((p.stock/p.maxStock)*100);
    const isLow = p.stock <= 2;
    return `
    <div class="product-card" id="prod-${p.id}">
      <div class="product-img">
        <span style="font-size:90px">${p.emoji}</span>
        <div class="product-badge ${isLow?'red':''}">${isLow?'ALMOST GONE':'CAMERA ✓'}</div>
        <div class="product-viewers"><span class="viewers-dot"></span>${p.viewers} viewing</div>
      </div>
      <div class="product-info">
        <div class="product-name">${p.name}</div>
        <div class="product-condition">Size ${p.size} &nbsp;·&nbsp; Condition: <span>${p.condition}</span></div>
        <div class="product-bottom">
          <div>
            <span class="product-price">KES ${p.price.toLocaleString()}<span class="orig">KES ${p.orig.toLocaleString()}</span></span>
          </div>
          <button class="add-cart" onclick="addToCart(${p.id})">ADD TO CART</button>
        </div>
        <div class="scarcity">
          <div class="scarcity-bar"><div class="scarcity-fill" style="width:${pct}%"></div></div>
          ${isLow ? `Only ${p.stock} left — 1 of 1 piece` : `${p.stock} of ${p.maxStock} remaining`}
        </div>
      </div>
    </div>`;
  }).join('');
}

function filterProducts(cat, btn){
  currentFilter = cat;
  document.querySelectorAll('.filter-btn').forEach(b=>b.classList.remove('active'));
  if(btn) btn.classList.add('active');
  renderProducts(cat);
}

function addToCart(id){
  const p = products.find(x=>x.id===id);
  if(!p) return;
  if(cart.find(x=>x.id===id)){
    showToast('Already in cart!'); return;
  }
  cart.push({...p, addedAt: Date.now()});
  updateCartUI();
  openCart();
  showToast(`${p.name} added to cart 🛍`);
}

function removeFromCart(id){
  cart = cart.filter(x=>x.id!==id);
  updateCartUI();
}

function updateCartUI(){
  const count = cart.length;
  document.getElementById('cartCount').textContent = count;
  const itemsEl = document.getElementById('cartItemsEl');
  const footer = document.getElementById('cartFooter');
  
  if(count === 0){
    itemsEl.innerHTML = `<div class="cart-empty"><div class="cart-empty-icon">🛍</div><div style="font-weight:600;margin-bottom:8px">Cart is empty</div><div style="font-size:13px;color:var(--muted)">Add some camera pieces!</div></div>`;
    footer.style.display = 'none';
    return;
  }
  
  const subtotal = cart.reduce((a,b)=>a+b.price,0);
  const delivery = 150;
  const total = subtotal + delivery;
  
  itemsEl.innerHTML = cart.map(p=>{
    const remaining = Math.max(0, 900 - Math.floor((Date.now()-p.addedAt)/1000));
    const mm = String(Math.floor(remaining/60)).padStart(2,'0');
    const ss = String(remaining%60).padStart(2,'0');
    return `
    <div class="cart-item" id="ci-${p.id}">
      <div class="cart-item-img">${p.emoji}</div>
      <div class="cart-item-info">
        <div class="cart-item-name">${p.name}</div>
        <div class="cart-item-size">Size ${p.size}</div>
        <div class="cart-item-price">KES ${p.price.toLocaleString()}</div>
        <div class="cart-item-timer">⏱ Reserved: ${mm}:${ss}</div>
      </div>
      <button class="remove-item" onclick="removeFromCart(${p.id})">✕</button>
    </div>`;
  }).join('');
  
  document.getElementById('cartSubtotal').textContent = 'KES '+subtotal.toLocaleString();
  document.getElementById('cartTotal').textContent = 'KES '+(total).toLocaleString();
  footer.style.display = 'block';
}

function openCart(){
  document.getElementById('cartOverlay').classList.add('open');
  document.getElementById('cartSidebar').classList.add('open');
  document.body.style.overflow='hidden';
}
function closeCart(){
  document.getElementById('cartOverlay').classList.remove('open');
  document.getElementById('cartSidebar').classList.remove('open');
  document.body.style.overflow='';
}

function openCheckout(){
  if(cart.length===0){showToast('Cart is empty!');return;}
  closeCart();
  document.getElementById('checkoutModal').classList.add('open');
  showStep('step1');
}
function closeCheckout(){
  document.getElementById('checkoutModal').classList.remove('open');
}
function showStep(id){
  document.querySelectorAll('.modal-step').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
}

function updateDelivery(){
  const fee = parseInt(document.getElementById('chkZone').value);
  const sub = cart.reduce((a,b)=>a+b.price,0);
  document.getElementById('cartTotal').textContent='KES '+(sub+fee).toLocaleString();
}

let stkInterval;
function triggerSTK(){
  const name = document.getElementById('chkName').value.trim();
  const phone = document.getElementById('chkPhone').value.trim();
  if(!name){showToast('Please enter your name');return;}
  if(!phone || phone.length<10){showToast('Please enter a valid M-Pesa number');return;}
  
  const fee = parseInt(document.getElementById('chkZone').value);
  const sub = cart.reduce((a,b)=>a+b.price,0);
  const total = sub+fee;
  document.getElementById('payAmount').textContent='KES '+total.toLocaleString();
  
  showStep('step2');
  let secs = 60;
  document.getElementById('stkTimer').textContent = secs;
  clearInterval(stkInterval);
  stkInterval = setInterval(()=>{
    secs--;
    document.getElementById('stkTimer').textContent = secs;
    if(secs <= 0){
      clearInterval(stkInterval);
      showStep('step3');
    }
  },1000);
  
  setTimeout(()=>{
    clearInterval(stkInterval);
    showStep('step3');
  }, 5000);
}

function clearCart(){
  cart=[];
  updateCartUI();
}

function joinWhatsapp(){
  const num = document.getElementById('waInput').value.trim();
  if(!num || num.length < 10){showToast('Please enter a valid WhatsApp number');return;}
  showToast('🎉 Sasa! Check WhatsApp for your FREERIDER promo code!');
  document.getElementById('waInput').value='';
}

let toastTimeout;
function showToast(msg){
  let t = document.getElementById('toast');
  if(!t){
    t = document.createElement('div');
    t.id='toast';
    t.style.cssText='position:fixed;bottom:100px;left:50%;transform:translateX(-50%);background:var(--black);color:var(--white);padding:12px 24px;font-size:14px;font-weight:500;z-index:500;pointer-events:none;transition:opacity .3s;';
    document.body.appendChild(t);
  }
  t.textContent = msg;
  t.style.opacity='1';
  clearTimeout(toastTimeout);
  toastTimeout = setTimeout(()=>{t.style.opacity='0';},2500);
}

// Hero word rotation
const words=['Camera','Fiti','Fresh','Drip'];
let wi=0;
setInterval(()=>{
  wi=(wi+1)%words.length;
  const el=document.getElementById('heroWord');
  el.style.opacity='0';
  setTimeout(()=>{el.textContent=words[wi];el.style.opacity='1';},300);
},2500);
document.getElementById('heroWord').style.transition='opacity .3s';

// Cart timer refresh
setInterval(updateCartUI, 1000);

// Init
renderProducts('all');
</script>
</body>
</html>


