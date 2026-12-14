# Opdrachten per persoon: Pirate Token Hunt 3D

We werken met z'n drieën. Iedereen voegt **zelf** één stuk code toe aan `sketch.js` (en persoon C ook aan `index.html`). Elke opdracht hoort bij een andere **rol**:

| Persoon | Rol | Opdracht | Je leert / kunt uitleggen |
|---|---|---|---|
| **A** | Gameplay-programmeur | **Schatkist**: een kist die een extra leven geeft | lijsten (arrays), objecten, botsingen, spelregels |
| **B** | 3D-vormgever | **Piratenschip** dat op zee dobbert | 3D-vormen, `push`/`pop`, `translate`/`rotate`, animatie met `sin()` |
| **C** | UX-ontwerper | **Pauzefunctie** met een pauzescherm | toestanden (*state machine*), toetsenbord, HTML en CSS koppelen aan JavaScript |

De opdrachten zitten in verschillende delen van de code. Jullie kunnen dus tegelijk werken zonder elkaar in de weg te zitten.

> **Spelregel:** schrijf de code zelf. De stukjes code hieronder hebben **gaten (`___`)** die je zelf invult. Lukt het niet? Kijk bij de hints, vraag het aan elkaar, of vraag de AI om een **hint** (niet om de oplossing). Zet in je eigen toelichting (`BRONNEN-EN-AI-LOGBOEK.md`) eerlijk waar je hulp bij had.

---

## Zo werk je (voor iedereen)

### 1. Zorg dat iedereen bij de repository kan
De eigenaar van de repository voegt de anderen toe: **Settings → Collaborators → Add people** en vult hun GitHub-gebruikersnaam in. Zo komt **elke commit op je eigen naam** te staan. Dat is je bewijs dat jij het hebt gedaan.

### 2. Werk in GitHub Codespaces (zoals de opdracht vraagt)
1. Ga naar https://github.com/lars-hacker/piratetoken-hunt
2. Klik op de groene knop **Code** → tabblad **Codespaces** → **Create codespace on gh-pages**.
3. Maak in de terminal (onderaan) je **eigen branch**, bijvoorbeeld:
   ```bash
   git checkout -b schatkist
   ```
   (B gebruikt `schip`, C gebruikt `pauze`.)
4. Start een testserver, zodat je het spel kunt spelen:
   ```bash
   python3 -m http.server 8000
   ```
   Klik daarna op **Open in Browser** in de melding die verschijnt.
5. Pas `sketch.js` aan en sla op (Ctrl + S). Herlaad het spel in de browser met **Ctrl + F5**.
6. Werkt een opdracht nog niet? Druk in de browser op **F12** en kijk bij **Console**. Daar staan foutmeldingen met het regelnummer.

### 3. Opslaan op GitHub
Als het werkt, in de terminal (stop eerst de testserver met Ctrl + C):
```bash
git add -A
git commit -m "Schatkist toegevoegd die een extra leven geeft"
git push -u origin schatkist
```
Ga daarna naar GitHub, klik op **Compare & pull request** en maak een pull request naar `gh-pages`. De anderen kijken de code na en klikken op **Merge**.

---

## Opdracht A: schatkist (gameplay)

**Doel:** af en toe staat er een **schatkist** op het strand. Ren je erdoorheen, dan krijg je **1 leven terug** (maar nooit meer dan het maximum van je moeilijkheid).

Je volgt precies hetzelfde patroon als de tokens. Zoek in `sketch.js` met **Ctrl + F** waar de tokens worden gemaakt, bewogen, gecontroleerd en getekend, en doe hetzelfde voor kisten.

### Stap 1: variabelen
Zet bij de andere `let`-variabelen (bij `let tokens = [];`):
```js
let kisten = [];      // elke kist: { x, z }
let volgendeKist = 0; // afstand tot de volgende kist
```

### Stap 2: resetten bij een nieuw spel
In de functie `resetSpel()`:
```js
kisten = [];
volgendeKist = ___;   // tip: een kist pas na een flink stuk rennen, bijv. 3000
```

### Stap 3: kisten laten verschijnen
In `bijwerken(dt)`, bij het stuk `// --- Nieuwe voorwerpen laten verschijnen ---`:
```js
volgendeKist -= stap;
if (volgendeKist <= 0) {
  kisten.push({ x: BANEN[floor(random(3))], z: ___ });   // tip: waar verschijnen tonnen?
  volgendeKist = random(___, ___);                        // tip: niet te vaak, bijv. 4000 tot 7000
}
```

### Stap 4: kisten bewegen
Bij `// --- Alles naar de dino toe schuiven ---`, zoals bij de tokens:
```js
for (const kist of kisten) kist.z += ___;
```

### Stap 5: botsing en spelregel
Maak een nieuwe functie (bijvoorbeeld onder `raaktToken`). Kijk hoe `raaktTon()` werkt: een kist is net als een ton een "doos" op de grond, maar dan 40 hoog.
```js
function raaktKist(kist) {
  const overlapX = Math.abs(dino.x - kist.x) < DINO_HALVE_BREEDTE + 25;
  const overlapZ = Math.abs(kist.z - 0) < ___;
  const overlapY = dino.y < ___;
  return overlapX && overlapZ && overlapY;
}
```
En in `bijwerken(dt)`, bij `// --- Tokens oppakken ---`:
```js
for (const kist of kisten) {
  if (!kist.gepakt && raaktKist(kist)) {
    kist.gepakt = true;
    if (levens < instelling.levens) {
      ___;   // tip: 1 leven erbij
    }
  }
}
```
Vergeet niet de opgepakte en voorbijgekomen kisten op te ruimen. Kijk naar de regel met `tokens = tokens.filter(...)` en maak er een voor `kisten`.

### Stap 6: tekenen
Maak een functie `tekenKist(kist)` (bijvoorbeeld onder `tekenToken`):
```js
function tekenKist(kist) {
  push();
  translate(kist.x, -20, kist.z);   // -20: het midden van een kist van 40 hoog
  fill('#7a4a1e');                  // donker hout
  box(50, 40, 36);
  fill('#f4c430');                  // gouden band
  box(___, 4, ___);                 // tip: iets groter dan de kist, anders zie je hem niet
  pop();
}
```
En roep hem aan in `tekenen()`, bij de regel `for (const token of tokens) tekenToken(token);`.

### Testen
- [ ] Er verschijnt af en toe een kist op een van de drie banen.
- [ ] Met maximaal aantal levens: door de kist rennen geeft **geen** extra leven.
- [ ] Na een botsing met een ton: door de kist rennen geeft 1 leven terug (de hartjes linksboven).
- [ ] Geen fouten in de Console (F12).

**Extra uitdaging:** laat de kist glanzen met `specularMaterial()`, of zet er een deksel op.

**Kun je uitleggen…** waarom het spel een lijst (array) gebruikt voor de kisten? Wat `filter()` doet? Waarom `kist.gepakt` nodig is?

---

## Opdracht B: piratenschip (3D-vormgeving)

**Doel:** links op zee vaart een **piratenschip** dat op en neer dobbert en een beetje heen en weer schommelt.

### Stap 1: een functie voor het schip
Maak onder `tekenStrandEnZee()` een nieuwe functie:
```js
function tekenSchip() {
  // Dobberen: een sinus gaat tussen -1 en 1, dus het schip gaat 6 omhoog en omlaag.
  const dobber = sin(tijd * 2) * 6;

  push();
  translate(-700, -20 - dobber, -1500);   // links op zee, een eind weg
  rotateZ(sin(tijd * 1.5) * ___);         // tip: heel klein, bijv. 0.05 (in radialen)

  // Romp
  fill('#6b3e1f');
  box(260, 50, 90);

  // Mast: een cilinder die omhoog wijst
  push();
  translate(0, ___, 0);                   // tip: omhoog = negatieve y in p5.js
  fill('#4a2a12');
  cylinder(6, 220);
  pop();

  // Zeil: een wit, dun blok aan de mast
  push();
  translate(___, ___, 0);
  fill(255);
  box(120, 110, 4);
  pop();

  // Zwarte vlag bovenin de mast
  // ___ (bedenk zelf: translate + fill + box)

  pop();
}
```

### Stap 2: tekenen
Roep `tekenSchip();` aan in `tekenen()`, direct na `tekenStrandEnZee();`.

### Stap 3: zelf mooier maken (kies er minstens één)
- een tweede mast met een kleiner zeil;
- een wit doodshoofd op de vlag (klein `box()`-je met twee zwarte oogjes, net als op de hoed van de dino);
- het schip laten **varen**: laat de x-positie langzaam veranderen met `tijd`, en gebruik `%` (modulo) zodat het schip opnieuw begint als het uit beeld is;
- kanonnen: zwarte cilinders aan de zijkant (gebruik `rotateZ(HALF_PI)` om een cilinder op zijn kant te leggen).

### Testen
- [ ] Het schip is te zien op zee, links van het strand.
- [ ] Het schip dobbert en schommelt rustig.
- [ ] De mast en het zeil staan op de goede plek (niet in de romp of zwevend erboven).
- [ ] Het spel loopt nog net zo soepel.

**Kun je uitleggen…** wat `push()` en `pop()` doen en waarom de mast er een eigen `push()`/`pop()` omheen heeft? Waarom `-y` omhoog is? Hoe `sin(tijd)` voor het dobberen zorgt?

---

## Opdracht C: pauzefunctie (UX)

**Doel:** met de toets **P** zet je het spel op pauze. Er verschijnt een pauzescherm. Met **P** of **spatie** (of een knop) ga je verder.

Het spel kent nu drie **toestanden**: `'start'`, `'spelen'` en `'gameover'`. Jij voegt een vierde toe: `'pauze'`. Handig om te weten: in `draw()` wordt het spel alleen bijgewerkt als `toestand === 'spelen'`. In de toestand `'pauze'` staat alles dus vanzelf stil.

> **Al gedaan (met hulp van AI, vermeld dit in je logboek):** stap 1 (het pauzescherm in `index.html`) en stap 2 (de regel in `toonScherm()`). In `sketch.js` staan lege functies `pauzeer()` en `gaVerder()` en `TODO`-opmerkingen op de plekken waar jij stap 3, 4 en 5 schrijft. Die drie stappen zijn jouw eigen werk.

### Stap 1: het pauzescherm in HTML
Zet in `index.html`, onder het game-over-scherm (na de `</div>` van `id="gameover"`):
```html
<!-- Pauzescherm -->
<div id="pauze" class="scherm verborgen">
    <div class="kaart">
        <h1 class="titel">PAUZE</h1>
        <p>Druk op <kbd>P</kbd> of <kbd>spatie</kbd> om verder te gaan.</p>
        <button id="verder-knop" class="start-knop">VERDER</button>
    </div>
</div>
```

### Stap 2: het scherm tonen en verbergen
In de functie `toonScherm(id)` staat per scherm een regel. Voeg er een toe voor het pauzescherm:
```js
document.getElementById('___').classList.toggle('verborgen', id !== '___');
```

### Stap 3: pauzeren en verder gaan
Maak twee functies (bijvoorbeeld onder `startSpel()`):
```js
function pauzeer() {
  toestand = ___;
  toonScherm(___);
}

function gaVerder() {
  toestand = ___;
  toonScherm(null);   // null = geen scherm, alleen het spel en de HUD
}
```

### Stap 4: de toets P
Pas `keyPressed()` aan. Let op, dit is lastig: zit het spel op pauze, dan komt het nu in het `else`-deel terecht, en daar start **spatie** een **nieuw** spel. Je moet de pauze dus **vóór** dat `else` afhandelen:
```js
function keyPressed() {
  if (toestand === 'spelen') {
    // ... de bestaande regels ...
    if (key === 'p') ___;
  } else if (toestand === 'pauze') {
    if (key === 'p' || key === ' ') ___;
  } else {
    // ... de bestaande regels ...
  }
  return false;
}
```

### Stap 5: de knop VERDER
In `koppelKnoppen()`:
```js
document.getElementById('verder-knop').addEventListener('click', function () {
  this.blur();   // anders "drukt" spatie straks nog een keer op de knop
  ___;
});
```

### Testen
- [ ] Tijdens het spelen: P → het spel staat stil en het pauzescherm verschijnt.
- [ ] P of spatie → het spel gaat verder op **dezelfde plek** (score en levens zijn niet gereset).
- [ ] De knop VERDER werkt ook.
- [ ] Op het beginscherm en na game over doet P niets geks.

**Extra uitdaging:** pauzeer automatisch als je naar een ander tabblad gaat. Zoek op wat `document.addEventListener('visibilitychange', ...)` en `document.hidden` doen.

**Kun je uitleggen…** wat een toestand (*state*) is en waarom het spel vanzelf stilstaat in de toestand `'pauze'`? Waarom de pauze vóór het `else`-deel moet staan? Hoe JavaScript het HTML-scherm laat verschijnen (`classList.toggle`)?

---

## Na afloop
1. Laat iemand anders je code nalezen voordat je op **Merge** klikt.
2. Zet je eigen stuk in `AANPASSINGEN.md` (aanpassing 14, 15 en 16), in je eigen woorden.
3. Laat in de vlog je eigen stuk zien: eerst in het spel, dan in de code (en op GitHub dat de commit op jouw naam staat).
