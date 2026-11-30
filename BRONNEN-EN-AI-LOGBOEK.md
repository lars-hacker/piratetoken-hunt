# Bronnen en AI-logboek: Pirate Token Hunt

Dit document hoort bij **onderdeel 1** van het beoordelingsmodel: welke bronnen en tools zijn gebruikt, waarvoor, en hoe. Omdat er een AI is gebruikt, staat hieronder ook een **historie van de vragen en antwoorden**, met per stap wie wat heeft gedaan.

Alle technische uitleg van de code staat in [`AANPASSINGEN.md`](AANPASSINGEN.md).

---

## 1. Gebruikte bronnen

| # | Bron | Soort | Waarvoor gebruikt | Hoe uitgebreid |
|---|---|---|---|---|
| 1 | [wayou/t-rex-runner](https://github.com/wayou/t-rex-runner) | Bestaande code (GitHub) | Startpunt: het dinospel uit Google Chrome, losgehaald uit de broncode. Hierop zijn aanpassing 1 t/m 11 gebouwd. | Volledig: alle spelfunctionaliteit van de 2D-versie (game loop, botsingen, obstakels, sprite sheet) is hergebruikt en daarna uitgebreid. |
| 2 | Google Chrome, `chrome://dino` | Origineel spel | Vergelijken hoe het origineel werkt en eruitziet. | Als referentie. |
| 3 | [p5.js](https://p5js.org) en de [p5.js-referentie](https://p5js.org/reference/) | Bibliotheek + documentatie | De 3D-versie (aanpassing 12 en 13): `createCanvas(..., WEBGL)`, `box()`, `cylinder()`, `plane()`, `camera()`, `ambientLight()`, `directionalLight()`, `lerp()`, `constrain()`, `map()`, `shuffle()`. | Volledig: het hele 3D-spel draait op p5.js. |
| 4 | Claude Code (AI-assistent van Anthropic) | AI | Code schrijven, testen, uitleg schrijven, en het spel online zetten via GitHub Pull Requests. | Uitgebreid: zie het logboek hieronder. |
| 5 | GitHub en GitHub Pages | Tool | Versiebeheer (commits, branches, pull requests) en het spel als website online zetten. | Uitgebreid: 5 pull requests, website op https://lars-hacker.github.io/piratetoken-hunt/ |

---

## 2. Werkwijze met de AI

- **De leerling** bedacht steeds wat er moest veranderen (de ideeën), controleerde het resultaat door het spel te spelen, en besliste of het online ging door de pull request op GitHub samen te voegen (*merge*).
- **De AI** schreef de code, testte die automatisch in een browser (Playwright), schreef de uitleg in `AANPASSINGEN.md` en maakte de pull requests.
- Elke wijziging staat als **commit** in GitHub. Zo is precies terug te zien wat er per stap veranderde (tabblad *Commits* en *Pull requests* op GitHub).

---

## 3. Logboek: vragen en antwoorden

Per stap: de vraag van de leerling (letterlijk of kort samengevat), wat de AI heeft gedaan, en welke problemen er waren.

| Datum | Vraag / idee van de leerling | Wat de AI deed | Problemen en oplossing |
|---|---|---|---|
| 12 okt | *(eigen wijziging, zonder AI)* Sprongsnelheid `INITIAL_JUMP_VELOCITY` van 12 naar 100. | — | Bleek later **geen effect** te hebben: de dino las die waarde nergens uit. |
| 12 nov | "Ik moet een spel hebben en dat aanpassen voor informatica en de aanpassingen uitleggen." | Code onderzocht; aanpassing 1 t/m 4: sprongsnelheid echt laten werken, dubbele sprong, 3 levens, highscore opslaan in `localStorage`. Uitleg in `AANPASSINGEN.md`. | Ontdekt dat de eigen wijziging (100) niets deed, en dat 100 bovendien veel te hoog is (canvas is 150 px). Bij testen vloog de dino met de dubbele sprong boven het scherm uit → "plafond" toegevoegd. Pushen naar GitHub lukte niet → leerling heeft GitHub-toegang ingesteld. |
| 12 nov | "Hoe kan ik nu het spel spelen?" / "Hoe maak ik er een website van die iedereen kan spelen?" | Speellink gemaakt; uitgelegd hoe GitHub Pages werkt; pull request #1. | — |
| 12 nov | "Ik wil een kleur achtergrond." | Aanpassing 5: lichtblauwe lucht via een CSS-variabele. | Leerling zag de kleur niet online → oude kopie in de browser; opgelost met Ctrl + F5. |
| 12 nov | "Ik wil een menu waar je kan kiezen tussen 3 verschillende moeilijkheden." | Aanpassing 6: menu met Makkelijk / Normaal / Moeilijk, eigen highscore per moeilijkheid. | Menu lag over de score en "GAME OVER" heen → naar onderen verplaatst. |
| 16 nov | "Kan je een beginscherm maken?" | Aanpassing 7: beginscherm met titel, dino, moeilijkheid, besturing en highscores. Startcode verhuisd naar een eigen functie (refactoring). | Online zag het beginscherm er kapot uit (tekst zonder opmaak) → oorzaak: browser gebruikte nieuwe HTML met oude CSS/JS. Opgelost met **cache busting** (aanpassing 8). |
| 16 nov | Naam: "pirate token hunt" | Aanpassing 9: titel en tabblad aangepast. | Titel paste niet op één regel op een telefoon → regelafstand aangepast. |
| 16 nov | "Yes make it pirate theme" | Aanpassing 10 en 11: gouden tokens (+10 punten), dino met piratenhoed en ooglapje, tonnen in plaats van cactussen, zee en strand. | Om de hoed goed te plaatsen zijn eerst de pixels van de dino als tekst uitgeprint. Zand begon onder de grondlijn → verschoven. |
| 16 nov | Leerling hernoemde de repository zelf naar `piratetoken-hunt`. | — | — |
| 23 nov | Beoordelingsmodel geüpload. | Beoordelingsmodel doorgelopen. | AI wees erop dat de opdracht om een **p5.js**-game vraagt en het spel nog geen p5.js gebruikte. |
| 23 nov | "Ik wil het 3D maken, denk je dat het mogelijk is?" → "Just 3D through GitHub, how I am working now" → "Yes, and explain me how it works" | Opties vergeleken (p5.js, Three.js, nep-3D); gekozen voor **p5.js WEBGL** (sluit aan op de opdracht). Aanpassing 12: 3D-versie met drie banen, opnieuw geschreven met p5.js. Uitleg in de code en in `AANPASSINGEN.md`. | 3D-voorwerpen te licht door de belichting en te veel palmbomen → licht zachter, minder bomen. Tokens te klein → groter. |
| 23 nov | "Ik zie nog geen 3D" / "Ik wil alleen een 3D-versie." | Aanpassing 13: 3D-versie naar de hoofdmap, 2D-bestanden verwijderd, doorverwijspagina voor oude links. | De 3D-versie stond eerst op een aparte link (`/3d/`). |
| 30 nov | Beoordelingsmodel met minimale scores. | Dit logboek en een voorbereiding voor vlog en mondeling (`VLOG-EN-MONDELING.md`). | — |

---

## 4. Wie deed wat?

| | Leerling | AI |
|---|---|---|
| Ideeën: achtergrondkleur, moeilijkheidsmenu, beginscherm, naam, piratenthema, 3D, alleen 3D | ✔ | |
| Ideeën: tokens als spelonderdeel, piratenhoed, tonnen, cache busting, drie banen in 3D | | ✔ (voorgesteld, leerling koos) |
| Keuze voor p5.js in plaats van Three.js | ✔ (koos) | voorgesteld |
| Code schrijven | | ✔ |
| Testen | ✔ (zelf spelen, problemen melden) | ✔ (automatische tests) |
| Online zetten: pull requests samenvoegen, GitHub Pages aanzetten, repository hernoemen | ✔ | pull requests gemaakt |
| Uitleg in `AANPASSINGEN.md` | | ✔ |
| Problemen opmerken (geen blauwe lucht, geen 3D, kapotte opmaak) | ✔ | ✔ (oplossing) |

---

## 5. Eigen toelichting (in te vullen door de leerling)

> Dit deel schrijf je **zelf**, in je eigen woorden. Dit is wat het beoordelingsmodel bedoelt met "een toelichting wat betreft de kwaliteit van de output, waarbij te zien is waar het werk van de AI is gestopt en de groep verder is gegaan".

**Hoe goed was de output van de AI?**
*(Wat werkte meteen goed? Waar zaten fouten in? Wat moest er worden verbeterd na jouw feedback?)*

-
-

**Waar is het werk van de AI gestopt en ben ik verder gegaan?**
*(Wat heb je zelf gedaan of veranderd? Denk aan: ideeën, keuzes, testen, online zetten, zelf iets in de code aangepast.)*

-
-

**Wat heb ik geleerd?**

-
-
