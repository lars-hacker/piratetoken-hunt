# Voorbereiding vlog en mondeling: Pirate Token Hunt

Dit document helpt bij **onderdeel 2** van het beoordelingsmodel (vlog max. 15 min, mondeling max. 15 min). Voor score 3 vraagt het beoordelingsmodel:

> *Duidelijk verteld en een goede demo die duidelijk beeld geeft van eigen inbreng. Geeft inzicht in het gevolgde pad, de keuzes en eventuele obstakels en hoe ze overwonnen zijn.*

**Belangrijk:** gebruik dit als geheugensteun, niet als tekst om voor te lezen. Vertel het in je eigen woorden. Je docent wil horen dat **jij** het begrijpt.

---

## Deel A: opbouw van de vlog (ongeveer 12 minuten)

| Tijd | Onderdeel | Wat laat je zien | Wat vertel je |
|---|---|---|---|
| 0:00 – 1:00 | **Intro** | Het spel in de browser: https://lars-hacker.github.io/piratetoken-hunt/ | Naam van het spel, wat het is (3D-runner in piratenstijl), gemaakt met p5.js, online via GitHub Pages. |
| 1:00 – 3:00 | **Demo** | Een potje spelen: moeilijkheid kiezen, van baan wisselen, (dubbel) springen, token pakken, ton raken, game over, highscore. | Benoem tijdens het spelen wat je ziet: "nu verlies ik een leven, de dino knippert, ik ben 1,5 seconde onkwetsbaar". |
| 3:00 – 5:30 | **Het gevolgde pad** | Op GitHub: het tabblad *Pull requests* (#1 t/m #5) of *Commits*. Eventueel een screenshot van het originele Chrome-dinospel (`chrome://dino`). | Begin: een kopie van het Chrome-dinospel. Daarna stap voor stap: dubbele sprong, levens, highscore → achtergrond, menu, beginscherm → naam en piratenthema → 3D. |
| 5:30 – 7:30 | **Keuzes** | — | Waarom een piratenthema? Waarom 3D? Waarom **p5.js** en niet Three.js (de opdracht vraagt p5.js, en p5.js is makkelijker uit te leggen)? Waarom alleen nog 3D? |
| 7:30 – 9:30 | **Obstakels en oplossingen** | Kies er 2 of 3 uit de lijst hieronder. | Wat ging er mis, hoe merkte je het, hoe is het opgelost? |
| 9:30 – 12:00 | **Hoe de code werkt** | `sketch.js` op GitHub, kies 3 stukjes uit Deel C. | Leg ze uit met de code in beeld. |
| 12:00 – 13:00 | **Eigen inbreng en AI** | `BRONNEN-EN-AI-LOGBOEK.md` | Eerlijk: wat bedacht en deed jij, wat deed de AI, wat vond je van de kwaliteit? |
| 13:00 – 14:00 | **Afsluiting** | — | Wat heb je geleerd? Wat zou je nog willen toevoegen? |

### Obstakels om te vertellen (kies er 2 of 3)
1. **De sprongsnelheid op 100 deed niets.** De waarde stond in de instellingen, maar de dino las hem nergens uit. Bovendien was 100 veel te hoog: het speelveld was maar 150 pixels hoog.
2. **De dino vloog uit beeld** bij de dubbele sprong. Opgelost met een "plafond": als y kleiner dan 0 wordt, stopt de stijging.
3. **De website zag er kapot uit** na een update (tekst zonder opmaak). De browser gebruikte nieuwe HTML met een oude, bewaarde CSS (de *cache*). Opgelost met *cache busting*: `style.css?v=2`.
4. **Het menu bedekte de score.** Naar de onderkant van het scherm verplaatst.
5. **De opdracht vroeg om p5.js**, maar het spel gebruikte geen p5.js. Daarom is de 3D-versie met p5.js gemaakt.

---

## Deel B: tips voor de vlog

- **Laat je scherm zien én hoor je stem.** Je gezicht in beeld mag, maar hoeft niet. Opnemen kan met bijvoorbeeld OBS Studio (gratis), de Xbox Game Bar in Windows (Windows-toets + G) of QuickTime op een Mac.
- **Oefen één keer** voordat je opneemt, en houd de tijd in de gaten (max. 15 minuten).
- **Zoom in op de code** (Ctrl + plus in de browser), zodat je docent het kan lezen.
- **Wees eerlijk over de AI.** Het beoordelingsmodel beloont juist dat je laat zien waar de AI stopte en jij verder ging.

---

## Deel C: oefenvragen voor het mondeling

Probeer eerst zelf te antwoorden. Klap daarna het antwoord open en vergelijk.

### Algemeen

<details><summary><b>1. Wat doen <code>setup()</code> en <code>draw()</code>?</b></summary>

p5.js roept `setup()` één keer aan bij het starten (canvas maken met `createCanvas(..., WEBGL)`, knoppen koppelen). `draw()` wordt daarna steeds opnieuw aangeroepen, ongeveer 60 keer per seconde: dat is de **game loop**. Elke keer wordt eerst alles bijgewerkt (`bijwerken`) en daarna alles getekend (`tekenen`).
</details>

<details><summary><b>2. Waarom wordt alles vermenigvuldigd met <code>dt</code>?</b></summary>

`dt` is de tijd sinds het vorige frame (in seconden). Een snelle computer tekent meer frames per seconde dan een langzame. Door afstand = snelheid × dt te rekenen, gaat het spel op elke computer even snel.
</details>

<details><summary><b>3. De dino rent toch vooruit? Hoe werkt dat?</b></summary>

Nee, de dino blijft op z = 0 staan. Alle tonnen, tokens en palmbomen schuiven naar de dino toe (`ton.z += stap`). Ze verschijnen ver weg (z = −2600) en worden verwijderd als ze achter de camera zijn. Dat is makkelijker dan de dino en de camera te laten bewegen, en het ziet er hetzelfde uit.
</details>

<details><summary><b>4. Waarom staat er steeds <code>translate(x, -y, z)</code> met een minteken?</b></summary>

In p5.js WEBGL wijst de y-as naar **beneden**. Wij rekenen met y = omhoog (hoogte van de sprong). Het minteken draait dat om.
</details>

### 3D tekenen

<details><summary><b>5. Waar bestaat de dino uit?</b></summary>

Uit allemaal `box()`-blokjes: lijf, kop, staart, poten, armpjes, en een hoed met een gouden band. De hulpfunctie `blokje(x, y, z, b, h, d)` zet een blok op de juiste plek.
</details>

<details><summary><b>6. Wat doen <code>push()</code> en <code>pop()</code>?</b></summary>

`push()` onthoudt de huidige positie, draaiing en kleur; `pop()` zet die weer terug. Zo werkt een `translate()` of `rotate()` alleen voor dat ene voorwerp en niet ook voor alles wat erna getekend wordt.
</details>

<details><summary><b>7. Hoe bewegen de pootjes?</b></summary>

Met een sinus: `sin(tijd * 18) * 8`. Een sinus gaat op en neer tussen −1 en 1, dus de poot gaat heen en weer tussen −8 en 8. De andere poot krijgt het tegengestelde (`-loop`), zodat ze om en om bewegen.
</details>

<details><summary><b>8. Waarom zie je verschil tussen licht en donker op de vormen?</b></summary>

Door `directionalLight()`: licht uit één richting, zoals de zon. De kant die naar het licht gericht is, is lichter. `ambientLight()` zorgt dat de schaduwkant niet helemaal zwart is. Dat verschil geeft diepte.
</details>

<details><summary><b>9. Hoe werkt de schaduw onder de dino?</b></summary>

Dat is een nepschaduw: een donkere, halfdoorzichtige ellips op de grond. Met `map()` wordt hij kleiner naarmate de dino hoger springt.
</details>

### Bewegen en botsingen

<details><summary><b>10. Hoe werkt het springen?</b></summary>

Zoals in de natuurkunde: de zwaartekracht verandert de snelheid (`vy -= ZWAARTEKRACHT * dt`) en de snelheid verandert de hoogte (`y += vy * dt`). Bij y ≤ 0 staat de dino weer op de grond. De maximale hoogte is v² / 2g = 760² / (2 × 2200) ≈ 131, hoog genoeg voor een ton van 70.
</details>

<details><summary><b>11. Hoe werkt de dubbele sprong?</b></summary>

De variabele `luchtsprongen` telt hoe vaak je in de lucht hebt gesprongen. Is dat minder dan `MAX_LUCHTSPRONGEN` (1), dan krijg je opnieuw snelheid omhoog. Op de grond wordt de teller weer 0.
</details>

<details><summary><b>12. Hoe schuift de dino soepel naar een andere baan?</b></summary>

Met `lerp()` (lineaire interpolatie): elk frame gaat de x-positie een stukje dichter naar de x van de nieuwe baan. `constrain()` zorgt dat de baan tussen 0 en 2 blijft.
</details>

<details><summary><b>13. Hoe weet het spel dat je een ton raakt?</b></summary>

Met een **AABB-test**: om de dino en de ton zit een denkbeeldige doos. Er is een botsing als de dozen in alle drie de richtingen overlappen: x (zelfde baan), z (op dezelfde plek) en y (de dino is niet hoger dan de ton).
</details>

<details><summary><b>14. Hoe weet het spel dat je een token pakt?</b></summary>

Met Pythagoras in 3D: als dx² + dy² + dz² kleiner is dan (straal)², is de afstand tussen dino en token klein genoeg. De wortel is niet nodig, omdat we de kwadraten vergelijken.
</details>

<details><summary><b>15. Waarom is het spel nooit onmogelijk?</b></summary>

In elke rij staan 1 of 2 tonnen, nooit 3. `shuffle([0, 1, 2])` zet de banen in willekeurige volgorde, en alleen de eerste 1 of 2 krijgen een ton. Er is dus altijd een vrije baan.
</details>

### Overig

<details><summary><b>16. Hoe lijkt het strand eindeloos?</b></summary>

De streepjes in het zand en de golfjes schuiven mee met `afstand % 200` (de rest na delen door 200). Na 200 eenheden beginnen ze weer vooraan. Omdat het er dan precies hetzelfde uitziet, merk je dat niet.
</details>

<details><summary><b>17. Hoe wordt de highscore bewaard?</b></summary>

In `localStorage`: een kleine opslag in de browser die blijft bestaan als je de pagina sluit. Per moeilijkheid is er een eigen sleutel, bijvoorbeeld `pth3d-highscore-moeilijk`. Er staat een `try/catch` omheen, omdat `localStorage` in een privévenster geblokkeerd kan zijn.
</details>

<details><summary><b>18. Waarom staan de menu's in HTML en niet in het 3D-beeld?</b></summary>

Tekst tekenen in WEBGL is lastig (je moet een lettertype laden). Met gewone HTML en CSS over het canvas heen (`position: fixed`) gaat dat veel makkelijker, en werken knoppen vanzelf.
</details>

<details><summary><b>19. Wat is cache busting?</b></summary>

Browsers bewaren een kopie van bestanden (de cache). Na een update kan de browser dan nog de oude CSS of JavaScript gebruiken. Door een versienummer achter de bestandsnaam te zetten (`sketch.js?v=2`) is het voor de browser een nieuw adres, en haalt hij de nieuwe versie op.
</details>

<details><summary><b>20. Wat heb je zelf gedaan en wat de AI?</b></summary>

Beantwoord dit **eerlijk en in je eigen woorden**. Zie het overzicht "Wie deed wat?" in `BRONNEN-EN-AI-LOGBOEK.md`.
</details>
