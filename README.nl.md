[🇬🇧 English](README.md) · [🇩🇪 Deutsch](README.de.md) · 🇳🇱 Nederlands

# eGym → Garmin

Zet een screenshot van je eGym-trainingssamenvatting om in een Garmin Connect-activiteit — geen handmatige invoer, geen server, geen account nodig.

**Live app:** https://tuguntke.github.io/egym2garmin/

## Wat de app doet

1. Je maakt screenshots van het scherm "Details van de training" in de eGym-app (krachtapparaten en/of cardio-apparaten zoals loopband, fiets, crosstrainer).
2. De app leest de screenshots in je eigen browser met tekstherkenning (OCR) — er wordt niets ergens naartoe geüpload.
3. Daaruit wordt een standaard `.fit`-activiteitenbestand gemaakt, met de herkende sets, herhalingen, gewicht, calorieën, duur en afstand.
4. Je importeert dat `.fit`-bestand in Garmin Connect. Is je Garmin-account gekoppeld aan Strava, dan verschijnt de activiteit daarna automatisch ook daar.

Het geheel draait als één statische HTML-pagina. Er is geen backend, geen inlog, en er verlaat geen data je toestel — behalve de eenmalige download van de OCR-engine (Tesseract.js, van een publieke CDN) bij het eerste gebruik.

## Functies

- **Krachttraining**: herkent oefeningnaam, sets, herhalingen, gewicht (kg) en calorieën uit eGym-screenshots, en koppelt elke oefening aan de bijpassende officiële Garmin-oefeningcategorie (zodat hij bij naam in Garmin/Strava verschijnt in plaats van "Onbekend").
- **Cardio-apparaten**: loopband, fiets en crosstrainer worden apart herkend, elk met een eigen `.fit`-bestand inclusief duur en afstand per interval.
- **Bewerkbaar vóór export**: elke herkende waarde (en datum/tijd) kan handmatig worden gecorrigeerd voordat het FIT-bestand wordt gemaakt, en regels kunnen ook handmatig worden toegevoegd als een screenshot niet herkend werd of OCR niet beschikbaar is.
- **Minder handelingen**: oefeningen die de app met vertrouwen herkent, worden compact getoond met een vinkje in plaats van een volledige invulrij — tik erop om 'm alsnog open te klappen. Een FIT-bestand downloaden opent ook automatisch de Garmin Connect-importpagina, en bij meerdere cardio-apparaten staat er één "Download alle cardio FIT-bestanden"-knop in plaats van eentje per apparaat.
- **Optioneel automatisch downloaden**: zet "Automatisch downloaden zodra alles met vertrouwen herkend is" aan onder Instellingen, en de app downloadt de FIT-bestanden — inclusief het openen van de Garmin Connect-import — vanzelf zodra elke regel zeker is en datum/tijd zijn ingevuld. Staat standaard uit; bij onzekere regels moet je nog steeds eerst zelf controleren.
- **Installeerbare PWA**: werkt na eerste gebruik volledig offline (zet 'm op je beginscherm op Android of iPhone) en toont een klein versienummer zodat je altijd weet welke build actief is.
- **Meertalig**: Engels (standaard), Duits en Nederlands, op elk moment te wisselen rechtsboven — ook nadat screenshots al verwerkt zijn. De keuze wordt onthouden op het toestel.
- **Delen**: tik op elk moment op het QR-icoon rechtsboven voor een QR-code en link naar de live app, met installatiestappen voor iPhone en Android. Dezelfde QR-code en link verschijnen ook op het successcherm na een download, zodat je 'm in een paar seconden aan een andere eGym-gebruiker kunt doorgeven.
- **Ingebouwde feedback**: na een geslaagde download laten een sterrenbeoordeling en een opmerkingenveld testers feedback of featuretips rechtstreeks per e-mail naar de beheerder sturen — zonder apart formulier of account. Een knop "App-info kopiëren" voegt versie-/browserdetails toe voor bugmeldingen.

## Installeren op je telefoon

De app is een Progressive Web App (PWA) — je installeert 'm rechtstreeks vanuit de browser, geen appstore nodig.

**Android:** open de live app-link in Chrome → menu (⋮) → "Toevoegen aan startscherm".

**iPhone:** open de live app-link in Safari → deel-icoon → "Zet op beginscherm".

Eenmaal geïnstalleerd opent hij volledig scherm zoals een gewone app en blijft werken zonder internetverbinding (de OCR-engine wordt na het eerste gebruik gecached).

## Gebruik na een training

1. Open in de eGym-app je afgeronde training en maak screenshots van de oefeningenlijst (scroll en maak meerdere screenshots indien nodig — overlap is geen probleem, duplicaten worden automatisch verwijderd). Zorg dat de kop met "X Oefeningen" en de datum/tijd op minstens één screenshot te zien zijn.
2. Open de eGym → Garmin app en tik op het upload-vlak (of sleep je screenshots erop) om alle screenshots van die sessie te selecteren. Tik op het "?"-icoontje rechtsboven voor een korte opfrisser van hoe de app werkt.
3. Controleer de herkende tabel. Datum en aanvangstijd zijn uit de screenshot gelezen, maar aanpasbaar. Regels waar de app zeker van is worden compact getoond met een vinkje — tik erop als de gekoppelde Garmin-oefening niet klopt. Onzekere regels blijven open staan met een keuzemenu. Is er niets herkend, dan verschijnt automatisch de tip "Werkt de tekstherkenning niet?".
4. Tik op **Maak & download FIT-bestand** (eenmaal voor krachttraining; bij cardio gebruik je **Download alle cardio FIT-bestanden** als er meerdere apparaten gevonden zijn, anders de knop per apparaat). De Garmin Connect-importpagina opent hierbij automatisch in een nieuw tabblad. Staat automatisch downloaden aan bij Instellingen, dan gebeurt deze stap vanzelf zodra alles er zeker uitziet.
5. Kies daar "Gegevens importeren" en selecteer het zojuist gedownloade `.fit`-bestand. Geen nieuw tabblad gezien? Gebruik de knop **Open Garmin Connect Import**.
6. Klaar — zijn Garmin en Strava gekoppeld, dan synchroniseert de activiteit automatisch met Strava.

## Delen met anderen

Zodra je een FIT-bestand hebt gedownload, verschijnt onder de importstap een kaart **Deel deze app** met een QR-code die naar de live app-link wijst, plus de link zelf met een "Link kopiëren"-knop. Laat de QR-code zien aan een andere eGym-gebruiker, of stuur de link rechtstreeks door.

## Contact en feedback

**Loop je vast, heb je een vraag of een idee?** Tik op elk moment rechtsboven op het **?** en kies **Mail de maker**. Dat opent een e-mail waarin app-versie, browser en taal al zijn ingevuld; je ziet en wijzigt alles voordat je verstuurt. Je kunt ook [een issue op GitHub aanmaken](https://github.com/Tuguntke/egym2garmin/issues) (daarvoor heb je een GitHub-account nodig).


Op datzelfde successcherm staat ook een **Feedback**-kaart: beoordeel de app met 1–5 sterren en/of schrijf een opmerking of featuretip, tik daarna op **Feedback versturen** — dat opent een vooringevulde e-mail naar de beheerder, er wordt niets automatisch verzameld. Meld je een bug, tik dan eerst op **App-info kopiëren** en plak dat in de e-mail, zodat versie, browser en taal meegestuurd worden.

## Aandachtspunten en beperkingen

- De setduur bij krachttraining wordt geschat (standaard 60 sec actief / 50 sec rust per set, aan te passen onder "Instellingen") — de eGym-app toont geen tijden per set.
- Garmin ondersteunt geen eigen activiteitstitel via het FIT-bestandsformaat; activiteitnamen worden door Garmin zelf bepaald (uit locatie of dagdeel). Hernoem de activiteit handmatig in Garmin Connect als je "eGym" in de titel wilt — dat gaat automatisch mee naar Strava.
- Verandert eGym de schermindeling, dan moet de herkenning mogelijk worden bijgewerkt.
- Getest tegen echte Garmin Connect- en Strava-syncs, voor zowel kracht- als cardio-activiteiten.

## Techniek

Eén op zichzelf staand `index.html`-bestand (styling, logica en een zelfgeschreven FIT-binaire encoder, geverifieerd tegen het officiële Garmin FIT SDK-profiel). Geen build-stap, geen afhankelijkheden buiten Tesseract.js (alleen bij gebruik geladen van een CDN, uitsluitend voor OCR). `manifest.json` en `sw.js` zorgen voor het installeerbare, offline werkende PWA-gedrag. De QR-code op de deel-kaart is een statische, in de pagina ingebakken afbeelding — delen werkt dus ook offline.

Zie `CHANGELOG.md` voor de volledige versiegeschiedenis.
