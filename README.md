# SLLAAP Real Estate — Website (Groep 26)

Voorbeeldwebsite voor het tentamen **Webdesign / Web Programming 1**.
Bedrijf: **SLLAAP Real Estate** — een makelaarskantoor in Paramaribo, Suriname.
Gebouwd met **HTML5, CSS3, Bootstrap 5.3 en vanilla JavaScript** (geen frameworks, geen build-tools).

---

## 1. Openen in VS Code

1. Pak de map `sllaap-website` uit.
2. Open de map in VS Code (`File → Open Folder…`).
3. Installeer de extensie **Live Server** (Ritwick Dey) en klik rechtsonder op **Go Live**,
   of open `index.html` gewoon met dubbelklik in je browser.

> Alles werkt ook **zonder internet**: Bootstrap staat lokaal in `vendor/bootstrap/`
> en de promotievideo staat in `video/`. Alleen de Google Fonts, de Google Maps-kaart
> en de YouTube-video's hebben internet nodig.

---

## 2. Mappenstructuur

```
sllaap-website/
├── index.html          Welkomstpagina met carrousel (4 klikbare foto's)
├── listings.html       Ons aanbod (6 woningen)
├── about.html          Over ons: missie, visie, team, openingstijden, Google Maps, formulier
├── videos.html         Mijn video's: eigen promo + 6 YouTube-video's
├── game.html           Game-pagina met SLLAAP Snake
├── contact.html        Contactformulier + loginformulier
├── css/
│   └── style.css       Alle eigen opmaak (met commentaar per onderdeel)
├── js/
│   ├── main.js         Animaties, navbar, zoekknop, formuliercontrole, tellers
│   └── snake.js        Het Snake-spel op een <canvas>
├── images/             Logo, favicon en alle illustraties (.svg + .png)
├── video/
│   └── sllaap-promo.mp4  Eigen promotievideo (lokaal)
└── vendor/bootstrap/   Bootstrap 5.3.3 (css + js bundle)
```

---

## 3. Waar staat welke eis? (checklist tentamen)

| # | Eis uit de opdracht | Waar |
|---|---|---|
| 1 | Type website: onderneming/bedrijf | Makelaardij SLLAAP Real Estate |
| 2 | Lay-out in Bootstrap 4/5 | `vendor/bootstrap/` + grid (`row`/`col-`) op elke pagina |
| 3 | Welkomstpagina heeft andere lay-out dan de rest | `index.html`: transparante navbar + carrousel van 100vh. Andere pagina's: donkere navbar + compacte `.page-header` |
| 4 | Minimaal 4 pagina's (home, about, video's, game) | 6 pagina's: home, listings, about, videos, game, contact |
| 5 | Carrousel met 4 foto's, elke foto linkt naar de bijbehorende pagina | `index.html`, `<div id="heroCarousel">` — elke slide heeft `<a class="slide-link">` naar listings / about / videos / game |
| 6 | Juiste paginatitel in de browser | `<title>` in elke pagina |
| 7 | Bedrijfsnaam + logo op de pagina | `images/logo.svg` in de navbar en de footer |
| 8 | Achtergrondkleur of -foto | crème achtergrond `--cream` + fotoachtergrond in `.page-header` |
| 9 | Twee `<h1>`-koppen op de homepagina | "Sleep well…" en "This is what we do every day" |
| 10 | Foto's van bedrijf/diensten met alt-tekst | overal `alt="..."` |
| 11 | Alle foto's zelfde afmeting + kader | class `.photo-frame` (`height: var(--photo-height)`, `object-fit: cover`, 4px gouden rand) |
| 12 | Animatie bij het laden (van links naar rechts) | classes `.anim .anim-left / .anim-right / .anim-up` + `IntersectionObserver` in `js/main.js` |
| 13 | Navigatiebalk op elke pagina + hover/klik-kleur | `.navbar-sllaap .nav-link:hover / :active / .active` in `css/style.css` |
| 14 | Over-ons: gegevens, e-mail, telefoon, missie, visie, openingstijden, Google Maps | `about.html` |
| 15 | Dynamische Over-ons pagina | lopende tekst `.marquee` boven aan `about.html` |
| 16 | Minimaal één formulier | `contact.html` (contactformulier + login) én een kort vragenformulier in `about.html` |
| 17 | Zijmenu met ≥ 3 externe links op elke pagina | `<aside class="side-menu">` op alle pagina's (5 externe links) |
| 18 | Drop-down in de navigatiebalk | menu **Resources** in de navbar |
| 19 | Pagina "Mijn video's" met werkende links | `videos.html`: eigen mp4 + 6 YouTube-video's (embed + link) |
| 20 | Zoekknop rechtsboven op elke pagina | `<form class="search-box">` rechts in de navbar |
| 21 | Uniform lettertype + Google Fonts | Playfair Display (koppen) + Inter (tekst) via Google Fonts |
| 22 | Moderne, professionele stijl | donkerblauw/goud kleurenschema, `--shadow-*`, afgeronde hoeken |
| 23 | Footer op elke pagina met adres + contact | `<footer class="site-footer">` |
| 24 | JavaScript-spel op de game-pagina + bronvermelding | `game.html` + `js/snake.js`, bron staat in het bestand en op de pagina |
| 25 | Mobielvriendelijk / responsive | `<meta name="viewport">`, Bootstrap-grid, media queries onderaan `style.css` |

---

## 4. Uitleg van de belangrijkste code (handig voor de mondelinge toetsing)

### Carrousel met klikbare foto's
Elke slide bevat een `<img>`, een overlay-link over de hele slide
(`<a class="slide-link" href="listings.html">`) en een `.carousel-caption`.
De caption heeft in CSS `pointer-events: none`, waardoor een klik altijd
bij de link eronder terechtkomt.

### Animaties
Elementen krijgen de class `anim` (+ richting `anim-left`, `anim-right`, `anim-up`).
In `main.js` kijkt een `IntersectionObserver` of het element in beeld komt en zet dan
de class `run`. Pas dan start de `@keyframes`-animatie in `style.css`.
Wie `prefers-reduced-motion` aan heeft staan, ziet geen animaties (toegankelijkheid).

### Formulier
Het formulier gebruikt de **Bootstrap-validatie** (`novalidate` + `.needs-validation`).
In `main.js` wordt `form.checkValidity()` aangeroepen; is alles goed ingevuld, dan
verschijnt een groene bevestiging in `.form-message`. Er is geen server, dus het
formulier verstuurt niets echt.

### Snake
`js/snake.js` tekent op een `<canvas>` van 20 × 20 vakjes. De slang is een array van
`{x, y}`-coördinaten; elke `setInterval`-stap wordt er een nieuwe kop vooraan
toegevoegd (`unshift`) en de staart verwijderd (`pop`) — tenzij er een huisje is
opgehaald, dan groeit de slang en wordt het spel iets sneller.
Botsing met de muur of met zichzelf = game over.

---

## 5. Eigen foto's gebruiken

De illustraties in `images/` zijn zelfgemaakte SVG-tekeningen (dus rechtenvrij).
Wil je echte foto's? Download rechtenvrije foto's van
[pexels.com](https://www.pexels.com/search/house/) of [unsplash.com](https://unsplash.com),
zet ze in de map `images/` en vervang alleen de `src="..."` in de HTML.
Omdat de opmaak via `.photo-frame` gaat, houden alle foto's automatisch
dezelfde afmeting en hetzelfde kader.

---

## 6. Bronnen

- Bootstrap 5.3 — <https://getbootstrap.com>
- Google Fonts (Playfair Display, Inter) — <https://fonts.google.com>
- Snake-spel gebaseerd op het klassieke canvas-voorbeeld:
  <https://www.w3schools.com/graphics/game_intro.asp> en
  <https://www.geeksforgeeks.org/create-a-snake-game-using-html-css-javascript/>
- YouTube-video's op `videos.html` zijn eigendom van de oorspronkelijke makers en worden
  alleen ingesloten.
