<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Culture Hors Sol BF – Formation</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700;900&family=Inter:wght@300;400;500;600&family=Space+Mono:wght@400;700&display=swap');
:root {
  --terre:#C4682A;--savane:#8B6914;--vert:#3A7D44;--vert-c:#6AAF6E;
  --ciel:#E8D5A3;--nuit:#1A1209;--sable:#F5EDD6;--blanc:#FAFAF5;
  --gris:#2C2416;--err:#C0392B;--ok:#27AE60;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{background:var(--blanc);color:var(--gris);font-family:'Inter',sans-serif;font-size:16px;line-height:1.7}
/* ─── SCREENS ─── */
.screen{display:none;min-height:100vh}
.screen.active{display:block}
/* ─── AUTH ─── */
#screen-auth{background:var(--nuit);display:flex;align-items:center;justify-content:center;padding:2rem}
.auth-box{background:rgba(255,255,255,0.04);border:1px solid rgba(255,255,255,0.1);padding:3rem 2.5rem;width:100%;max-width:420px}
.auth-logo{font-family:'Playfair Display',serif;font-size:1.6rem;color:var(--sable);margin-bottom:0.25rem}
.auth-sub{font-family:'Space Mono',monospace;font-size:0.65rem;color:var(--vert-c);letter-spacing:0.15em;text-transform:uppercase;margin-bottom:2rem}
.auth-tabs{display:flex;gap:0;margin-bottom:2rem;border-bottom:1px solid rgba(255,255,255,0.1)}
.auth-tab{background:none;border:none;color:rgba(229,213,163,0.4);font-family:'Space Mono',monospace;font-size:0.65rem;letter-spacing:0.1em;text-transform:uppercase;padding:0.6rem 1.2rem;cursor:pointer;border-bottom:2px solid transparent;transition:all .2s}
.auth-tab.active{color:var(--vert-c);border-bottom-color:var(--vert-c)}
.auth-form{display:none}
.auth-form.active{display:block}
.field{margin-bottom:1.25rem}
.field label{display:block;font-family:'Space Mono',monospace;font-size:0.6rem;color:var(--ciel);letter-spacing:0.1em;text-transform:uppercase;margin-bottom:0.4rem;opacity:.7}
.field input,.field select{width:100%;background:rgba(255,255,255,0.06);border:1px solid rgba(255,255,255,0.12);color:var(--sable);padding:.75rem 1rem;font-family:'Inter',sans-serif;font-size:.9rem;outline:none;transition:border-color .2s}
.field input:focus,.field select:focus{border-color:var(--vert-c)}
.field input::placeholder{color:rgba(229,213,163,0.3)}
.field select option{background:#2a1f0a;color:var(--sable)}
.btn{display:inline-block;padding:.8rem 1.8rem;font-family:'Space Mono',monospace;font-size:.7rem;letter-spacing:.1em;text-transform:uppercase;cursor:pointer;border:none;transition:all .2s}
.btn-terre{background:var(--terre);color:#fff}
.btn-terre:hover{background:#a8531e}
.btn-vert{background:var(--vert);color:#fff}
.btn-vert:hover{background:#2d6435}
.btn-outline{background:transparent;color:var(--ciel);border:1px solid rgba(229,213,163,.3)}
.btn-outline:hover{border-color:var(--vert-c);color:var(--vert-c)}
.btn-full{width:100%;text-align:center}
.msg{padding:.6rem 1rem;font-size:.82rem;margin-bottom:1rem;display:none}
.msg.show{display:block}
.msg-err{background:rgba(192,57,43,.15);color:#e07070;border-left:3px solid var(--err)}
.msg-ok{background:rgba(39,174,96,.15);color:#6dd99c;border-left:3px solid var(--ok)}
/* ─── DASHBOARD ─── */
#screen-dashboard{background:var(--blanc)}
/* sidebar */
.app-layout{display:grid;grid-template-columns:260px 1fr;min-height:100vh}
.sidebar{background:var(--nuit);display:flex;flex-direction:column;position:sticky;top:0;height:100vh;overflow-y:auto}
.sidebar-brand{padding:1.5rem 1.5rem 1rem;border-bottom:1px solid rgba(255,255,255,.06)}
.sidebar-brand h2{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--sable)}
.sidebar-brand p{font-family:'Space Mono',monospace;font-size:.55rem;color:var(--vert-c);letter-spacing:.1em;text-transform:uppercase;margin-top:.2rem}
.user-card{padding:1rem 1.5rem;background:rgba(255,255,255,.03);border-bottom:1px solid rgba(255,255,255,.06);display:flex;align-items:center;gap:.75rem}
.user-avatar{width:36px;height:36px;border-radius:50%;background:var(--terre);display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:1rem;color:#fff;flex-shrink:0}
.user-info{flex:1;min-width:0}
.user-name{font-size:.85rem;color:var(--ciel);font-weight:500;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.user-role{font-family:'Space Mono',monospace;font-size:.55rem;color:rgba(229,213,163,.4);letter-spacing:.08em;text-transform:uppercase}
.sidebar-nav{flex:1;padding:1rem 0}
.nav-section{font-family:'Space Mono',monospace;font-size:.55rem;color:rgba(229,213,163,.3);letter-spacing:.12em;text-transform:uppercase;padding:.5rem 1.5rem;margin-top:.5rem}
.nav-item{display:flex;align-items:center;gap:.75rem;padding:.65rem 1.5rem;color:rgba(229,213,163,.5);font-size:.88rem;cursor:pointer;transition:all .2s;border-left:2px solid transparent}
.nav-item:hover{color:var(--ciel);background:rgba(255,255,255,.03)}
.nav-item.active{color:var(--vert-c);background:rgba(106,175,110,.06);border-left-color:var(--vert-c)}
.nav-item .icon{font-size:1rem;flex-shrink:0}
.sidebar-footer{padding:1rem 1.5rem;border-top:1px solid rgba(255,255,255,.06)}
.logout-btn{width:100%;background:transparent;border:1px solid rgba(192,57,43,.3);color:rgba(192,57,43,.7);font-family:'Space Mono',monospace;font-size:.6rem;letter-spacing:.08em;text-transform:uppercase;padding:.5rem;cursor:pointer;transition:all .2s}
.logout-btn:hover{background:rgba(192,57,43,.1);color:#e07070;border-color:rgba(192,57,43,.6)}
/* main content */
.main-content{background:var(--blanc);overflow-y:auto}
.page{display:none;padding:2.5rem}
.page.active{display:block}
.page-header{margin-bottom:2rem;padding-bottom:1.5rem;border-bottom:1px solid #eee}
.page-eyebrow{font-family:'Space Mono',monospace;font-size:.65rem;color:var(--terre);letter-spacing:.15em;text-transform:uppercase;margin-bottom:.5rem}
.page-title{font-family:'Playfair Display',serif;font-size:2rem;color:var(--nuit)}
/* ─── HOME PAGE ─── */
.welcome-banner{background:var(--nuit);padding:2rem 2.5rem;margin-bottom:2rem;display:grid;grid-template-columns:1fr auto;align-items:center;gap:2rem}
.welcome-banner h3{font-family:'Playfair Display',serif;font-size:1.4rem;color:var(--sable);margin-bottom:.25rem}
.welcome-banner p{font-size:.88rem;color:rgba(229,213,163,.6)}
.progress-ring-wrap{text-align:center}
.progress-ring-wrap svg{transform:rotate(-90deg)}
.ring-text{font-family:'Playfair Display',serif;font-size:1.4rem;color:var(--vert-c);fill:var(--vert-c)}
.ring-label{font-family:'Space Mono',monospace;font-size:.55rem;color:rgba(229,213,163,.5);fill:rgba(229,213,163,.5);text-transform:uppercase;letter-spacing:.08em}
.stats-row{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem;margin-bottom:2rem}
.stat-card{background:#fff;border:1px solid #eee;padding:1.25rem;border-top:3px solid var(--terre)}
.stat-card .num{font-family:'Playfair Display',serif;font-size:1.8rem;color:var(--terre);line-height:1}
.stat-card .lbl{font-family:'Space Mono',monospace;font-size:.6rem;color:#999;letter-spacing:.08em;text-transform:uppercase;margin-top:.25rem}
.section-label{font-family:'Space Mono',monospace;font-size:.65rem;color:var(--terre);letter-spacing:.15em;text-transform:uppercase;margin-bottom:1rem}
.modules-mini{display:grid;grid-template-columns:1fr 1fr;gap:.75rem;margin-bottom:2rem}
.mod-mini{background:#fff;border:1px solid #eee;padding:1.25rem;cursor:pointer;transition:all .2s;border-left:3px solid #eee}
.mod-mini:hover{border-left-color:var(--vert);transform:translateX(3px)}
.mod-mini.done{border-left-color:var(--ok)}
.mod-mini.active-mod{border-left-color:var(--terre)}
.mod-mini-head{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:.4rem}
.mod-mini-title{font-family:'Playfair Display',serif;font-size:.95rem;color:var(--nuit)}
.mod-mini-badge{font-family:'Space Mono',monospace;font-size:.55rem;padding:.15rem .4rem;text-transform:uppercase;letter-spacing:.06em}
.badge-done{background:rgba(39,174,96,.12);color:var(--ok)}
.badge-active{background:rgba(196,104,42,.12);color:var(--terre)}
.badge-locked{background:rgba(0,0,0,.06);color:#aaa}
.mod-mini-progress{height:3px;background:#eee;margin-top:.5rem}
.mod-mini-progress-bar{height:100%;background:var(--vert);transition:width .4s}
/* ─── MODULES PAGE ─── */
.modules-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:1.25rem}
.mod-card{background:#fff;border:1px solid #eee;padding:1.75rem;cursor:pointer;transition:all .2s;position:relative;overflow:hidden}
.mod-card::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:var(--vert)}
.mod-card.locked::before{background:#ddd}
.mod-card.done::before{background:var(--ok)}
.mod-card:hover:not(.locked){transform:translateY(-3px);box-shadow:0 8px 30px rgba(0,0,0,.08)}
.mod-card.locked{opacity:.65;cursor:not-allowed}
.mod-card-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:.75rem}
.mod-num{font-family:'Space Mono',monospace;font-size:.6rem;color:var(--vert);letter-spacing:.1em;text-transform:uppercase}
.mod-status-icon{font-size:1.1rem}
.mod-title{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--nuit);margin-bottom:.5rem;line-height:1.3}
.mod-desc{font-size:.82rem;color:#6a5a40;line-height:1.5;margin-bottom:1rem}
.mod-meta{display:flex;gap:1rem;font-family:'Space Mono',monospace;font-size:.6rem;color:#aaa;letter-spacing:.06em;text-transform:uppercase}
.mod-progress-bar-wrap{height:4px;background:#f0f0f0;margin-top:1rem}
.mod-progress-bar{height:100%;background:var(--vert);transition:width .5s}
/* ─── LESSON VIEW ─── */
#screen-lesson{background:var(--blanc)}
.lesson-layout{display:grid;grid-template-columns:300px 1fr;min-height:100vh}
.lesson-sidebar{background:var(--nuit);padding:1.5rem;overflow-y:auto;position:sticky;top:0;height:100vh}
.lesson-sidebar h3{font-family:'Playfair Display',serif;font-size:1rem;color:var(--sable);margin-bottom:1rem;padding-bottom:.75rem;border-bottom:1px solid rgba(255,255,255,.08)}
.lesson-list-item{display:flex;align-items:center;gap:.6rem;padding:.6rem .75rem;cursor:pointer;border-radius:2px;transition:background .2s;margin-bottom:.25rem}
.lesson-list-item:hover{background:rgba(255,255,255,.04)}
.lesson-list-item.active-lesson{background:rgba(106,175,110,.1);border-left:2px solid var(--vert-c)}
.lesson-list-item.done-lesson .l-icon{color:var(--ok)}
.l-icon{font-size:.9rem;flex-shrink:0}
.l-title{font-size:.82rem;color:rgba(229,213,163,.65);line-height:1.3}
.lesson-list-item.active-lesson .l-title{color:var(--vert-c)}
.lesson-main{padding:2.5rem;max-width:800px}
.lesson-header{margin-bottom:2rem}
.lesson-mod-label{font-family:'Space Mono',monospace;font-size:.6rem;color:var(--terre);letter-spacing:.12em;text-transform:uppercase;margin-bottom:.5rem}
.lesson-title{font-family:'Playfair Display',serif;font-size:1.8rem;color:var(--nuit);margin-bottom:.75rem}
.lesson-meta{display:flex;gap:1.5rem;font-family:'Space Mono',monospace;font-size:.6rem;color:#aaa;letter-spacing:.06em;text-transform:uppercase}
.video-placeholder{background:var(--nuit);aspect-ratio:16/9;display:flex;flex-direction:column;align-items:center;justify-content:center;margin-bottom:2rem;position:relative;overflow:hidden}
.video-placeholder::before{content:'';position:absolute;inset:0;background:radial-gradient(ellipse at center, rgba(58,125,68,.15) 0%, transparent 70%)}
.play-btn{width:72px;height:72px;border-radius:50%;background:rgba(196,104,42,.9);border:none;font-size:1.8rem;cursor:pointer;transition:transform .2s;display:flex;align-items:center;justify-content:center;color:#fff;position:relative;z-index:1}
.play-btn:hover{transform:scale(1.08)}
.video-label{font-family:'Space Mono',monospace;font-size:.6rem;color:rgba(229,213,163,.4);letter-spacing:.1em;text-transform:uppercase;margin-top:1rem;position:relative;z-index:1}
.lesson-body{font-size:.95rem;color:#3a2e1e;line-height:1.8;margin-bottom:2rem}
.lesson-body h4{font-family:'Playfair Display',serif;font-size:1.2rem;color:var(--nuit);margin:1.5rem 0 .5rem}
.lesson-body p{margin-bottom:1rem}
.lesson-body ul{margin:.5rem 0 1rem 1.2rem}
.lesson-body li{margin-bottom:.3rem}
.info-box{background:rgba(58,125,68,.06);border-left:3px solid var(--vert);padding:1rem 1.25rem;margin:1.5rem 0;font-size:.88rem;color:#3a5a3a}
.info-box strong{color:var(--vert)}
.lesson-nav{display:flex;justify-content:space-between;align-items:center;padding-top:1.5rem;border-top:1px solid #eee}
.mark-done-btn{background:var(--vert);color:#fff;border:none;padding:.75rem 2rem;font-family:'Space Mono',monospace;font-size:.7rem;letter-spacing:.1em;text-transform:uppercase;cursor:pointer;transition:background .2s}
.mark-done-btn:hover{background:#2d6435}
.mark-done-btn.already-done{background:var(--ok);cursor:default}
/* ─── QUIZ PAGE ─── */
.quiz-container{max-width:680px}
.quiz-progress-bar{height:5px;background:#eee;margin-bottom:2rem}
.quiz-progress-fill{height:100%;background:var(--terre);transition:width .3s}
.question-card{background:#fff;border:1px solid #eee;padding:2rem;margin-bottom:1.5rem}
.question-num{font-family:'Space Mono',monospace;font-size:.6rem;color:var(--terre);letter-spacing:.12em;text-transform:uppercase;margin-bottom:.75rem}
.question-text{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--nuit);margin-bottom:1.25rem;line-height:1.4}
.options{display:grid;gap:.6rem}
.option-btn{background:var(--blanc);border:1.5px solid #e0e0e0;padding:.85rem 1.2rem;text-align:left;font-family:'Inter',sans-serif;font-size:.88rem;color:var(--gris);cursor:pointer;transition:all .2s;display:flex;align-items:center;gap:.75rem}
.option-btn:hover{border-color:var(--vert);background:rgba(58,125,68,.04)}
.option-btn.selected{border-color:var(--terre);background:rgba(196,104,42,.06);color:var(--terre)}
.option-btn.correct{border-color:var(--ok);background:rgba(39,174,96,.08);color:var(--ok)}
.option-btn.wrong{border-color:var(--err);background:rgba(192,57,43,.08);color:var(--err)}
.option-letter{width:24px;height:24px;border-radius:50%;background:#f0f0f0;display:flex;align-items:center;justify-content:center;font-family:'Space Mono',monospace;font-size:.65rem;font-weight:700;flex-shrink:0}
.option-btn.selected .option-letter{background:var(--terre);color:#fff}
.option-btn.correct .option-letter{background:var(--ok);color:#fff}
.option-btn.wrong .option-letter{background:var(--err);color:#fff}
.explanation{padding:1rem 1.25rem;font-size:.85rem;margin-top:.5rem;display:none}
.explanation.show{display:block}
.explanation.ok-exp{background:rgba(39,174,96,.08);border-left:3px solid var(--ok);color:#2d7a45}
.explanation.err-exp{background:rgba(192,57,43,.08);border-left:3px solid var(--err);color:#8b2020}
.quiz-nav{display:flex;justify-content:space-between;align-items:center;margin-top:1.5rem}
/* ─── QUIZ RESULT ─── */
.result-card{background:#fff;border:1px solid #eee;padding:3rem;text-align:center;max-width:520px;margin:2rem auto}
.result-score{font-family:'Playfair Display',serif;font-size:4rem;font-weight:900;line-height:1;margin-bottom:.25rem}
.result-score.pass{color:var(--ok)}
.result-score.fail{color:var(--err)}
.result-label{font-family:'Space Mono',monospace;font-size:.65rem;letter-spacing:.12em;text-transform:uppercase;color:#999;margin-bottom:1.5rem}
.result-msg{font-size:1rem;color:var(--gris);margin-bottom:2rem;line-height:1.6}
.result-actions{display:flex;gap:1rem;justify-content:center}
/* ─── CERTIFICAT ─── */
.cert-wrap{display:flex;align-items:center;justify-content:center;min-height:80vh;padding:2rem}
.cert{background:#fff;border:8px solid var(--nuit);padding:4rem;max-width:700px;width:100%;text-align:center;position:relative;box-shadow:0 20px 60px rgba(0,0,0,.15)}
.cert::before{content:'';position:absolute;inset:12px;border:2px solid var(--terre);pointer-events:none}
.cert-top{font-family:'Space Mono',monospace;font-size:.6rem;color:var(--terre);letter-spacing:.2em;text-transform:uppercase;margin-bottom:1.5rem}
.cert-title{font-family:'Playfair Display',serif;font-size:2.5rem;color:var(--nuit);margin-bottom:.5rem}
.cert-sub{font-family:'Space Mono',monospace;font-size:.7rem;color:#999;letter-spacing:.12em;text-transform:uppercase;margin-bottom:2rem}
.cert-name{font-family:'Playfair Display',serif;font-size:2rem;color:var(--terre);margin-bottom:.75rem;padding:.5rem 2rem;border-bottom:2px solid var(--terre);display:inline-block}
.cert-body{font-size:.95rem;color:#5a4a35;margin-bottom:2rem;line-height:1.8}
.cert-formation{font-family:'Playfair Display',serif;font-size:1.3rem;color:var(--vert);font-style:italic}
.cert-meta{display:grid;grid-template-columns:1fr 1fr;gap:2rem;margin-top:2rem;padding-top:2rem;border-top:1px solid #eee}
.cert-meta-item{text-align:center}
.cert-meta-label{font-family:'Space Mono',monospace;font-size:.55rem;color:#aaa;letter-spacing:.1em;text-transform:uppercase;margin-bottom:.25rem}
.cert-meta-val{font-family:'Playfair Display',serif;font-size:.95rem;color:var(--nuit)}
.cert-seal{font-size:3rem;margin:1.5rem 0}
.locked-cert{text-align:center;padding:4rem 2rem}
.locked-cert h3{font-family:'Playfair Display',serif;font-size:1.5rem;color:var(--nuit);margin-bottom:.75rem}
.locked-cert p{color:#6a5a40;margin-bottom:2rem}
.progress-items{display:grid;gap:.5rem;max-width:400px;margin:0 auto 2rem}
.progress-item{display:flex;justify-content:space-between;align-items:center;padding:.5rem .75rem;background:#f5f5f0;font-size:.82rem}
.progress-item span{color:var(--ok)}
/* ─── PROFIL ─── */
.profil-grid{display:grid;grid-template-columns:1fr 2fr;gap:2rem;align-items:start}
.profil-card{background:#fff;border:1px solid #eee;padding:2rem;text-align:center}
.profil-avatar{width:80px;height:80px;border-radius:50%;background:var(--terre);display:flex;align-items:center;justify-content:center;font-family:'Playfair Display',serif;font-size:2rem;color:#fff;margin:0 auto 1rem}
.profil-name{font-family:'Playfair Display',serif;font-size:1.3rem;color:var(--nuit);margin-bottom:.25rem}
.profil-email{font-size:.82rem;color:#aaa;margin-bottom:1.5rem}
.profil-stats{display:grid;gap:.5rem}
.ps-item{display:flex;justify-content:space-between;padding:.5rem 0;border-bottom:1px solid #f0f0f0;font-size:.85rem}
.ps-item span:last-child{font-weight:600;color:var(--vert)}
.profil-details{background:#fff;border:1px solid #eee;padding:2rem}
.profil-details h3{font-family:'Playfair Display',serif;font-size:1.2rem;color:var(--nuit);margin-bottom:1.5rem}
.form-row{margin-bottom:1.25rem}
.form-row label{display:block;font-family:'Space Mono',monospace;font-size:.6rem;color:#999;letter-spacing:.08em;text-transform:uppercase;margin-bottom:.4rem}
.form-row input,.form-row select{width:100%;border:1px solid #e0e0e0;padding:.7rem 1rem;font-family:'Inter',sans-serif;font-size:.9rem;color:var(--gris);outline:none;background:var(--blanc);transition:border-color .2s}
.form-row input:focus,.form-row select:focus{border-color:var(--vert)}
/* ─── RESSOURCES ─── */
.ressources-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem}
.res-card{background:#fff;border:1px solid #eee;padding:1.5rem;display:flex;gap:1rem;transition:border-color .2s;cursor:pointer}
.res-card:hover{border-color:var(--vert)}
.res-icon{width:44px;height:44px;background:rgba(58,125,68,.1);display:flex;align-items:center;justify-content:center;font-size:1.2rem;flex-shrink:0}
.res-info h4{font-family:'Playfair Display',serif;font-size:.95rem;color:var(--nuit);margin-bottom:.25rem}
.res-info p{font-size:.78rem;color:#7a6a55;line-height:1.4}
.res-type{font-family:'Space Mono',monospace;font-size:.55rem;text-transform:uppercase;letter-spacing:.08em;margin-top:.4rem;display:block;color:var(--terre)}
.res-download-btn{margin-top:1rem;background:rgba(58,125,68,.1);border:none;color:var(--vert);font-family:'Space Mono',monospace;font-size:.6rem;letter-spacing:.08em;text-transform:uppercase;padding:.4rem .8rem;cursor:pointer;transition:background .2s;width:100%;text-align:center}
.res-download-btn:hover{background:rgba(58,125,68,.2)}
/* ─── TOAST ─── */
.toast{position:fixed;bottom:2rem;right:2rem;background:var(--nuit);color:var(--ciel);padding:1rem 1.5rem;font-family:'Space Mono',monospace;font-size:.7rem;letter-spacing:.08em;z-index:9999;transform:translateY(100px);opacity:0;transition:all .3s;border-left:3px solid var(--vert)}
.toast.show{transform:translateY(0);opacity:1}
.toast.toast-err{border-left-color:var(--err)}
/* ─── RESPONSIVE ─── */
@media(max-width:900px){
  .app-layout{grid-template-columns:1fr}
  .sidebar{position:fixed;left:-260px;z-index:200;transition:left .3s;height:100vh}
  .sidebar.open{left:0}
  .modules-grid{grid-template-columns:1fr}
  .stats-row{grid-template-columns:1fr 1fr}
  .profil-grid{grid-template-columns:1fr}
  .ressources-grid{grid-template-columns:1fr}
  .modules-mini{grid-template-columns:1fr}
  .mobile-menu-btn{display:flex}
  .lesson-layout{grid-template-columns:1fr}
  .lesson-sidebar{display:none}
  .cert{padding:2rem}
  .cert-title{font-size:1.8rem}
  .cert-name{font-size:1.4rem}
}
.mobile-menu-btn{display:none;position:fixed;top:1rem;left:1rem;z-index:300;background:var(--nuit);color:var(--ciel);border:none;padding:.5rem .75rem;font-size:1.2rem;cursor:pointer;border-radius:2px}
.overlay{display:none;position:fixed;inset:0;background:rgba(0,0,0,.5);z-index:150}
.overlay.show{display:block}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
</style>
</head>
<body>

<!-- TOAST -->
<div class="toast" id="toast"></div>

<!-- OVERLAY (mobile) -->
<div class="overlay" id="overlay" onclick="closeSidebar()"></div>

<!-- MOBILE MENU -->
<button class="mobile-menu-btn" onclick="toggleSidebar()">☰</button>

<!-- ══════════════════════════════════════════
     SCREEN 1 : AUTH
══════════════════════════════════════════ -->
<div class="screen active" id="screen-auth">
  <div class="auth-box">
    <div class="auth-logo">Culture Hors Sol BF</div>
    <div class="auth-sub">Formation en ligne · Burkina Faso</div>

    <div class="auth-tabs">
      <button class="auth-tab active" onclick="switchAuthTab('login')">Connexion</button>
      <button class="auth-tab" onclick="switchAuthTab('register')">Inscription</button>
    </div>

    <!-- LOGIN -->
    <div class="auth-form active" id="form-login">
      <div class="msg msg-err" id="login-err"></div>
      <div class="field"><label>Email</label><input type="email" id="login-email" placeholder="votre@email.com"></div>
      <div class="field"><label>Mot de passe</label><input type="password" id="login-pass" placeholder="••••••••"></div>
      <button class="btn btn-terre btn-full" onclick="doLogin()">Se connecter</button>
      <p style="font-size:.75rem;color:rgba(229,213,163,.3);text-align:center;margin-top:1rem;">Pas encore inscrit ? <span style="color:var(--vert-c);cursor:pointer" onclick="switchAuthTab('register')">Créer un compte</span></p>
      <p style="font-size:.7rem;color:rgba(229,213,163,.2);text-align:center;margin-top:.5rem;">Démo : admin@hsb.bf / admin123</p>
    </div>

    <!-- REGISTER -->
    <div class="auth-form" id="form-register">
      <div class="msg msg-err" id="reg-err"></div>
      <div class="msg msg-ok" id="reg-ok"></div>
      <div class="field"><label>Prénom et nom</label><input type="text" id="reg-name" placeholder="Ex : Aminata Ouédraogo"></div>
      <div class="field"><label>Email</label><input type="email" id="reg-email" placeholder="votre@email.com"></div>
      <div class="field"><label>Région / Ville</label>
        <select id="reg-region">
          <option value="">-- Choisir --</option>
          <option>Ouagadougou</option><option>Bobo-Dioulasso</option><option>Koudougou</option>
          <option>Banfora</option><option>Fada N'Gourma</option><option>Dédougou</option>
          <option>Ouahigouya</option><option>Autre ville</option>
        </select>
      </div>
      <div class="field"><label>Mot de passe</label><input type="password" id="reg-pass" placeholder="Minimum 6 caractères"></div>
      <div class="field"><label>Confirmer le mot de passe</label><input type="password" id="reg-pass2" placeholder="Répétez le mot de passe"></div>
      <button class="btn btn-vert btn-full" onclick="doRegister()">Créer mon compte</button>
    </div>
  </div>
</div>

<!-- ══════════════════════════════════════════
     SCREEN 2 : DASHBOARD
══════════════════════════════════════════ -->
<div class="screen" id="screen-dashboard">
  <div class="app-layout">
    <!-- SIDEBAR -->
    <aside class="sidebar" id="sidebar">
      <div class="sidebar-brand">
        <h2>Culture Hors Sol BF</h2>
        <p>Formation en ligne</p>
      </div>
      <div class="user-card">
        <div class="user-avatar" id="sb-avatar">?</div>
        <div class="user-info">
          <div class="user-name" id="sb-name">–</div>
          <div class="user-role">Apprenant actif</div>
        </div>
      </div>
      <nav class="sidebar-nav">
        <div class="nav-section">Navigation</div>
        <div class="nav-item active" onclick="showPage('home')" data-page="home"><span class="icon">🏠</span>Accueil</div>
        <div class="nav-item" onclick="showPage('modules')" data-page="modules"><span class="icon">📚</span>Modules</div>
        <div class="nav-item" onclick="showPage('quiz')" data-page="quiz"><span class="icon">📝</span>Quiz</div>
        <div class="nav-item" onclick="showPage('ressources')" data-page="ressources"><span class="icon">📁</span>Ressources</div>
        <div class="nav-item" onclick="showPage('certificat')" data-page="certificat"><span class="icon">🏅</span>Certificat</div>
        <div class="nav-section">Mon espace</div>
        <div class="nav-item" onclick="showPage('profil')" data-page="profil"><span class="icon">👤</span>Mon profil</div>
      </nav>
      <div class="sidebar-footer">
        <button class="logout-btn" onclick="doLogout()">⬡ Se déconnecter</button>
      </div>
    </aside>

    <!-- MAIN -->
    <main class="main-content" id="main-content">

      <!-- HOME -->
      <div class="page active" id="page-home">
        <div class="welcome-banner">
          <div>
            <h3 id="welcome-msg">Bienvenue !</h3>
            <p>Continuez votre parcours de formation en culture hors sol sahélienne.</p>
          </div>
          <div class="progress-ring-wrap">
            <svg width="90" height="90" viewBox="0 0 90 90">
              <circle cx="45" cy="45" r="38" stroke="rgba(255,255,255,.1)" stroke-width="7" fill="none"/>
              <circle id="ring-circle" cx="45" cy="45" r="38" stroke="#6AAF6E" stroke-width="7" fill="none"
                stroke-dasharray="238.76" stroke-dashoffset="238.76" stroke-linecap="round" style="transition:stroke-dashoffset 1s ease"/>
              <text x="45" y="42" text-anchor="middle" font-family="'Playfair Display',serif" font-size="16" fill="#6AAF6E" font-weight="700" id="ring-pct">0%</text>
              <text x="45" y="54" text-anchor="middle" font-family="'Space Mono',monospace" font-size="6" fill="rgba(229,213,163,.4)" text-transform="uppercase">COMPLÉTÉ</text>
            </svg>
          </div>
        </div>
        <div class="stats-row">
          <div class="stat-card"><div class="num" id="stat-modules">0/8</div><div class="lbl">Modules terminés</div></div>
          <div class="stat-card"><div class="num" id="stat-quiz">0/8</div><div class="lbl">Quiz réussis</div></div>
          <div class="stat-card"><div class="num" id="stat-score">–</div><div class="lbl">Score moyen</div></div>
          <div class="stat-card"><div class="num" id="stat-cert">Non</div><div class="lbl">Certificat obtenu</div></div>
        </div>
        <div class="section-label">Progression par module</div>
        <div class="modules-mini" id="modules-mini-list"></div>
        <div class="section-label">Prochaine étape recommandée</div>
        <div id="next-step-card" style="background:#fff;border:1px solid #eee;padding:1.5rem;border-left:3px solid var(--terre);max-width:500px"></div>
      </div>

      <!-- MODULES -->
      <div class="page" id="page-modules">
        <div class="page-header">
          <div class="page-eyebrow">Formation complète</div>
          <h1 class="page-title">Les 8 modules</h1>
        </div>
        <div class="modules-grid" id="modules-grid"></div>
      </div>

      <!-- QUIZ -->
      <div class="page" id="page-quiz">
        <div class="page-header">
          <div class="page-eyebrow">Évaluation</div>
          <h1 class="page-title">Quiz par module</h1>
        </div>
        <div id="quiz-select-view">
          <p style="color:#6a5a40;margin-bottom:1.5rem;font-size:.9rem">Sélectionnez un module pour passer son quiz. Vous devez avoir terminé le module pour débloquer son quiz.</p>
          <div style="display:grid;grid-template-columns:1fr 1fr;gap:.75rem" id="quiz-select-grid"></div>
        </div>
        <div id="quiz-active-view" style="display:none">
          <div style="display:flex;align-items:center;gap:1rem;margin-bottom:1.5rem">
            <button class="btn btn-outline" onclick="exitQuiz()" style="font-size:.6rem;padding:.5rem 1rem">← Quitter</button>
            <div>
              <div style="font-family:'Space Mono',monospace;font-size:.6rem;color:var(--terre);text-transform:uppercase;letter-spacing:.1em" id="quiz-mod-label"></div>
              <div style="font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--nuit)" id="quiz-title"></div>
            </div>
          </div>
          <div class="quiz-progress-bar"><div class="quiz-progress-fill" id="quiz-fill"></div></div>
          <div class="quiz-container" id="quiz-body"></div>
        </div>
        <div id="quiz-result-view" style="display:none"></div>
      </div>

      <!-- RESSOURCES -->
      <div class="page" id="page-ressources">
        <div class="page-header">
          <div class="page-eyebrow">Matériel pédagogique</div>
          <h1 class="page-title">Ressources de formation</h1>
        </div>
        <div class="ressources-grid" id="ressources-grid"></div>
      </div>

      <!-- CERTIFICAT -->
      <div class="page" id="page-certificat">
        <div class="page-header">
          <div class="page-eyebrow">Validation</div>
          <h1 class="page-title">Mon certificat</h1>
        </div>
        <div id="cert-content"></div>
      </div>

      <!-- PROFIL -->
      <div class="page" id="page-profil">
        <div class="page-header">
          <div class="page-eyebrow">Mon espace</div>
          <h1 class="page-title">Mon profil</h1>
        </div>
        <div class="profil-grid">
          <div class="profil-card">
            <div class="profil-avatar" id="profil-av"></div>
            <div class="profil-name" id="profil-name-disp"></div>
            <div class="profil-email" id="profil-email-disp"></div>
            <div class="profil-stats" id="profil-stats"></div>
          </div>
          <div class="profil-details">
            <h3>Informations personnelles</h3>
            <div class="msg msg-ok" id="profil-ok"></div>
            <div class="form-row"><label>Prénom et nom</label><input type="text" id="edit-name"></div>
            <div class="form-row"><label>Région / Ville</label>
              <select id="edit-region">
                <option>Ouagadougou</option><option>Bobo-Dioulasso</option><option>Koudougou</option>
                <option>Banfora</option><option>Fada N'Gourma</option><option>Dédougou</option>
                <option>Ouahigouya</option><option>Autre ville</option>
              </select>
            </div>
            <div class="form-row"><label>Email</label><input type="email" id="edit-email"></div>
            <button class="btn btn-vert" onclick="saveProfile()">Enregistrer les modifications</button>
          </div>
        </div>
      </div>

    </main>
  </div>
</div>

<!-- ══════════════════════════════════════════
     SCREEN 3 : LESSON
══════════════════════════════════════════ -->
<div class="screen" id="screen-lesson">
  <div class="lesson-layout">
    <aside class="lesson-sidebar" id="lesson-sidebar">
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:1rem">
        <span style="font-family:'Space Mono',monospace;font-size:.6rem;color:var(--vert-c);letter-spacing:.1em;text-transform:uppercase">Leçons</span>
        <button onclick="backToDashboard()" style="background:none;border:none;color:rgba(229,213,163,.5);cursor:pointer;font-size:.8rem">← Retour</button>
      </div>
      <div id="lesson-list"></div>
    </aside>
    <div class="lesson-main" id="lesson-main"></div>
  </div>
</div>

<script>
// ════════════════════════════════════════════
// DATA
// ════════════════════════════════════════════
const MODULES = [
  {id:1,title:"Fondements de la culture hors sol",icon:"🌿",duration:"4h",lessons:[
    {id:"1-1",title:"Qu'est-ce que la culture hors sol ?",type:"video",duration:"18 min",content:`<h4>Définition et principes</h4><p>La culture hors sol (ou hydroponique) est une technique de production végétale qui se passe entièrement du sol traditionnel. Les plantes poussent dans des substrats inertes ou directement dans l'eau, nourries par une solution nutritive complète.</p><p>Au Burkina Faso, cette approche répond à un défi majeur : plus de 60% des sols cultivables souffrent de dégradation avancée, et les précipitations restent concentrées sur 3 à 4 mois par an.</p><div class="info-box"><strong>💡 À retenir :</strong> Une plante a besoin de lumière, d'eau, d'oxygène et de nutriments. La culture hors sol lui apporte tout cela de façon contrôlée, sans dépendre de la qualité du sol.</div><h4>Avantages en contexte sahélien</h4><ul><li>Économie d'eau de 70 à 90% par rapport à l'agriculture conventionnelle</li><li>Production possible toute l'année, même en saison sèche</li><li>Rendements 3 à 5 fois supérieurs par m²</li><li>Indépendance vis-à-vis de la qualité du sol</li><li>Adaptable aux espaces urbains et périurbains</li></ul>`},
    {id:"1-2",title:"Histoire de l'hydroponique en Afrique",type:"lecture",duration:"12 min",content:`<h4>Des origines lointaines</h4><p>La culture sans sol n'est pas une invention récente. Les jardins flottants aztèques (Chinampas) ou les cultures sur radeaux en Asie du Sud-Est en sont des précurseurs historiques.</p><p>En Afrique, l'hydroponique moderne commence dans les années 1980 avec des projets FAO pour sécuriser l'alimentation dans les zones arides du Sahel.</p><div class="info-box"><strong>Au Burkina Faso aujourd'hui</strong><br>Des initiatives comme le projet PNUD-Maraîchage Urbain à Ouagadougou (2015-2020) ont démontré qu'il est possible de produire des légumes frais toute l'année dans les cours des maisons avec moins de 200 litres d'eau par semaine.</div><h4>Pionniers burkinabè</h4><p>Des producteurs comme Mamadou Traoré à Bobo-Dioulasso cultivent des tomates hors sol depuis 2018 sur 200 m², avec une production hebdomadaire de 80 kg, soit 4 à 5 fois ce que permettrait la même surface en plein champ.</p>`},
    {id:"1-3",title:"Comparaison : sol vs hors sol au Sahel",type:"lecture",duration:"15 min",content:`<h4>Tableau comparatif</h4><p>Comprendre les différences fondamentales entre l'agriculture conventionnelle et la culture hors sol dans le contexte du Burkina Faso est essentiel avant de se lancer.</p><div class="info-box"><strong>Sol :</strong> Consommation d'eau : 40–60 L/m²/jour | Risque d'érosion élevé | Production saisonnière | Rendement : 3–5 kg/m²/an pour la tomate<br><br><strong>Hors sol :</strong> Consommation d'eau : 2–6 L/m²/jour | Zéro érosion | Production 12 mois/an | Rendement : 20–50 kg/m²/an pour la tomate</div><h4>Quand choisir le hors sol ?</h4><ul><li>Vous disposez de moins de 500 m² de terrain</li><li>L'accès à l'eau est limité ou coûteux</li><li>Vous souhaitez produire en ville ou en périphérie</li><li>Vous voulez une production régulière toute l'année</li><li>Vos sols sont latéritiques ou dégradés</li></ul>`}
  ]},
  {id:2,title:"Gestion de l'eau et des nutriments",icon:"💧",duration:"5h",lessons:[
    {id:"2-1",title:"La solution nutritive : bases essentielles",type:"video",duration:"22 min",content:`<h4>Qu'est-ce qu'une solution nutritive ?</h4><p>Une solution nutritive est de l'eau dans laquelle sont dissous tous les éléments minéraux dont la plante a besoin : azote (N), phosphore (P), potassium (K), calcium, magnésium, soufre et oligo-éléments (fer, manganèse, zinc, cuivre, bore, molybdène).</p><div class="info-box"><strong>🧪 Règle d'or :</strong> Une solution nutritive pour légumes doit avoir une concentration en sels dissous (EC) entre 1,5 et 3,0 mS/cm et un pH entre 5,8 et 6,5 pour que la plante absorbe efficacement les nutriments.</div><h4>Adaptation à la chaleur burkinabè</h4><p>À 35–40°C, les plantes transpirent davantage et consomment plus d'eau. La solution se concentre progressivement. Il faut surveiller l'EC deux fois par jour en saison sèche et rajouter de l'eau pure dès que l'EC dépasse 3,5 mS/cm.</p><ul><li>Mesurer le pH chaque matin (le mieux avant arrosage)</li><li>Corriger avec du bicarbonate (si pH trop bas) ou du vinaigre blanc (si pH trop haut)</li><li>Changer la solution complète tous les 7–14 jours</li></ul>`},
    {id:"2-2",title:"Formulation de nutriments avec intrants locaux",type:"video",duration:"28 min",content:`<h4>Intrants disponibles à Ouagadougou</h4><p>Des engrais minéraux solubles sont disponibles dans les boutiques agricoles de Ouagadougou (Secteur 28, marché de Rood Woko) et à Bobo-Dioulasso. Voici une formulation économique pour 100 litres d'eau :</p><div class="info-box"><strong>Recette de base (légumes-feuilles)</strong><br>• Nitrate de calcium : 100 g<br>• Sulfate de magnésium (sel d'Epsom) : 50 g<br>• Engrais NPK 15-15-15 : 40 g<br>• Sulfate de fer (chélaté) : 5 g<br>• Coût estimé : 250–400 FCFA / 100 L</div><h4>Alternatives biologiques locales</h4><p>Des solutions nutritives partiellement biologiques peuvent être préparées à partir de jus de compost filtré, d'extrait de fiente de volaille fermentée, ou d'urine humaine diluée 1/30 (riche en azote). Ces méthodes réduisent les coûts mais exigent plus de surveillance du pH.</p>`}
  ]},
  {id:3,title:"Substrats adaptés au Sahel",icon:"🪨",duration:"4h",lessons:[
    {id:"3-1",title:"Critères de choix d'un substrat",type:"lecture",duration:"20 min",content:`<h4>Qu'attend-on d'un bon substrat ?</h4><p>Un substrat hors sol doit être inerte chimiquement (ne pas réagir avec la solution nutritive), avoir une bonne porosité (retenir l'eau tout en permettant la circulation d'air aux racines), être stérilisable et durable.</p><div class="info-box"><strong>Les 5 qualités essentielles :</strong><br>1. Inertie chimique (pH stable)<br>2. Rétention d'eau adaptée (ni trop, ni trop peu)<br>3. Drainage efficace (racines jamais asphyxiées)<br>4. Disponibilité locale ou faible coût<br>5. Résistance à la chaleur et aux UV</div><h4>Substrats locaux testés au Burkina</h4><ul><li><strong>Balle de riz carbonisée :</strong> excellente, disponible dans la vallée du Mouhoun</li><li><strong>Sable de rivière lavé :</strong> économique, mais rétention d'eau limitée</li><li><strong>Coque de karité broyée :</strong> bonne porosité, pH légèrement alcalin à corriger</li><li><strong>Sciure de bois traité :</strong> à composter 3 mois avant utilisation</li></ul>`},
    {id:"3-2",title:"Préparation de la balle de riz carbonisée",type:"video",duration:"25 min",content:`<h4>Pourquoi la carbonisation ?</h4><p>La balle de riz brute contient des sucres et acides organiques qui peuvent brûler les racines et déséquilibrer la solution nutritive. La carbonisation (transformation en biochar) la rend inerte, stérilisée et améliore sa porosité.</p><div class="info-box"><strong>Procédure de carbonisation simple</strong><br>1. Construire un fût métallique avec grille au fond<br>2. Allumer un feu de brindilles en dessous<br>3. Verser la balle de riz progressivement en remuant<br>4. La balle doit devenir noire mais PAS blanche (cendre)<br>5. Éteindre à l'eau froide et laisser sécher au soleil 24h<br><br>⏱ Durée : 2–3h pour 50 litres de substrat</div><h4>Test de qualité</h4><p>Un bon biochar de balle de riz est noir à l'extérieur, léger, craque sous les doigts sans se réduire en poudre fine. Son pH devrait être entre 7 et 8 (à neutraliser avec du vinaigre dilué si nécessaire).</p>`}
  ]},
  {id:4,title:"Systèmes et installations",icon:"🏗️",duration:"6h",lessons:[
    {id:"4-1",title:"Le système NFT : principe et construction",type:"video",duration:"30 min",content:`<h4>Comment fonctionne le NFT ?</h4><p>NFT signifie « Nutrient Film Technique ». Un mince film d'eau nutritive circule en continu dans des goulottes inclinées (pente de 1 à 2%). Les racines baignent dans ce film, tout en étant partiellement exposées à l'air.</p><div class="info-box"><strong>Matériel nécessaire (pour 10 m linéaires)</strong><br>• Gouttière PVC 80mm (ou bambou de 8–10 cm) : 10 m<br>• Pompe immergée 12V (1200 L/h) : disponible à Ouaga<br>• Bac réservoir 50–100 L : bassine plastique récupérée<br>• Panneau solaire 50W + batterie 12Ah<br>• Filet anti-insectes (optionnel)<br><br>💰 Coût total estimé : 45 000–80 000 FCFA</div><h4>Construction étape par étape</h4><ul><li>Installer les goulottes à 1,5% de pente vers le bac de récupération</li><li>Percer des trous de 5 cm tous les 20–25 cm pour les plants</li><li>Connecter la pompe au réservoir et à l'entrée des goulottes</li><li>Tester avec de l'eau claire avant d'ajouter les nutriments</li><li>Couvrir le réservoir pour éviter les algues (sacs de jute ou peinture noire)</li></ul>`},
    {id:"4-2",title:"Irrigation goutte-à-goutte solaire",type:"video",duration:"35 min",content:`<h4>L'alliance parfaite au Burkina</h4><p>Le Burkina Faso bénéficie de 6 à 8 heures de soleil par jour en moyenne annuelle. Un système d'irrigation goutte-à-goutte alimenté par panneau solaire est la solution idéale pour les cultures hors sol sur substrat.</p><div class="info-box"><strong>Kit solaire de base (50 m² de culture)</strong><br>• Panneau solaire 100W monocristallin : 35 000–50 000 FCFA<br>• Contrôleur de charge 10A : 8 000 FCFA<br>• Batterie 12V/40Ah : 25 000 FCFA<br>• Pompe centrifuge 12V : 15 000 FCFA<br>• Tuyau goutteur 16mm + goutteurs 2L/h : 12 000 FCFA<br><br>💰 Total : 95 000–110 000 FCFA | Retour sur investissement : 6–10 mois</div><h4>Programmation du déclenchement</h4><p>Sans contrôleur électronique, une simple minuterie à bille mécanique (disponible en quincaillerie, environ 3 000 FCFA) permet de programmer 3 à 6 arrosages par jour de 15 à 30 minutes. En saison sèche, augmenter la fréquence.</p>`}
  ]},
  {id:5,title:"Cultures prioritaires au Burkina",icon:"🍅",duration:"5h",lessons:[
    {id:"5-1",title:"La tomate hors sol : conduite complète",type:"video",duration:"35 min",content:`<h4>Pourquoi la tomate ?</h4><p>La tomate est le légume le plus consommé et le plus rentable au Burkina Faso. Sa production locale reste insuffisante, obligeant d'importants achats au Ghana et en Côte d'Ivoire. La culture hors sol permet de produire des tomates de qualité toute l'année.</p><div class="info-box"><strong>Variétés recommandées pour le hors sol burkinabè</strong><br>• Tropimech F1 : résistante à la chaleur, fruits fermes<br>• Mongal F1 : très productive, tolère 42°C<br>• Roma VF : classique pour sauce, bonne conservation<br><br>Éviter les variétés européennes à peau fine : elles brûlent à 38°C+</div><h4>Calendrier de production</h4><ul><li><strong>Semis :</strong> en godets remplis de biochar de balle de riz, 0,5 cm de profondeur</li><li><strong>Germination :</strong> 5–8 jours à l'ombre partielle</li><li><strong>Repiquage :</strong> à 15–20 cm, quand 2–3 vraies feuilles apparaissent</li><li><strong>Floraison :</strong> 35–45 jours après semis</li><li><strong>Première récolte :</strong> 60–80 jours après semis</li><li><strong>Durée de production :</strong> 90–120 jours supplémentaires</li></ul>`},
    {id:"5-2",title:"Légumes-feuilles et herbes aromatiques",type:"lecture",duration:"25 min",content:`<h4>Le marché des herbes à Ouagadougou</h4><p>La menthe, le basilic, la ciboulette et le persil se vendent 500 à 1500 FCFA la botte sur les marchés de Ouagadougou. En NFT, une gouttière de 2 mètres peut produire 30 à 40 pieds toutes les 3–4 semaines, soit un revenu régulier et prévisible.</p><div class="info-box"><strong>Production rapide recommandée</strong><br>• Laitue feuille de chêne : 28–35 jours de semis à récolte<br>• Roquette : 25–30 jours, très résistante à la chaleur<br>• Basilic : 35–40 jours, forte demande restaurants<br>• Menthe : bouture directe, production en 3 semaines</div><h4>Stratégie de succession</h4><p>Plantez de nouveaux semis toutes les 2 semaines pour avoir une récolte continue. Avec 3 goulottes NFT de 3 mètres, vous pouvez récolter environ 2 kg de laitues par semaine toute l'année, soit un revenu mensuel de 40 000–60 000 FCFA.</p>`}
  ]},
  {id:6,title:"Protection sanitaire en zone tropicale",icon:"🦟",duration:"4h",lessons:[
    {id:"6-1",title:"Ravageurs courants au Burkina Faso",type:"video",duration:"20 min",content:`<h4>Les principaux ennemis de vos cultures</h4><p>En culture hors sol au Burkina Faso, les principaux ravageurs sont la mouche blanche (Bemisia tabaci), le thrips (Thrips palmi), le puceron vert, l'acarien rouge et la mineuse de la tomate (Tuta absoluta).</p><div class="info-box"><strong>Signes d'alerte précoces</strong><br>• Feuilles qui jaunissent par le dessous → mouche blanche<br>• Petits points argentés sur les feuilles → thrips<br>• Feuilles recroquevillées et collantes → pucerons<br>• Toiles fines entre feuilles → acariens (forte chaleur)<br>• Galeries dans les feuilles → mineuse de la tomate</div><h4>Méthode de dépistage</h4><p>Inspectez vos cultures tôt le matin, deux fois par semaine, en regardant SOUS les feuilles. Installez des pièges collants jaunes (1 par 10 m²) pour détecter les premiers envahisseurs. Un insecte trouvé tôt se traite facilement ; une infestation évitée est bien meilleure que guérie.</p>`},
    {id:"6-2",title:"Préparations naturelles à base de neem",type:"video",duration:"22 min",content:`<h4>Le neem : l'arbre providenciel du Sahel</h4><p>Le Neem (Azadirachta indica) est présent dans toutes les villes et villages du Burkina Faso. Ses feuilles, graines et huile contiennent de l'azadirachtine, un puissant insectifuge et insecticide naturel inoffensif pour l'humain et les oiseaux.</p><div class="info-box"><strong>Préparation insecticide neem (recette simple)</strong><br>1. Broyer 200 g de graines de neem sèches<br>2. Faire tremper dans 1 litre d'eau 12 heures<br>3. Filtrer avec un tissu fin<br>4. Diluer à 2% (20 ml pour 1 litre) avant pulvérisation<br>5. Pulvériser le soir (éviter la chaleur du jour)<br>6. Renouveler tous les 5–7 jours<br><br>💰 Coût : quasi nul (feuilles gratuites partout)</div><h4>Autres préparations locales efficaces</h4><ul><li><strong>Décoction de piment fort :</strong> 50 g de piments séchés dans 1 L d'eau, filtrer, diluer 1/5</li><li><strong>Savon de karité dilué :</strong> 20 g dans 1 L d'eau, contre les pucerons et acariens</li><li><strong>Cendre de bois :</strong> saupoudrer au sol contre les fourmis et limaces</li></ul>`}
  ]},
  {id:7,title:"Énergie solaire et autonomie",icon:"☀️",duration:"5h",lessons:[
    {id:"7-1",title:"Dimensionner un système solaire pour l'irrigation",type:"video",duration:"30 min",content:`<h4>Le soleil : votre meilleur allié</h4><p>Le Burkina Faso reçoit entre 5,5 et 6,5 kWh/m²/jour de rayonnement solaire, l'un des taux les plus élevés d'Afrique de l'Ouest. C'est une ressource gratuite et inépuisable qui peut alimenter entièrement votre système d'irrigation hors sol.</p><div class="info-box"><strong>Calcul pour une ferme de 100 m²</strong><br>• Pompe : 50W<br>• Minuterie + contrôles : 5W<br>• Fonctionnement 4h/jour : (50+5) × 4 = 220 Wh/jour<br>• Panneau nécessaire : 220 / 5h soleil = 50W (prévoir 100W)<br>• Batterie : 220 × 2 jours autonomie / 0,5 décharge = 880 Wh ≈ 75Ah à 12V<br><br>Budget : 70 000–90 000 FCFA</div><h4>Où acheter à Ouagadougou</h4><ul><li>SONABHY (boulevard de l'Indépendance) – panneaux certifiés</li><li>Marché de Rood Woko – batteries et régulateurs</li><li>Solaris Burkina – solutions complètes clé en main</li><li>Avenue Kwame N'Krumah – quincailleries spécialisées</li></ul>`}
  ]},
  {id:8,title:"Commercialisation et modèle économique",icon:"💼",duration:"7h",lessons:[
    {id:"8-1",title:"Calculer son prix de revient et sa marge",type:"lecture",duration:"30 min",content:`<h4>Exemple concret : production de laitues</h4><p>Calculons ensemble la rentabilité d'une installation NFT de 20 goulottes de 3 mètres (surface utile : environ 60 m linéaires, 300 plants).</p><div class="info-box"><strong>Charges mensuelles (300 plants laitues)</strong><br>• Eau : 3 000 FCFA (eau robinet 0,6 m³)<br>• Nutriments : 4 500 FCFA<br>• Électricité/solaire (amortissement) : 2 000 FCFA<br>• Semences : 1 500 FCFA<br>• Main d'œuvre (soi-même) : à valoriser<br>• <strong>Total charges : ~11 000 FCFA</strong><br><br><strong>Recettes mensuelles (2 cycles de 300 laitues)</strong><br>• 600 bottes × 500 FCFA/botte = 300 000 FCFA<br><br><strong>Marge brute : ~289 000 FCFA/mois</strong></div><h4>Marchés porteurs identifiés</h4><ul><li>Restaurants et hôtels de Ouagadougou (payer 30–50% plus cher)</li><li>Supermarchés SCORE, SOCOCE, TIMESTIC</li><li>Collectivités et cantines scolaires (contrats annuels)</li><li>Marché de Rood Woko (volume mais prix plus bas)</li><li>Livraison directe à domicile (WhatsApp Business)</li></ul>`},
    {id:"8-2",title:"Créer et gérer une coopérative maraîchère",type:"lecture",duration:"25 min",content:`<h4>La force du collectif au Burkina</h4><p>La création d'un groupement ou d'une coopérative agricole permet d'accéder à des financements bancaires, de mutualiser les achats d'intrants (coûts réduits de 30–40%) et de négocier de meilleurs prix de vente.</p><div class="info-box"><strong>Étapes de création d'un groupement (Burkina Faso)</strong><br>1. Réunir au minimum 7 membres fondateurs<br>2. Rédiger les statuts et le règlement intérieur<br>3. Tenir une assemblée constitutive (procès-verbal)<br>4. Déposer le dossier à la DGESS-MEF (Ouaga) ou DRAS (régions)<br>5. Obtenir le récépissé de reconnaissance (2–4 semaines)<br>6. Ouvrir un compte bancaire au nom du groupement<br><br>💰 Coût de création : 15 000–25 000 FCFA</div><h4>Accès aux financements</h4><ul><li><strong>FAARF :</strong> Fonds d'Appui aux Activités Rémunératrices des Femmes (prêts 50 000–500 000 FCFA)</li><li><strong>FASI :</strong> Fonds d'Appui au Secteur Informel</li><li><strong>RCPB :</strong> Réseau des Caisses Populaires du Burkina</li><li><strong>Banque Agricole du Burkina :</strong> crédit équipement agricole</li></ul>`}
  ]}
];

const QUIZZES = [
  {modId:1,title:"Quiz – Fondements",questions:[
    {q:"Quel est le principal avantage de la culture hors sol au Burkina Faso ?",opts:["Elle ne nécessite pas d'eau","Elle économise 70 à 90% d'eau par rapport à l'agriculture conventionnelle","Elle produit uniquement en saison des pluies","Elle ne nécessite pas de nutriments"],ans:1,exp:"La culture hors sol permet d'économiser 70 à 90% d'eau car la solution nutritive est recyclée et l'évaporation du sol est éliminée."},
    {q:"Que signifie l'acronyme NFT en culture hors sol ?",opts:["Natural Farming Technology","Nutrient Film Technique","New Farming Tools","Native Fertilizer Technique"],ans:1,exp:"NFT (Nutrient Film Technique) désigne la technique du film nutritif où un mince filet de solution nutritive circule dans des goulottes."},
    {q:"Quel est le principal défi agricole au Burkina Faso que résout la culture hors sol ?",opts:["L'excès de pluie","La dégradation des sols et le manque d'eau","Le manque de main-d'œuvre","La trop forte densité de population"],ans:1,exp:"Plus de 60% des sols cultivables au Burkina souffrent de dégradation, et la pluviométrie est concentrée sur 3-4 mois. La culture hors sol s'affranchit de ces deux contraintes."},
    {q:"Quel est le rendement de la tomate hors sol comparé au sol en pleine terre ?",opts:["Identique","2 fois supérieur","3 à 5 fois supérieur","10 fois supérieur"],ans:2,exp:"La culture hors sol de tomates peut produire 20 à 50 kg/m²/an contre 3 à 5 kg/m²/an en plein champ, soit 3 à 5 fois plus."},
    {q:"Depuis quelle décennie l'hydroponique moderne est-elle introduite en Afrique dans les zones sahéliennes ?",opts:["Les années 1950","Les années 1980","Les années 2000","Les années 2010"],ans:1,exp:"L'hydroponique moderne commence en Afrique dans les années 1980, notamment avec des projets FAO pour la sécurité alimentaire au Sahel."}
  ]},
  {modId:2,title:"Quiz – Eau et nutriments",questions:[
    {q:"Quel doit être le pH idéal d'une solution nutritive pour légumes ?",opts:["4.0 – 5.0","5.8 – 6.5","7.0 – 8.0","8.5 – 9.0"],ans:1,exp:"Le pH idéal se situe entre 5.8 et 6.5 pour permettre une absorption optimale de tous les nutriments minéraux par les racines."},
    {q:"Que faire quand l'EC (conductivité électrique) dépasse 3.5 mS/cm en saison sèche ?",opts:["Ajouter plus d'engrais","Rajouter de l'eau pure","Vider et remplacer toute la solution","Baisser la température"],ans:1,exp:"En saison sèche, les plantes transpirent plus et consomment plus d'eau, concentrant la solution. Il faut rajouter de l'eau pure pour revenir à l'EC cible."},
    {q:"Quelle dilution de l'urine humaine peut être utilisée comme apport d'azote ?",opts:["1/5","1/10","1/30","1/100"],ans:2,exp:"L'urine humaine diluée à 1/30 est riche en azote et peut servir d'apport nutritif partiel. Elle doit être utilisée fraîche et la plante bien rincée avant consommation."},
    {q:"Combien de fois par semaine faut-il surveiller le pH en saison sèche ?",opts:["Une fois par semaine","Deux fois par jour","Une fois par mois","À la plantation seulement"],ans:1,exp:"En saison sèche avec des températures élevées, le pH peut varier rapidement. Une mesure matin et soir permet d'intervenir rapidement."},
    {q:"Quel produit courant permet de baisser le pH d'une solution trop alcaline ?",opts:["Du sucre","Du sel de cuisine","Du vinaigre blanc","De la cendre de bois"],ans:2,exp:"Le vinaigre blanc (acide acétique) est accessible, peu coûteux et efficace pour baisser le pH d'une solution trop alcaline."}
  ]},
  {modId:3,title:"Quiz – Substrats",questions:[
    {q:"Pourquoi carbonise-t-on la balle de riz avant de l'utiliser comme substrat ?",opts:["Pour lui donner une belle couleur noire","Pour la rendre inerte, stérile et améliorer sa porosité","Pour augmenter son poids","Pour la rendre plus acide"],ans:1,exp:"La carbonisation transforme la balle de riz en biochar, la rendant chimiquement inerte, stérile (plus de pathogènes) et améliorant sa structure poreuse."},
    {q:"Quelle couleur doit avoir la balle de riz correctement carbonisée ?",opts:["Blanche (comme de la cendre)","Jaune","Noire mais non réduite en poudre fine","Brune"],ans:2,exp:"Le biochar doit être noir mais structuré. Trop blanc = trop brûlé (cendre inutile). Trop brun = pas assez carbonisé (encore des composés organiques réactifs)."},
    {q:"Quel substrat local disponible dans la vallée du Mouhoun est particulièrement recommandé ?",opts:["Sable de désert","Latérite brute","Balle de riz carbonisée","Argile expansée importée"],ans:2,exp:"La balle de riz carbonisée est abondante dans les zones rizicoles de la vallée du Mouhoun et constitue un excellent substrat économique et performant."},
    {q:"Quel pH aura généralement un biochar de balle de riz fraîchement préparé ?",opts:["3 – 4 (très acide)","5.5 – 6.5 (légèrement acide)","7 – 8 (neutre à légèrement alcalin)","9 – 10 (très alcalin)"],ans:2,exp:"Le biochar de balle de riz a naturellement un pH entre 7 et 8. On peut le neutraliser avec du vinaigre dilué si nécessaire selon la culture."},
    {q:"Quel substrat local a la PLUS FAIBLE rétention d'eau parmi ces options ?",opts:["Fibre de coco","Balle de riz carbonisée","Sable de rivière lavé","Vermiculite"],ans:2,exp:"Le sable de rivière lavé est très drainant et retient peu d'eau. Il est à utiliser en mélange avec d'autres substrats pour les cultures qui nécessitent de l'humidité."}
  ]},
  {modId:4,title:"Quiz – Systèmes",questions:[
    {q:"Quelle pente recommande-t-on pour les goulottes NFT ?",opts:["0% (horizontal)","1 à 2%","5 à 10%","Plus de 15%"],ans:1,exp:"Une pente de 1 à 2% permet au film nutritif de circuler correctement sans couler trop vite (mauvaise absorption) ni stagner (asphyxie des racines)."},
    {q:"Pourquoi faut-il couvrir le réservoir de solution nutritive d'un NFT ?",opts:["Pour garder l'eau au chaud","Pour éviter la prolifération d'algues liées à la lumière","Pour empêcher les insectes de boire","Pour augmenter la pression"],ans:1,exp:"La lumière du soleil favorise la croissance des algues dans la solution nutritive, ce qui consomme les nutriments et peut obstruer les pompes et tuyaux."},
    {q:"Quel panneau solaire minimum est recommandé pour une pompe de 50W fonctionnant 4h/jour ?",opts:["10W","25W","100W","500W"],ans:2,exp:"En calculant : 50W × 4h = 200Wh/jour. Avec 5h d'ensoleillement : 200/5 = 40W minimum. On prend 100W pour avoir une marge de sécurité et pour recharger la batterie."},
    {q:"Quel espacement est recommandé entre les trous de plantation dans une gouttière NFT pour laitues ?",opts:["5 cm","20 à 25 cm","50 cm","1 mètre"],ans:1,exp:"Un espacement de 20 à 25 cm entre plants permet aux laitues de se développer correctement sans se gêner mutuellement."},
    {q:"Qu'est-ce que le DWC en culture hors sol ?",opts:["Dry Watering Culture","Deep Water Culture (culture en eau profonde)","Daily Watering Cycle","Direct Weed Control"],ans:1,exp:"DWC (Deep Water Culture) est la culture en eau profonde où les racines plongent directement dans la solution nutritive oxygénée par une pompe à air."}
  ]},
  {modId:5,title:"Quiz – Cultures prioritaires",questions:[
    {q:"Quel est le délai habituel entre semis et première récolte pour la tomate hors sol ?",opts:["15 à 20 jours","30 à 40 jours","60 à 80 jours","6 mois"],ans:2,exp:"La tomate hors sol est prête à sa première récolte 60 à 80 jours après le semis, soit 2 cycles de moins que certaines variétés traditionnelles."},
    {q:"Quelle variété de tomate est recommandée pour résister aux fortes chaleurs burkinabè ?",opts:["Tomate cerise européenne","Mongal F1","Tomate verte mexicaine","Tomate noire de Crimée"],ans:1,exp:"La variété Mongal F1 est spécialement sélectionnée pour les zones chaudes tropicales et peut tolérer des températures allant jusqu'à 42°C."},
    {q:"En combien de jours peut-on récolter de la roquette en NFT ?",opts:["7 à 10 jours","25 à 30 jours","60 à 70 jours","3 mois"],ans:1,exp:"La roquette est une culture rapide : 25 à 30 jours du semis à la récolte, ce qui permet 12 à 15 cycles par an dans le même espace."},
    {q:"Quelle stratégie permet d'avoir une récolte continue de laitues ?",opts:["Tout planter en même temps","Planter de nouveaux semis toutes les 2 semaines","N'arroser que le soir","Choisir une seule variété"],ans:1,exp:"La plantation en succession (nouveaux semis tous les 14 jours) garantit des récoltes hebdomadaires régulières tout au long de l'année."},
    {q:"Quel marché de Ouagadougou paye généralement les meilleures laitues et herbes ?",opts:["Marché de Rood Woko","Restaurants, hôtels et supermarchés","Marché de Gounghin","Bord de route"],ans:1,exp:"Les restaurants, hôtels et supermarchés (SCORE, SOCOCE) paient 30 à 50% plus cher pour des légumes de qualité et livraison régulière garantie."}
  ]},
  {modId:6,title:"Quiz – Protection sanitaire",questions:[
    {q:"Quel signe indique une probable infestation de mouche blanche ?",opts:["Feuilles qui brunissent sur les bords","Feuilles qui jaunissent par le dessous","Tiges qui se cassent","Fleurs qui tombent"],ans:1,exp:"La mouche blanche (Bemisia tabaci) se loge sous les feuilles et suce la sève. Les feuilles jaunissent d'abord par le dessous, avant de chuter."},
    {q:"À quelle dilution utilise-t-on généralement l'extrait de graines de neem contre les insectes ?",opts:["50% (1 part eau / 1 part extrait)","10% (1 part extrait / 9 parts eau)","2% (20 ml pour 1 litre)","0.1% (1 ml pour 1 litre)"],ans:2,exp:"L'extrait de graines de neem s'utilise à 2% (20 ml pour 1 litre d'eau) pour être efficace sans brûler les feuilles des plantes."},
    {q:"À quel moment de la journée faut-il pulvériser les préparations insecticides ?",opts:["En plein midi sous le soleil","Le matin tôt","Le soir après le coucher du soleil","À n'importe quel moment"],ans:2,exp:"Les pulvérisations se font le soir pour éviter que la chaleur du jour ne dégrade les principes actifs et pour protéger les insectes pollinisateurs actifs le jour."},
    {q:"Quel produit local et gratuit peut être utilisé contre les fourmis et limaces au pied des plants ?",opts:["Huile de moteur","Cendre de bois","Jus de citron","Eau salée"],ans:1,exp:"La cendre de bois saupoudrée au pied des plants crée une barrière que les fourmis et limaces évitent. Elle est gratuite et disponible partout."},
    {q:"À quelle fréquence faut-il inspecter ses cultures pour détecter les ravageurs ?",opts:["Une fois par mois","Une fois par semaine","Deux fois par semaine (tôt le matin)","Seulement quand on voit des dégâts"],ans:2,exp:"L'inspection deux fois par semaine tôt le matin permet une détection précoce. Un ravageur trouvé à temps se traite en une application ; une infestation établie prend 2 à 4 semaines à contrôler."}
  ]},
  {modId:7,title:"Quiz – Énergie solaire",questions:[
    {q:"Combien d'heures de rayonnement solaire utile reçoit le Burkina Faso en moyenne par jour ?",opts:["2 à 3 heures","5,5 à 6,5 heures","8 à 10 heures","12 heures"],ans:1,exp:"Le Burkina Faso bénéficie de 5,5 à 6,5 kWh/m²/jour, l'un des taux les plus élevés d'Afrique de l'Ouest, ce qui rend le solaire particulièrement rentable."},
    {q:"Pour une pompe de 50W fonctionnant 4h/jour, quelle capacité de batterie est nécessaire pour 2 jours d'autonomie ?",opts:["20 Ah à 12V","40 Ah à 12V","75 Ah à 12V","200 Ah à 12V"],ans:2,exp:"Calcul : 50W × 4h = 200 Wh/jour × 2 jours = 400 Wh. Avec décharge à 50% max : 400/0.5 = 800 Wh. En 12V : 800/12 ≈ 67 Ah → on prend 75 Ah."},
    {q:"Quel type de minuterie simple permet de programmer l'irrigation sans électronique complexe ?",opts:["Minuterie digitale programmable","Minuterie à bille mécanique","Contrôleur Arduino","Minuterie à roue dentée"],ans:1,exp:"Une minuterie à bille mécanique (environ 3 000 FCFA en quincaillerie) est fiable, économique et facile à utiliser pour programmer 3 à 6 irrigations par jour."},
    {q:"Où peut-on trouver des panneaux solaires certifiés à Ouagadougou ?",opts:["Uniquement à Abidjan","SONABHY sur le boulevard de l'Indépendance","Uniquement importation directe","Supermarchés SCORE"],ans:1,exp:"La SONABHY sur le boulevard de l'Indépendance à Ouagadougou distribue du matériel solaire certifié. Solaris Burkina propose également des solutions complètes."},
    {q:"Quel est le budget approximatif pour un kit solaire complet pour 50 m² de culture hors sol ?",opts:["5 000 à 10 000 FCFA","30 000 à 40 000 FCFA","95 000 à 110 000 FCFA","500 000 FCFA"],ans:2,exp:"Un kit complet (panneau 100W, contrôleur, batterie 40Ah, pompe 12V, tuyaux goutteurs) pour 50 m² coûte entre 95 000 et 110 000 FCFA, avec un retour sur investissement en 6 à 10 mois."}
  ]},
  {modId:8,title:"Quiz – Commercialisation",questions:[
    {q:"Quelle est la marge brute mensuelle estimée pour 300 pieds de laitues en NFT ?",opts:["10 000 FCFA","50 000 FCFA","150 000 FCFA","289 000 FCFA"],ans:3,exp:"600 bottes × 500 FCFA = 300 000 FCFA de recettes – 11 000 FCFA de charges = 289 000 FCFA de marge brute, soit environ 9 fois l'investissement mensuel."},
    {q:"Quel organisme burkinabè soutient financièrement les activités des femmes rurales en agriculture ?",opts:["FAARF (Fonds d'Appui aux Activités Rémunératrices des Femmes)","SONABHY","DGESS","ANFP"],ans:0,exp:"Le FAARF est spécifiquement créé pour soutenir les activités économiques des femmes au Burkina Faso, avec des prêts allant de 50 000 à 500 000 FCFA."},
    {q:"Combien de membres fondateurs minimum faut-il pour créer un groupement agricole au Burkina ?",opts:["2 membres","5 membres","7 membres","10 membres"],ans:2,exp:"La législation burkinabè sur les coopératives agricoles exige un minimum de 7 membres fondateurs pour constituer un groupement légalement reconnu."},
    {q:"De combien de % les achats d'intrants peuvent-ils être réduits via un groupement d'achat ?",opts:["5%","10%","30 à 40%","60%"],ans:2,exp:"La mutualisation des achats d'intrants (semences, engrais, matériel) au sein d'un groupement permet généralement de réduire les coûts de 30 à 40% grâce aux volumes."},
    {q:"Quel réseau de microfinance est particulièrement présent en zones rurales du Burkina Faso ?",opts:["Banque Mondiale","RCPB (Réseau des Caisses Populaires du Burkina)","BNP Paribas","Fonds Monétaire International"],ans:1,exp:"Le RCPB est le principal réseau de microfinance coopérative au Burkina Faso, présent dans les villes comme dans les zones rurales, avec des produits adaptés aux agriculteurs."}
  ]}
];

const RESSOURCES = [
  {icon:"📹",title:"Guide vidéo NFT simplifié",desc:"Construction d'un système NFT avec matériaux locaux. Filmé à Ouagadougou.",type:"Vidéo · 45 min",file:"guide-nft.pdf"},
  {icon:"📐",title:"Plans de construction hors sol",desc:"12 plans techniques pour systèmes NFT, DWC et sur substrat. Format A3.",type:"PDF · Plans techniques",file:"plans-construction.pdf"},
  {icon:"🧪",title:"Recettes de solutions nutritives",desc:"10 formulations avec intrants locaux. Coûts comparatifs inclus.",type:"PDF · Fiches techniques",file:"solutions-nutritives.pdf"},
  {icon:"🌿",title:"Guide des cultures du Sahel",desc:"24 fiches cultures adaptées au contexte climatique burkinabè.",type:"Guide · 80 pages",file:"guide-cultures.pdf"},
  {icon:"📊",title:"Tableur de suivi production",desc:"Outil Excel pour suivre production, coûts et rentabilité semaine par semaine.",type:"Tableur Excel",file:"suivi-production.xlsx"},
  {icon:"🏪",title:"Annuaire fournisseurs Burkina",desc:"Liste actualisée des fournisseurs à Ouagadougou, Bobo et autres villes.",type:"Annuaire PDF",file:"annuaire-fournisseurs.pdf"},
  {icon:"📱",title:"Mémo cultures hors ligne",desc:"Aide-mémoire condensé pour utilisation sans connexion internet.",type:"PDF · 8 pages",file:"memo-cultures.pdf"},
  {icon:"💰",title:"Modèle de plan d'affaires",desc:"Template complet pour créer votre business plan maraîchage hors sol.",type:"Word · Modifiable",file:"plan-affaires.docx"}
];

// ════════════════════════════════════════════
// STATE (localStorage)
// ════════════════════════════════════════════
function getUsers(){return JSON.parse(localStorage.getItem('hsb_users')||'{}');}
function saveUsers(u){localStorage.setItem('hsb_users',JSON.stringify(u));}
function getCurrentUser(){return JSON.parse(localStorage.getItem('hsb_current')||'null');}
function setCurrentUser(u){localStorage.setItem('hsb_current',JSON.stringify(u));}
function getUserProgress(email){
  const all=JSON.parse(localStorage.getItem('hsb_progress')||'{}');
  return all[email]||{lessons:{},quizScores:{},modDone:[]};
}
function saveUserProgress(email,prog){
  const all=JSON.parse(localStorage.getItem('hsb_progress')||'{}');
  all[email]=prog; localStorage.setItem('hsb_progress',JSON.stringify(all));
}

// Init demo user
(function(){
  const users=getUsers();
  if(!users['admin@hsb.bf']){
    users['admin@hsb.bf']={name:'Admin Démo',email:'admin@hsb.bf',pass:'admin123',region:'Ouagadougou'};
    saveUsers(users);
  }
})();

// ════════════════════════════════════════════
// AUTH
// ════════════════════════════════════════════
function switchAuthTab(tab){
  document.querySelectorAll('.auth-tab').forEach(t=>t.classList.remove('active'));
  document.querySelectorAll('.auth-form').forEach(f=>f.classList.remove('active'));
  document.querySelector(`.auth-tab:${tab==='login'?'first-child':'last-child'}`).classList.add('active');
  document.getElementById(`form-${tab}`).classList.add('active');
}
function showMsg(id,text,show=true){const el=document.getElementById(id);el.textContent=text;el.classList.toggle('show',show);}
function doLogin(){
  const email=document.getElementById('login-email').value.trim();
  const pass=document.getElementById('login-pass').value;
  const users=getUsers();
  if(!email||!pass){showMsg('login-err','Veuillez remplir tous les champs.');return;}
  if(!users[email]){showMsg('login-err','Email inconnu. Créez un compte.');return;}
  if(users[email].pass!==pass){showMsg('login-err','Mot de passe incorrect.');return;}
  setCurrentUser(users[email]);
  initDashboard();
}
function doRegister(){
  const name=document.getElementById('reg-name').value.trim();
  const email=document.getElementById('reg-email').value.trim();
  const region=document.getElementById('reg-region').value;
  const pass=document.getElementById('reg-pass').value;
  const pass2=document.getElementById('reg-pass2').value;
  showMsg('reg-err','',false); showMsg('reg-ok','',false);
  if(!name||!email||!region||!pass){showMsg('reg-err','Veuillez remplir tous les champs.');return;}
  if(pass.length<6){showMsg('reg-err','Le mot de passe doit comporter au moins 6 caractères.');return;}
  if(pass!==pass2){showMsg('reg-err','Les mots de passe ne correspondent pas.');return;}
  const users=getUsers();
  if(users[email]){showMsg('reg-err','Un compte avec cet email existe déjà.');return;}
  users[email]={name,email,pass,region};
  saveUsers(users); setCurrentUser(users[email]);
  showMsg('reg-ok','Compte créé ! Connexion en cours...');
  setTimeout(()=>initDashboard(),1000);
}
function doLogout(){
  localStorage.removeItem('hsb_current');
  document.getElementById('screen-dashboard').classList.remove('active');
  document.getElementById('screen-auth').classList.add('active');
  document.getElementById('screen-lesson').classList.remove('active');
  showMsg('login-err','',false);
  document.getElementById('login-email').value='';
  document.getElementById('login-pass').value='';
}

// ════════════════════════════════════════════
// DASHBOARD INIT
// ════════════════════════════════════════════
function initDashboard(){
  document.getElementById('screen-auth').classList.remove('active');
  document.getElementById('screen-dashboard').classList.add('active');
  document.getElementById('screen-lesson').classList.remove('active');
  const u=getCurrentUser();
  const ini=u.name.split(' ').map(p=>p[0]).join('').toUpperCase().slice(0,2);
  document.getElementById('sb-avatar').textContent=ini;
  document.getElementById('sb-name').textContent=u.name;
  renderHome(); renderModulesPage(); renderQuizSelect(); renderRessources();
  showPage('home');
}

// ════════════════════════════════════════════
// NAVIGATION
// ════════════════════════════════════════════
function showPage(page){
  document.querySelectorAll('.page').forEach(p=>p.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(n=>n.classList.remove('active'));
  document.getElementById(`page-${page}`).classList.add('active');
  document.querySelector(`[data-page="${page}"]`).classList.add('active');
  if(page==='certificat') renderCertificat();
  if(page==='profil') renderProfil();
  closeSidebar();
}
function toggleSidebar(){
  document.getElementById('sidebar').classList.toggle('open');
  document.getElementById('overlay').classList.toggle('show');
}
function closeSidebar(){
  document.getElementById('sidebar').classList.remove('open');
  document.getElementById('overlay').classList.remove('show');
}

// ════════════════════════════════════════════
// HOME
// ════════════════════════════════════════════
function renderHome(){
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  const modDone=prog.modDone.length;
  const quizDone=Object.keys(prog.quizScores).filter(k=>prog.quizScores[k]>=60).length;
  const scores=Object.values(prog.quizScores);
  const avgScore=scores.length?Math.round(scores.reduce((a,b)=>a+b,0)/scores.length):null;
  const certOk=modDone>=8&&quizDone>=8&&avgScore>=70;
  const pct=Math.round((modDone/8)*100);
  document.getElementById('welcome-msg').textContent=`Bonjour, ${u.name.split(' ')[0]} !`;
  document.getElementById('stat-modules').textContent=`${modDone}/8`;
  document.getElementById('stat-quiz').textContent=`${quizDone}/8`;
  document.getElementById('stat-score').textContent=avgScore?`${avgScore}%`:'–';
  document.getElementById('stat-cert').textContent=certOk?'Oui ✓':'Non';
  // ring
  const circ=238.76; const offset=circ-(pct/100*circ);
  document.getElementById('ring-circle').style.strokeDashoffset=offset;
  document.getElementById('ring-pct').textContent=`${pct}%`;
  // modules mini
  const ml=document.getElementById('modules-mini-list');
  ml.innerHTML=MODULES.map(m=>{
    const done=prog.modDone.includes(m.id);
    const lessonsDone=Object.keys(prog.lessons).filter(k=>k.startsWith(m.id+'-')&&prog.lessons[k]).length;
    const total=m.lessons.length; const lpct=Math.round((lessonsDone/total)*100);
    const status=done?'done':(lessonsDone>0?'active-mod':'');
    const badge=done?`<span class="mod-mini-badge badge-done">Terminé</span>`:(lessonsDone>0?`<span class="mod-mini-badge badge-active">En cours</span>`:`<span class="mod-mini-badge badge-locked">Non commencé</span>`);
    return `<div class="mod-mini ${status}" onclick="openModule(${m.id})">
      <div class="mod-mini-head"><span class="mod-mini-title">${m.icon} ${m.title}</span>${badge}</div>
      <div style="font-family:'Space Mono',monospace;font-size:.6rem;color:#aaa">${lessonsDone}/${total} leçons</div>
      <div class="mod-mini-progress"><div class="mod-mini-progress-bar" style="width:${lpct}%"></div></div>
    </div>`;
  }).join('');
  // next step
  const nextMod=MODULES.find(m=>!prog.modDone.includes(m.id));
  const ns=document.getElementById('next-step-card');
  if(certOk){
    ns.innerHTML=`<div style="font-size:1.5rem;margin-bottom:.5rem">🏅</div><strong style="font-family:'Playfair Display',serif;font-size:1.1rem">Félicitations ! Votre certificat est disponible.</strong><br><span style="font-size:.85rem;color:#6a5a40">Accédez à l'onglet Certificat pour le télécharger.</span><br><br><button class="btn btn-vert" onclick="showPage('certificat')">Voir mon certificat</button>`;
  } else if(nextMod){
    const nq=QUIZZES.find(q=>q.modId===nextMod.id);
    ns.innerHTML=`<div style="font-family:'Space Mono',monospace;font-size:.6rem;color:var(--terre);text-transform:uppercase;letter-spacing:.1em;margin-bottom:.5rem">Prochaine étape</div><strong style="font-family:'Playfair Display',serif;font-size:1.1rem">${nextMod.icon} ${nextMod.title}</strong><br><span style="font-size:.82rem;color:#6a5a40">Commencez ce module pour avancer dans votre formation.</span><br><br><button class="btn btn-terre" onclick="openModule(${nextMod.id})">Ouvrir ce module →</button>`;
  } else {
    const nextQuiz=QUIZZES.find(q=>!prog.quizScores[q.modId]||prog.quizScores[q.modId]<60);
    if(nextQuiz){ns.innerHTML=`<div style="font-family:'Space Mono',monospace;font-size:.6rem;color:var(--terre);text-transform:uppercase;letter-spacing:.1em;margin-bottom:.5rem">Quiz disponible</div><strong style="font-family:'Playfair Display',serif;font-size:1.1rem">📝 ${nextQuiz.title}</strong><br><span style="font-size:.82rem;color:#6a5a40">Passez ce quiz pour valider votre module.</span><br><br><button class="btn btn-terre" onclick="startQuiz(${nextQuiz.modId})">Passer le quiz →</button>`;}
  }
}

// ════════════════════════════════════════════
// MODULES PAGE
// ════════════════════════════════════════════
function renderModulesPage(){
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  const grid=document.getElementById('modules-grid');
  grid.innerHTML=MODULES.map((m,i)=>{
    const done=prog.modDone.includes(m.id);
    const lessonsDone=Object.keys(prog.lessons).filter(k=>k.startsWith(m.id+'-')&&prog.lessons[k]).length;
    const lpct=Math.round((lessonsDone/m.lessons.length)*100);
    const locked=i>0&&!prog.modDone.includes(MODULES[i-1].id);
    const icon=done?'✅':(locked?'🔒':'📖');
    return `<div class="mod-card ${done?'done':''} ${locked?'locked':''}" onclick="${locked?'showToast(\"Terminez d\'abord le module précédent.\",true)':'openModule('+m.id+')'}">
      <div class="mod-card-top">
        <span class="mod-num">Module ${String(m.id).padStart(2,'0')}</span>
        <span class="mod-status-icon">${icon}</span>
      </div>
      <div class="mod-title">${m.icon} ${m.title}</div>
      <div class="mod-desc">${m.lessons.length} leçons · ${m.duration}</div>
      <div class="mod-meta"><span>⏱ ${m.duration}</span><span>📖 ${m.lessons.length} leçons</span>${done?'<span style="color:var(--ok)">✓ Terminé</span>':''}</div>
      <div class="mod-progress-bar-wrap"><div class="mod-progress-bar" style="width:${lpct}%"></div></div>
    </div>`;
  }).join('');
}

// ════════════════════════════════════════════
// LESSON VIEW
// ════════════════════════════════════════════
let currentModId=null, currentLessonId=null;
function openModule(modId){
  currentModId=modId;
  const mod=MODULES.find(m=>m.id===modId);
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  // find first undone lesson
  const firstLesson=mod.lessons.find(l=>!prog.lessons[l.id])||mod.lessons[0];
  openLesson(modId,firstLesson.id);
}
function openLesson(modId,lessonId){
  currentModId=modId; currentLessonId=lessonId;
  document.getElementById('screen-dashboard').classList.remove('active');
  document.getElementById('screen-lesson').classList.add('active');
  renderLessonSidebar(); renderLessonContent();
}
function renderLessonSidebar(){
  const mod=MODULES.find(m=>m.id===currentModId);
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  const list=document.getElementById('lesson-list');
  list.innerHTML=`<div style="font-family:'Playfair Display',serif;font-size:.9rem;color:var(--terre);margin-bottom:.75rem;padding-bottom:.5rem;border-bottom:1px solid rgba(255,255,255,.06)">${mod.icon} ${mod.title}</div>`;
  list.innerHTML+=mod.lessons.map(l=>{
    const done=prog.lessons[l.id];
    const active=l.id===currentLessonId;
    return `<div class="lesson-list-item ${active?'active-lesson':''} ${done?'done-lesson':''}" onclick="openLesson(${currentModId},'${l.id}')">
      <span class="l-icon">${done?'✅':l.type==='video'?'🎬':'📄'}</span>
      <span class="l-title">${l.title}</span>
    </div>`;
  }).join('');
}
function renderLessonContent(){
  const mod=MODULES.find(m=>m.id===currentModId);
  const lesson=mod.lessons.find(l=>l.id===currentLessonId);
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  const done=prog.lessons[lesson.id];
  const idx=mod.lessons.indexOf(lesson);
  const prev=idx>0?mod.lessons[idx-1]:null;
  const next=idx<mod.lessons.length-1?mod.lessons[idx+1]:null;
  const allDone=mod.lessons.every(l=>prog.lessons[l.id]);
  const main=document.getElementById('lesson-main');
  main.innerHTML=`
    <div class="lesson-header">
      <div class="lesson-mod-label">Module ${mod.id} – ${mod.title}</div>
      <h1 class="lesson-title">${lesson.title}</h1>
      <div class="lesson-meta">
        <span>${lesson.type==='video'?'🎬 Vidéo':'📄 Lecture'}</span>
        <span>⏱ ${lesson.duration}</span>
        ${done?'<span style="color:var(--ok)">✅ Terminée</span>':''}
      </div>
    </div>
    ${lesson.type==='video'?`
    <div class="video-placeholder">
      <button class="play-btn" onclick="playVideo(this)">▶</button>
      <div class="video-label">Cliquez pour lancer la démonstration vidéo</div>
    </div>`:''}
    <div class="lesson-body">${lesson.content}</div>
    <div class="lesson-nav">
      <div>${prev?`<button class="btn btn-outline" onclick="openLesson(${currentModId},'${prev.id}')">← Précédent</button>`:'<span></span>'}</div>
      <div style="display:flex;gap:1rem;align-items:center">
        ${!done?`<button class="mark-done-btn" onclick="markLessonDone('${lesson.id}',${mod.id})">Marquer comme terminée ✓</button>`:`<button class="mark-done-btn already-done">Leçon terminée ✅</button>`}
        ${next?`<button class="btn btn-terre" onclick="openLesson(${currentModId},'${next.id}')">Suivant →</button>`:
          allDone?`<button class="btn btn-vert" onclick="promptQuiz(${mod.id})">Passer le quiz →</button>`:
          `<button class="btn btn-vert" onclick="markLessonDone('${lesson.id}',${mod.id},true)">Terminer le module</button>`}
      </div>
    </div>`;
}
function playVideo(btn){
  btn.parentElement.innerHTML=`<div style="width:100%;height:100%;display:flex;flex-direction:column;align-items:center;justify-content:center;background:rgba(0,0,0,.3)"><div style="font-size:3rem;animation:spin 2s linear infinite">⏳</div><p style="font-family:'Space Mono',monospace;font-size:.65rem;color:rgba(229,213,163,.5);margin-top:1rem;letter-spacing:.1em;text-transform:uppercase">Vidéo disponible dans la version complète déployée</p><p style="font-size:.75rem;color:rgba(229,213,163,.3);margin-top:.5rem">Les vidéos nécessitent un hébergement externe (YouTube, Vimeo)</p></div>`;
}
function markLessonDone(lessonId,modId,redirect=false){
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  prog.lessons[lessonId]=true;
  const mod=MODULES.find(m=>m.id===modId);
  const allDone=mod.lessons.every(l=>prog.lessons[l.id]);
  if(allDone&&!prog.modDone.includes(modId)){
    prog.modDone.push(modId);
    showToast(`🎉 Module ${modId} terminé !`);
  }
  saveUserProgress(u.email,prog);
  renderLessonSidebar(); renderLessonContent();
  renderHome(); renderModulesPage();
  if(redirect&&allDone) promptQuiz(modId);
}
function promptQuiz(modId){
  if(confirm('Excellent ! Vous avez terminé toutes les leçons de ce module. Voulez-vous passer le quiz maintenant ?')){
    backToDashboard(); showPage('quiz'); startQuiz(modId);
  }
}
function backToDashboard(){
  document.getElementById('screen-lesson').classList.remove('active');
  document.getElementById('screen-dashboard').classList.add('active');
  renderHome(); renderModulesPage();
}

// ════════════════════════════════════════════
// QUIZ
// ════════════════════════════════════════════
let activeQuiz=null, currentQ=0, answers=[], answered=false;
function renderQuizSelect(){
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  const grid=document.getElementById('quiz-select-grid');
  grid.innerHTML=QUIZZES.map(q=>{
    const modDone=prog.modDone.includes(q.modId);
    const score=prog.quizScores[q.modId];
    const passed=score>=60;
    const locked=!modDone;
    return `<div class="mod-card ${passed?'done':''} ${locked?'locked':''}" onclick="${locked?`showToast('Terminez d\\'abord le module ${q.modId}.',true)`:`startQuiz(${q.modId})`}" style="cursor:${locked?'not-allowed':'pointer'}">
      <div class="mod-card-top">
        <span class="mod-num">Module ${String(q.modId).padStart(2,'0')}</span>
        <span>${locked?'🔒':passed?'✅':'📝'}</span>
      </div>
      <div class="mod-title">${q.title}</div>
      <div class="mod-meta">
        <span>❓ ${q.questions.length} questions</span>
        ${score!==undefined?`<span style="color:${passed?'var(--ok)':'var(--err)'}">${score}% ${passed?'✓':'✗'}</span>`:'<span>Non passé</span>'}
      </div>
    </div>`;
  }).join('');
}
function startQuiz(modId){
  activeQuiz=QUIZZES.find(q=>q.modId===modId);
  currentQ=0; answers=new Array(activeQuiz.questions.length).fill(null); answered=false;
  document.getElementById('quiz-select-view').style.display='none';
  document.getElementById('quiz-active-view').style.display='block';
  document.getElementById('quiz-result-view').style.display='none';
  document.getElementById('quiz-mod-label').textContent=`Module ${modId}`;
  document.getElementById('quiz-title').textContent=activeQuiz.title;
  renderQuestion();
}
function renderQuestion(){
  const q=activeQuiz.questions[currentQ]; answered=false;
  const fill=((currentQ+1)/activeQuiz.questions.length*100);
  document.getElementById('quiz-fill').style.width=fill+'%';
  const body=document.getElementById('quiz-body');
  const letters=['A','B','C','D'];
  body.innerHTML=`<div class="question-card">
    <div class="question-num">Question ${currentQ+1} sur ${activeQuiz.questions.length}</div>
    <div class="question-text">${q.q}</div>
    <div class="options">${q.opts.map((o,i)=>`
      <button class="option-btn" onclick="selectOption(${i})" id="opt-${i}">
        <span class="option-letter">${letters[i]}</span>${o}
      </button>`).join('')}
    </div>
    <div class="explanation" id="exp"></div>
  </div>
  <div class="quiz-nav">
    <span style="font-family:'Space Mono',monospace;font-size:.6rem;color:#aaa">${currentQ+1}/${activeQuiz.questions.length}</span>
    <button class="btn btn-terre" id="next-btn" style="display:none" onclick="nextQuestion()">
      ${currentQ===activeQuiz.questions.length-1?'Voir les résultats':'Question suivante →'}
    </button>
  </div>`;
}
function selectOption(i){
  if(answered) return; answered=true;
  const q=activeQuiz.questions[currentQ]; answers[currentQ]=i;
  const correct=q.ans===i;
  document.querySelectorAll('.option-btn').forEach((btn,idx)=>{
    if(idx===q.ans) btn.classList.add('correct');
    else if(idx===i&&!correct) btn.classList.add('wrong');
    btn.onclick=null;
  });
  const exp=document.getElementById('exp');
  exp.textContent=q.exp; exp.classList.add('show',correct?'ok-exp':'err-exp');
  document.getElementById('next-btn').style.display='block';
}
function nextQuestion(){
  currentQ++;
  if(currentQ>=activeQuiz.questions.length) showQuizResult();
  else renderQuestion();
}
function showQuizResult(){
  const correct=answers.filter((a,i)=>a===activeQuiz.questions[i].ans).length;
  const total=activeQuiz.questions.length;
  const score=Math.round((correct/total)*100);
  const pass=score>=60;
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  const prev=prog.quizScores[activeQuiz.modId]||0;
  if(score>prev) prog.quizScores[activeQuiz.modId]=score;
  saveUserProgress(u.email,prog);
  renderQuizSelect(); renderHome();
  document.getElementById('quiz-active-view').style.display='none';
  const rv=document.getElementById('quiz-result-view');
  rv.style.display='block';
  rv.innerHTML=`<div class="result-card">
    <div class="result-score ${pass?'pass':'fail'}">${score}%</div>
    <div class="result-label">${correct}/${total} bonnes réponses</div>
    <div class="result-msg">${pass?
      `🎉 Bravo ! Vous avez réussi ce quiz avec ${score}%. Le module ${activeQuiz.modId} est validé dans votre progression.`:
      `Vous avez obtenu ${score}%. Il faut 60% minimum pour valider. Relisez les leçons et réessayez !`}
    </div>
    <div class="result-actions">
      ${!pass?`<button class="btn btn-outline" onclick="startQuiz(${activeQuiz.modId})">Réessayer le quiz</button>`:''}
      <button class="btn btn-terre" onclick="exitQuiz()">Retour aux quiz</button>
      ${pass?`<button class="btn btn-vert" onclick="showPage('certificat')">Voir mon certificat</button>`:''}
    </div>
  </div>`;
}
function exitQuiz(){
  activeQuiz=null; currentQ=0;
  document.getElementById('quiz-active-view').style.display='none';
  document.getElementById('quiz-result-view').style.display='none';
  document.getElementById('quiz-select-view').style.display='block';
}

// ════════════════════════════════════════════
// RESSOURCES
// ════════════════════════════════════════════
function renderRessources(){
  const grid=document.getElementById('ressources-grid');
  grid.innerHTML=RESSOURCES.map(r=>`
    <div class="res-card">
      <div class="res-icon">${r.icon}</div>
      <div class="res-info">
        <h4>${r.title}</h4>
        <p>${r.desc}</p>
        <span class="res-type">${r.type}</span>
        <button class="res-download-btn" onclick="downloadRes('${r.title}')">⬇ Télécharger</button>
      </div>
    </div>`).join('');
}
function downloadRes(title){
  showToast(`"${title}" sera disponible dans la version déployée avec serveur de fichiers.`);
}

// ════════════════════════════════════════════
// CERTIFICAT
// ════════════════════════════════════════════
function renderCertificat(){
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  const modDone=prog.modDone.length;
  const scores=Object.values(prog.quizScores);
  const quizDone=scores.filter(s=>s>=60).length;
  const avgScore=scores.length?Math.round(scores.reduce((a,b)=>a+b,0)/scores.length):0;
  const certOk=modDone>=8&&quizDone>=8&&avgScore>=70;
  const cc=document.getElementById('cert-content');
  if(certOk){
    const today=new Date().toLocaleDateString('fr-FR',{day:'numeric',month:'long',year:'numeric'});
    cc.innerHTML=`<div class="cert-wrap"><div class="cert">
      <div class="cert-top">Formation professionnelle en ligne · Burkina Faso</div>
      <div class="cert-seal">🌱</div>
      <div class="cert-title">Certificat de Compétences</div>
      <div class="cert-sub">Culture Hors Sol Sahélienne</div>
      <p style="font-size:.85rem;color:#aaa;margin-bottom:1rem">Décerné à</p>
      <div class="cert-name">${u.name}</div>
      <div class="cert-body">
        a suivi avec succès et validé l'intégralité de la formation<br>
        <span class="cert-formation">« Culture Hors Sol au Burkina Faso »</span><br>
        dispensée sur la plateforme Culture Hors Sol BF.
      </div>
      <div class="cert-meta">
        <div class="cert-meta-item"><div class="cert-meta-label">Score moyen</div><div class="cert-meta-val">${avgScore}%</div></div>
        <div class="cert-meta-item"><div class="cert-meta-label">Date d'obtention</div><div class="cert-meta-val">${today}</div></div>
        <div class="cert-meta-item"><div class="cert-meta-label">Modules validés</div><div class="cert-meta-val">8 / 8</div></div>
        <div class="cert-meta-item"><div class="cert-meta-label">Région</div><div class="cert-meta-val">${u.region||'Burkina Faso'}</div></div>
      </div>
    </div></div>
    <div style="text-align:center;margin-top:1rem">
      <button class="btn btn-terre" onclick="printCert()">🖨 Imprimer le certificat</button>
    </div>`;
  } else {
    const items=[
      {label:`Modules terminés (${modDone}/8)`,done:modDone>=8},
      {label:`Quiz réussis à 60%+ (${quizDone}/8)`,done:quizDone>=8},
      {label:`Score moyen ≥ 70% (${avgScore||0}%)`,done:avgScore>=70}
    ];
    cc.innerHTML=`<div class="locked-cert">
      <div style="font-size:3rem;margin-bottom:1rem">🔒</div>
      <h3>Certificat non encore disponible</h3>
      <p>Complétez les conditions ci-dessous pour débloquer votre certificat.</p>
      <div class="progress-items">${items.map(it=>`
        <div class="progress-item">
          <span>${it.label}</span>
          <span>${it.done?'✅':'⏳'}</span>
        </div>`).join('')}
      </div>
      <button class="btn btn-terre" onclick="showPage('modules')">Continuer ma formation →</button>
    </div>`;
  }
}
function printCert(){window.print();}

// ════════════════════════════════════════════
// PROFIL
// ════════════════════════════════════════════
function renderProfil(){
  const u=getCurrentUser(); const prog=getUserProgress(u.email);
  const ini=u.name.split(' ').map(p=>p[0]).join('').toUpperCase().slice(0,2);
  document.getElementById('profil-av').textContent=ini;
  document.getElementById('profil-name-disp').textContent=u.name;
  document.getElementById('profil-email-disp').textContent=u.email;
  document.getElementById('edit-name').value=u.name;
  document.getElementById('edit-email').value=u.email;
  document.getElementById('edit-region').value=u.region||'';
  const modDone=prog.modDone.length;
  const scores=Object.values(prog.quizScores);
  const avg=scores.length?Math.round(scores.reduce((a,b)=>a+b,0)/scores.length):0;
  const lessonsDone=Object.keys(prog.lessons).filter(k=>prog.lessons[k]).length;
  document.getElementById('profil-stats').innerHTML=`
    <div class="ps-item"><span>Modules terminés</span><span>${modDone}/8</span></div>
    <div class="ps-item"><span>Leçons complétées</span><span>${lessonsDone}</span></div>
    <div class="ps-item"><span>Score moyen aux quiz</span><span>${avg||'–'}%</span></div>
    <div class="ps-item"><span>Région</span><span>${u.region||'–'}</span></div>`;
}
function saveProfile(){
  const u=getCurrentUser();
  const users=getUsers();
  u.name=document.getElementById('edit-name').value.trim()||u.name;
  u.email=document.getElementById('edit-email').value.trim()||u.email;
  u.region=document.getElementById('edit-region').value;
  users[u.email]=u;
  saveUsers(users); setCurrentUser(u);
  document.getElementById('sb-name').textContent=u.name;
  const ini=u.name.split(' ').map(p=>p[0]).join('').toUpperCase().slice(0,2);
  document.getElementById('sb-avatar').textContent=ini;
  showMsg('profil-ok','Profil mis à jour avec succès !');
  renderProfil();
  setTimeout(()=>showMsg('profil-ok','',false),3000);
}

// ════════════════════════════════════════════
// TOAST
// ════════════════════════════════════════════
function showToast(msg,err=false){
  const t=document.getElementById('toast');
  t.textContent=msg;
  t.className='toast'+(err?' toast-err':'')+' show';
  setTimeout(()=>t.classList.remove('show'),3500);
}

// ════════════════════════════════════════════
// AUTO-LOGIN
// ════════════════════════════════════════════
window.addEventListener('load',()=>{
  const u=getCurrentUser();
  if(u) initDashboard();
});
</script>
</body>
</html>
