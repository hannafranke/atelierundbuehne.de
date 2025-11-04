hannafranke-website/
├─ index.html
├─ about.html
├─ projects.html
├─ contact.html
├─ css/
│   └─ style.css
├─ js/
│   └─ script.js
└─ images/
    ├─ hero.jpg      # Platzhalter, kann jedes Bild sein
    ├─ project1.jpg  # Platzhalter
    ├─ project2.jpg  # Platzhalter
    └─ profile.jpg   # Platzhalter
```
```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hanna Franke Atelier & Bühne</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
<nav>
<a href="index.html" class="logo">Hanna Franke</a>
<ul>
<li><a href="about.html">Über mich</a></li>
<li><a href="projects.html">Projekte</a></li>
<li><a href="contact.html">Kontakt</a></li>
</ul>
</nav>
</header>

<section class="hero">
<img src="images/hero.jpg" alt="Atelier & Bühne" />
<div class="hero-text">
<h1>Willkommen im Hanna Franke Atelier & Bühne</h1>
<p>Theaterpädagogik, Schauspiel & Gesang</p>
<a href="projects.html" class="btn">Projekte ansehen</a>
</div>
</section>

<footer>
<p>&copy; 2025 Hanna Franke. Alle Rechte vorbehalten.</p>
<div class="social">
<a href="#">Instagram</a> | <a href="#">Facebook</a>
</div>
</footer>
</body>
</html>
```

---

### 2️⃣ about.html

```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Über mich - Hanna Franke</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
<nav>
<a href="index.html" class="logo">Hanna Franke</a>
<ul>
<li><a href="about.html">Über mich</a></li>
<li><a href="projects.html">Projekte</a></li>
<li><a href="contact.html">Kontakt</a></li>
</ul>
</nav>
</header>

<section class="about">
<h2>Über mich</h2>
<img src="images/profile.jpg" alt="Profilbild" />
<p>Hier kommt ein kurzer Text über Hanna Franke, ihre Arbeit und künstlerische Projekte.</p>
</section>

<footer>
<p>&copy; 2025 Hanna Franke. Alle Rechte vorbehalten.</p>
</footer>
</body>
</html>

```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Projekte - Hanna Franke</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
<nav>
<a href="index.html" class="logo">Hanna Franke</a>
<ul>
<li><a href="about.html">Über mich</a></li>
<li><a href="projects.html">Projekte</a></li>
<li><a href="contact.html">Kontakt</a></li>
</ul>
</nav>
</header>

<section class="projects">
<h2>Projekte</h2>
<div class="project-grid">
<div class="project-card">
<img src="images/project1.jpg" alt="Projekt 1">
<h3>Projekt 1</h3>
<p>Kurzbeschreibung Projekt 1</p>
</div>
<div class="project-card">
<img src="images/project2.jpg" alt="Projekt 2">
<h3>Projekt 2</h3>
<p>Kurzbeschreibung Projekt 2</p>
</div>
</div>
</section>

<footer>
<p>&copy; 2025 Hanna Franke. Alle Rechte vorbehalten.</p>
</footer>
</body>
</html>
```

---

### 4️⃣ contact.html (Netlify Forms)

```html
<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Kontakt - Hanna Franke</title>
<link rel="stylesheet" href="css/style.css">
</head>
<body>
<header>
<nav>
<a href="index.html" class="logo">Hanna Franke</a>
<ul>
<li><a href="about.html">Über mich</a></li>
<li><a href="projects.html">Projekte</a></li>
<li><a href="contact.html">Kontakt</a></li>
</ul>
</nav>
</header>

<section class="contact">
<h2>Kontakt</h2>
<form name="contact" method="POST" data-netlify="true">
<label for="name">Name</label>
<input type="text" name="name" required>

<label for="email">E-Mail</label>
<input type="email" name="email" required>

<label for="message">Nachricht</label>
<textarea name="message" rows="5" required></textarea>

<button type="submit">Absenden</button>
</form>
</section>

<footer>
<p>&copy; 2025 Hanna Franke. Alle Rechte vorbehalten.</p>
</footer>
</body>
</html>
```
```css
* { margin:0; padding:0; box-sizing:border-box; font-family:'Arial', sans-serif; }
body { line-height:1.6; color:#333; background:#fff; }
header { display:flex; justify-content:space-between; padding:20px 40px; background:#fafafa; }
nav ul { display:flex; list-style:none; }
nav ul li { margin-left:20px; }
nav a { text-decoration:none; color:#333; font-weight:500; }
nav a.logo { font-weight:bold; font-size:1.2rem; }
.hero { position:relative; text-align:center; }
.hero img { width:100%; height:60vh; object-fit:cover; }
.hero-text { position:absolute; top:50%; left:50%; transform:translate(-50%, -50%); color:#fff; }
.hero-text h1 { font-size:2.5rem; margin-bottom:10px; }
.hero-text p { font-size:1.2rem; margin-bottom:20px; }
.btn { background:#333; color:#fff; padding:10px 20px; text-decoration:none; border-radius:5px; }
footer { text-align:center; padding:20px; background:#fafafa; margin-top:40px; }
footer .social a { margin:0 5px; color:#333; text-decoration:none; }
.project-grid { display:flex; gap:20px; flex-wrap:wrap; justify-content:center; }
.project-card { border:1px solid #ddd; padding:10px; width:250px; text-align:center; border-radius:5px; }
.project-card img { width:100%; height:auto; border-radius:5px; }
.contact { max-width:600px; margin:40px auto; padding:0 20px; }
.contact label { display:block; margin-top:10px; }
.contact input, .contact textarea { width:100%; padding:8px; margin-top:5px; border:1px solid #ccc; border-radius:4px; }
.contact button { margin-top:10px; padding:10px 20px; background:#333; color:#fff; border:none; border-radius:5px; cursor:pointer; }
.contact button:hover { background:#555; }
```

Willst du, dass ich das mache?

# atelierundbuehne.de
