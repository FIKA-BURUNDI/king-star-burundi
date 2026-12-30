<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KING STAR BURUNDI | Vente de véhicules</title>
<style>
:root {
  --gold:#d4af37;
  --black:#101010;
  --white:#fff;
}
* {box-sizing:border-box}
body {
  margin:0;
  font-family:Arial,sans-serif;
  background:#f4f4f4;
  color:#222;
}
header {
  background:var(--black);
  color:white;
  padding:22px 6%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  flex-wrap:wrap;
  gap:15px;
  border-bottom:3px solid var(--gold);
}
.logo {font-size:24px;font-weight:bold;color:var(--gold)}
nav a {
  color:white;text-decoration:none;margin:0 10px;font-size:14px;
}
nav a:hover {color:var(--gold)}
.hero {
  background:linear-gradient(120deg,#111,#333);
  color:white;text-align:center;padding:75px 20px;
}
.hero h1 {font-size:38px;margin:0 0 15px}
.hero h1 span {color:var(--gold)}
.hero p {font-size:17px;color:#ddd}
.btn {
  display:inline-block;background:var(--gold);color:#111;
  padding:13px 22px;border:0;border-radius:5px;
  font-weight:bold;text-decoration:none;cursor:pointer;
}
section {padding:45px 6%}
.section-title {text-align:center;margin-bottom:30px}
.section-title h2 {font-size:28px}
.section-title span {color:#b38b15}
.filters {
  display:flex;gap:10px;flex-wrap:wrap;
  justify-content:center;margin-bottom:30px;
}
input,select,textarea {
  padding:12px;width:100%;border:1px solid #ccc;
  border-radius:5px;font-size:15px;
}
.filters input,.filters select {width:auto;min-width:180px}
.cars {
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
  gap:22px;
}
.car {
  background:white;border-radius:9px;overflow:hidden;
  box-shadow:0 3px 12px #0001;
}
.car img {
  width:100%;height:190px;object-fit:cover;background:#ddd;
}
.car-content {padding:18px}
.car h3 {margin:0 0 10px}
.price {font-size:22px;color:#a47b00;font-weight:bold}
.details {color:#666;font-size:14px;line-height:1.8}
.status {
  display:inline-block;background:#eee;padding:5px 9px;
  border-radius:4px;font-size:12px;margin:8px 0;
}
.form-box {
  max-width:750px;margin:auto;background:white;
  padding:25px;border-radius:10px;
  box-shadow:0 3px 12px #0001;
}
.form-grid {
  display:grid;grid-template-columns:1fr 1fr;gap:15px;
}
.form-box label {display:block;font-weight:bold;margin:12px 0 6px}
.form-box button {margin-top:20px;width:100%}
footer {
  background:#101010;color:white;text-align:center;
  padding:30px 15px;border-top:3px solid var(--gold);
}
footer strong {color:var(--gold)}
@media(max-width:600px) {
  .hero h1 {font-size:28px}
  nav {width:100%}
  nav a {margin:0 6px}
  .form-grid {grid-template-columns:1fr}
}
</style>
</head>
<body>

<header>
  <div class="logo">👑 KING STAR BURUNDI</div>
  <nav>
    <a href="#accueil">Accueil</a>
    <a href="#voitures">Véhicules</a>
    <a href="#publier">Vendre</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="hero" id="accueil">
  <h1>Votre voiture, <span>votre choix !</span></h1>
  <p>Achat et vente de véhicules au Burundi en toute confiance.</p>
  <a class="btn" href="#voitures">Voir les véhicules</a>
</div>

<section id="voitures">
  <div class="section-title">
    <h2>Nos <span>véhicules</span></h2>
    <p>Découvrez les véhicules disponibles à la vente.</p>
  </div>

  <div class="filters">
    <input id="search" placeholder="Rechercher une marque...">
    <select id="fuel">
      <option value="">Tous les carburants</option>
      <option>Essence</option>
      <option>Diesel</option>
      <option>Hybride</option>
      <option>Électrique</option>
    </select>
  </div>

  <div class="cars" id="carList">
    <div class="car">
      <img src="https://images.unsplash.com/photo-1552519507-da3b142c6e3d?w=800" alt="Voiture">
      <div class="car-content">
        <h3>Chevrolet Camaro</h3>
        <div class="price">Prix sur demande</div>
        <span class="status">Exemple de véhicule</span>
        <div class="details">
          Année : 2022<br>
          Carburant : Essence<br>
          Transmission : Automatique<br>
          Carte Rose : À confirmer
        </div>
      </div>
    </div>
  </div>
</section>

<section id="publier">
  <div class="section-title">
    <h2>Publier un <span>véhicule</span></h2>
    <p>Proposez votre véhicule à KING STAR BURUNDI.</p>
  </div>

  <div class="form-box">
    <form id="vehicleForm">
      <div class="form-grid">
        <div>
          <label>Marque</label>
          <input name="brand" required placeholder="Ex: Toyota">
        </div>
        <div>
          <label>Modèle</label>
          <input name="model" required placeholder="Ex: RAV4">
        </div>
        <div>
          <label>Année</label>
          <input name="year" type="number" required placeholder="2020">
        </div>
        <div>
          <label>Prix (FBu)</label>
          <input name="price" type="number" required>
        </div>
        <div>
          <label>Carburant</label>
          <select name="fuel" required>
            <option value="">Choisir</option>
            <option>Essence</option>
            <option>Diesel</option>
            <option>Hybride</option>
            <option>Électrique</option>
          </select>
        </div>
        <div>
          <label>Kilométrage</label>
          <input name="mileage" type="number" placeholder="Ex: 80000">
        </div>
        <div>
          <label>Carte Rose</label>
          <select name="carteRose">
            <option>Oui</option>
            <option>Non</option>
            <option>En cours</option>
          </select>
        </div>
        <div>
          <label>Localisation</label>
          <input name="location" placeholder="Ex: Bujumbura">
        </div>
      </div>

      <label>Numéro de téléphone</label>
      <input name="phone" type="tel" required placeholder="+257...">

      <label>Description du véhicule</label>
      <textarea name="description" rows="4" placeholder="Décrivez votre véhicule..."></textarea>

      <button class="btn" type="submit">Envoyer ma proposition</button>
    </form>
    <p id="formMessage"></p>
  </div>
</section>

<section id="contact">
  <div class="section-title">
    <h2>Contactez <span>KING STAR BURUNDI</span></h2>
    <p>Votre partenaire pour acheter et vendre des véhicules au Burundi.</p>
  </div>
  <div style="text-align:center">
    <p>📍 Burundi – Bujumbura</p>
    <p>📞 Contact : à compléter</p>
  </div>
</section>

<footer>
  <strong>👑 KING STAR BURUNDI</strong>
  <p>Achat • Vente • Intermédiation automobile</p>
  <p>© 2026 KING STAR BURUNDI. Tous droits réservés.</p>
</footer>

<script>
const search = document.getElementById("search");
const fuel = document.getElementById("fuel");

function filterCars() {
  const query = search.value.toLowerCase();
  document.querySelectorAll(".car").forEach(car => {
    const matchesText = car.innerText.toLowerCase().includes(query);
    const matchesFuel = !fuel.value || car.innerText.includes(fuel.value);
    car.style.display = matchesText && matchesFuel ? "" : "none";
  });
}

search.addEventListener("input", filterCars);
fuel.addEventListener("change", filterCars);

document.getElementById("vehicleForm").addEventListener("submit", function(e) {
  e.preventDefault();
  document.getElementById("formMessage").textContent =
    "Merci ! Votre formulaire est prêt. L'envoi réel sera activé après la connexion à Firebase.";
  this.reset();
});
</script>
</body>
</html>
