<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="theme-color" content="#0072ff">
<title>Prisha Enterprise Supplies</title>
<link href="https://fonts.googleapis.com/css2?family=Bebas+Neue&family=Nunito:wght@400;600;700;800;900&display=swap" rel="stylesheet">
<style>
*,*::before,*::after{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent;}
:root{--blue:#0072ff;--deep:#003fa3;--sky:#00c6ff;--green:#25d366;--white:#fff;--bg:#f0f7ff;--card:#fff;--text:#0a1a3a;--muted:#6a8aaa;}
html,body{width:100%;min-height:100vh;background:#c8e0f8;font-family:'Nunito',sans-serif;-webkit-font-smoothing:antialiased;}

/* ── PHONE SHELL ── */
.shell{display:flex;justify-content:center;align-items:flex-start;padding:24px 12px 36px;min-height:100vh;}
.frame{width:100%;max-width:390px;background:#111;border-radius:46px;padding:14px 10px;box-shadow:0 30px 90px rgba(0,0,0,0.4),0 0 0 1px #2a2a2a;position:relative;}
.notch{width:126px;height:30px;background:#111;border-radius:0 0 22px 22px;margin:0 auto 6px;display:flex;align-items:center;justify-content:center;gap:10px;}
.notch-cam{width:10px;height:10px;border-radius:50%;background:#1e1e1e;border:1.5px solid #2e2e2e;}
.notch-spk{width:52px;height:5px;border-radius:3px;background:#1e1e1e;}
.screen{background:var(--bg);border-radius:34px;overflow:hidden;position:relative;display:flex;flex-direction:column;height:780px;}

/* Status bar */
.sbar{display:flex;justify-content:space-between;align-items:center;padding:10px 20px 5px;font-size:11px;font-weight:900;color:var(--deep);background:rgba(255,255,255,0.7);backdrop-filter:blur(8px);flex-shrink:0;z-index:100;}
.sbar-icons{display:flex;gap:4px;align-items:center;}
.sbar-icons svg{width:13px;height:13px;fill:var(--deep);}

/* Pages */
.pages{flex:1;overflow:hidden;position:relative;}
.page{position:absolute;inset:0;overflow-y:auto;-webkit-overflow-scrolling:touch;scrollbar-width:none;transition:transform 0.32s cubic-bezier(.4,0,.2,1),opacity 0.32s ease;opacity:0;pointer-events:none;transform:translateX(40px);}
.page::-webkit-scrollbar{display:none;}
.page.active{opacity:1;pointer-events:all;transform:translateX(0);}

/* Bottom Nav */
.bnav{display:flex;background:rgba(255,255,255,0.95);backdrop-filter:blur(12px);border-top:1px solid rgba(0,100,200,0.1);flex-shrink:0;z-index:100;}
.bnav-item{flex:1;display:flex;flex-direction:column;align-items:center;justify-content:center;padding:8px 4px 10px;font-size:9px;font-weight:800;letter-spacing:.5px;text-transform:uppercase;color:#99aacc;cursor:pointer;position:relative;border:none;background:none;transition:color .2s;}
.bnav-item.active{color:var(--blue);}
.bnav-item .bicon{font-size:20px;margin-bottom:2px;}
.bnav-badge{position:absolute;top:6px;right:calc(50% - 18px);background:#ff3b30;color:#fff;font-size:9px;font-weight:900;min-width:17px;height:17px;border-radius:9px;display:flex;align-items:center;justify-content:center;padding:0 4px;display:none;}
.bnav-badge.show{display:flex;}
.home-ind{width:100px;height:4px;background:#333;border-radius:3px;margin:8px auto 2px;}

/* ════════════ HOME PAGE ════════════ */
.hero{background:linear-gradient(145deg,#002e8a 0%,#0055d4 50%,#0099e6 100%);padding:18px 18px 0;position:relative;overflow:hidden;}
.hero::before{content:'';position:absolute;top:-50px;right:-50px;width:180px;height:180px;border-radius:50%;background:rgba(255,255,255,0.06);}
.hero-live{display:inline-flex;align-items:center;gap:6px;background:rgba(255,255,255,0.15);border:1px solid rgba(255,255,255,0.25);border-radius:20px;padding:4px 12px;margin-bottom:12px;}
.ldot{width:6px;height:6px;border-radius:50%;background:#7fffb2;box-shadow:0 0 8px #7fffb2;animation:lp 1.4s ease infinite;}
@keyframes lp{0%,100%{opacity:1;}50%{opacity:.3;}}
.hero-live span{font-size:9px;font-weight:800;letter-spacing:2px;color:#fff;text-transform:uppercase;}
.hero-h{font-family:'Bebas Neue',sans-serif;font-size:50px;line-height:.92;letter-spacing:2px;color:#fff;text-shadow:0 3px 16px rgba(0,0,0,.2);margin-bottom:3px;}
.hero-h .sky{color:#a0e8ff;}
.hero-hsub{font-size:10px;font-weight:700;letter-spacing:3px;text-transform:uppercase;color:rgba(200,235,255,.7);margin-bottom:14px;}
.shop-pill{position:relative;background:rgba(255,255,255,.13);border:1.5px solid rgba(255,255,255,.28);border-radius:13px;padding:10px 15px 8px;margin-bottom:16px;overflow:hidden;}
.shop-pill::before{content:'';position:absolute;top:0;left:-60%;width:50%;height:100%;background:linear-gradient(120deg,transparent,rgba(255,255,255,.16),transparent);animation:sw 3.5s ease-in-out infinite;}
@keyframes sw{0%{left:-60%;}60%,100%{left:120%;}}
.shop-pill .sn{font-family:'Bebas Neue',sans-serif;font-size:21px;letter-spacing:3px;color:#fff;text-shadow:0 2px 10px rgba(0,0,0,.25);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.shop-pill .ss{font-size:9px;font-weight:700;letter-spacing:2px;color:rgba(200,235,255,.7);text-transform:uppercase;margin-top:2px;}
.btl-strip{display:flex;justify-content:space-around;align-items:flex-end;padding:0 4px;margin-bottom:-2px;}
.bw{display:flex;flex-direction:column;align-items:center;gap:3px;animation:fb ease-in-out infinite;}
.bw:nth-child(1){animation-duration:3.2s;animation-delay:0s;}
.bw:nth-child(2){animation-duration:3.8s;animation-delay:.4s;}
.bw:nth-child(3){animation-duration:3s;animation-delay:.8s;}
.bw:nth-child(4){animation-duration:4s;animation-delay:.2s;}
.bw:nth-child(5){animation-duration:3.5s;animation-delay:.6s;}
@keyframes fb{0%,100%{transform:translateY(0);}50%{transform:translateY(-7px);}}
.blbl{font-size:8px;font-weight:800;letter-spacing:.5px;text-transform:uppercase;color:rgba(220,240,255,.85);background:rgba(0,0,0,.22);padding:2px 6px;border-radius:6px;white-space:nowrap;}

/* Home content */
.hcontent{padding:14px 14px 18px;display:flex;flex-direction:column;gap:13px;}
.sec-lbl{font-size:9px;font-weight:900;letter-spacing:3px;text-transform:uppercase;color:var(--blue);margin-bottom:7px;}
.chips{display:flex;flex-wrap:wrap;gap:7px;}
.chip{display:flex;align-items:center;gap:5px;background:#fff;border:1.5px solid rgba(0,114,255,.14);border-radius:30px;padding:6px 12px;box-shadow:0 2px 8px rgba(0,100,255,.07);cursor:pointer;transition:transform .15s;}
.chip:active{transform:scale(.95);}
.chip-ic{font-size:14px;}
.chip-tx{font-size:10px;font-weight:800;color:#004fa3;text-transform:uppercase;letter-spacing:.4px;}
.fcards{display:grid;grid-template-columns:1fr 1fr 1fr;gap:8px;}
.fcard{background:#fff;border:1.5px solid rgba(0,140,255,.1);border-radius:14px;padding:11px 7px;text-align:center;box-shadow:0 2px 10px rgba(0,80,200,.06);}
.fic{font-size:20px;margin-bottom:3px;}
.ftl{font-size:10px;font-weight:900;color:#0055aa;text-transform:uppercase;letter-spacing:.3px;}
.fsb{font-size:9px;font-weight:600;color:#88aacc;margin-top:1px;}
.divrow{display:flex;align-items:center;gap:10px;}
.dl{flex:1;height:1.5px;border-radius:2px;background:linear-gradient(90deg,transparent,#00c6ff,#0072ff);}
.dl.r{background:linear-gradient(90deg,#0072ff,#00c6ff,transparent);}

/* Call button */
.call-btn{display:flex;align-items:center;justify-content:space-between;background:linear-gradient(135deg,#004fd4,#0072ff 50%,#00b4d8);border-radius:18px;padding:14px 18px;text-decoration:none;box-shadow:0 8px 28px rgba(0,100,255,.3);position:relative;overflow:hidden;transition:transform .15s;}
.call-btn:active{transform:scale(.97);}
.call-btn::before{content:'';position:absolute;top:-36px;right:-36px;width:90px;height:90px;border-radius:50%;background:rgba(255,255,255,.08);}
.cl-lbl{font-size:9px;font-weight:800;letter-spacing:2px;text-transform:uppercase;color:rgba(200,235,255,.8);margin-bottom:2px;}
.cl-txt{font-family:'Bebas Neue',sans-serif;font-size:20px;letter-spacing:2px;color:#fff;}
.cl-right{display:flex;align-items:center;gap:8px;position:relative;z-index:1;}
.ph-wrap{width:44px;height:44px;border-radius:50%;background:rgba(255,255,255,.2);border:2px solid rgba(255,255,255,.4);display:flex;align-items:center;justify-content:center;position:relative;flex-shrink:0;}
.rw{position:absolute;inset:-6px;border-radius:50%;border:2px solid rgba(255,255,255,.65);animation:rp 2s ease-out infinite;pointer-events:none;}
.rw2{animation-delay:.85s;}
@keyframes rp{0%{transform:scale(1);opacity:.8;}100%{transform:scale(2.4);opacity:0;}}
.cl-num{font-family:'Bebas Neue',sans-serif;font-size:24px;letter-spacing:2px;color:#fff;text-shadow:0 2px 8px rgba(0,0,0,.15);}
.wa-btn{display:flex;align-items:center;justify-content:center;gap:10px;background:linear-gradient(135deg,#128C7E,#25d366);border-radius:18px;padding:14px 18px;text-decoration:none;box-shadow:0 8px 28px rgba(37,211,102,.3);transition:transform .15s;}
.wa-btn:active{transform:scale(.97);}
.wa-ic{width:28px;height:28px;}
.wa-txt{font-family:'Bebas Neue',sans-serif;font-size:22px;letter-spacing:2px;color:#fff;}
.tap-hint{display:flex;align-items:center;justify-content:center;gap:7px;margin-top:-4px;}
.th-txt{font-size:9px;font-weight:800;letter-spacing:1.5px;text-transform:uppercase;color:var(--blue);}
.ta{font-size:12px;animation:tb 1.2s ease-in-out infinite;}
@keyframes tb{0%,100%{transform:translateY(0);}50%{transform:translateY(4px);}}
.tagbar{background:rgba(0,114,255,.06);border:1.5px solid rgba(0,150,255,.12);border-radius:11px;padding:11px;text-align:center;}
.tagtx{font-size:9px;font-weight:800;letter-spacing:2px;text-transform:uppercase;color:#5599cc;}
.tagtx span{color:var(--blue);}

/* ════════════ CATALOG PAGE ════════════ */
.page-header{padding:16px 16px 10px;background:#fff;border-bottom:1px solid rgba(0,100,200,.07);position:sticky;top:0;z-index:50;backdrop-filter:blur(8px);background:rgba(255,255,255,.95);}
.ph-title{font-family:'Bebas Neue',sans-serif;font-size:26px;letter-spacing:2px;color:var(--deep);}
.ph-sub{font-size:10px;font-weight:700;color:var(--muted);margin-top:1px;}
.cat-tabs{display:flex;gap:8px;overflow-x:auto;padding:10px 14px 4px;scrollbar-width:none;flex-shrink:0;}
.cat-tabs::-webkit-scrollbar{display:none;}
.ctab{white-space:nowrap;padding:6px 14px;border-radius:20px;font-size:10px;font-weight:800;letter-spacing:.5px;text-transform:uppercase;border:1.5px solid rgba(0,114,255,.2);color:#5577aa;background:#fff;cursor:pointer;transition:all .2s;flex-shrink:0;}
.ctab.active{background:var(--blue);color:#fff;border-color:var(--blue);box-shadow:0 4px 12px rgba(0,114,255,.25);}
.prod-grid{padding:10px 12px 80px;display:grid;grid-template-columns:1fr 1fr;gap:10px;}
.prod-card{background:#fff;border-radius:18px;overflow:hidden;box-shadow:0 3px 14px rgba(0,80,200,.08);transition:transform .15s;}
.prod-card:active{transform:scale(.97);}
.prod-img{height:100px;display:flex;align-items:center;justify-content:center;position:relative;}
.prod-badge{position:absolute;top:8px;left:8px;font-size:8px;font-weight:900;letter-spacing:.5px;text-transform:uppercase;padding:3px 7px;border-radius:8px;color:#fff;}
.prod-info{padding:10px 10px 12px;}
.prod-name{font-size:12px;font-weight:900;color:var(--text);margin-bottom:2px;}
.prod-desc{font-size:9px;font-weight:600;color:var(--muted);margin-bottom:8px;line-height:1.4;}
.prod-footer{display:flex;align-items:center;justify-content:space-between;}
.prod-price{font-family:'Bebas Neue',sans-serif;font-size:18px;letter-spacing:1px;color:var(--blue);}
.prod-price span{font-size:10px;font-family:'Nunito',sans-serif;font-weight:700;color:var(--muted);}
.add-btn{width:30px;height:30px;border-radius:50%;background:linear-gradient(135deg,var(--blue),var(--sky));border:none;display:flex;align-items:center;justify-content:center;cursor:pointer;box-shadow:0 3px 10px rgba(0,114,255,.3);transition:transform .15s;}
.add-btn:active{transform:scale(.88);}
.add-btn svg{width:14px;height:14px;fill:#fff;}
.qty-ctrl{display:flex;align-items:center;gap:6px;}
.qty-btn{width:26px;height:26px;border-radius:50%;background:rgba(0,114,255,.1);border:none;font-size:14px;font-weight:900;color:var(--blue);cursor:pointer;display:flex;align-items:center;justify-content:center;transition:background .15s;}
.qty-btn:active{background:rgba(0,114,255,.2);}
.qty-num{font-size:13px;font-weight:900;color:var(--text);min-width:18px;text-align:center;}

/* ════════════ CART PAGE ════════════ */
.cart-body{padding:0 12px 100px;}
.cart-empty{display:flex;flex-direction:column;align-items:center;justify-content:center;height:400px;gap:12px;}
.cart-empty-ic{font-size:56px;}
.cart-empty-tx{font-size:14px;font-weight:800;color:var(--muted);}
.cart-item{background:#fff;border-radius:16px;padding:12px;display:flex;align-items:center;gap:10px;box-shadow:0 2px 10px rgba(0,80,200,.07);margin-bottom:8px;margin-top:8px;}
.ci-img{width:50px;height:50px;display:flex;align-items:center;justify-content:center;background:var(--bg);border-radius:12px;flex-shrink:0;}
.ci-info{flex:1;min-width:0;}
.ci-name{font-size:12px;font-weight:900;color:var(--text);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.ci-price{font-size:11px;font-weight:700;color:var(--blue);margin-top:2px;}
.ci-qty{display:flex;align-items:center;gap:8px;margin-top:6px;}
.ci-del{background:none;border:none;font-size:18px;cursor:pointer;color:#ff3b30;padding:2px;}
.cart-summary{background:#fff;border-radius:18px;padding:14px;box-shadow:0 3px 14px rgba(0,80,200,.08);margin-top:6px;}
.cs-row{display:flex;justify-content:space-between;align-items:center;padding:5px 0;border-bottom:1px solid rgba(0,100,200,.06);}
.cs-row:last-child{border-bottom:none;}
.cs-lbl{font-size:11px;font-weight:700;color:var(--muted);}
.cs-val{font-size:12px;font-weight:900;color:var(--text);}
.cs-total .cs-lbl{font-size:13px;font-weight:900;color:var(--text);}
.cs-total .cs-val{font-size:16px;font-family:'Bebas Neue',sans-serif;letter-spacing:1px;color:var(--blue);}
.checkout-btn{width:100%;margin-top:12px;padding:15px;background:linear-gradient(135deg,#004fd4,#0072ff,#00b4d8);border:none;border-radius:16px;font-family:'Bebas Neue',sans-serif;font-size:22px;letter-spacing:2px;color:#fff;cursor:pointer;box-shadow:0 8px 24px rgba(0,100,255,.28);transition:transform .15s;}
.checkout-btn:active{transform:scale(.97);}

/* ════════════ ORDER FORM PAGE ════════════ */
.oform{padding:14px 14px 100px;display:flex;flex-direction:column;gap:12px;}
.form-card{background:#fff;border-radius:18px;padding:15px;box-shadow:0 2px 12px rgba(0,80,200,.07);}
.form-card-title{font-size:11px;font-weight:900;letter-spacing:2px;text-transform:uppercase;color:var(--blue);margin-bottom:12px;display:flex;align-items:center;gap:6px;}
.field{display:flex;flex-direction:column;gap:5px;margin-bottom:10px;}
.field:last-child{margin-bottom:0;}
.field label{font-size:10px;font-weight:800;letter-spacing:.8px;text-transform:uppercase;color:var(--muted);}
.field input,.field textarea,.field select{width:100%;padding:10px 13px;border:1.5px solid rgba(0,114,255,.15);border-radius:12px;font-size:13px;font-family:'Nunito',sans-serif;font-weight:700;color:var(--text);background:#f7faff;outline:none;transition:border-color .2s;}
.field input:focus,.field textarea:focus,.field select:focus{border-color:var(--blue);background:#fff;}
.field textarea{resize:none;height:70px;line-height:1.5;}
.field select{appearance:none;-webkit-appearance:none;background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%230072ff' stroke-width='2.5'%3E%3Cpolyline points='6 9 12 15 18 9'/%3E%3C/svg%3E");background-repeat:no-repeat;background-position:right 12px center;}
.field-row{display:grid;grid-template-columns:1fr 1fr;gap:8px;}
.order-items-preview{display:flex;flex-direction:column;gap:6px;}
.oip-item{display:flex;justify-content:space-between;align-items:center;font-size:11px;padding:7px 10px;background:#f0f7ff;border-radius:10px;}
.oip-name{font-weight:800;color:var(--text);}
.oip-qty{font-weight:700;color:var(--muted);}
.oip-price{font-weight:900;color:var(--blue);}
.ototal{display:flex;justify-content:space-between;align-items:center;padding:10px 10px 0;border-top:1.5px dashed rgba(0,114,255,.15);margin-top:4px;}
.ototal-lbl{font-size:12px;font-weight:900;color:var(--text);}
.ototal-val{font-family:'Bebas Neue',sans-serif;font-size:22px;letter-spacing:1px;color:var(--blue);}
.submit-btn{width:100%;padding:16px;background:linear-gradient(135deg,#004fd4,#0072ff,#00b4d8);border:none;border-radius:16px;font-family:'Bebas Neue',sans-serif;font-size:24px;letter-spacing:2px;color:#fff;cursor:pointer;box-shadow:0 8px 24px rgba(0,100,255,.28);transition:transform .15s;}
.submit-btn:active{transform:scale(.97);}
.wa-order-btn{width:100%;padding:14px;background:linear-gradient(135deg,#128C7E,#25d366);border:none;border-radius:16px;font-family:'Bebas Neue',sans-serif;font-size:20px;letter-spacing:2px;color:#fff;cursor:pointer;box-shadow:0 6px 20px rgba(37,211,102,.25);display:flex;align-items:center;justify-content:center;gap:10px;transition:transform .15s;text-decoration:none;}
.wa-order-btn:active{transform:scale(.97);}

/* Success overlay */
.success-overlay{position:fixed;inset:0;background:rgba(0,40,120,.7);backdrop-filter:blur(4px);display:none;align-items:center;justify-content:center;z-index:999;padding:20px;}
.success-overlay.show{display:flex;}
.success-card{background:#fff;border-radius:24px;padding:28px 22px;text-align:center;max-width:340px;width:100%;box-shadow:0 20px 60px rgba(0,0,0,.2);}
.success-ic{font-size:56px;margin-bottom:12px;}
.success-title{font-family:'Bebas Neue',sans-serif;font-size:28px;letter-spacing:2px;color:var(--deep);margin-bottom:6px;}
.success-msg{font-size:12px;font-weight:700;color:var(--muted);line-height:1.6;margin-bottom:18px;}
.success-close{width:100%;padding:13px;background:linear-gradient(135deg,var(--blue),var(--sky));border:none;border-radius:14px;font-family:'Bebas Neue',sans-serif;font-size:20px;letter-spacing:2px;color:#fff;cursor:pointer;}

/* ════════════ MAP PAGE ════════════ */
.map-content{padding:14px 14px 80px;}
.map-box{background:#fff;border-radius:18px;overflow:hidden;box-shadow:0 3px 14px rgba(0,80,200,.08);margin-bottom:12px;}
.map-visual{height:200px;background:linear-gradient(135deg,#e3f0ff,#c8e0ff);position:relative;display:flex;align-items:center;justify-content:center;overflow:hidden;}
.map-grid{position:absolute;inset:0;opacity:.3;background-image:linear-gradient(rgba(0,100,200,.15) 1px,transparent 1px),linear-gradient(90deg,rgba(0,100,200,.15) 1px,transparent 1px);background-size:28px 28px;}
.map-roads{position:absolute;inset:0;}
.map-pin{position:absolute;display:flex;flex-direction:column;align-items:center;animation:pinBob 2.5s ease-in-out infinite;}
@keyframes pinBob{0%,100%{transform:translateY(0);}50%{transform:translateY(-6px);}}
.pin-ic{font-size:32px;filter:drop-shadow(0 4px 8px rgba(0,80,200,.3));}
.pin-ring{width:40px;height:10px;border-radius:50%;background:rgba(0,100,200,.15);margin-top:-4px;}
.map-lbl{position:absolute;background:var(--blue);color:#fff;font-size:9px;font-weight:900;letter-spacing:1px;padding:4px 10px;border-radius:20px;box-shadow:0 4px 12px rgba(0,114,255,.3);}
.map-info{padding:14px;}
.map-info-row{display:flex;align-items:flex-start;gap:10px;padding:8px 0;border-bottom:1px solid rgba(0,100,200,.06);}
.map-info-row:last-child{border-bottom:none;}
.miri{font-size:18px;flex-shrink:0;margin-top:1px;}
.mirinfo{flex:1;}
.mirtt{font-size:11px;font-weight:900;color:var(--text);margin-bottom:1px;}
.mirsb{font-size:10px;font-weight:600;color:var(--muted);line-height:1.4;}
.area-cards{display:flex;flex-direction:column;gap:8px;}
.area-card{background:#fff;border-radius:14px;padding:12px 14px;display:flex;align-items:center;justify-content:space-between;box-shadow:0 2px 10px rgba(0,80,200,.06);}
.ac-left{display:flex;align-items:center;gap:9px;}
.ac-dot{width:10px;height:10px;border-radius:50%;background:var(--blue);flex-shrink:0;}
.ac-dot.green{background:#25d366;}
.ac-dot.orange{background:#ff9800;}
.ac-name{font-size:12px;font-weight:800;color:var(--text);}
.ac-time{font-size:10px;font-weight:600;color:var(--muted);}
.ac-badge{font-size:9px;font-weight:900;text-transform:uppercase;letter-spacing:.5px;padding:3px 8px;border-radius:8px;}
.ac-badge.avail{background:#e6fff2;color:#25d366;}
.ac-badge.soon{background:#fff3e0;color:#ff9800;}

/* Bubbles */
.bub{position:absolute;border-radius:50%;background:radial-gradient(circle at 35% 35%,rgba(255,255,255,.85),rgba(180,230,255,.3));border:1px solid rgba(0,180,255,.14);animation:bf ease-in-out infinite;pointer-events:none;}
@keyframes bf{0%,100%{transform:translateY(0);opacity:.7;}50%{transform:translateY(-12px);opacity:1;}}

/* ── Responsive on real mobile ── */
@media(max-width:430px){
  .shell{padding:0;background:none;}
  .frame{max-width:100%;border-radius:0;padding:0;box-shadow:none;background:transparent;}
  .notch{display:none;}
  .screen{border-radius:0;height:100svh;}
  .sbar{padding-top:max(14px,env(safe-area-inset-top));}
  .bnav{padding-bottom:max(8px,env(safe-area-inset-bottom));}
  .home-ind{display:none;}
}
</style>
</head>
<body>
<div class="shell">
<div class="frame">
  <div class="notch"><div class="notch-cam"></div><div class="notch-spk"></div><div class="notch-cam"></div></div>
  <div class="screen">

    <!-- STATUS BAR -->
    <div class="sbar">
      <span style="font-size:13px;font-weight:900;">9:41</span>
      <span style="font-size:10px;font-weight:900;color:var(--deep);">PRISHA ENTERPRISE</span>
      <div class="sbar-icons">
        <svg viewBox="0 0 24 24"><rect x="1" y="15" width="3" height="6" rx="1"/><rect x="6" y="11" width="3" height="10" rx="1"/><rect x="11" y="7" width="3" height="14" rx="1"/><rect x="16" y="3" width="3" height="18" rx="1" opacity=".3"/></svg>
        <svg viewBox="0 0 24 24"><path d="M1.5 8.5C6 4 18 4 22.5 8.5" stroke="#003fa3" stroke-width="2" fill="none" stroke-linecap="round"/><path d="M5 12c3.9-3.9 11-3.9 14 0" stroke="#003fa3" stroke-width="2" fill="none" stroke-linecap="round"/><path d="M8.5 15.5c1.9-1.9 5.1-1.9 7 0" stroke="#003fa3" stroke-width="2" fill="none" stroke-linecap="round"/><circle cx="12" cy="19" r="1.5" fill="#003fa3"/></svg>
        <svg viewBox="0 0 24 24"><rect x="2" y="7" width="18" height="10" rx="2" stroke="#003fa3" stroke-width="1.5" fill="none"/><rect x="20" y="10" width="2" height="4" rx="1" fill="#003fa3"/><rect x="3.5" y="8.5" width="14" height="7" rx="1" fill="#003fa3"/></svg>
      </div>
    </div>

    <!-- PAGES -->
    <div class="pages">

      <!-- ══ HOME ══ -->
      <div class="page active" id="pg-home">
        <div class="hero">
          <div class="bub" style="width:34px;height:34px;top:12px;right:55px;animation-duration:4s;"></div>
          <div class="bub" style="width:18px;height:18px;top:50px;right:18px;animation-duration:5s;animation-delay:.8s;"></div>
          <div class="bub" style="width:14px;height:14px;top:28px;left:28px;animation-duration:3.5s;animation-delay:.4s;"></div>
          <div class="hero-live"><div class="ldot"></div><span>Delivering Now</span></div>
          <div class="hero-h">STAY<br><span class="sky">ICE COLD</span></div>
          <div class="hero-hsub">Your Trusted Beverage Partner</div>
          <div class="shop-pill">
            <div class="sn">PRISHA ENTERPRISE SUPPLIES</div>
            <div class="ss">Cold Drinks &nbsp;·&nbsp; Soft Drinks &nbsp;·&nbsp; Water Bottles</div>
          </div>
          <div class="btl-strip">
            <div class="bw"><svg width="40" height="92" viewBox="0 0 58 132" fill="none"><rect x="21" y="1" width="16" height="11" rx="3.5" fill="#c0392b"/><rect x="19" y="10" width="20" height="6" rx="2" fill="#96281b"/><path d="M19 16 Q14 23 13 31 L45 31 Q44 23 39 16 Z" fill="#ddd"/><path d="M13 31 Q7 42 7 57 L7 100 Q7 116 29 118 Q51 116 51 100 L51 57 Q51 42 45 31 Z" fill="#222034"/><rect x="9" y="53" width="40" height="42" rx="5" fill="#c0392b"/><rect x="9" y="53" width="40" height="8" rx="5 5 0 0" fill="#96281b"/><rect x="9" y="87" width="40" height="8" rx="0 0 5 5" fill="#96281b"/><text x="29" y="72" text-anchor="middle" fill="white" font-size="8" font-weight="bold" font-family="Arial">COLA</text><text x="29" y="83" text-anchor="middle" fill="rgba(255,255,255,0.8)" font-size="5.5" font-family="Arial">SOFT DRINK</text><path d="M15 39 Q17 33 21 31 L21 77 Q17 71 15 58 Z" fill="rgba(255,255,255,0.1)"/><ellipse cx="29" cy="116" rx="22" ry="5" fill="#1a1a2e"/></svg><span class="blbl">Cola</span></div>
            <div class="bw"><svg width="37" height="100" viewBox="0 0 54 142" fill="none"><rect x="19" y="1" width="16" height="10" rx="3" fill="#27ae60"/><rect x="17" y="9" width="20" height="6" rx="2" fill="#1e8449"/><path d="M17 15 Q13 22 12 30 L42 30 Q41 22 37 15 Z" fill="#d5f5e3"/><path d="M12 30 Q7 42 7 56 L7 106 Q7 122 27 124 Q47 122 47 106 L47 56 Q47 42 42 30 Z" fill="#eafaf1"/><rect x="9" y="54" width="36" height="44" rx="5" fill="#2ecc71"/><rect x="9" y="54" width="36" height="9" rx="5 5 0 0" fill="#27ae60"/><rect x="9" y="89" width="36" height="9" rx="0 0 5 5" fill="#27ae60"/><text x="27" y="73" text-anchor="middle" fill="white" font-size="7" font-weight="bold" font-family="Arial">LEMON</text><text x="27" y="83" text-anchor="middle" fill="rgba(255,255,255,0.85)" font-size="5.5" font-family="Arial">SODA</text><path d="M13 38 Q15 32 19 30 L19 78 Q14 72 13 58 Z" fill="rgba(255,255,255,0.18)"/><ellipse cx="27" cy="122" rx="20" ry="4" fill="#1e8449"/></svg><span class="blbl">Lemon</span></div>
            <div class="bw"><svg width="50" height="112" viewBox="0 0 72 158" fill="none"><rect x="27" y="1" width="18" height="12" rx="4" fill="#1565c0"/><rect x="25" y="11" width="22" height="6" rx="3" fill="#0d47a1"/><path d="M25 17 Q19 26 18 35 L54 35 Q53 26 47 17 Z" fill="#d0e8ff"/><path d="M18 35 Q11 46 11 58 L61 58 Q61 46 54 35 Z" fill="#bbdefb"/><rect x="11" y="58" width="50" height="82" rx="5" fill="#e3f2fd"/><rect x="11" y="88" width="50" height="52" rx="0 0 5 5" fill="#90caf9" opacity=".55"/><path d="M11 88 Q21 83 36 88 Q51 93 61 88 L61 93 Q51 98 36 93 Q21 88 11 93 Z" fill="#42a5f5" opacity=".5"/><rect x="15" y="62" width="42" height="52" rx="5" fill="white" opacity=".88"/><text x="36" y="82" text-anchor="middle" fill="#1565c0" font-size="8" font-weight="bold" font-family="Arial">AQUA</text><text x="36" y="93" text-anchor="middle" fill="#1976d2" font-size="5.5" font-family="Arial">PURE WATER</text><path d="M32 100 Q36 94 40 100 Q40 105 36 106 Q32 105 32 100 Z" fill="#42a5f5"/><path d="M15 62 Q17 54 21 52 L21 108 Q16 100 14 84 Z" fill="rgba(255,255,255,0.28)"/><ellipse cx="36" cy="140" rx="25" ry="5" fill="#90caf9"/><rect x="11" y="137" width="50" height="5" rx="3" fill="#90caf9"/></svg><span class="blbl">Water</span></div>
            <div class="bw"><svg width="40" height="90" viewBox="0 0 58 128" fill="none"><ellipse cx="29" cy="14" rx="21" ry="6" fill="#e0e0e0"/><rect x="25" y="9" width="8" height="4" rx="2" fill="#bbb"/><path d="M8 14 L8 108 Q8 122 29 122 Q50 122 50 108 L50 14 Z" fill="#e65100"/><rect x="8" y="45" width="42" height="48" fill="white" opacity=".93"/><rect x="8" y="45" width="42" height="10" fill="#ff6d00"/><rect x="8" y="83" width="42" height="10" fill="#ff6d00"/><text x="29" y="67" text-anchor="middle" fill="#bf360c" font-size="7" font-weight="bold" font-family="Arial">ORANGE</text><text x="29" y="78" text-anchor="middle" fill="#e65100" font-size="5.5" font-family="Arial">COLD DRINK</text><path d="M10 18 Q12 15 15 14 L15 80 Q11 72 10 55 Z" fill="rgba(255,255,255,0.15)"/><ellipse cx="29" cy="120" rx="21" ry="5" fill="#bf360c"/></svg><span class="blbl">Orange</span></div>
            <div class="bw"><svg width="38" height="92" viewBox="0 0 56 130" fill="none"><rect x="20" y="1" width="16" height="10" rx="3" fill="#e65c00"/><rect x="18" y="9" width="20" height="6" rx="2" fill="#bf360c"/><path d="M18 15 Q14 22 13 30 L43 30 Q42 22 38 15 Z" fill="#fff3e0"/><path d="M13 30 Q7 40 7 54 L7 100 Q7 116 28 118 Q49 116 49 100 L49 54 Q49 40 43 30 Z" fill="#fff8e1"/><rect x="9" y="50" width="38" height="44" rx="5" fill="#ff9800"/><rect x="9" y="50" width="38" height="9" rx="5 5 0 0" fill="#e65c00"/><rect x="9" y="85" width="38" height="9" rx="0 0 5 5" fill="#e65c00"/><text x="28" y="68" text-anchor="middle" fill="white" font-size="7" font-weight="bold" font-family="Arial">MANGO</text><text x="28" y="78" text-anchor="middle" fill="rgba(255,255,255,0.85)" font-size="5.5" font-family="Arial">JUICE</text><ellipse cx="28" cy="86" rx="5.5" ry="4.5" fill="#ffcc02"/><path d="M28 81 Q30 78 28 77 Q26 78 28 81" fill="#4caf50"/><path d="M12 38 Q14 32 18 30 L18 72 Q13 66 12 52 Z" fill="rgba(255,255,255,0.2)"/><ellipse cx="28" cy="116" rx="21" ry="4.5" fill="#e65c00"/></svg><span class="blbl">Mango</span></div>
          </div>
        </div>
        <div class="hcontent">
          <div>
            <div class="sec-lbl">What We Supply</div>
            <div class="chips">
              <div class="chip"><span class="chip-ic">💧</span><span class="chip-tx">Water</span></div>
              <div class="chip"><span class="chip-ic">🥤</span><span class="chip-tx">Pepsi / Dew</span></div>
              <div class="chip"><span class="chip-ic">🟥</span><span class="chip-tx">Coke</span></div>
              <div class="chip"><span class="chip-ic">🥭</span><span class="chip-tx">Maaza</span></div>
              <div class="chip"><span class="chip-ic">⚡</span><span class="chip-tx">Sting</span></div>
              <div class="chip"><span class="chip-ic">📦</span><span class="chip-tx">Bulk</span></div>
            </div>
          </div>
          <div>
            <div class="sec-lbl">Why Choose Us</div>
            <div class="fcards">
              <div class="fcard"><div class="fic">⚡</div><div class="ftl">Fast</div><div class="fsb">Same Day</div></div>
              <div class="fcard"><div class="fic">🏆</div><div class="ftl">All Brands</div><div class="fsb">Wide Range</div></div>
              <div class="fcard"><div class="fic">💰</div><div class="ftl">Best Price</div><div class="fsb">Bulk Deals</div></div>
            </div>
          </div>
          <div class="divrow"><div class="dl"></div><span style="font-size:15px;">❄️</span><div class="dl r"></div></div>
          <a href="tel:+918929311923" class="call-btn">
            <div><div class="cl-lbl">📲 Tap to Call &amp; Order</div><div class="cl-txt">Place Your Order</div></div>
            <div class="cl-right">
              <div class="ph-wrap"><svg width="22" height="22" viewBox="0 0 26 26" fill="none"><path d="M5.5 3C5.5 3 4 3 3 4.5C2 6 2.5 8 4 10C5.5 12 8 14.5 10 16.5C12 18.5 14.5 21 16.5 22.5C18.5 24 20.5 24 22 23C23.5 22 23 20.5 23 20.5L20.5 18C20.5 18 19.5 17 18.5 17.5C17.5 18 16.5 19 16.5 19C16.5 19 14 17.5 11.5 15C9 12.5 7.5 10 7.5 10C7.5 10 8.5 9 9 8C9.5 7 8.5 6 8.5 6L5.5 3Z" fill="white"/></svg><span class="rw"></span><span class="rw rw2"></span></div>
              <div class="cl-num">89293<br>11923</div>
            </div>
          </a>
          <a href="https://wa.me/918929311923?text=Hi%20Prisha%20Enterprise%2C%20I%20want%20to%20place%20an%20order!" class="wa-btn" target="_blank">
            <svg class="wa-ic" viewBox="0 0 32 32" fill="none"><circle cx="16" cy="16" r="16" fill="#25d366"/><path d="M22.7 19.4c-.3-.2-1.9-.9-2.2-1s-.5-.2-.7.2-.8 1-1 1.2-.4.2-.7.1a9.1 9.1 0 01-2.7-1.7 10 10 0 01-1.8-2.3c-.2-.4 0-.6.1-.7l.5-.6.3-.5v-.5L13.2 12c-.2-.5-.4-.4-.6-.4h-.6c-.2 0-.5.1-.8.4a4 4 0 00-1.2 3c0 1.8 1.3 3.5 1.5 3.7s2.5 3.9 6.1 5.4a20 20 0 002 .8c.9.3 1.6.2 2.2.1.7-.1 2-.8 2.3-1.6.3-.8.3-1.4.2-1.6-.1-.1-.3-.2-.6-.4z" fill="white"/></svg>
            <span>Order on WhatsApp</span>
          </a>
          <div class="tagbar"><div class="tagtx"><span>Soft Drinks · Cold Drinks · Water Bottles</span><br>Supplied Fresh Every Day</div></div>
        </div>
      </div>

      <!-- ══ CATALOG ══ -->
      <div class="page" id="pg-catalog">
        <div class="page-header">
          <div class="ph-title">Our Products</div>
          <div class="ph-sub">Select items and add to cart</div>
        </div>
        <div class="cat-tabs" id="catTabs">
          <div class="ctab active" onclick="filterCat('all',this)">All</div>
          <div class="ctab" onclick="filterCat('water',this)">Water</div>
          <div class="ctab" onclick="filterCat('coke',this)">Coke</div>
          <div class="ctab" onclick="filterCat('pepsi',this)">Pepsi / Dew</div>
          <div class="ctab" onclick="filterCat('maaza',this)">Maaza</div>
          <div class="ctab" onclick="filterCat('special',this)">Special</div>
        </div>
        <div class="prod-grid" id="prodGrid"></div>
      </div>

      <!-- ══ CART ══ -->
      <div class="page" id="pg-cart">
        <div class="page-header">
          <div class="ph-title">My Cart</div>
          <div class="ph-sub" id="cartSubtitle">0 items selected</div>
        </div>
        <div class="cart-body">
          <div id="cartEmpty" class="cart-empty">
            <div class="cart-empty-ic">🛒</div>
            <div class="cart-empty-tx">Your cart is empty</div>
            <div style="font-size:11px;color:var(--muted);font-weight:600;">Add items from the catalog</div>
          </div>
          <div id="cartItems"></div>
          <div id="cartSummary" style="display:none;">
            <div class="cart-summary">
              <div class="cs-row"><span class="cs-lbl">Subtotal</span><span class="cs-val" id="csSubtotal">₹0</span></div>
              <div class="cs-row"><span class="cs-lbl">Delivery</span><span class="cs-val" style="color:#25d366;">Free</span></div>
              <div class="cs-row cs-total"><span class="cs-lbl">Total</span><span class="cs-val" id="csTotal">₹0</span></div>
            </div>
            <button class="checkout-btn" onclick="goToOrder()">Proceed to Order →</button>
          </div>
        </div>
      </div>

      <!-- ══ ORDER FORM ══ -->
      <div class="page" id="pg-order">
        <div class="page-header">
          <div class="ph-title">Place Order</div>
          <div class="ph-sub">Fill details to confirm your order</div>
        </div>
        <div class="oform">
          <!-- Order items -->
          <div class="form-card">
            <div class="form-card-title">🛒 Order Summary</div>
            <div class="order-items-preview" id="oSummary"></div>
            <div class="ototal"><span class="ototal-lbl">Total Amount</span><span class="ototal-val" id="oTotal">₹0</span></div>
          </div>
          <!-- Contact details -->
          <div class="form-card">
            <div class="form-card-title">👤 Contact Details</div>
            <div class="field"><label>Full Name *</label><input type="text" id="fName" placeholder="Enter your full name" /></div>
            <div class="field-row">
              <div class="field"><label>Mobile *</label><input type="tel" id="fPhone" placeholder="10-digit number" maxlength="10"/></div>
              <div class="field"><label>Alt. Mobile</label><input type="tel" id="fPhone2" placeholder="Optional" maxlength="10"/></div>
            </div>
          </div>
          <!-- Delivery details -->
          <div class="form-card">
            <div class="form-card-title">🚚 Delivery Details</div>
            <div class="field"><label>Full Address *</label><textarea id="fAddr" placeholder="House/Shop No., Street, Area..."></textarea></div>
            <div class="field-row">
              <div class="field"><label>City *</label><input type="text" id="fCity" placeholder="City" /></div>
              <div class="field"><label>Pincode *</label><input type="text" id="fPin" placeholder="Pincode" maxlength="6"/></div>
            </div>
            <div class="field"><label>Landmark</label><input type="text" id="fLandmark" placeholder="Near temple, school etc." /></div>
            <div class="field"><label>Delivery Time</label>
              <select id="fTime">
                <option value="asap">As Soon As Possible</option>
                <option value="morning">Morning (8AM–12PM)</option>
                <option value="afternoon">Afternoon (12PM–4PM)</option>
                <option value="evening">Evening (4PM–8PM)</option>
              </select>
            </div>
          </div>
          <!-- Order type -->
          <div class="form-card">
            <div class="form-card-title">📦 Order Type</div>
            <div class="field"><label>Order For</label>
              <select id="fOrderType">
                <option value="personal">Personal Use</option>
                <option value="shop">Shop / Retail</option>
                <option value="event">Event / Party</option>
                <option value="office">Office / Corporate</option>
                <option value="bulk">Bulk / Wholesale</option>
              </select>
            </div>
            <div class="field"><label>Special Instructions</label><textarea id="fNote" placeholder="Any special requests, brand preferences..."></textarea></div>
          </div>
          <button class="wa-order-btn" onclick="submitOrder()">
            <svg width="26" height="26" viewBox="0 0 32 32" fill="none"><circle cx="16" cy="16" r="16" fill="rgba(255,255,255,0.2)"/><path d="M22.7 19.4c-.3-.2-1.9-.9-2.2-1s-.5-.2-.7.2-.8 1-1 1.2-.4.2-.7.1a9.1 9.1 0 01-2.7-1.7 10 10 0 01-1.8-2.3c-.2-.4 0-.6.1-.7l.5-.6.3-.5v-.5L13.2 12c-.2-.5-.4-.4-.6-.4h-.6c-.2 0-.5.1-.8.4a4 4 0 00-1.2 3c0 1.8 1.3 3.5 1.5 3.7s2.5 3.9 6.1 5.4a20 20 0 002 .8c.9.3 1.6.2 2.2.1.7-.1 2-.8 2.3-1.6.3-.8.3-1.4.2-1.6-.1-.1-.3-.2-.6-.4z" fill="white"/></svg>
            ORDER ON WHATSAPP
          </button>

        </div>
      </div>

      <!-- ══ MAP / DELIVERY AREA ══ -->
      <div class="page" id="pg-map">
        <div class="page-header">
          <div class="ph-title">Delivery Areas</div>
          <div class="ph-sub">We deliver across these locations</div>
        </div>
        <div class="map-content">
          <div class="map-box">
            <div class="map-visual">
              <div class="map-grid"></div>
              <svg class="map-roads" viewBox="0 0 370 200" fill="none" style="position:absolute;inset:0;width:100%;height:100%;">
                <path d="M0 100 Q90 80 185 100 Q280 120 370 100" stroke="rgba(0,100,200,.2)" stroke-width="8" fill="none"/>
                <path d="M0 60 Q100 50 185 60 Q280 70 370 55" stroke="rgba(0,100,200,.12)" stroke-width="5" fill="none"/>
                <path d="M185 0 Q195 50 185 100 Q175 150 185 200" stroke="rgba(0,100,200,.15)" stroke-width="6" fill="none"/>
                <path d="M80 0 Q90 50 85 100 Q80 150 88 200" stroke="rgba(0,100,200,.08)" stroke-width="3" fill="none"/>
                <path d="M280 0 Q290 50 285 100 Q280 150 288 200" stroke="rgba(0,100,200,.08)" stroke-width="3" fill="none"/>
              </svg>
              <div class="map-pin" style="top:60px;left:50%;">
                <div class="pin-ic">📍</div>
                <div class="pin-ring"></div>
              </div>
              <div class="map-lbl" style="bottom:16px;left:50%;transform:translateX(-50%);">Prisha Enterprise HQ</div>
            </div>
            <div class="map-info">
              <div class="map-info-row"><span class="miri">📍</span><div class="mirinfo"><div class="mirtt">Shop Address</div><div class="mirsb">Prisha Enterprise Supplies, Near Main Market, Delhi NCR</div></div></div>
              <div class="map-info-row"><span class="miri">🕐</span><div class="mirinfo"><div class="mirtt">Working Hours</div><div class="mirsb">Monday – Saturday: 8:00 AM – 8:00 PM<br>Sunday: 9:00 AM – 5:00 PM</div></div></div>
              <div class="map-info-row"><span class="miri">📞</span><div class="mirinfo"><div class="mirtt">Contact</div><div class="mirsb">+91 89293 11923</div></div></div>
            </div>
          </div>
          <div class="sec-lbl">Delivery Coverage</div>
          <div class="area-cards">
            <div class="area-card"><div class="ac-left"><div class="ac-dot green"></div><div><div class="ac-name">Central Delhi</div><div class="ac-time">30–60 min delivery</div></div></div><div class="ac-badge avail">Available</div></div>
            <div class="area-card"><div class="ac-left"><div class="ac-dot green"></div><div><div class="ac-name">Noida / Greater Noida</div><div class="ac-time">45–90 min delivery</div></div></div><div class="ac-badge avail">Available</div></div>
            <div class="area-card"><div class="ac-left"><div class="ac-dot green"></div><div><div class="ac-name">Gurgaon / Faridabad</div><div class="ac-time">60–90 min delivery</div></div></div><div class="ac-badge avail">Available</div></div>
            <div class="area-card"><div class="ac-left"><div class="ac-dot"></div><div><div class="ac-name">Ghaziabad</div><div class="ac-time">Same Day</div></div></div><div class="ac-badge avail">Available</div></div>
            <div class="area-card"><div class="ac-left"><div class="ac-dot orange"></div><div><div class="ac-name">Meerut / Agra</div><div class="ac-time">Next Day Delivery</div></div></div><div class="ac-badge soon">Coming Soon</div></div>
          </div>
          <div style="margin-top:14px;">
            <a href="tel:+918929311923" class="call-btn" style="border-radius:16px;text-decoration:none;">
              <div><div class="cl-lbl">📲 Call for Custom Delivery</div><div class="cl-txt">+91 89293 11923</div></div>
              <div class="ph-wrap"><svg width="20" height="20" viewBox="0 0 26 26" fill="none"><path d="M5.5 3C5.5 3 4 3 3 4.5C2 6 2.5 8 4 10C5.5 12 8 14.5 10 16.5C12 18.5 14.5 21 16.5 22.5C18.5 24 20.5 24 22 23C23.5 22 23 20.5 23 20.5L20.5 18C20.5 18 19.5 17 18.5 17.5C17.5 18 16.5 19 16.5 19C16.5 19 14 17.5 11.5 15C9 12.5 7.5 10 7.5 10C7.5 10 8.5 9 9 8C9.5 7 8.5 6 8.5 6L5.5 3Z" fill="white"/></svg><span class="rw"></span><span class="rw rw2"></span></div>
            </a>
          </div>
        </div>
      </div>

    </div><!-- end pages -->

    <!-- BOTTOM NAV -->
    <div class="bnav">
      <button class="bnav-item active" id="nav-home" onclick="goPage('home')"><span class="bicon">🏠</span>Home</button>
      <button class="bnav-item" id="nav-catalog" onclick="goPage('catalog')"><span class="bicon">🛍️</span>Products</button>
      <button class="bnav-item" id="nav-cart" onclick="goPage('cart')"><span class="bicon">🛒</span>Cart<span class="bnav-badge" id="cartBadge">0</span></button>
      <button class="bnav-item" id="nav-order" onclick="goPage('order')"><span class="bicon">📋</span>Order</button>
      <button class="bnav-item" id="nav-map" onclick="goPage('map')"><span class="bicon">📍</span>Delivery</button>
    </div>
  </div><!-- end screen -->
  <div class="home-ind"></div>
</div><!-- end frame -->
</div><!-- end shell -->

<!-- SUCCESS OVERLAY -->
<div class="success-overlay" id="successOverlay">
  <div class="success-card">
    <div class="success-ic">🎉</div>
    <div class="success-title">Order Ready!</div>
    <div style="display:inline-flex;align-items:center;gap:6px;background:#e6fff2;border:1px solid #25d36644;border-radius:20px;padding:5px 12px;margin-bottom:10px;">
      <span style="font-size:11px;">🔔</span>
      <span style="font-size:10px;font-weight:800;color:#128C7E;letter-spacing:.5px;">Owner will be notified on WhatsApp</span>
    </div>
    <div class="success-msg" id="successMsg"></div>
    <button id="successWaBtn" onclick="sendOrderOnWhatsApp(event)" style="display:flex;align-items:center;justify-content:center;gap:10px;width:100%;padding:15px;background:linear-gradient(135deg,#128C7E,#25d366);border:none;border-radius:14px;font-family:'Bebas Neue',sans-serif;font-size:22px;letter-spacing:2px;color:#fff;cursor:pointer;box-shadow:0 6px 20px rgba(37,211,102,0.35);margin-bottom:10px;">
      <svg width="26" height="26" viewBox="0 0 32 32" fill="none"><circle cx="16" cy="16" r="16" fill="rgba(255,255,255,0.2)"/><path d="M22.7 19.4c-.3-.2-1.9-.9-2.2-1s-.5-.2-.7.2-.8 1-1 1.2-.4.2-.7.1a9.1 9.1 0 01-2.7-1.7 10 10 0 01-1.8-2.3c-.2-.4 0-.6.1-.7l.5-.6.3-.5v-.5L13.2 12c-.2-.5-.4-.4-.6-.4h-.6c-.2 0-.5.1-.8.4a4 4 0 00-1.2 3c0 1.8 1.3 3.5 1.5 3.7s2.5 3.9 6.1 5.4a20 20 0 002 .8c.9.3 1.6.2 2.2.1.7-.1 2-.8 2.3-1.6.3-.8.3-1.4.2-1.6-.1-.1-.3-.2-.6-.4z" fill="white"/></svg>
      📲 Send Order on WhatsApp
    </button>
    <div style="font-size:10px;font-weight:700;color:#888;text-align:center;margin-bottom:10px;">WhatsApp will open → tap Send to confirm your order</div>
    <button class="success-close" onclick="closeSuccess()">✅ Done — Back to Home</button>
  </div>
</div>

<script>
// ── PRODUCTS DATA ──
// SVG icons as data URIs rendered inline via emoji field (we use svgIcon key)
const products = [
  // ── WATER (sabse upar) ──
  {id:1,
   name:'Water Bottle – 1L',
   desc:'Sealed drinking water · 1 litre · per bottle',
   price:90,unit:'per bottle',cat:'water',
   color:'#dff0ff',badge:'Top Seller',badgeColor:'#1565c0',
   svgIcon:`<svg width="52" height="96" viewBox="0 0 52 96" fill="none">
     <rect x="18" y="1" width="16" height="9" rx="3" fill="#90caf9"/>
     <rect x="16" y="8" width="20" height="6" rx="2" fill="#64b5f6"/>
     <path d="M16 14 Q11 22 10 31 L42 31 Q41 22 36 14Z" fill="#e3f2fd"/>
     <rect x="10" y="31" width="32" height="55" rx="5" fill="#e8f5ff"/>
     <rect x="10" y="52" width="32" height="20" fill="white" opacity=".9"/>
     <text x="26" y="62" text-anchor="middle" fill="#1565c0" font-size="6" font-weight="bold" font-family="Arial">WATER</text>
     <text x="26" y="71" text-anchor="middle" fill="#1976d2" font-size="5" font-family="Arial">1 LITRE</text>
     <path d="M23 77 Q26 72 29 77 Q29 82 26 83 Q23 82 23 77Z" fill="#64b5f6"/>
     <path d="M12 34 Q14 28 17 27 L17 72 Q13 65 12 50Z" fill="rgba(255,255,255,0.35)"/>
     <ellipse cx="26" cy="86" rx="16" ry="3.5" fill="#90caf9"/>
   </svg>`},

  // ── PEPSI ──
  {id:2,
   name:'Pepsi – 850ml',
   desc:'Pepsi cola · 850ml bottle · per crate',
   price:660,unit:'per crate',cat:'pepsi',
   color:'#e3f2fd',badge:'Popular',badgeColor:'#1a237e',
   svgIcon:`<svg width="46" height="100" viewBox="0 0 46 100" fill="none">
     <ellipse cx="23" cy="10" rx="13" ry="4.5" fill="#1565c0"/>
     <rect x="17" y="7" width="12" height="4" rx="2" fill="#0d47a1"/>
     <path d="M10 10 L10 89 Q10 96 23 96 Q36 96 36 89 L36 10Z" fill="#1565c0"/>
     <rect x="10" y="38" width="26" height="32" fill="white" opacity=".92"/>
     <rect x="10" y="38" width="26" height="8" fill="#1976d2"/>
     <rect x="10" y="62" width="26" height="8" fill="#1976d2"/>
     <text x="23" y="51" text-anchor="middle" fill="#0d47a1" font-size="6" font-weight="bold" font-family="Arial">PEPSI</text>
     <text x="23" y="60" text-anchor="middle" fill="#1565c0" font-size="4.5" font-family="Arial">850ml</text>
     <path d="M12 14 Q14 10 17 9 L17 76 Q12 67 11 47Z" fill="rgba(255,255,255,0.15)"/>
     <ellipse cx="23" cy="93" rx="13" ry="3.5" fill="#0d47a1"/>
   </svg>`},

  {id:3,
   name:'Pepsi – 400ml',
   desc:'Pepsi cola · 400ml bottle · per crate',
   price:595,unit:'per crate',cat:'pepsi',
   color:'#e8f0ff',badge:'',badgeColor:'',
   svgIcon:`<svg width="40" height="82" viewBox="0 0 40 82" fill="none">
     <ellipse cx="20" cy="9" rx="11" ry="3.5" fill="#1565c0"/>
     <rect x="15" y="6" width="10" height="4" rx="2" fill="#0d47a1"/>
     <path d="M9 9 L9 73 Q9 79 20 79 Q31 79 31 73 L31 9Z" fill="#1976d2"/>
     <rect x="9" y="30" width="22" height="24" fill="white" opacity=".9"/>
     <rect x="9" y="30" width="22" height="6" fill="#1565c0"/>
     <rect x="9" y="48" width="22" height="6" fill="#1565c0"/>
     <text x="20" y="39" text-anchor="middle" fill="#0d47a1" font-size="5" font-weight="bold" font-family="Arial">PEPSI</text>
     <text x="20" y="46" text-anchor="middle" fill="#1565c0" font-size="4" font-family="Arial">400ml</text>
     <path d="M11 12 Q12 9 15 8 L15 52 Q10 46 10 32Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  {id:4,
   name:'Pepsi – 750ml',
   desc:'Pepsi cola · 750ml bottle · per crate',
   price:700,unit:'per crate',cat:'pepsi',
   color:'#dce8ff',badge:'',badgeColor:'',
   svgIcon:`<svg width="42" height="96" viewBox="0 0 42 96" fill="none">
     <ellipse cx="21" cy="9" rx="12" ry="3.5" fill="#1565c0"/>
     <rect x="15" y="6" width="12" height="4" rx="2" fill="#0d47a1"/>
     <path d="M9 9 L9 86 Q9 93 21 93 Q33 93 33 86 L33 9Z" fill="#1976d2"/>
     <rect x="9" y="35" width="24" height="28" fill="white" opacity=".9"/>
     <rect x="9" y="35" width="24" height="7" fill="#1565c0"/>
     <rect x="9" y="56" width="24" height="7" fill="#1565c0"/>
     <text x="21" y="46" text-anchor="middle" fill="#0d47a1" font-size="5" font-weight="bold" font-family="Arial">PEPSI</text>
     <text x="21" y="54" text-anchor="middle" fill="#1565c0" font-size="4" font-family="Arial">750ml</text>
     <path d="M11 13 Q13 9 16 8 L16 64 Q11 56 10 38Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  {id:5,
   name:'Pepsi – 1.25L',
   desc:'Pepsi cola · 1.25 litre bottle · per crate',
   price:680,unit:'per crate',cat:'pepsi',
   color:'#e3f2fd',badge:'Best Value',badgeColor:'#1565c0',
   svgIcon:`<svg width="46" height="106" viewBox="0 0 46 106" fill="none">
     <ellipse cx="23" cy="10" rx="13" ry="4" fill="#1565c0"/>
     <rect x="17" y="7" width="12" height="4" rx="2" fill="#0d47a1"/>
     <path d="M10 10 L10 95 Q10 102 23 102 Q36 102 36 95 L36 10Z" fill="#1976d2"/>
     <rect x="10" y="40" width="26" height="32" fill="white" opacity=".9"/>
     <rect x="10" y="40" width="26" height="7" fill="#1565c0"/>
     <rect x="10" y="65" width="26" height="7" fill="#1565c0"/>
     <text x="23" y="53" text-anchor="middle" fill="#0d47a1" font-size="5.5" font-weight="bold" font-family="Arial">PEPSI</text>
     <text x="23" y="62" text-anchor="middle" fill="#1565c0" font-size="4.5" font-family="Arial">1.25L</text>
     <path d="M12 14 Q14 10 17 9 L17 78 Q12 68 11 48Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  {id:6,
   name:'Pepsi – 2L',
   desc:'Pepsi cola · 2 litre bottle · per crate',
   price:700,unit:'per crate',cat:'pepsi',
   color:'#dce8ff',badge:'',badgeColor:'',
   svgIcon:`<svg width="50" height="114" viewBox="0 0 50 114" fill="none">
     <ellipse cx="25" cy="11" rx="14" ry="4.5" fill="#1565c0"/>
     <rect x="18" y="7" width="14" height="5" rx="2.5" fill="#0d47a1"/>
     <path d="M11 11 L11 102 Q11 110 25 110 Q39 110 39 102 L39 11Z" fill="#1976d2"/>
     <rect x="11" y="44" width="28" height="36" fill="white" opacity=".9"/>
     <rect x="11" y="44" width="28" height="8" fill="#1565c0"/>
     <rect x="11" y="72" width="28" height="8" fill="#1565c0"/>
     <text x="25" y="59" text-anchor="middle" fill="#0d47a1" font-size="6" font-weight="bold" font-family="Arial">PEPSI</text>
     <text x="25" y="68" text-anchor="middle" fill="#1565c0" font-size="5" font-family="Arial">2L</text>
     <path d="M13 15 Q15 11 19 10 L19 86 Q13 74 12 54Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  // ── MOUNTAIN DEW ──
  {id:7,
   name:'Mountain Dew – 400ml',
   desc:'Mountain Dew · 400ml bottle · per crate',
   price:595,unit:'per crate',cat:'pepsi',
   color:'#f9fbe7',badge:'',badgeColor:'',
   svgIcon:`<svg width="40" height="82" viewBox="0 0 40 82" fill="none">
     <ellipse cx="20" cy="9" rx="11" ry="3.5" fill="#558b2f"/>
     <rect x="15" y="6" width="10" height="4" rx="2" fill="#33691e"/>
     <path d="M9 9 L9 73 Q9 79 20 79 Q31 79 31 73 L31 9Z" fill="#7cb342"/>
     <rect x="9" y="30" width="22" height="24" fill="white" opacity=".9"/>
     <rect x="9" y="30" width="22" height="6" fill="#8bc34a"/>
     <rect x="9" y="48" width="22" height="6" fill="#8bc34a"/>
     <text x="20" y="39" text-anchor="middle" fill="#33691e" font-size="5" font-weight="bold" font-family="Arial">DEW</text>
     <text x="20" y="46" text-anchor="middle" fill="#558b2f" font-size="4" font-family="Arial">400ml</text>
     <path d="M11 12 Q12 9 15 8 L15 52 Q10 46 10 32Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  {id:8,
   name:'Mountain Dew – 750ml',
   desc:'Mountain Dew · 750ml bottle · per crate',
   price:700,unit:'per crate',cat:'pepsi',
   color:'#f0f4c3',badge:'',badgeColor:'',
   svgIcon:`<svg width="42" height="96" viewBox="0 0 42 96" fill="none">
     <ellipse cx="21" cy="9" rx="12" ry="3.5" fill="#558b2f"/>
     <rect x="15" y="6" width="12" height="4" rx="2" fill="#33691e"/>
     <path d="M9 9 L9 86 Q9 93 21 93 Q33 93 33 86 L33 9Z" fill="#7cb342"/>
     <rect x="9" y="35" width="24" height="28" fill="white" opacity=".9"/>
     <rect x="9" y="35" width="24" height="7" fill="#8bc34a"/>
     <rect x="9" y="56" width="24" height="7" fill="#8bc34a"/>
     <text x="21" y="46" text-anchor="middle" fill="#33691e" font-size="5" font-weight="bold" font-family="Arial">DEW</text>
     <text x="21" y="54" text-anchor="middle" fill="#558b2f" font-size="4" font-family="Arial">750ml</text>
     <path d="M11 13 Q13 9 16 8 L16 64 Q11 56 10 38Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  {id:9,
   name:'Mountain Dew – 1.25L',
   desc:'Mountain Dew · 1.25 litre · per crate',
   price:680,unit:'per crate',cat:'pepsi',
   color:'#f9fbe7',badge:'Best Value',badgeColor:'#558b2f',
   svgIcon:`<svg width="46" height="106" viewBox="0 0 46 106" fill="none">
     <ellipse cx="23" cy="10" rx="13" ry="4" fill="#558b2f"/>
     <rect x="17" y="7" width="12" height="4" rx="2" fill="#33691e"/>
     <path d="M10 10 L10 95 Q10 102 23 102 Q36 102 36 95 L36 10Z" fill="#7cb342"/>
     <rect x="10" y="40" width="26" height="32" fill="white" opacity=".9"/>
     <rect x="10" y="40" width="26" height="7" fill="#8bc34a"/>
     <rect x="10" y="65" width="26" height="7" fill="#8bc34a"/>
     <text x="23" y="53" text-anchor="middle" fill="#33691e" font-size="5.5" font-weight="bold" font-family="Arial">DEW</text>
     <text x="23" y="62" text-anchor="middle" fill="#558b2f" font-size="4.5" font-family="Arial">1.25L</text>
     <path d="M12 14 Q14 10 17 9 L17 78 Q12 68 11 48Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  {id:10,
   name:'Mountain Dew – 2L',
   desc:'Mountain Dew · 2 litre · per crate',
   price:700,unit:'per crate',cat:'pepsi',
   color:'#f0f4c3',badge:'',badgeColor:'',
   svgIcon:`<svg width="50" height="114" viewBox="0 0 50 114" fill="none">
     <ellipse cx="25" cy="11" rx="14" ry="4.5" fill="#558b2f"/>
     <rect x="18" y="7" width="14" height="5" rx="2.5" fill="#33691e"/>
     <path d="M11 11 L11 102 Q11 110 25 110 Q39 110 25 110 Q11 110 11 102Z" fill="#7cb342"/>
     <rect x="11" y="44" width="28" height="36" fill="white" opacity=".9"/>
     <rect x="11" y="44" width="28" height="8" fill="#8bc34a"/>
     <rect x="11" y="72" width="28" height="8" fill="#8bc34a"/>
     <text x="25" y="59" text-anchor="middle" fill="#33691e" font-size="6" font-weight="bold" font-family="Arial">DEW</text>
     <text x="25" y="68" text-anchor="middle" fill="#558b2f" font-size="5" font-family="Arial">2L</text>
     <path d="M13 15 Q15 11 19 10 L19 86 Q13 74 12 54Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  // ── MAAZA ──
  {id:11,
   name:'Maaza – 850ml',
   desc:'Mango fruit drink · 850ml · per crate',
   price:660,unit:'per crate',cat:'maaza',
   color:'#fff8e1',badge:'Popular',badgeColor:'#e65100',
   svgIcon:`<svg width="46" height="100" viewBox="0 0 46 100" fill="none">
     <ellipse cx="23" cy="10" rx="13" ry="4.5" fill="#f57c00"/>
     <rect x="17" y="7" width="12" height="4" rx="2" fill="#e65100"/>
     <path d="M10 10 L10 89 Q10 96 23 96 Q36 96 36 89 L36 10Z" fill="#ffb300"/>
     <rect x="10" y="38" width="26" height="32" fill="white" opacity=".92"/>
     <rect x="10" y="38" width="26" height="8" fill="#ff8f00"/>
     <rect x="10" y="62" width="26" height="8" fill="#ff8f00"/>
     <text x="23" y="51" text-anchor="middle" fill="#e65100" font-size="6" font-weight="bold" font-family="Arial">MAAZA</text>
     <text x="23" y="60" text-anchor="middle" fill="#f57c00" font-size="4.5" font-family="Arial">850ml</text>
     <ellipse cx="23" cy="25" rx="5" ry="4" fill="#ffcc02"/>
     <path d="M23 20 Q25 17 23 16 Q21 17 23 20" fill="#4caf50"/>
     <path d="M12 14 Q14 10 17 9 L17 76 Q12 67 11 47Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  {id:12,
   name:'Maaza – 250ml',
   desc:'Mango fruit drink · 250ml · per crate',
   price:530,unit:'per crate',cat:'maaza',
   color:'#fff8e1',badge:'',badgeColor:'',
   svgIcon:`<svg width="42" height="86" viewBox="0 0 42 86" fill="none">
     <ellipse cx="21" cy="9" rx="12" ry="4" fill="#f57c00"/>
     <rect x="15" y="6" width="12" height="4" rx="2" fill="#e65100"/>
     <path d="M9 9 L9 76 Q9 83 21 83 Q33 83 33 76 L33 9Z" fill="#ffb300"/>
     <rect x="9" y="30" width="24" height="28" fill="white" opacity=".92"/>
     <rect x="9" y="30" width="24" height="7" fill="#ff8f00"/>
     <rect x="9" y="51" width="24" height="7" fill="#ff8f00"/>
     <text x="21" y="41" text-anchor="middle" fill="#e65100" font-size="5.5" font-weight="bold" font-family="Arial">MAAZA</text>
     <text x="21" y="49" text-anchor="middle" fill="#f57c00" font-size="4.5" font-family="Arial">250ml</text>
     <ellipse cx="21" cy="22" rx="5" ry="4" fill="#ffcc02"/>
     <path d="M21 17 Q23 14 21 13 Q19 14 21 17" fill="#4caf50"/>
     <path d="M11 13 Q13 9 16 8 L16 56 Q10 48 10 33Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  // ── COCA-COLA BRANDS ──
  {id:13,
   name:'Coca-Cola – 250ml',
   desc:'Coca-Cola · 250ml bottle · per crate',
   price:520,unit:'per crate',cat:'coke',
   color:'#fce4ec',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="82" viewBox="0 0 44 82" fill="none">
     <ellipse cx="22" cy="10" rx="14" ry="4.5" fill="#e53935"/>
     <rect x="17" y="7" width="10" height="4" rx="2" fill="#b71c1c"/>
     <path d="M8 10 L8 72 Q8 80 22 80 Q36 80 36 72 L36 10Z" fill="#c62828"/>
     <rect x="8" y="32" width="28" height="26" fill="white" opacity=".92"/>
     <rect x="8" y="32" width="28" height="7" fill="#e53935"/>
     <rect x="8" y="51" width="28" height="7" fill="#e53935"/>
     <text x="22" y="43" text-anchor="middle" fill="#c62828" font-size="4.5" font-weight="bold" font-family="Arial">COLA</text>
     <text x="22" y="50" text-anchor="middle" fill="#e53935" font-size="4.5" font-family="Arial">250ml</text>
     <path d="M10 14 Q12 10 15 9 L15 56 Q11 49 10 36Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:14,
   name:'Thums Up – 250ml',
   desc:'Thums Up · 250ml bottle · per crate',
   price:520,unit:'per crate',cat:'coke',
   color:'#fce4ec',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="82" viewBox="0 0 44 82" fill="none">
     <ellipse cx="22" cy="10" rx="14" ry="4.5" fill="#b71c1c"/>
     <rect x="17" y="7" width="10" height="4" rx="2" fill="#7f0000"/>
     <path d="M8 10 L8 72 Q8 80 22 80 Q36 80 36 72 L36 10Z" fill="#c62828"/>
     <rect x="8" y="32" width="28" height="26" fill="white" opacity=".92"/>
     <rect x="8" y="32" width="28" height="7" fill="#b71c1c"/>
     <rect x="8" y="51" width="28" height="7" fill="#b71c1c"/>
     <text x="22" y="42" text-anchor="middle" fill="#7f0000" font-size="4" font-weight="bold" font-family="Arial">THUMS</text>
     <text x="22" y="49" text-anchor="middle" fill="#7f0000" font-size="4" font-family="Arial">UP 250ml</text>
     <path d="M10 14 Q12 10 15 9 L15 56 Q11 49 10 36Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:15,
   name:'Limca – 250ml',
   desc:'Limca lemon soda · 250ml · per crate',
   price:520,unit:'per crate',cat:'coke',
   color:'#f9fbe7',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="82" viewBox="0 0 44 82" fill="none">
     <ellipse cx="22" cy="10" rx="14" ry="4.5" fill="#afb42b"/>
     <rect x="17" y="7" width="10" height="4" rx="2" fill="#827717"/>
     <path d="M8 10 L8 72 Q8 80 22 80 Q36 80 36 72 L36 10Z" fill="#cddc39"/>
     <rect x="8" y="32" width="28" height="26" fill="white" opacity=".92"/>
     <rect x="8" y="32" width="28" height="7" fill="#afb42b"/>
     <rect x="8" y="51" width="28" height="7" fill="#afb42b"/>
     <text x="22" y="43" text-anchor="middle" fill="#827717" font-size="4.5" font-weight="bold" font-family="Arial">LIMCA</text>
     <text x="22" y="50" text-anchor="middle" fill="#afb42b" font-size="4.5" font-family="Arial">250ml</text>
     <path d="M10 14 Q12 10 15 9 L15 56 Q11 49 10 36Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  {id:16,
   name:'Sprite – 250ml',
   desc:'Sprite lemon lime · 250ml · per crate',
   price:520,unit:'per crate',cat:'coke',
   color:'#e8f5e9',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="82" viewBox="0 0 44 82" fill="none">
     <ellipse cx="22" cy="10" rx="14" ry="4.5" fill="#2e7d32"/>
     <rect x="17" y="7" width="10" height="4" rx="2" fill="#1b5e20"/>
     <path d="M8 10 L8 72 Q8 80 22 80 Q36 80 36 72 L36 10Z" fill="#43a047"/>
     <rect x="8" y="32" width="28" height="26" fill="white" opacity=".92"/>
     <rect x="8" y="32" width="28" height="7" fill="#2e7d32"/>
     <rect x="8" y="51" width="28" height="7" fill="#2e7d32"/>
     <text x="22" y="43" text-anchor="middle" fill="#1b5e20" font-size="4.5" font-weight="bold" font-family="Arial">SPRITE</text>
     <text x="22" y="50" text-anchor="middle" fill="#2e7d32" font-size="4.5" font-family="Arial">250ml</text>
     <path d="M10 14 Q12 10 15 9 L15 56 Q11 49 10 36Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  {id:17,
   name:'Coca-Cola – 750ml',
   desc:'Coca-Cola · 750ml bottle · per crate',
   price:700,unit:'per crate',cat:'coke',
   color:'#ffebee',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="96" viewBox="0 0 44 96" fill="none">
     <ellipse cx="22" cy="10" rx="13" ry="4" fill="#e53935"/>
     <rect x="17" y="7" width="10" height="4" rx="2" fill="#b71c1c"/>
     <path d="M9 10 L9 84 Q9 92 22 92 Q35 92 35 84 L35 10Z" fill="#c62828"/>
     <rect x="9" y="36" width="26" height="30" fill="white" opacity=".92"/>
     <rect x="9" y="36" width="26" height="7" fill="#e53935"/>
     <rect x="9" y="59" width="26" height="7" fill="#e53935"/>
     <text x="22" y="49" text-anchor="middle" fill="#c62828" font-size="4.5" font-weight="bold" font-family="Arial">COLA</text>
     <text x="22" y="57" text-anchor="middle" fill="#e53935" font-size="4.5" font-family="Arial">750ml</text>
     <path d="M11 14 Q13 10 16 9 L16 70 Q12 62 11 44Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:18,
   name:'Thums Up – 750ml',
   desc:'Thums Up · 750ml bottle · per crate',
   price:700,unit:'per crate',cat:'coke',
   color:'#ffebee',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="96" viewBox="0 0 44 96" fill="none">
     <ellipse cx="22" cy="10" rx="13" ry="4" fill="#b71c1c"/>
     <rect x="17" y="7" width="10" height="4" rx="2" fill="#7f0000"/>
     <path d="M9 10 L9 84 Q9 92 22 92 Q35 92 35 84 L35 10Z" fill="#c62828"/>
     <rect x="9" y="36" width="26" height="30" fill="white" opacity=".92"/>
     <rect x="9" y="36" width="26" height="7" fill="#b71c1c"/>
     <rect x="9" y="59" width="26" height="7" fill="#b71c1c"/>
     <text x="22" y="48" text-anchor="middle" fill="#7f0000" font-size="4" font-weight="bold" font-family="Arial">THUMS</text>
     <text x="22" y="57" text-anchor="middle" fill="#7f0000" font-size="4" font-family="Arial">UP 750ml</text>
     <path d="M11 14 Q13 10 16 9 L16 70 Q12 62 11 44Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:19,
   name:'Limca – 750ml',
   desc:'Limca lemon soda · 750ml · per crate',
   price:700,unit:'per crate',cat:'coke',
   color:'#f9fbe7',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="96" viewBox="0 0 44 96" fill="none">
     <ellipse cx="22" cy="10" rx="13" ry="4" fill="#afb42b"/>
     <rect x="17" y="7" width="10" height="4" rx="2" fill="#827717"/>
     <path d="M9 10 L9 84 Q9 92 22 92 Q35 92 35 84 L35 10Z" fill="#cddc39"/>
     <rect x="9" y="36" width="26" height="30" fill="white" opacity=".92"/>
     <rect x="9" y="36" width="26" height="7" fill="#afb42b"/>
     <rect x="9" y="59" width="26" height="7" fill="#afb42b"/>
     <text x="22" y="49" text-anchor="middle" fill="#827717" font-size="4.5" font-weight="bold" font-family="Arial">LIMCA</text>
     <text x="22" y="57" text-anchor="middle" fill="#afb42b" font-size="4.5" font-family="Arial">750ml</text>
     <path d="M11 14 Q13 10 16 9 L16 70 Q12 62 11 44Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  {id:20,
   name:'Sprite – 750ml',
   desc:'Sprite lemon lime · 750ml · per crate',
   price:700,unit:'per crate',cat:'coke',
   color:'#e8f5e9',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="96" viewBox="0 0 44 96" fill="none">
     <ellipse cx="22" cy="10" rx="13" ry="4" fill="#2e7d32"/>
     <rect x="17" y="7" width="10" height="4" rx="2" fill="#1b5e20"/>
     <path d="M9 10 L9 84 Q9 92 22 92 Q35 92 35 84 L35 10Z" fill="#43a047"/>
     <rect x="9" y="36" width="26" height="30" fill="white" opacity=".92"/>
     <rect x="9" y="36" width="26" height="7" fill="#2e7d32"/>
     <rect x="9" y="59" width="26" height="7" fill="#2e7d32"/>
     <text x="22" y="49" text-anchor="middle" fill="#1b5e20" font-size="4.5" font-weight="bold" font-family="Arial">SPRITE</text>
     <text x="22" y="57" text-anchor="middle" fill="#2e7d32" font-size="4.5" font-family="Arial">750ml</text>
     <path d="M11 14 Q13 10 16 9 L16 70 Q12 62 11 44Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  {id:21,
   name:'Coca-Cola – 1L',
   desc:'Coca-Cola · 1 litre bottle · per crate',
   price:620,unit:'per crate',cat:'coke',
   color:'#fce4ec',badge:'Popular',badgeColor:'#c62828',
   svgIcon:`<svg width="46" height="104" viewBox="0 0 46 104" fill="none">
     <ellipse cx="23" cy="10" rx="13" ry="4" fill="#e53935"/>
     <rect x="18" y="7" width="10" height="4" rx="2" fill="#b71c1c"/>
     <path d="M10 10 L10 92 Q10 100 23 100 Q36 100 36 92 L36 10Z" fill="#c62828"/>
     <rect x="10" y="40" width="26" height="34" fill="white" opacity=".92"/>
     <rect x="10" y="40" width="26" height="8" fill="#e53935"/>
     <rect x="10" y="66" width="26" height="8" fill="#e53935"/>
     <text x="23" y="55" text-anchor="middle" fill="#c62828" font-size="4.5" font-weight="bold" font-family="Arial">COLA</text>
     <text x="23" y="63" text-anchor="middle" fill="#e53935" font-size="4.5" font-family="Arial">1 LITRE</text>
     <path d="M12 14 Q14 10 17 9 L17 78 Q12 68 11 48Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:22,
   name:'Thums Up – 1L',
   desc:'Thums Up · 1 litre bottle · per crate',
   price:620,unit:'per crate',cat:'coke',
   color:'#fce4ec',badge:'',badgeColor:'',
   svgIcon:`<svg width="46" height="104" viewBox="0 0 46 104" fill="none">
     <ellipse cx="23" cy="10" rx="13" ry="4" fill="#b71c1c"/>
     <rect x="18" y="7" width="10" height="4" rx="2" fill="#7f0000"/>
     <path d="M10 10 L10 92 Q10 100 23 100 Q36 100 36 92 L36 10Z" fill="#c62828"/>
     <rect x="10" y="40" width="26" height="34" fill="white" opacity=".92"/>
     <rect x="10" y="40" width="26" height="8" fill="#b71c1c"/>
     <rect x="10" y="66" width="26" height="8" fill="#b71c1c"/>
     <text x="23" y="54" text-anchor="middle" fill="#7f0000" font-size="4" font-weight="bold" font-family="Arial">THUMS</text>
     <text x="23" y="63" text-anchor="middle" fill="#7f0000" font-size="4" font-family="Arial">UP 1L</text>
     <path d="M12 14 Q14 10 17 9 L17 78 Q12 68 11 48Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:23,
   name:'Limca – 1L',
   desc:'Limca lemon soda · 1 litre · per crate',
   price:620,unit:'per crate',cat:'coke',
   color:'#f9fbe7',badge:'',badgeColor:'',
   svgIcon:`<svg width="46" height="104" viewBox="0 0 46 104" fill="none">
     <ellipse cx="23" cy="10" rx="13" ry="4" fill="#afb42b"/>
     <rect x="18" y="7" width="10" height="4" rx="2" fill="#827717"/>
     <path d="M10 10 L10 92 Q10 100 23 100 Q36 100 36 92 L36 10Z" fill="#cddc39"/>
     <rect x="10" y="40" width="26" height="34" fill="white" opacity=".92"/>
     <rect x="10" y="40" width="26" height="8" fill="#afb42b"/>
     <rect x="10" y="66" width="26" height="8" fill="#afb42b"/>
     <text x="23" y="55" text-anchor="middle" fill="#827717" font-size="4.5" font-weight="bold" font-family="Arial">LIMCA</text>
     <text x="23" y="63" text-anchor="middle" fill="#afb42b" font-size="4.5" font-family="Arial">1 LITRE</text>
     <path d="M12 14 Q14 10 17 9 L17 78 Q12 68 11 48Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  {id:24,
   name:'Sprite – 1L',
   desc:'Sprite lemon lime · 1 litre · per crate',
   price:620,unit:'per crate',cat:'coke',
   color:'#e8f5e9',badge:'',badgeColor:'',
   svgIcon:`<svg width="46" height="104" viewBox="0 0 46 104" fill="none">
     <ellipse cx="23" cy="10" rx="13" ry="4" fill="#2e7d32"/>
     <rect x="18" y="7" width="10" height="4" rx="2" fill="#1b5e20"/>
     <path d="M10 10 L10 92 Q10 100 23 100 Q36 100 36 92 L36 10Z" fill="#43a047"/>
     <rect x="10" y="40" width="26" height="34" fill="white" opacity=".92"/>
     <rect x="10" y="40" width="26" height="8" fill="#2e7d32"/>
     <rect x="10" y="66" width="26" height="8" fill="#2e7d32"/>
     <text x="23" y="55" text-anchor="middle" fill="#1b5e20" font-size="4.5" font-weight="bold" font-family="Arial">SPRITE</text>
     <text x="23" y="63" text-anchor="middle" fill="#2e7d32" font-size="4.5" font-family="Arial">1 LITRE</text>
     <path d="M12 14 Q14 10 17 9 L17 78 Q12 68 11 48Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  {id:25,
   name:'Coca-Cola – 2L',
   desc:'Coca-Cola · 2 litre bottle · per crate',
   price:620,unit:'per crate',cat:'coke',
   color:'#ffebee',badge:'',badgeColor:'',
   svgIcon:`<svg width="52" height="114" viewBox="0 0 52 114" fill="none">
     <ellipse cx="26" cy="11" rx="15" ry="5" fill="#e53935"/>
     <rect x="20" y="7" width="12" height="5" rx="2.5" fill="#b71c1c"/>
     <path d="M11 11 L11 102 Q11 110 26 110 Q41 110 41 102 L41 11Z" fill="#c62828"/>
     <rect x="11" y="44" width="30" height="38" fill="white" opacity=".92"/>
     <rect x="11" y="44" width="30" height="9" fill="#e53935"/>
     <rect x="11" y="73" width="30" height="9" fill="#e53935"/>
     <text x="26" y="61" text-anchor="middle" fill="#c62828" font-size="5" font-weight="bold" font-family="Arial">COLA</text>
     <text x="26" y="70" text-anchor="middle" fill="#e53935" font-size="5" font-family="Arial">2 LITRE</text>
     <path d="M13 15 Q15 11 19 10 L19 88 Q13 76 12 55Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:26,
   name:'Thums Up – 2L',
   desc:'Thums Up · 2 litre bottle · per crate',
   price:620,unit:'per crate',cat:'coke',
   color:'#ffebee',badge:'',badgeColor:'',
   svgIcon:`<svg width="52" height="114" viewBox="0 0 52 114" fill="none">
     <ellipse cx="26" cy="11" rx="15" ry="5" fill="#b71c1c"/>
     <rect x="20" y="7" width="12" height="5" rx="2.5" fill="#7f0000"/>
     <path d="M11 11 L11 102 Q11 110 26 110 Q41 110 41 102 L41 11Z" fill="#c62828"/>
     <rect x="11" y="44" width="30" height="38" fill="white" opacity=".92"/>
     <rect x="11" y="44" width="30" height="9" fill="#b71c1c"/>
     <rect x="11" y="73" width="30" height="9" fill="#b71c1c"/>
     <text x="26" y="60" text-anchor="middle" fill="#7f0000" font-size="4.5" font-weight="bold" font-family="Arial">THUMS</text>
     <text x="26" y="70" text-anchor="middle" fill="#7f0000" font-size="4.5" font-family="Arial">UP 2L</text>
     <path d="M13 15 Q15 11 19 10 L19 88 Q13 76 12 55Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:27,
   name:'Limca – 2L',
   desc:'Limca lemon soda · 2 litre · per crate',
   price:620,unit:'per crate',cat:'coke',
   color:'#f9fbe7',badge:'',badgeColor:'',
   svgIcon:`<svg width="52" height="114" viewBox="0 0 52 114" fill="none">
     <ellipse cx="26" cy="11" rx="15" ry="5" fill="#afb42b"/>
     <rect x="20" y="7" width="12" height="5" rx="2.5" fill="#827717"/>
     <path d="M11 11 L11 102 Q11 110 26 110 Q41 110 41 102 L41 11Z" fill="#cddc39"/>
     <rect x="11" y="44" width="30" height="38" fill="white" opacity=".92"/>
     <rect x="11" y="44" width="30" height="9" fill="#afb42b"/>
     <rect x="11" y="73" width="30" height="9" fill="#afb42b"/>
     <text x="26" y="61" text-anchor="middle" fill="#827717" font-size="5" font-weight="bold" font-family="Arial">LIMCA</text>
     <text x="26" y="70" text-anchor="middle" fill="#afb42b" font-size="5" font-family="Arial">2 LITRE</text>
     <path d="M13 15 Q15 11 19 10 L19 88 Q13 76 12 55Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  {id:28,
   name:'Sprite – 2L',
   desc:'Sprite lemon lime · 2 litre · per crate',
   price:620,unit:'per crate',cat:'coke',
   color:'#e8f5e9',badge:'',badgeColor:'',
   svgIcon:`<svg width="52" height="114" viewBox="0 0 52 114" fill="none">
     <ellipse cx="26" cy="11" rx="15" ry="5" fill="#2e7d32"/>
     <rect x="20" y="7" width="12" height="5" rx="2.5" fill="#1b5e20"/>
     <path d="M11 11 L11 102 Q11 110 26 110 Q41 110 41 102 L41 11Z" fill="#43a047"/>
     <rect x="11" y="44" width="30" height="38" fill="white" opacity=".92"/>
     <rect x="11" y="44" width="30" height="9" fill="#2e7d32"/>
     <rect x="11" y="73" width="30" height="9" fill="#2e7d32"/>
     <text x="26" y="61" text-anchor="middle" fill="#1b5e20" font-size="5" font-weight="bold" font-family="Arial">SPRITE</text>
     <text x="26" y="70" text-anchor="middle" fill="#2e7d32" font-size="5" font-family="Arial">2 LITRE</text>
     <path d="M13 15 Q15 11 19 10 L19 88 Q13 76 12 55Z" fill="rgba(255,255,255,0.18)"/>
   </svg>`},

  // ── SPECIAL ──
  {id:29,
   name:'Nimbu Pani',
   desc:'Fresh lemon drink · chilled · per crate',
   price:595,unit:'per crate',cat:'special',
   color:'#f9fbe7',badge:'',badgeColor:'',
   svgIcon:`<svg width="44" height="90" viewBox="0 0 44 90" fill="none">
     <rect x="15" y="1" width="14" height="9" rx="3.5" fill="#afb42b"/>
     <rect x="13" y="8" width="18" height="6" rx="2" fill="#9e9d24"/>
     <path d="M13 14 Q9 22 8 30 L36 30 Q35 22 31 14Z" fill="#f9fbe7"/>
     <path d="M8 30 Q4 41 4 54 L4 76 Q4 88 22 88 Q40 88 40 76 L40 54 Q40 41 36 30Z" fill="#f9fbe7"/>
     <rect x="6" y="46" width="30" height="24" rx="5" fill="#cddc39"/>
     <rect x="6" y="46" width="30" height="7" rx="5 5 0 0" fill="#afb42b"/>
     <rect x="6" y="63" width="30" height="7" rx="0 0 5 5" fill="#afb42b"/>
     <text x="22" y="57" text-anchor="middle" fill="white" font-size="5" font-weight="bold" font-family="Arial">NIMBU</text>
     <text x="22" y="64" text-anchor="middle" fill="rgba(255,255,255,0.9)" font-size="4.5" font-family="Arial">PANI</text>
     <circle cx="22" cy="36" r="5" fill="#ffee58" opacity=".8"/>
     <path d="M10 38 Q12 32 16 30 L16 72 Q11 65 10 51Z" fill="rgba(255,255,255,0.2)"/>
   </svg>`},

  {id:30,
   name:'Sting',
   desc:'Energy drink · bold & strong · per crate',
   price:525,unit:'per crate',cat:'special',
   color:'#fce4ec',badge:'Energy',badgeColor:'#880e4f',
   svgIcon:`<svg width="42" height="90" viewBox="0 0 42 90" fill="none">
     <ellipse cx="21" cy="9" rx="12" ry="4" fill="#880e4f"/>
     <rect x="15" y="6" width="12" height="4" rx="2" fill="#560027"/>
     <path d="M9 9 L9 80 Q9 87 21 87 Q33 87 33 80 L33 9Z" fill="#ad1457"/>
     <rect x="9" y="32" width="24" height="28" fill="white" opacity=".92"/>
     <rect x="9" y="32" width="24" height="7" fill="#c2185b"/>
     <rect x="9" y="53" width="24" height="7" fill="#c2185b"/>
     <text x="21" y="42" text-anchor="middle" fill="#880e4f" font-size="7" font-weight="bold" font-family="Arial">STING</text>
     <text x="21" y="51" text-anchor="middle" fill="#ad1457" font-size="4.5" font-family="Arial">ENERGY</text>
     <path d="M24 19 L19 27 L23 27 L18 36 L26 25 L22 25Z" fill="#ffee58" opacity=".9"/>
     <path d="M11 13 Q13 9 16 8 L16 58 Q10 50 10 34Z" fill="rgba(255,255,255,0.12)"/>
   </svg>`},

  {id:31,
   name:'Kesar Badam',
   desc:'Rich saffron & almond drink · per crate',
   price:525,unit:'per crate',cat:'special',
   color:'#fff3e0',badge:'',badgeColor:'',
   svgIcon:`<svg width="46" height="96" viewBox="0 0 46 96" fill="none">
     <rect x="16" y="1" width="14" height="9" rx="3.5" fill="#e65100"/>
     <rect x="14" y="8" width="18" height="6" rx="2" fill="#bf360c"/>
     <path d="M14 14 Q10 22 9 31 L37 31 Q36 22 32 14Z" fill="#fff8e1"/>
     <path d="M9 31 Q5 42 5 56 L5 80 Q5 92 23 92 Q41 92 41 80 L41 56 Q41 42 37 31Z" fill="#fff8e1"/>
     <rect x="7" y="48" width="32" height="26" rx="5" fill="#ff9800"/>
     <rect x="7" y="48" width="32" height="8" rx="5 5 0 0" fill="#e65100"/>
     <rect x="7" y="66" width="32" height="8" rx="0 0 5 5" fill="#e65100"/>
     <text x="23" y="59" text-anchor="middle" fill="white" font-size="5" font-weight="bold" font-family="Arial">KESAR</text>
     <text x="23" y="67" text-anchor="middle" fill="rgba(255,255,255,0.9)" font-size="4.5" font-family="Arial">BADAM</text>
     <circle cx="23" cy="40" r="5" fill="#ffb300" opacity=".7"/>
     <path d="M11 38 Q13 32 17 30 L17 74 Q12 68 11 54Z" fill="rgba(255,255,255,0.15)"/>
   </svg>`},
];


// ── CART STATE ──
let cart = {};

// ── PAGE NAV ──
function goPage(name){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.bnav-item').forEach(b=>b.classList.remove('active'));
  document.getElementById('pg-'+name).classList.add('active');
  document.getElementById('nav-'+name).classList.add('active');
  if(name==='catalog') renderCatalog('all');
  if(name==='cart') renderCart();
  if(name==='order') renderOrderForm();
}

// ── CATALOG ──
let currentCat = 'all';
function filterCat(cat, el){
  currentCat = cat;
  document.querySelectorAll('.ctab').forEach(t=>t.classList.remove('active'));
  el.classList.add('active');
  renderCatalog(cat);
}
function renderCatalog(cat){
  const grid = document.getElementById('prodGrid');
  const items = cat==='all' ? products : products.filter(p=>p.cat===cat);
  grid.innerHTML = items.map(p=>{
    const q = cart[p.id]||0;
    return `<div class="prod-card">
      <div class="prod-img" style="background:${p.color};">
        ${p.badge?`<div class="prod-badge" style="background:${p.badgeColor};">${p.badge}</div>`:''}
        ${p.svgIcon}
      </div>
      <div class="prod-info">
        <div class="prod-name">${p.name}</div>
        <div class="prod-desc">${p.desc}</div>
        <div class="prod-footer">
          <div class="prod-price">₹${p.price}<span> / ${p.unit}</span></div>
          ${q===0
            ? `<button class="add-btn" onclick="addToCart(${p.id})"><svg viewBox="0 0 24 24"><path d="M12 5v14M5 12h14"/></svg></button>`
            : `<div class="qty-ctrl">
                <button class="qty-btn" onclick="changeQty(${p.id},-1)">−</button>
                <span class="qty-num">${q}</span>
                <button class="qty-btn" onclick="changeQty(${p.id},1)">+</button>
               </div>`
          }
        </div>
      </div>
    </div>`;
  }).join('');
}

function addToCart(id){ cart[id]=1; updateBadge(); renderCatalog(currentCat); }
function changeQty(id,delta){
  cart[id] = Math.max(0,(cart[id]||0)+delta);
  if(cart[id]===0) delete cart[id];
  updateBadge(); renderCatalog(currentCat);
}
function updateBadge(){
  const total = Object.values(cart).reduce((a,b)=>a+b,0);
  const badge = document.getElementById('cartBadge');
  badge.textContent = total;
  total>0 ? badge.classList.add('show') : badge.classList.remove('show');
}

// ── CART ──
function renderCart(){
  const items = Object.keys(cart);
  const empty = document.getElementById('cartEmpty');
  const itemsEl = document.getElementById('cartItems');
  const sumEl = document.getElementById('cartSummary');
  const subEl = document.getElementById('csSubtotal');
  const totEl = document.getElementById('csTotal');
  const subTitle = document.getElementById('cartSubtitle');
  if(items.length===0){
    empty.style.display='flex'; itemsEl.innerHTML=''; sumEl.style.display='none';
    subTitle.textContent='0 items selected'; return;
  }
  empty.style.display='none'; sumEl.style.display='block';
  let total=0, count=0;
  itemsEl.innerHTML = items.map(id=>{
    const p = products.find(x=>x.id==id);
    const q = cart[id]; total+=p.price*q; count+=q;
    return `<div class="cart-item">
      <div class="ci-img">${p.svgIcon.replace(/width="\d+" height="\d+"/, 'width="36" height="36"')}</div>
      <div class="ci-info">
        <div class="ci-name">${p.name}</div>
        <div class="ci-price">₹${p.price} × ${q} = ₹${p.price*q}</div>
        <div class="ci-qty">
          <button class="qty-btn" onclick="cartChangeQty(${id},-1)">−</button>
          <span class="qty-num">${q}</span>
          <button class="qty-btn" onclick="cartChangeQty(${id},1)">+</button>
          <button class="ci-del" onclick="cartRemove(${id})">🗑️</button>
        </div>
      </div>
    </div>`;
  }).join('');
  subEl.textContent='₹'+total; totEl.textContent='₹'+total;
  subTitle.textContent=count+' item'+(count!==1?'s':'')+' · ₹'+total;
}
function cartChangeQty(id,d){ changeQty(id,d); renderCart(); }
function cartRemove(id){ delete cart[id]; updateBadge(); renderCart(); }

// ── OWNER WHATSAPP NUMBER ──
// Change this to the owner's WhatsApp number (with country code, no + or spaces)
const OWNER_WA_NUMBER = '918929311923';

// ── ORDER FORM ──
function goToOrder(){ goPage('order'); }
function renderOrderForm(){
  const items = Object.keys(cart);
  const sumEl = document.getElementById('oSummary');
  const totEl = document.getElementById('oTotal');
  let total=0;
  sumEl.innerHTML = items.map(id=>{
    const p=products.find(x=>x.id==id); const q=cart[id]; total+=p.price*q;
    return `<div class="oip-item"><span class="oip-name">${p.emoji} ${p.name}</span><span class="oip-qty">×${q}</span><span class="oip-price">₹${p.price*q}</span></div>`;
  }).join('') || '<div style="font-size:11px;color:var(--muted);font-weight:600;padding:8px;">No items in cart. Add items from Products tab.</div>';
  totEl.textContent='₹'+total;
}

// Store the current order URL so it never goes stale
let _pendingOrderURL = '';
let _pendingOwnerURL = '';

function submitOrder(){
  const name     = document.getElementById('fName').value.trim();
  const phone    = document.getElementById('fPhone').value.trim();
  const phone2   = document.getElementById('fPhone2').value.trim();
  const addr     = document.getElementById('fAddr').value.trim();
  const city     = document.getElementById('fCity').value.trim();
  const pin      = document.getElementById('fPin').value.trim();
  const landmark = document.getElementById('fLandmark').value.trim();
  const timeEl   = document.getElementById('fTime');
  const typeEl   = document.getElementById('fOrderType');
  const note     = document.getElementById('fNote').value.trim();

  if(!name)                         { alert('Please enter your full name.');return; }
  if(!phone || phone.length!==10)   { alert('Please enter a valid 10-digit mobile number.');return; }
  if(!addr)                         { alert('Please enter your delivery address.');return; }
  if(!city)                         { alert('Please enter your city.');return; }
  if(!pin || pin.length!==6)        { alert('Please enter a valid 6-digit pincode.');return; }
  if(Object.keys(cart).length===0)  { alert('Your cart is empty! Please add items first.');return; }

  const itemLines = Object.keys(cart).map(id => {
    const p = products.find(x => x.id == id);
    return '• ' + p.name + ' ×' + cart[id] + ' = Rs.' + (p.price * cart[id]);
  }).join('\n');

  const total = Object.keys(cart).reduce((s,id) => {
    const p = products.find(x => x.id == id);
    return s + p.price * cart[id];
  }, 0);

  const timeLabel = timeEl.options[timeEl.selectedIndex].text;
  const typeLabel = typeEl.options[typeEl.selectedIndex].text;
  const orderTime = new Date().toLocaleString('en-IN',{day:'2-digit',month:'short',year:'numeric',hour:'2-digit',minute:'2-digit'});

  // Message sent TO OWNER (you get this on your WhatsApp)
  const ownerLines = [
    '🔔 *NEW ORDER RECEIVED!*',
    '─────────────────────',
    '👤 *Customer:* ' + name,
    '📞 *Mobile:* ' + phone,
    phone2 ? '📞 *Alt:* ' + phone2 : null,
    '📍 *Address:* ' + addr + ', ' + city + ' - ' + pin,
    landmark ? '🗺️ *Landmark:* ' + landmark : null,
    '⏰ *Delivery Time:* ' + timeLabel,
    '📦 *Order Type:* ' + typeLabel,
    '─────────────────────',
    '🧾 *Items:*',
    itemLines,
    '─────────────────────',
    '💰 *TOTAL: Rs.' + total + '*',
    note ? '📝 *Note:* ' + note : null,
    '🕐 *Ordered at:* ' + orderTime
  ].filter(l => l !== null).join('\n');

  // Message sent BY CUSTOMER confirming their order
  const customerLines = [
    '🛒 *Order from Prisha Enterprise Supplies*',
    '',
    '👤 *Name:* ' + name,
    '📞 *Mobile:* ' + phone,
    phone2 ? '📞 *Alt Mobile:* ' + phone2 : null,
    '📍 *Address:* ' + addr,
    '🏙️ *City:* ' + city + ' - ' + pin,
    landmark ? '🗺️ *Landmark:* ' + landmark : null,
    '⏰ *Delivery:* ' + timeLabel,
    '📦 *Order Type:* ' + typeLabel,
    '',
    '🧾 *Items Ordered:*',
    itemLines,
    '',
    '💰 *Grand Total: Rs.' + total + '*',
    note ? '📝 *Note:* ' + note : null,
    '',
    '✅ Please confirm this order. Thank you!'
  ].filter(l => l !== null).join('\n');

  // Build URLs fresh — store in module-level variables (never stale)
  _pendingOrderURL = 'https://wa.me/' + OWNER_WA_NUMBER + '?text=' + encodeURIComponent(ownerLines);
  _pendingOwnerURL = 'https://wa.me/' + OWNER_WA_NUMBER + '?text=' + encodeURIComponent(customerLines);

  document.getElementById('successMsg').textContent =
    'Order ready! Total Rs.' + total + '. Tap "Send Order on WhatsApp" — your order will go to ' + name + ' and the owner gets notified too!';

  document.getElementById('successOverlay').classList.add('show');
}

// Called when user taps "Send Order on WhatsApp" button
function sendOrderOnWhatsApp(e){
  e.preventDefault();
  if(!_pendingOrderURL){ return; }
  // Open WhatsApp with the owner-notification message
  window.location.href = _pendingOrderURL;
}

function closeSuccess(){
  document.getElementById('successOverlay').classList.remove('show');
  // Clear form fields
  ['fName','fPhone','fPhone2','fAddr','fCity','fPin','fLandmark','fNote'].forEach(function(id){
    var el = document.getElementById(id); if(el) el.value='';
  });
  // Clear cart and go home
  cart={}; _pendingOrderURL=''; _pendingOwnerURL='';
  updateBadge(); goPage('home');
}

// Init catalog
renderCatalog('all');
</script>
</body>
</html>
