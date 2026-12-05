# Secret Santa – er is iemand zijn briefje kwijt

Een site waar iedereen ingeeft wie hij heeft getrokken. De naam die overblijft, is de persoon van wie zijn briefje kwijt is.

## Hoe het werkt

1. Jij stelt als beheerder in hoeveel mensen er meedoen (`…/#beheer`, pincode).
2. Iedereen opent de gewone link en vult de zin aan: *"Ik ben … en ik heb … getrokken."*
3. Wie zijn briefje kwijt is, krijgt een eigen link: `…/#kwijt`. Hij zegt daar één keer wie hij is en ziet een dichtgevouwen briefje.
   Zodra iedereen heeft ingevuld, kan hij het openvouwen en staat zijn naam erin.

Op de beheerpagina zie je ondertussen wie er al ingevuld heeft, welke namen nog niet getrokken zijn, wie nog moet invullen en mogelijke typfouten.

## Wat er bewaard wordt

```json
{
  "aantal": 6,
  "ingevuld":  { "Jan": true, "Kas": true, "Lisa": true },
  "getrokken": { "Lotte": true, "Piet": true },
  "vergeten":  { "Kas": true }
}
```

Er staat nergens wie wie heeft getrokken. Het zijn losse lijsten, alfabetisch gesorteerd en zonder tijdstippen.
Via de site kun je alleen namen **toevoegen**, niet wijzigen of wissen (zie `database.rules.json`).

---

## Zelf online zetten (± 10 minuten)

### Stap 1 – Firebase (de database)

1. Ga naar <https://console.firebase.google.com> en log in met je Google-account.
2. **Create a project** (Project aanmaken), noem het bv. `secret-santa`. Google Analytics mag je uitzetten.
3. Kies links **Build → Realtime Database → Create Database**.
   Locatie: `europe-west1 (Belgium)`. Kies **Start in locked mode**.
4. Open de tab **Rules**, wis alles, plak de inhoud van `database.rules.json` en klik **Publish**.
5. Ga naar ⚙️ **Project settings** (tandwiel linksboven) → onderaan bij *Your apps* klik je op het **`</>`-icoon (Web)**.
   Geef een naam (bv. `santa`). Firebase Hosting hoef je niet aan te vinken. Klik **Register app**.
6. Je krijgt een stukje code met `const firebaseConfig = { … }`. Neem de waarden over in `index.html`, bovenaan het script:

   ```js
   const firebaseConfig = {
     apiKey: "AIza…",
     authDomain: "secret-santa-xxxx.firebaseapp.com",
     databaseURL: "https://secret-santa-xxxx-default-rtdb.europe-west1.firebasedatabase.app",
     projectId: "secret-santa-xxxx",
     appId: "1:…"
   };
   ```

   Staat `databaseURL` er niet bij? Dan vind je die bovenaan de pagina **Realtime Database → Data**.

> Die `apiKey` is geen geheim: hij hoort zichtbaar in een website te staan. De beveiliging zit in de regels uit stap 4.

### Stap 2 – GitHub Pages (de site)

1. Maak op <https://github.com/new> een nieuwe **public** repository, bv. `secret-santa`.
2. Klik **uploading an existing file** en sleep `index.html` erin. Klik **Commit changes**.
3. Ga naar **Settings → Pages**. Kies bij *Branch* `main` en `/ (root)`, en klik **Save**.
4. Na een minuutje staat de site op `https://<jouw-gebruikersnaam>.github.io/secret-santa/`.

### Stap 3 – Starten

1. Open `…/secret-santa/#beheer`, geef de pincode in en stel het **aantal deelnemers** in (Kas en jezelf inbegrepen).
2. Stuur de gewone link naar iedereen.

## Een fout rechtzetten

Firebase-console → **Realtime Database → Data** → klap de lijst open → ✕ naast de foute naam.

- **Typfout** (bv. `Lote` in plaats van `Lotte`): wis `Lote` bij `getrokken` en voeg `Lotte` met waarde `true` toe.
- **Iemand moet opnieuw invullen**: wis zijn naam bij `ingevuld` (en `vergeten`) en de naam die hij bij `getrokken` zette.

## Testen zonder Firebase

Zolang `apiKey` op `"VUL_IN"` staat, draait de site in **demo-modus**: alles blijft in je eigen browser.
Zo kun je gewoon `index.html` openen en uitproberen.

## Over de pincode

De pincode staat niet leesbaar in de code (alleen een hash). Het is wel een "deurtje", geen kluis.
De beheerpagina toont ook niets wat niet al in de (leesbare) lijsten staat, behalve de conclusie als alles klaar is.
