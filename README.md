# Firmenwagen vs. Gehaltserhöhung – Rechner 2026

Eine einzelne, self-contained `index.html` (kein Build, keine Abhängigkeiten). Interaktiver SEO-Rechner, der den geldwerten Vorteil eines Firmenwagens, die Netto-Belastung und die **äquivalente Brutto-Gehaltserhöhung** berechnet – inkl. E-Auto-Sonderregel 2026 (0,25 %, Deckel 100.000 €).

Gedacht als **Blaupause für ein Portfolio SEO-getriebener Nischen-Rechner**: eine Datei kopieren, Logik + Text austauschen, hosten, ranken lassen.

---

## Funktionen

- **Live-Rechner** mit Slidern, drei Antriebsarten (Elektro/PHEV/Verbrenner) und E-Auto-Deckel-Automatik.
- **Äquivalente Brutto-Gehaltserhöhung** als Kernzahl + Live-Empfehlung (Auto vs. Bargeld).
- **Drei-Wege-Vergleichsbalken** und **Break-even-Chart** (Pendelweg).
- **🔗 Link teilen:** kopiert eine URL mit allen Eingaben als Query-Parameter (der Empfänger sieht dieselbe Berechnung).
- **🖨 Als PDF speichern:** erzeugt über den Druckdialog einen sauberen 1-Seiten-Report (nur Ergebnis, ohne UI-Chrome).
- Light/Dark automatisch, mobile-first, keine externen Requests.

---

## Hosten (kostenlos)

Es ist eine statische Datei – überall lauffähig.

**Lokal testen:** `index.html` doppelklicken, oder im Ordner `python3 -m http.server 8770` starten und `http://localhost:8770` aufrufen.

**Deploy (Account beim jeweiligen Anbieter nötig, Configs liegen bei):**

```bash
# Vercel  (vercel.json ist dabei)
npx vercel            # Vorschau-Deploy
npx vercel --prod     # Live

# Netlify (netlify.toml ist dabei)
npx netlify-cli deploy            # Vorschau-Deploy
npx netlify-cli deploy --prod     # Live
```

**GitHub Pages:** Repo anlegen, Ordner pushen, in den Repo-Settings Pages aktivieren.

Nach dem Deploy in `index.html` die Platzhalter-Domain `example.com` ersetzen:
- `<link rel="canonical" ...>` → echte URL
- `og:url`, `og:title`, `og:description`
- `"url"` in beiden JSON-LD-Blöcken

Optional für SEO: `robots.txt` (`Sitemap: https://…/sitemap.xml`) und eine kleine `sitemap.xml` mit der Rechner-URL ergänzen; bei Google Search Console einreichen.

---

## Aufbau der Datei (bewusst als Template)

| Block | Wo | Zweck |
|---|---|---|
| SEO-Meta | `<head>` | Title, Description, OG, Canonical |
| JSON-LD | `<head>` | `WebApplication` + `FAQPage` – **SEO-Vorsprung**, Text muss = sichtbare FAQ sein |
| CSS-Tokens | `<style>` oben | Farben/Theme (Light/Dark). Bleibt beim Klonen gleich |
| Inhalt | `<body>` | H1, Rechner, „Das Wichtigste in Kürze", Erklärtexte, FAQ, Disclaimer |
| `CONFIG` | `<script>` oben | **Alle Steuer-/SV-Konstanten 2026** – hier zuerst gucken |
| Rechenkern | `<script>` Mitte | Reine Funktionen, framework-frei, ohne DOM testbar |
| DOM-Bindung | `<script>` unten | Liest Inputs, rendert Ergebnis, Balken, Chart |

---

## Als Vorlage für den nächsten Rechner klonen

1. `index.html` in einen neuen Ordner kopieren (z. B. `elterngeld-rechner/`).
2. **`CONFIG` + Rechenfunktionen austauschen** – das ist die eigentliche Arbeit.
3. Eingabefelder im `<form>` und die Ergebnis-Elemente im `#result` anpassen; `readInputs()` / `render()` entsprechend.
4. **Texte, FAQ und beide JSON-LD-Blöcke** auf das neue Thema umschreiben (FAQ sichtbar = FAQ im Schema!).
5. **Title, Meta-Description, H1, Keywords** ändern.
6. Deployen, in der Search Console einreichen, 3–6 Monate ranken lassen – parallel den nächsten bauen.

CSS, Layout, Slider-Kopplung und SEO-Gerüst bleiben unverändert = der Zeitspar-Effekt des Templates.

---

## Monetarisierung

Deine echten Affiliate-Links trägst du an **einer Stelle** ein: im `AFFILIATE`-Objekt oben im `<script>` (nach `CONFIG`). Solange `url: ''` leer ist, zeigt der Slot einen klar gekennzeichneten **Platzhalter**; sobald ein Link drinsteht, wird automatisch ein echter Button mit `rel="sponsored nofollow"` gerendert.

```js
const AFFILIATE = {
  leasing: { enabled: true, url: 'DEIN_LINK', titel: '…', text: '…', cta: 'Angebote vergleichen' },
  inhalt:  { enabled: true, url: 'DEIN_LINK', titel: '…', text: '…', cta: 'Jetzt vergleichen' }
};
```

| Slot | Position | Passende Programme (Beispiele) |
|---|---|---|
| `leasing` | direkt unter dem Ergebnis (höchster Intent) | LeasingMarkt.de, Vehiculum, FINN |
| `inhalt` | In-Content | CHECK24 / Verivox (Kfz-Versicherung), VLH / Taxfix / WISO (Steuer) |

**Wo bekommst du die Links?** Bei einem Affiliate-Netzwerk anmelden (z. B. **financeAds**, **Awin**, **CHECK24 Partnerprogramm**) oder direkt beim Anbieter – dort bekommst du deinen personalisierten Tracking-Link, den du oben einträgst. Weitere Slots (z. B. Display-Ads) lassen sich analog ergänzen.

Bewusst wenig Werbung → Abgrenzung zum überladenen Wettbewerb (bessere Rankings, mehr Vertrauen).

---

## Rechenmodell & Datenstand

- **Stand 2026**, Werte recherchiert und quervalidiert (§ 32a EStG 2026, Sozialabgaben + Beitragsbemessungsgrenzen 2026, E-Auto-Deckel 100.000 € ab 01.07.2025, Entfernungspauschale 0,38 €/km).
- Die Grenzbelastung ist eine **Näherung** (marginaler ESt-Satz + AN-Sozialabgaben bis BBG, pauschale Sonderausgaben-Korrektur), Abweichung zum echten Netto ±5 %. Kein Ersatz für Steuerberatung.
- Für ein anderes Jahr: nur die Konstanten in `CONFIG` austauschen.

**Wichtige Korrektur ggü. verbreiteten Angaben:** Die oft genannte 95.000-€-Grenze für die 0,25-%-Regel wurde nie Gesetz – gültig sind **100.000 €** (Anschaffung ab Juli 2025).
