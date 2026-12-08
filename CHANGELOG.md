# Wijzigingenlog — eGym → Garmin

Bij elke update van de app komt hier een nieuw blokje bij: wat is toegevoegd,
veranderd, verwijderd, en welke bugs zijn opgelost. Het huidige versienummer
staat rechtsboven in de app (bijv. "v1.6.0").

## v1.12.0 — 2026-12-08

### Toegevoegd
- Contact altijd bereikbaar: het help-venster (het "?" rechtsboven) heeft nu
  een blok "Vragen, problemen of ideeën?" met de knop "Mail de maker" en een
  link naar de GitHub-issues. De mail bevat al de app-versie, browser en taal.
  Voorheen kon je de maker alleen bereiken via de feedbackkaart, en die
  verschijnt pas na een geslaagde download; wie vastliep, zag hem nooit.

---

## v1.11.0 — 2026-12-05

### Toegevoegd
- Cardio-apparaten in de oefeningenlijst ("Details van de training") worden
  nu herkend, bv. "Treadmill — 5 min 3 s • 0,49 km • 24 kcal" en
  "Bike Ergometer — 10 min • 4,12 km • 63 kcal". Voorheen werden alleen de
  aparte detailschermen van Loopband/Fiets/Crosstrainer gelezen en vielen
  deze regels weg. Treadmill → loopband, Bike/Ergometer → fiets,
  Cross Trainer/Elliptical → crosstrainer.
- Calorieën van cardio-apparaten gaan nu mee in het FIT-bestand (nieuwe
  kolom "kcal" in de cardiotabel, aanpasbaar).

### Opgelost
- "X Oefeningen" telt cardio-apparaten mee; de waarschuwing over het aantal
  krachtoefeningen trekt die er nu vanaf, zodat er geen onterechte melding
  meer komt (en auto-download niet meer onnodig geblokkeerd wordt).

---

## v1.10.0 — 2026-12-05

### Toegevoegd
- QR-knop in de header (naast "?"), altijd bereikbaar. Opent een venster
  "Deel deze app" met een QR-code naar de live app, de link met
  "Link kopiëren", een "Delen via…"-knop (alleen als het toestel dat
  ondersteunt) en korte installatie-instructies voor iPhone/iPad (Safari)
  en Android (Chrome). Voorheen verscheen de QR-code pas na een geslaagde
  FIT-download.

---

## v1.9.2 — 2026-10-18

### Opgelost
- Oefeningen met precies 1 set werden niet meer herkend. De eGym-app
  schrijft bij één set "1 Set" (enkelvoud) i.p.v. "1 Sets"; de
  tekstherkenning zocht alleen naar "Sets" (meervoud), waardoor zulke
  regels werden overgeslagen. Hierdoor ontbrak soms het grootste deel van
  een training (bijv. 8 van de 10 oefeningen). Regex aangepast zodat
  zowel "1 Set" als "2 Sets" worden herkend.

---

## v1.9.1 — 2026-09-08

### Veranderd
- De tekstuele EGYM/Garmin-wordmarks in de header zijn vervangen door de
  echte app-iconen (EGYM fitness-icoon → pijl → Garmin Connect-icoon) in
  één oogopslag, zodat direct duidelijk is wat de app doet.

### Opgelost
- Geen nieuwe bugfixes in deze release.

---

## v1.9.0 — 2026-09-08

### Toegevoegd
- Compacte help-knop "?" rechtsboven opent een korte 3-staps uitleg ("Zo werkt
  het") als bottom sheet, in plaats van de tekstlink op het beginscherm.
- Het beginscherm heeft nu één duidelijke actie: een upload-vlak ("dropzone")
  waar je op kunt tikken óf screenshots op kunt neerslepen, in plaats van een
  losse knop.
- "Werkt de tekstherkenning niet?" staat niet meer standaard in beeld — de
  tip verschijnt pas vanzelf als er niets herkend is of de herkenning
  mislukt.
- Feedback (sterren + opmerking) en "Deel deze app" (QR-code/link) staan niet
  meer op het beginscherm; ze verschijnen nu pas op het successcherm, direct
  onder de Garmin-importstap, nadat er echt een FIT-bestand is gedownload.

### Veranderd
- Volledige visuele opfrisbeurt: EGYM/Garmin-woordmerken met pijl in de
  header i.p.v. platte tekst, ondergeschikte (kleinere, grijzere) tagline,
  discreet versienummer, en ALL-CAPS teksten op knoppen en labels vervangen
  door gewone zinsbouw voor een rustigere uitstraling. De eGym→FIT-conversie
  zelf is ongewijzigd.

### Opgelost
- Geen nieuwe bugfixes in deze release (feature-release).

---

## v1.8.0 — 2026-09-08

### Toegevoegd
- Nieuwe instelling "Automatisch downloaden zodra alles met vertrouwen
  herkend is" (uit onder "Instellingen", standaard uit). Staat 'm aan, dan
  downloadt de app het FIT-bestand voor krachttraining vanzelf zodra alle
  regels compact/bevestigd zijn en de datum/tijd bekend is, en downloadt hij
  meteen ook alle cardio-FIT-bestanden — geen tik op een downloadknop meer
  nodig. Onzekere regels of een lege datum/tijd blokkeren dit nog steeds
  (dan moet er eerst gecontroleerd worden). De Garmin Connect-importpagina
  opent hierbij automatisch, net als bij een handmatige download.
- De QR-code/deel-kaart staat niet meer los in beeld op het startscherm,
  maar zit nu achter een link "App delen →" bovenaan de app. Tikken toont
  de kaart (en scrollt ernaartoe); nogmaals tikken verbergt 'm weer.

### Veranderd
- Geen wijzigingen aan de eGym→FIT-conversie zelf in deze release.

### Opgelost
- Geen nieuwe bugfixes in deze release (feature-release).

---

## v1.7.0 — 2026-09-08

### Toegevoegd
- Bij "Maak & download FIT-bestand" (kracht én cardio) opent de Garmin Connect
  Import-pagina nu automatisch in een nieuw tabblad — scheelt de losse tik op
  "Open Garmin Connect Import". De knop blijft staan als terugval-optie (bv.
  als de browser het automatisch openen blokkeert).
- Bij meerdere cardio-apparaten (loopband/fiets/crosstrainer) staat er nu ook
  een "Download alle cardio FIT-bestanden"-knop bovenaan die alles in één tik
  download in plaats van per apparaat.
- Oefeningen die de app met vertrouwen herkent (naam, sets, herhalingen, gewicht
  én een duidelijke Garmin-koppeling) worden nu compact getoond met een
  vinkje i.p.v. de volledige invulrij — scheelt scrollen/controleren. Tik op
  de rij om 'm alsnog open te klappen en aan te passen. Onzekere regels
  (geen Garmin-match of ontbrekende gegevens) blijven zoals voorheen volledig
  open staan.

### Veranderd
- Toelichtingstekst boven de tabel aangepast aan het nieuwe inklapgedrag,
  in alle 3 talen.

### Opgelost
- Geen nieuwe bugfixes in deze release (feature-release).

---

## v1.6.0 — 2026-09-06

### Toegevoegd
- Korte tagline bovenaan ("Your eGym workouts, straight into Garmin.") i.p.v.
  de lange technische ondertitel, plus een "How it works →"-link naar de
  README op GitHub voor wie meer wil weten.
- "Deel deze app"-kaart: QR-code (naar de live GitHub Pages-link) en een
  kopieerbare link, met een oproep om de app te delen met andere eGym-gebruikers.
  De QR-code is als afbeelding ingebakken in de app zelf — werkt dus ook offline.
- "Feedback"-kaart: 5-sterrenbeoordeling plus vrij tekstveld voor opmerkingen
  en featuretips. "Feedback versturen" opent een kant-en-klare e-mail (geen
  server nodig). Aparte knop "App-info kopiëren" voor bugmeldingen (versie,
  taal, geïnstalleerd of niet, browser) zodat je precies weet waar een melding
  vandaan komt.

### Veranderd
- De vorige lange ondertitel bovenaan is vervangen door de tagline + link
  hierboven.

### Opgelost
- Geen nieuwe bugfixes in deze release (feature-release).

---

## v1.5.0 — 2026-09-06

### Toegevoegd
- Meertalig: Engels, Duits en Nederlands, met een taalkeuze rechtsboven in de
  app. Standaardtaal is Engels; de keuze wordt onthouden op het toestel.
  Wisselen kan ook nadat screenshots al zijn verwerkt.

### Veranderd
- Geen functionele wijzigingen aan de eGym→FIT-conversie zelf in deze
  release.

### Opgelost
- Geen nieuwe bugfixes in deze release (feature-release).

---

## v1.4.0 — 2026-09-05

### Toegevoegd
- App is nu een installeerbare PWA: manifest.json, app-icoon (donker met
  teal ring en "eG"-monogram, in stijl van de rest van de app) en een
  service worker voor offline app-shell caching. Hiermee is de app straks
  op zowel iPhone als Android te installeren via "Zet op beginscherm".

### Veranderd
- Geen functionele wijzigingen aan de eGym→FIT-conversie zelf in deze
  release.

### Opgelost
- Uitgezocht: een FIT-bestand kan de activiteitstitel in Garmin/Strava niet
  zelf zetten (Garmin bevestigt: geen naamveld in FIT-activiteitberichten).
  Titel wordt door Garmin automatisch bepaald uit locatie of dagdeel.
  Werkwijze voor "eGym" in de titel: na import 1x handmatig hernoemen in
  Garmin Connect — dit gaat automatisch mee naar Strava.

---

## v1.3.0 — 2026-09-05

### Toegevoegd
- Cardio-ondersteuning: Loopband, Fiets en Crosstrainer worden herkend op de
  eGym-schermen. Elk apparaat levert een eigen, bewerkbaar intervallentabel en
  een eigen downloadbaar FIT-bestand op (los te importeren in Garmin/Strava).
- Versienummer zichtbaar in de app (rechtsboven), zodat een nieuwe update op
  het scherm herkenbaar is.
- Dit wijzigingenlog, voortaan bijgewerkt bij elke release.

### Veranderd
- Standaardtijden per set voor krachttraining: 60 sec actief / 50 sec rust
  (was 45/60), op basis van de daadwerkelijk gemeten tijden in de sportschool.
- Opmaak vernieuwd: donker thema met strakkere, hoofdletter-koppen en een
  ingetogen groene accentkleur, geïnspireerd op de huisstijl van Healthclub
  Heijenoord.

### Opgelost
- Geen nieuwe bugfixes in deze release (feature-release).

---

## Eerdere ontwikkeling (samengevat, vóór dit wijzigingenlog)

- Eerste werkende versie: eGym-schermafbeeldingen → tekstherkenning (OCR) →
  FIT-bestand → import in Garmin Connect, met automatische doorstroom naar
  Strava via de Garmin-koppeling.
- Meerdere verbeterrondes aan de herkenning en de toewijzing van eGym-oefeningen
  aan Garmin-oefeningcategorieën, zodat oefeningen niet meer als "Onbekend" in
  Garmin verschijnen.
