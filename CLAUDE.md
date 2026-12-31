# Briefing Spaans Oefenen: overdracht voor Claude

Stand: 31-12-2026. Lees dit eerst voordat je iets aan deze app verandert.

## Doel en stand van zaken

Spaans Oefenen is een installeerbare web-app (PWA) waarmee de eigenaar, een Nederlandstalige volwassene, Castiliaans Spaans leert voor reizen en voor contact met familie en vrienden in Spanje. De app is van jmblom73 en werkt offline op de telefoon.

| Onderdeel | Waarde |
| --- | --- |
| Live adres | [jmblom73.github.io/spaans-oefenen](https://jmblom73.github.io/spaans-oefenen/) |
| Repository | [github.com/jmblom73/spaans-oefenen](https://github.com/jmblom73/spaans-oefenen) (openbaar, branch main, GitHub Pages) |
| Briefing | Ook als Claude-document: [Briefing Spaans Oefenen](https://claude.ai/artifact/HGReN5tHQUKrvdEuauXrG9), gelijk aan dit bestand |
| Laatste commit | zie GitHub (21-12-2026) |
| Cacheversie service worker | spaans-oefenen-v23 |
| Opslagsleutel in de browser | spaans\_oefenen\_v1 (localStorage) |
| Taalvariant en aanspreekvorm | Castiliaans (es-ES), tú en vosotros |
| Niveaus | 1. Starter (A1), 2. Gevorderd (A2), 3. Avanzado (B1/B2) |
| Copyright | © 2026 jmblom73, alle rechten voorbehouden (LICENSE in de repo) |

De zes tabbladen zijn Inicio, Woorden, Lessen, Oefenen, Gesprekken en Instellingen. Het tabblad Instellingen heeft intern nog de id `telefoon`; die id staat in opgeslagen voortgang en mag niet veranderen.

## Werkafspraken met de eigenaar

Antwoord altijd in het Nederlands, in gewone woorden. De eigenaar weet weinig van GitHub en code.

- **Keuzes als meerkeuzevraag**, met je aanbeveling voorop (A, B, C of een vraagkaart).
- **Bij elk artifact** ook een link geven die in de gewone browser opent.
- **Nederlandse teksten** leest de eigenaar zelf na; het Spaans controleert Claude.
- **De app is van de eigenaar.** Zet er geen bouwmateriaal voor anderen in, zoals uitleg om de app zelf online te zetten of kopieerbare code van manifest.json of service-worker.js. Gebruikers mogen de copyrightregel niet kunnen aanpassen.
- **Copyrightregel** onderaan: © 2026 jmblom73 • Spaans Oefenen • Alle rechten voorbehouden. Het jaartal staat vast op 2026.
- **Pushen naar main** gebeurt op verzoek van de eigenaar (“doe het voor me”, “werk alles bij”); de site gaat daarmee meteen live.
- **Geen extra tabbladen**: nieuwe functies krijgen een plek in een bestaand tabblad.
- **Afsluiten** met wat er veranderd is, dat het live staat, de stap op de telefoon (app helemaal sluiten en opnieuw openen met internet) en een volgende stap als meerkeuzevraag.
- De eigenaar heeft een eigen skill **taal-oefenapp-v2** voor taalapps. Deze app is daar niet mee gebouwd (zie Opbouw), maar de werkafspraken en de taalcontrole uit die skill gelden wel.

## Opbouw van de code

De hele app zit in één bestand, `index.html` (ongeveer 323 kB): HTML, CSS en JavaScript samen, zonder bouwstap of bibliotheken. Er is geen build.py en geen aparte databestanden; het sjabloon van de skill is niet gebruikt.

| Bestand | Inhoud |
| --- | --- |
| index.html | De app: stijlen, opmaak, alle inhoud en alle code |
| service-worker.js | Offline cache; bovenaan `const CACHE='spaans-oefenen-vN'` en de lijst `ASSETS` |
| manifest.json | Naam, kleuren, start\_url, icon-192.png en icon-512.png; `id` moet `/spaans-oefenen/` blijven, want met `./` ziet Chrome de app als dezelfde app als Red Palulu |
| LICENSE | Alle rechten voorbehouden, jmblom73 |
| CLAUDE.md | Deze briefing, voor Claude |
| menumuziek.mp3 | Menumuziek *Fuego Mental*, eigen nummer van de eigenaar (96 kbps, 2:27, 1,8 MB) |
| menumuziek2.mp3 | Menumuziek *Noches de sal*, eigen nummer van de eigenaar (96 kbps, 3:03, 2,2 MB) |
| menumuziek3.mp3 | Menumuziek *Anestesia de Asfalto*, eigen nummer van de eigenaar (96 kbps, 2:59, 2,2 MB; oorspronkelijke versie, stilte achteraan weggeknipt) |
| menumuziek4.mp3 | Menumuziek *Cuerpo y Fuego*, eigen nummer van de eigenaar (96 kbps, 2:32, 1,8 MB) |
| \*.jpeg | Negen plaatjes (verkleind tot max. 1200 px, samen ongeveer 1,4 MB) |
| Gemini\_Generated\_Gif\_….gif | Niet gebruikt in de app; mag blijven staan |

Belangrijkste blokken in het script van index.html, in volgorde:

1. `STORAGE_KEY` en `THEMES`: alle woorden per thema (zie Inhoud).
2. `THEME_MAP`, `WORDS` (afgeleid uit THEMES), `themeOf`, `themeLabel`, `themeBanner`.
3. `LESSONS` en `DIALOGUES`.
4. `WRITE_ITEMS`: de vertaalopdrachten.
5. `DEFAULT_STATE`, `VALID_TABS`, `loadState`, `saveState`.
6. Spraak: `initSpeech` (kiest een es-stem, of de stem uit `state.voiceName`), `speakEs`, `speakQueue`; snelheid wordt vermenigvuldigd met `state.speechRate`.
7. `applyPrefs` (thema, lettergrootte, voetregel) en `render()`: één functie die per `state.tab` de HTML van `main` opbouwt.
8. Oefenlogica: `quizPool`, `buildQuiz`, `buildSentence`, `normAnswer`.
9. `bindDynamic()`: koppelt na elke render alle knoppen; vaste knoppen (koptekst, modals) worden één keer gekoppeld onderaan.
10. Registratie van de service worker, alleen via http(s).
11. Menumuziek: de lijst `MUSIC_TRACKS` bevat vier nummers die na elkaar spelen (bij `ended` start `nextTrack`). `updateMusic()` draait na elke render; de muziek speelt alleen op Inicio en Instellingen (`musicTabs`), niet tijdens het oefenen, pas na de eerste tik (regel van browsers), met in- en uitfaden. De mp3-bestanden worden via `fetch` als blob geladen, zodat ze ook offline uit de cache van de service worker werken. In Instellingen kies je een nummer of tik je op ⏭ Volgend nummer; op Inicio staat ook een knop ⏭ (beide via `chooseTrack`); de keuze wordt bewaard in `state.musicTrack`. Een nieuw nummer: bestand op 96 kbps toevoegen, in `MUSIC_TRACKS` en in `ASSETS` zetten.

**Woord-id’s** zijn `"w_" + es.toLowerCase().replace(/\W+/g, "_")`. De voortgang (`state.known`, `state.wrongIds`) gebruikt die id’s. Verander dus nooit de Spaanse spelling van een bestaand woord en verander de id-formule niet: dan raakt de eigenaar voortgang kwijt. Letters met accent worden `_`; let bij nieuwe woorden op botsende id’s.

**Opgeslagen state** (localStorage): tab, level, theme, font (sm, md, lg, xl), temaFilter, known, doneLessons, quizScore, quizTotal, quizMode, quizTema, wrongIds, writePos (per niveau), customWords, speechRate, voiceName, music, musicVolume, musicTrack. Zoektekst en open les staan alleen in het geheugen. Bij het laden worden ongeldige waarden gerepareerd, zoals een oud themafilter.

## Inhoud

De app heeft 1.905 woorden in 78 thema’s, elk woord met een Spaanse voorbeeldzin en Nederlandse vertaling, plus 24 lessen, 15 gesprekken en 60 vertaalopdrachten. Alle inhoud is door een aparte agent op taal gecontroleerd; geen moedertaalspreker heeft meegelezen.

| Niveau | Thema’s | Woorden | Lessen | Gesprekken | Vertaalopdrachten |
| --- | --- | --- | --- | --- | --- |
| Starter | 27 | 687 | 8 | 5 | 21 |
| Gevorderd | 29 | 718 | 8 | 5 | 18 |
| Avanzado | 22 | 500 | 8 | 5 | 21 |

Formaten in index.html:

- **THEMES**: `{id, label, emoji, level, items:[[es, nl, voorbeeldzin, vertaling], …]}`. Thema-id’s beginnen met s-, g- of a- (bijv. `s-comida`). Zelfstandige naamwoorden krijgen bij voorkeur een lidwoord; de 124 oorspronkelijke woorden hebben hun oude spelling gehouden (soms zonder lidwoord) om hun id te bewaren.
- **LESSONS**: `{id, level, title, points:[…], table:{head, rows}, examples:[[es, nl]], quiz:[[vraag, [3 opties], indexJuist]]}`. In de data staat het juiste antwoord op index 0; de app schudt de volgorde vast per vraag (`shuffledOrder`). Alle vijf goed = les afgerond. Oude id’s l1, l2, l3 zijn bewaard.
- **DIALOGUES**: `{id, level, title, scene, lines:[[spreker, es, nl]]}`, zes zinnen per gesprek; binnen één gesprek blijft de aanspreekvorm gelijk.
- **WRITE\_ITEMS**: `{level, nl, model, alt?:[…]}`, hooguit 4 alt’s. Goed = gelijk aan model of alt na weglaten van hoofdletters en leestekens; gelijk zonder accenten geeft “Bijna goed: let op de accenten”.
- **Eigen woorden** van de gebruiker staan in `state.customWords` met tema `eigen` (Mijn woorden).

Onderdelen per tabblad: Inicio (banner, knoppen naar Woorden en Instellingen, knop 🎵 Muziek aan/uit met daarnaast ⏭ (volgend nummer, alleen als de muziek aan staat), voortgang met Reset, dagelijkse tip, tegels naar de andere tabbladen), Woorden (themakeuze per niveau, zoeken, flitskaart met voorbeeldzin en 🔊 Zin), Lessen (inklapbare lessen met uitleg, tabel, voorbeelden en 5 vragen), Oefenen (quiz per thema in drie richtingen met foutenlijst, zin bouwen uit voorbeeldzinnen, vertalen met accentknoppen en hint), Gesprekken (per niveau, per zin of hele gesprek afspelen, vertaling tonen), Instellingen (thema, lettergrootte, menumuziek aan/uit, volume, keuze van het nummer en ⏭ Volgend nummer, spreeksnelheid, stem, voortgangstabel, wissen, installatie-uitleg voor Android en iPhone).

## Werkwijze bij wijzigingen

Elke wijziging volgt dezelfde route; sla de cacheversie nooit over, anders blijft de telefoon de oude versie tonen.

1. **Schrijftoegang**: `add_repo` met owner jmblom73, repo spaans-oefenen en access push. Clone met `git clone --depth 1` naar `/home/claude/spaans-oefenen`. Werk altijd vanaf de nieuwste main (`git pull --depth 1`).
2. **Bewerken** met een klein Python-script dat elk stuk tekst precies één keer vervangt (`assert t.count(a) == 1`). Inhoud eerst in losse tekstbestanden schrijven en controleren, daarna als JSON in het juiste blok zetten.
3. **Controleren** met een script: dubbele woorden (zonder lidwoord en tekens vergeleken), botsende woord-id’s, aantallen per niveau, 5 vragen per les met 3 verschillende opties.
4. **Testen** met Playwright en Chrome (`/usr/bin/google-chrome`) op `file:///…/index.html`, 360 px breed: elk tabblad op elk niveau, ook met lettergrootte xl en extra grote systeemletters (html-font-size 130 %). `document.documentElement.scrollWidth` moet 360 blijven en er mogen geen pageerrors zijn. Bekijk schermafbeeldingen zelf.
5. **Cacheversie ophogen** in `service-worker.js` (nu v23, volgende v24). index.html bevat die string niet meer.
6. **Committen en pushen** naar main met user.name jmblom73 en `git -c push.negotiate=true push origin main`.
7. **Live controleren**: na ongeveer 90 seconden `https://jmblom73.github.io/spaans-oefenen/service-worker.js?v=N` ophalen (de query omzeilt de cache van WebFetch) en kijken of de nieuwe CACHE-naam er staat.
8. **Melden** aan de eigenaar: app op de telefoon helemaal sluiten en opnieuw openen met internet.

De service worker roept `skipWaiting` en `clients.claim` aan en verwijdert bij activeren alle oude caches. Hij werkt cache-first; zonder nieuwe CACHE-naam ziet de telefoon geen update. Een nieuw plaatje moet ook in `ASSETS` staan.

## Taalcontrole

Nieuwe Spaanse inhoud gaat pas live na een onafhankelijke controle door een aparte agent die de stof niet zelf geschreven heeft. Dat staat in de skill van de eigenaar en heeft bij elke ronde echte fouten opgeleverd.

- Geef de agent de losse bestanden en vraag om blokken `REGEL / PROBLEEM / VOORSTEL` (woorden) of `OUD / NIEUW / WAAROM` (lessen, opdrachten), met twijfelgevallen apart onder TWIJFEL.
- Laat hem letten op: spelling en accenten, natuurlijk Spaans uit Spanje, juistheid en natuurlijkheid van het Nederlands, feiten in zinnen, quizvragen met maar één juist antwoord, en ontbrekende goede antwoorden bij vertaalopdrachten.
- Verwerk de voorstellen met een script dat alleen exacte, unieke treffers vervangt, en meld wat er niet paste.
- Vertel de eigenaar eerlijk hoeveel er gevonden is en dat er geen moedertaalspreker heeft meegelezen.

Terugkerende fouten uit eerdere rondes: verkeerde vertaling van een werkwoord in context (“¿Qué llevas a la fiesta?” = wat neem je mee), Latijns-Amerikaans taalgebruik, “hacen veinticinco grados” (moet hace), twee juiste antwoorden in een quizvraag, “half zeven” tegenover “las seis y media”, en onnatuurlijk Nederlands (“op vijf minuten”).

## Valkuilen

Deze problemen zijn eerder echt opgetreden; controleer ze bij elke wijziging.

| Valkuil | Wat er gebeurde | Hoe voorkomen |
| --- | --- | --- |
| Manifest niet gekoppeld | App was niet installeerbaar: link rel=manifest ontbrak, geen iconen | Link en icon-192/512 laten staan |
| Offline bestanden van andere apps gewist | Alle apps delen jmblom73.github.io; de service worker wiste elke andere cache | Alleen caches wissen die met `spaans-oefenen-` beginnen |
| Bestandsnamen gewijzigd | Service worker vroeg .jpg op na hernoemen naar .jpeg, installatie mislukte | Elke naam in ASSETS moet bestaan |
| Cache niet opgehoogd | Telefoon bleef oude versie tonen | CACHE-naam altijd ophogen |
| Te brede inhoud | Kop, tegels en tabknoppen vielen buiten het scherm bij grote letters | min-width:0 op flex/grid-kinderen, testen op 360 px en 130 % |
| Witte tekst op licht label | Bannerlabel onleesbaar | Donkere achtergrond onder witte tekst |
| Zoekvak | Elke render wiste de getypte tekst | Zoektekst in state.search, focus terugzetten |
| Nepinhoud | 210 automatisch gegenereerde combinaties (“muy quedar”) stonden als woorden in de app | Nooit inhoud opvullen met gegenereerde varianten |
| Bouwmateriaal voor anderen | Tabblad toonde uitleg om de app zelf online te zetten | Alleen inhoud voor gebruikers |
| Grote plaatjes | 9 foto’s van samen 24 MB in de offline cache | Max. 1200 px, ongeveer 150 kB per stuk |
| Geluid afspelen | Browsers blokkeren geluid zonder tik; mediabestanden uit een cache kunnen haperen bij range-verzoeken | Muziek pas starten na de eerste tik; mp3 via fetch als blob laden, 96 kbps; muziek testen via een lokale http-server (op file:// faalt fetch, dat is geen fout in de app) |

Verder: de spreekstem komt van het toestel; in een testbrowser zonder stemmen toont de app “Geen Spaanse stem gevonden”, dat is geen fout. Gebruik `find`-teksten in scripts precies zoals ze in het bestand staan; door eerdere wijzigingen kan inspringing verschillen.

## Mogelijke volgende stappen

De eigenaar heeft nog niet gekozen; bied deze aan als meerkeuzevraag.

- Een instructiepagina met filmpje over installeren op de telefoon, om te delen.
- Een volgende woordenronde (nu 1.905 woorden), in nieuwe of bestaande thema’s; geen kunstmatige combinaties als opvulling.
- Het ongebruikte GIF-bestand uit de repo verwijderen (alleen op verzoek).
- Bij elke wijziging dit bestand en het Claude-document met de briefing gelijk houden.
