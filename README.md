<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nini Boutique | Nike P-6000 Street</title>
<link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
<link rel="icon" type="image/svg+xml" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect width='64' height='64' rx='14' fill='%23090909'/%3E%3Cpath d='M12 48 L24 18 L36 42 L48 18' stroke='%23e50914' stroke-width='5' fill='none' stroke-linecap='round' stroke-linejoin='round'/%3E%3Ccircle cx='50' cy='18' r='4' fill='%231e90ff'/%3E%3C/svg%3E">

<style>
:root{
  --bg:#080808; --card:#111; --border:#242424; --white:#fff;
  --grey:#ccc; --muted:#888; --red:#e50914; --blue:#1e90ff;
  --red-glow:rgba(229,9,20,.55); --blue-glow:rgba(30,144,255,.45);
}
*{margin:0;padding:0;box-sizing:border-box}
body{
  font-family:'Montserrat',sans-serif;background:var(--bg);color:var(--white);
  line-height:1.6;min-height:100vh;position:relative;overflow-x:hidden;
}
.bg-nike-3d{
  position:fixed;top:50%;left:50%;
  transform:translate(-50%,-50%) perspective(900px) rotateX(18deg) rotateY(-18deg) rotateZ(-8deg);
  z-index:0;pointer-events:none;user-select:none;
  font-weight:900;font-size:34vw;letter-spacing:1vw;color:#1a1a1a;
  text-transform:uppercase;line-height:1;white-space:nowrap;
  text-shadow:
    1px 1px 0 #2a2a2a,2px 2px 0 #252525,3px 3px 0 #202020,
    4px 4px 0 #1c1c1c,5px 5px 0 #181818,6px 6px 0 #141414,
    7px 7px 0 #101010,8px 8px 0 #0c0c0c,
    15px 15px 25px rgba(0,0,0,.95),
    0 0 80px rgba(229,9,20,.18),0 0 120px rgba(30,144,255,.12);
  -webkit-text-stroke:1px rgba(255,255,255,.06);
  animation:float3D 7s ease-in-out infinite;
}
@keyframes float3D{
  0%,100%{transform:translate(-50%,-50%) perspective(900px) rotateX(18deg) rotateY(-18deg) rotateZ(-8deg) translateY(0)}
  50%{transform:translate(-50%,-50%) perspective(900px) rotateX(18deg) rotateY(-18deg) rotateZ(-8deg) translateY(-18px)}
}
body::after{
  content:"";position:fixed;inset:0;
  background:
    radial-gradient(circle at 80% 20%,rgba(229,9,20,.14),transparent 45%),
    radial-gradient(circle at 15% 85%,rgba(30,144,255,.12),transparent 45%);
  pointer-events:none;z-index:0;
}
header,main,footer{position:relative;z-index:1}
header{
  background:rgba(8,8,8,.92);backdrop-filter:blur(10px);
  border-bottom:1px solid var(--border);padding:12px 5%;
  display:flex;justify-content:space-between;align-items:center;
  position:sticky;top:0;z-index:100;flex-wrap:wrap;gap:10px;
}
.logo{display:flex;align-items:center;gap:12px;text-decoration:none}
.logo-badge{
  width:50px;height:50px;display:flex;align-items:center;justify-content:center;
  background:#0d0d0d;border:1.5px solid var(--blue);
  clip-path:polygon(12% 0,100% 0,88% 100%,0 100%);
  box-shadow:0 0 16px var(--red-glow),inset 0 0 12px rgba(30,144,255,.25);
}
.logo-badge span{
  font-weight:900;font-size:1.15rem;color:#fff;
  text-shadow:2px 2px 0 var(--red),-1px -1px 0 var(--blue);
}
.logo-main{font-weight:900;font-size:1.25rem;text-transform:uppercase;color:#fff}
.logo-main span{color:var(--red)}
.logo-sub{font-size:.55rem;letter-spacing:3.5px;text-transform:uppercase;color:var(--blue);font-weight:700}
.header-title{
  font-size:.78rem;letter-spacing:3px;text-transform:uppercase;font-weight:700;
  color:#fff;border:1px solid var(--blue);padding:6px 14px;border-radius:30px;
  box-shadow:0 0 15px var(--blue-glow);
}
.hero{text-align:center;padding:45px 5% 15px}
.hero h1{font-weight:900;text-transform:uppercase;font-size:2.6rem;margin-bottom:8px}
.hero h1 em{color:var(--red);font-style:normal}
.hero h1 span{color:var(--blue)}
.hero p{font-size:.85rem;color:var(--grey);letter-spacing:2.5px;text-transform:uppercase}
.search-section{
  max-width:700px;margin:0 auto 25px;padding:0 5%;
  display:flex;gap:10px;align-items:center;
}
.search-box{position:relative;flex:1}
.search-box i{
  position:absolute;left:16px;top:50%;transform:translateY(-50%);
  color:var(--blue);font-size:.95rem;pointer-events:none;
}
#searchInput{
  width:100%;padding:14px 16px 14px 44px;
  background:#141414;border:1.5px solid #2e2e2e;border-radius:30px;
  color:#fff;font-family:'Montserrat',sans-serif;font-size:.9rem;
  outline:none;transition:.3s ease;
}
#searchInput::placeholder{color:#777}
#searchInput:focus{border-color:var(--blue);box-shadow:0 0 18px var(--blue-glow);background:#181818}
.btn-clear{
  padding:14px 20px;background:transparent;border:1.5px solid var(--red);
  color:var(--red);border-radius:30px;font-weight:700;font-size:.75rem;
  letter-spacing:1.5px;text-transform:uppercase;cursor:pointer;
  transition:.3s ease;font-family:'Montserrat',sans-serif;
}
.btn-clear:hover{background:var(--red);color:#fff}
.no-result{display:none;text-align:center;color:var(--muted);font-size:.9rem;padding:20px;letter-spacing:1px}
.products{
  display:grid;grid-template-columns:repeat(3,1fr);gap:30px;
  padding:10px 5% 70px;max-width:1300px;margin:0 auto;
}
.card{
  background:var(--card);border:1px solid var(--border);border-radius:10px;
  overflow:hidden;display:flex;flex-direction:column;
  transition:.3s ease;box-shadow:0 10px 28px rgba(0,0,0,.65);
}
.card.hide{display:none}
.card:hover{transform:translateY(-7px);border-color:var(--blue);box-shadow:0 16px 42px rgba(30,144,255,.3)}
.card-visual{position:relative;width:100%;height:480px;overflow:hidden;background:#151515}
.card-visual img{width:100%;height:100%;object-fit:cover;object-position:center top;display:block;transition:transform .6s ease}
.card:hover .card-visual img{transform:scale(1.05)}
.visual-overlay{
  position:absolute;inset:0;
  background:linear-gradient(to top,rgba(0,0,0,.85) 0%,rgba(0,0,0,.05) 45%,rgba(0,0,0,.35) 100%);
  pointer-events:none;
}
.visual-tag{
  position:absolute;top:14px;left:14px;background:rgba(8,8,8,.88);
  border-left:3px solid var(--red);padding:6px 12px;font-size:.65rem;
  font-weight:800;letter-spacing:2px;text-transform:uppercase;color:#fff;
}
.visual-tag.blue{border-left-color:var(--blue)}
.visual-brand{position:absolute;bottom:12px;right:14px;font-size:.65rem;font-weight:800;letter-spacing:2px;text-transform:uppercase;color:rgba(255,255,255,.9)}
.visual-brand strong{color:var(--red)}
.card-body{padding:22px;display:flex;flex-direction:column;gap:14px}
.card-body h2{font-size:1.12rem;font-weight:800;text-transform:uppercase}
.card-desc{font-size:.8rem;color:var(--grey)}
.price{font-size:1.45rem;font-weight:900;color:var(--red);text-shadow:0 0 12px rgba(229,9,20,.35)}
.size-label{font-size:.75rem;font-weight:600;text-transform:uppercase;color:var(--muted);display:block;margin-bottom:4px}
.sizes{display:flex;gap:8px;flex-wrap:wrap}
.size-btn{
  width:40px;height:40px;border:1px solid #444;background:#1a1a1a;color:#fff;
  font-weight:600;font-size:.85rem;cursor:pointer;border-radius:4px;
  transition:.3s ease;font-family:'Montserrat',sans-serif;
}
.size-btn:hover{border-color:var(--blue);color:var(--blue)}
.size-btn.active{background:var(--blue);color:#fff;border-color:var(--blue);box-shadow:0 0 14px var(--blue-glow)}
.btn-buy{
  margin-top:6px;width:100%;padding:14px;background:var(--red);color:#fff;
  border:none;font-weight:800;font-size:.78rem;letter-spacing:1.8px;
  text-transform:uppercase;cursor:pointer;border-radius:4px;
  transition:.3s ease;font-family:'Montserrat',sans-serif;
  box-shadow:0 4px 16px rgba(229,9,20,.4);
}
.btn-buy:hover{background:#ff1a25;box-shadow:0 6px 22px rgba(229,9,20,.6)}
.order-section{
  max-width:750px;margin:0 auto 70px;background:var(--card);
  border:1px solid var(--border);border-radius:10px;padding:35px;
  box-shadow:0 12px 32px rgba(0,0,0,.7);
}
.order-section h2{font-weight:900;text-transform:uppercase;font-size:1.5rem;text-align:center;margin-bottom:8px}
.order-section p.sub{text-align:center;font-size:.82rem;color:var(--muted);margin-bottom:25px}
.order-summary{background:#1a1a1a;border:1px dashed var(--blue);padding:15px 18px;border-radius:6px;margin-bottom:25px;font-size:.88rem;color:var(--grey)}
.form-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.form-group{display:flex;flex-direction:column;gap:6px}
.form-group.full{grid-column:1/-1}
.form-group label{font-size:.75rem;font-weight:700;text-transform:uppercase;color:var(--grey)}
.form-group input,.form-group textarea{
  padding:12px 14px;border:1px solid #3a3a3a;background:#1a1a1a;color:#fff;
  border-radius:5px;font-family:'Montserrat',sans-serif;font-size:.9rem;outline:none;transition:.3s ease;
}
.form-group input:focus,.form-group textarea:focus{border-color:var(--blue);box-shadow:0 0 10px rgba(30,144,255,.3)}
.btn-submit{
  grid-column:1/-1;margin-top:10px;padding:16px;
  background:linear-gradient(90deg,var(--red),#a8060f);color:#fff;border:none;
  font-weight:800;font-size:.82rem;letter-spacing:2px;text-transform:uppercase;
  cursor:pointer;border-radius:5px;transition:.3s ease;
  font-family:'Montserrat',sans-serif;box-shadow:0 4px 18px rgba(229,9,20,.45);
}
.btn-submit:hover{background:linear-gradient(90deg,#ff1a25,var(--red))}
.btn-submit:disabled{opacity:.6;cursor:not-allowed}
.success-msg{
  display:none;margin-top:16px;padding:14px;background:#102a43;color:#90cdf4;
  border:1px solid var(--blue);border-radius:6px;font-size:.9rem;text-align:center;font-weight:600;
}
footer{text-align:center;padding:25px 5%;border-top:1px solid var(--border);font-size:.78rem;color:var(--muted);background:#080808}
footer strong{color:var(--red)}
footer span{color:var(--blue)}

/* BOT */
.bot-fab{
  position:fixed;bottom:24px;right:24px;z-index:2000;
  width:62px;height:62px;border-radius:50%;border:none;cursor:pointer;
  background:linear-gradient(135deg,var(--red),#a8060f);
  color:#fff;font-size:1.6rem;display:flex;align-items:center;justify-content:center;
  box-shadow:0 6px 24px rgba(229,9,20,.6),0 0 0 3px rgba(30,144,255,.35);
  transition:transform .25s ease;
}
.bot-fab:hover{transform:scale(1.08)}
.bot-fab .ping{
  position:absolute;top:-4px;right:-4px;width:14px;height:14px;
  background:var(--blue);border-radius:50%;box-shadow:0 0 10px var(--blue);
}
.bot-window{
  position:fixed;bottom:100px;right:24px;z-index:2000;
  width:360px;max-width:calc(100vw - 32px);height:520px;max-height:calc(100vh - 130px);
  background:#111;border:1px solid var(--blue);border-radius:16px;
  box-shadow:0 20px 60px rgba(0,0,0,.85),0 0 30px rgba(30,144,255,.25);
  display:none;flex-direction:column;overflow:hidden;
}
.bot-window.open{display:flex;animation:botPop .25s ease}
@keyframes botPop{from{opacity:0;transform:translateY(15px) scale(.96)}to{opacity:1;transform:none}}
.bot-header{
  background:linear-gradient(90deg,#0d0d0d,#161616);
  padding:14px 16px;display:flex;align-items:center;gap:10px;
  border-bottom:1px solid var(--border);
}
.bot-avatar{
  width:38px;height:38px;border-radius:50%;
  background:linear-gradient(135deg,var(--blue),#0b5ed7);
  display:flex;align-items:center;justify-content:center;color:#fff;font-size:1.05rem;
  box-shadow:0 0 12px var(--blue-glow);
}
.bot-header-info{flex:1}
.bot-header-info strong{display:block;font-size:.88rem;letter-spacing:.5px}
.bot-header-info span{font-size:.68rem;color:#4ade80;letter-spacing:1px}
.bot-close{background:none;border:none;color:#ccc;font-size:1.3rem;cursor:pointer}
.bot-close:hover{color:var(--red)}
.bot-messages{
  flex:1;overflow-y:auto;padding:16px;display:flex;flex-direction:column;gap:10px;
  background:#0b0b0b;
}
.msg{max-width:82%;padding:10px 14px;border-radius:14px;font-size:.82rem;line-height:1.5;word-wrap:break-word}
.msg.bot{align-self:flex-start;background:#1c1c1c;border:1px solid #2c2c2c;border-bottom-left-radius:4px;color:#e8e8e8}
.msg.user{align-self:flex-end;background:var(--blue);color:#fff;border-bottom-right-radius:4px;font-weight:500}
.msg.bot strong{color:var(--red)}
.bot-quick{display:flex;gap:6px;padding:10px 12px;background:#0d0d0d;border-top:1px solid var(--border);flex-wrap:wrap}
.bot-quick button{
  background:#1a1a1a;border:1px solid #333;color:#ddd;
  padding:6px 10px;border-radius:20px;font-size:.68rem;cursor:pointer;
  transition:.25s ease;font-family:'Montserrat',sans-serif;
}
.bot-quick button:hover{background:var(--blue);border-color:var(--blue);color:#fff}
.bot-input-row{display:flex;padding:10px;gap:8px;background:#111;border-top:1px solid var(--border)}
#botInput{
  flex:1;padding:11px 14px;border-radius:24px;border:1px solid #333;
  background:#1a1a1a;color:#fff;font-family:'Montserrat',sans-serif;font-size:.82rem;outline:none;
}
#botInput:focus{border-color:var(--blue);box-shadow:0 0 10px rgba(30,144,255,.3)}
#botSend{width:44px;height:44px;border-radius:50%;border:none;cursor:pointer;background:var(--red);color:#fff;font-size:1rem;transition:.25s ease}
#botSend:hover{background:#ff1a25}

@media(max-width:960px){
  .products{grid-template-columns:1fr;max-width:450px}
  .form-grid{grid-template-columns:1fr}
  .hero h1{font-size:1.9rem}
  .bg-nike-3d{font-size:45vw}
  .search-section{flex-direction:column}
  .btn-clear{width:100%}
  .bot-window{right:12px;bottom:92px;width:calc(100vw - 24px)}
  .bot-fab{right:16px;bottom:16px}
}
</style>
</head>
<body>

<div class="bg-nike-3d" aria-hidden="true">NIKE</div>

<header>
  <a href="#" class="logo">
    <div class="logo-badge"><span>NB</span></div>
    <div>
      <span class="logo-main">Nini <span>Boutique</span></span>
      <span class="logo-sub">Street • Vague Wardrobe</span>
    </div>
  </a>
  <div class="header-title">Nike P-6000</div>
</header>

<main>
  <section class="hero">
    <h1>Nike <em>P-6000</em> <span>Street</span></h1>
    <p>Choisissez votre modèle et votre taille</p>
  </section>

  <section class="search-section">
    <div class="search-box">
      <i class="fa-solid fa-magnifying-glass"></i>
      <input type="text" id="searchInput" placeholder="Rechercher un modèle (ex: black, argent, full...)">
    </div>
    <button type="button" class="btn-clear" id="clearSearch">Effacer</button>
  </section>
  <p class="no-result" id="noResult">Aucun modèle ne correspond à votre recherche.</p>

  <section class="products" id="productsGrid">
    <div class="card" data-name="P-6000 White Argent" data-price="7000">
      <div class="card-visual">
        <img src="white-argent.jpg" alt="P-6000 White Argent">
        <div class="visual-overlay"></div>
        <span class="visual-tag blue">Edition Argent</span>
        <span class="visual-brand"><strong>NB</strong> Studio</span>
      </div>
      <div class="card-body">
        <h2>P-6000 White Argent</h2>
        <p class="card-desc">Blanc / Argent Métallisé</p>
        <div class="price">7 000 DA</div>
        <div>
          <span class="size-label">Taille disponible :</span>
          <div class="sizes">
            <button type="button" class="size-btn">37</button>
            <button type="button" class="size-btn">38</button>
            <button type="button" class="size-btn">39</button>
            <button type="button" class="size-btn">40</button>
            <button type="button" class="size-btn">41</button>
            <button type="button" class="size-btn">42</button>
          </div>
        </div>
        <button type="button" class="btn-buy">Choisir ce modèle</button>
      </div>
    </div>

    <div class="card" data-name="P-6000 Full Black" data-price="7000">
      <div class="card-visual">
        <img src="full-black.jpg" alt="P-6000 Full Black">
        <div class="visual-overlay"></div>
        <span class="visual-tag">Edition Black</span>
        <span class="visual-brand"><strong>NB</strong> Studio</span>
      </div>
      <div class="card-body">
        <h2>P-6000 Full Black</h2>
        <p class="card-desc">Noir intégral</p>
        <div class="price">7 000 DA</div>
        <div>
          <span class="size-label">Taille disponible :</span>
          <div class="sizes">
            <button type="button" class="size-btn">37</button>
            <button type="button" class="size-btn">38</button>
            <button type="button" class="size-btn">39</button>
            <button type="button" class="size-btn">40</button>
            <button type="button" class="size-btn">41</button>
            <button type="button" class="size-btn">42</button>
          </div>
        </div>
        <button type="button" class="btn-buy">Choisir ce modèle</button>
      </div>
    </div>

    <div class="card" data-name="P-6000 Black and White" data-price="7000">
      <div class="card-visual">
        <img src="black-white.jpg" alt="P-6000 Black and White">
        <div class="visual-overlay"></div>
        <span class="visual-tag">Edition Contrast</span>
        <span class="visual-brand"><strong>NB</strong> Studio</span>
      </div>
      <div class="card-body">
        <h2>P-6000 Black and White</h2>
        <p class="card-desc">Noir / Blanc contrasté</p>
        <div class="price">7 000 DA</div>
        <div>
          <span class="size-label">Taille disponible :</span>
          <div class="sizes">
            <button type="button" class="size-btn">37</button>
            <button type="button" class="size-btn">38</button>
            <button type="button" class="size-btn">39</button>
            <button type="button" class="size-btn">40</button>
            <button type="button" class="size-btn">41</button>
            <button type="button" class="size-btn">42</button>
          </div>
        </div>
        <button type="button" class="btn-buy">Choisir ce modèle</button>
      </div>
    </div>
  </section>

  <section class="order-section" id="orderSection">
    <h2>Informations de livraison</h2>
    <p class="sub">Remplissez vos coordonnées pour finaliser la commande</p>

    <div class="order-summary">
      <strong>Modèle sélectionné :</strong>
      <span id="selectedModelText">Aucun modèle sélectionné (cliquez sur une taille puis "Choisir ce modèle")</span>
    </div>

    <!-- FORMULAIRE QUI ENVOIE VERS FORMSUBMIT -> VOTRE EMAIL -->
    <form id="orderForm" class="form-grid" action="https://formsubmit.co/niniff3@gmail.com" method="POST">

      <!-- Configuration FormSubmit -->
      <input type="hidden" name="_subject" value="Nouvelle commande — Nini Boutique">
      <input type="hidden" name="_captcha" value="false">
      <input type="hidden" name="_template" value="table">
      <input type="hidden" name="_next" value="https://nini-boutique.netlify.app/#orderSection">

      <div class="form-group"><label for="nom">Nom *</label><input type="text" id="nom" name="Nom" required></div>
      <div class="form-group"><label for="prenom">Prénom *</label><input type="text" id="prenom" name="Prenom" required></div>
      <div class="form-group"><label for="telephone">Téléphone *</label><input type="tel" id="telephone" name="Telephone" required></div>
      <div class="form-group"><label for="ville">Ville / Commune *</label><input type="text" id="ville" name="Ville" required></div>
      <div class="form-group full"><label for="adresse">Adresse complète *</label><textarea id="adresse" name="Adresse" rows="3" required></textarea></div>
      <div class="form-group full"><label for="taille_input">Taille choisie *</label><input type="text" id="taille_input" name="Taille" readonly required></div>
      <input type="hidden" id="model_input" name="Modele" value="">
      <input type="hidden" id="price_input" name="Prix" value="">
      <button type="submit" class="btn-submit" id="btnSubmit">Confirmer la commande</button>
    </form>

    <div class="success-msg" id="successMsg">✅ Votre commande a bien été envoyée ! Nous vous appellerons très vite.</div>
  </section>
</main>

<footer>&copy; 2024 <strong>Nini boutique</strong> <span>•</span> Tous droits réservés.</footer>

<!-- BOT -->
<button class="bot-fab" id="botFab" aria-label="Ouvrir l'assistant">
  <i class="fa-solid fa-robot"></i>
  <span class="ping
