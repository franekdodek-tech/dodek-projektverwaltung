# Dodek Hub — CLAUDE.md

Dieses Repo enthält das interne ERP-System der Dodek Technik GmbH & Co. KG.
Lies diese Datei vollständig, bevor du irgendeine Änderung machst.

---

## Architektur

- **Single-file HTML-App** — die gesamte Anwendung steckt in `Projektuebersicht_APP.html` (inkl. CSS, JS, HTML)
- **Hosting:** GitHub Pages (`https://franekdodek-tech.github.io/dodek-projektverwaltung/`)
- **Backend:** SharePoint REST API (Dodek Microsoft 365 Tenant)
- **Auth:** MSAL Browser 2.38.3 (`msal-browser.min.js` liegt im Repo, wird lokal eingebunden)
- **Companion-Tools:** `spedition.html` und `bestellung.html` laufen als iframes im Hub und kommunizieren via `postMessage`-Bridge (Message-Types: `SPED_LOAD/SAVE/DELETE`, `BEST_LOAD/SAVE/DELETE`, `MZ_LOAD/SAVE/DELETE`, `ADDR_LOAD/SAVE/DELETE`, ab v1.6.99 `CONTACTS_LOAD` nur lesend). Kontakte haben ab v1.6.99 das Feld `openingHours` (Spalte `OpeningHours`); `spedition.html` kopiert gewählte Kontakte in den Auftrag und speichert je Adressblock `kontaktId`
- **Kein Build-Prozess** — keine npm, kein Bundler, kein Transpiler

## Dateistruktur

```
/
├── Projektuebersicht_APP.html   ← Haupt-App (diese Datei wird am häufigsten geändert)
├── spedition.html               ← Companion-Tool Speditionsaufträge
├── bestellung.html              ← Companion-Tool Filter/Ventilatoren-Bestellung
├── mz_bestellblatt.html         ← Companion-Tool MZ Aspiratori Bestellblatt (Druckformular, Speichern/Laden über die Hub-Bridge in die Liste MZBestellungen)
├── index.html                   ← Weiterleitung (meta refresh) auf Projektuebersicht_APP.html für GitHub Pages
├── msal-browser.min.js          ← MSAL-Bibliothek (NICHT ANFASSEN)
├── README.md                    ← Projektbeschreibung, Funktionsumfang, SharePoint-Listen, Phasenstatus
└── CLAUDE.md                    ← diese Datei
```

## Aktuelle Versionen

| Datei | Version |
|---|---|
| `Projektuebersicht_APP.html` | v1.6.120 |
| `spedition.html` | v0.6.2 |
| `bestellung.html` | v0.6.2 |
| `mz_bestellblatt.html` | v0.2.0 |

- `Projektuebersicht_APP.html`: Version steht als `const APP_VERSION = 'v...'` im JS-Block.
- `spedition.html` / `bestellung.html`: kein `APP_VERSION`; die Version ist fest im `<title>` und in einem `<span>` im Header eingetragen (jeweils beide Stellen ändern).
- `README.md` enthält eine Versionstabelle, die bei Versionsänderungen mitgepflegt werden muss.

---

## SharePoint-Konfiguration (SP_CONFIG)

Diese Werte sind technisch notwendig und werden VOR dem Login gebraucht.
**Niemals entfernen, umbenennen oder verschieben.**

```javascript
const SP_CONFIG = {
    tenantId:     '1100d6c4-c332-4483-a651-db30fc47132e',
    clientId:     'b1546e68-d699-43ac-8a09-277fd5f18b57',
    siteUrl:      'https://dodekgmbh.sharepoint.com/sites/DodekProjektverwaltung',
    redirectUri:  'https://franekdodek-tech.github.io/dodek-projektverwaltung/Projektuebersicht_APP.html',
    guidProjects: '1e1a835c-20b9-41ea-920f-f8b391981c71',
    guidArticles: '26a0bbca-31bf-4a0d-8bd2-abe07d614725',
    guidStock:    'df491bc5-f23b-493a-a8d0-37a15024cf29',
    guidSettings: '89b9fdeb-6907-4cfc-a1f5-2bc8bc0bdbe2',
    guidContacts: '3D2F7AE7-A6DE-4F84-A1EB-6FC7DDDDB70F',
    guidAnlagen:       'E7192882-A021-4BD4-86C5-F387B053D134',
    guidUVVPruefungen: '201B460E-3768-4401-A2F0-D1CD2A9BEB6E',
    guidUVVModule:     'DE98FE5E-7A10-4E5E-80A1-9BEC4F88D527',
    guidBasiskalkulation: 'FE6FCD09-3A0F-4FFD-A7E4-60F505E6F355'
};
```

---

## Hard Rules — IMMER einhalten

### Was nie geändert wird
- `msal-browser.min.js` — nicht anfassen
- `SP_CONFIG` (s.o.) — keine Umbenennung, keine Verschiebung
- SharePoint-Feldnamen und JSON-Schlüssel in gespeicherten Daten — Abwärtskompatibilität zwingend
- Git-Historie — nicht umschreiben (kein `--force`, kein Rebase auf gepushten Commits)
- Firmenname "Dodek" — bleibt, ist öffentlich bekannt

### Was bei jeder Änderung gilt
- **APP_VERSION immer hochzählen** bei jeder commit-würdigen Änderung (patch: letzte Stelle, z.B. v1.6.47 → v1.6.48)
- **Commit-Messages immer auf Deutsch**
- **Keine Refactorings**, keine reinen Formatierungsänderungen, keine neuen externen Abhängigkeiten
- **Keine Funktionsänderungen** ohne explizite Anforderung
- Annahmen, die nicht im Code belegt sind, **explizit kennzeichnen**

### Commit-Message-Format
```
<Was wurde geändert, auf Deutsch>

- Bullet 1
- Bullet 2
- APP_VERSION: vX.X.X → vX.X.Y

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
Claude-Session: https://claude.ai/code/session_0112q721THq4Xa5MtZn82Y5R
```

---

## Code-Architektur (Projektuebersicht_APP.html)

### Ausführungsreihenfolge
1. `SP_CONFIG` — global, ganz oben, vor allem anderen
2. Sidebar-Funktionen (global scope, vor `initApp`) — müssen global sein, weil onclick-Attribute im HTML sie direkt aufrufen
3. `initApp()` — großer Wrapper, startet nach Page-Load
4. `initAppAfterLogin()` — läuft nach erfolgreichem MSAL-Login; hier werden alle Daten geladen

### Wichtige Muster
- Funktionen die von `onclick`-Attributen aufgerufen werden **müssen** global sein (entweder vor `initApp()` definiert, oder `window.xxx = xxx` innerhalb von `initApp()`)
- `showView()`, `renderDashboard()` etc. sind über `window.xxx` exponiert
- `spFetch()` ist die zentrale Funktion für alle SharePoint REST-Calls
- `applyPermissions()` muss als **hoisted function declaration** vor `initApp()` stehen (kein `const` / `let`)

### Sidebar-System (eingeführt ab v1.6.44)
- Pinned-State: `localStorage.getItem('sidebarPinned') !== 'false'` → Standard ist pinned
- Body-Klasse `sidebar-unpinned` steuert Overlay-Modus
- Sidebar-Drawer im unpinned-Modus: `position: fixed; top: 60px` (unterhalb des App-Headers)
- Subnav-Accordions: `.subnav` / `.subnav.subnav-open` per `toggleSubnav(id)`
- Globale Sidebar-Funktionen: `togglePin()`, `toggleSidebar()`, `closeSidebar()`, `toggleSubnav()`, `openSubnav()`, `navToContactType()`, `navToTasksMember()`, `navToTool()`, `navToDashboardYear()`
- Einträge: „📊 Dashboard“ (`data-view="dashboardKpi"`, kein Subnav), „📋 Projektübersicht“ (`data-view="dashboard"`, Subnav mit Jahren), Statistiken, Aufgaben (Subnav), Lager, Kalkulation (Subnav: Kalkulationen, Basiskalkulationen), Kontakte (Subnav), Artikelstamm, Tools (Subnav)
- **`showView()` darf Subnav-Accordions nicht öffnen** (kein `openSubnav()` in `showView()`). Geöffnet wird nur per `toggleSubnav()` (Klick auf den Hauptpunkt) und in den `navTo…()`-Funktionen. Sonst lässt sich die Unterstruktur nicht mehr zuklappen.

### Navigation / Views (Stand v1.6.57)
- **View-Namen:** `showView()` bekommt den Namen ohne Suffix „View“, z. B. `showView('dashboardKpi')` → `#dashboardKpiView`, `showView('dashboard')` → `#dashboardView`. `showView('dashboardKpiView')` würde keinen View anzeigen.
- **Startansicht = Dashboard (KPI).** Muss an drei Stellen übereinstimmen: `class="view active"` auf `#dashboardKpiView` im HTML, der Start-Block am Ende des Scripts (`(async () => { … msalInstance.initialize() … })()`, setzt `dashboardKpiView` aktiv) und `showView('dashboardKpi')` am Ende von `initAppAfterLogin()`. Wird eine Stelle geändert, die anderen mitändern, sonst Flackern und falscher Zurück-Stack.
- **History:** `_navHistory` (max. 20), oberster Eintrag = aktuelle Ansicht, keine direkt aufeinanderfolgenden Duplikate. `goBack()` entfernt nur die aktuelle Ansicht und ruft `showView(prev)` mit `isNavigatingBack = true` auf; dann schreibt `showView()` nicht in den Stack. `isNavigatingBack` steht vor `initApp()`.
- **`renderDashboard()`** baut die Projektliste komplett neu auf und wendet am Ende `applyYearFilter()` (Jahres- und Status-Filter) wieder an. Das muss erhalten bleiben, sonst gehen Filter beim Neuaufbau verloren (z. B. Sidebar → Jahr). Der Suchbegriff wird beim Neuaufbau nicht wiederhergestellt (offen).

### Startseite — `dashboardKpiView`, `renderHome()` (ab v1.6.81)
- Kopf (Logo, Nutzername aus MSAL, Online-Status), drei Kacheln (UVV offen, Projekte, Anlagen), „Handlungsbedarf“ (ab v1.6.82 fünf ausklappbare Blöcke, standardmäßig eingeklappt, Zustand in `window._homeOpen`), „Zuletzt geöffnet“. Die Blöcke rendert `homeRenderActions()` aus `window._kpiSections`, das `renderDashboardKpi()` mit demselben HTML wie die Statistik-Ansicht befüllt (keine eigene Abfrage; „Meine offenen Aufgaben“ = Aufgaben und Einkaufspositionen des angemeldeten Nutzers). `renderHome()` läuft in `showView('dashboardKpi')`.
- **Zähler per eigenem SharePoint-Call** (`$select=Id&$top=500`, parallel, `Promise.allSettled`): UVV mit `$filter=Status eq 'Offen'`, Projekte und Anlagen ohne Filter. Bei mehr als 500 Einträgen ist der Zähler zu niedrig (`$top`-Grenze). „Projekte“ zählt alle Einträge, nicht nur aktive (Annahme: kein Aktiv-Flag in der Liste; „aktiv“ im Dashboard = `!hasInvoice`).
- `trackRecentItem(type, id, label)` (global, localStorage `dodek_recent_items`, max. 5): aufgerufen in `openProject()` (id = Projektnummer), `openAnlageDetail()`, `openPruefung()` (Label = Anlagen-Nr. — Kunde der Anlage) und `openExistingQuote()` (Typ `kalkulation`, Label = Kalkulationstitel, ab v1.6.85). Die Kacheln UVV und Anlagen öffnen die Anlagenliste, Projekte die Projektübersicht.

### Dashboard (KPI) — `renderDashboardKpi()`, seit v1.6.81 im `statisticsView`
- **Seit v1.6.81 liegen `#kpiYearTitle`, `#kpiTiles`, `#kpiMyTasks` und `#kpiActions` im `statisticsView` (zwischen Jahresfilter und „Projekt-Status Übersicht“); die Startseite zeigt sie nicht mehr.** `renderDashboardKpi()` läuft in `showView('statistics')`, in `renderHome()` und in `loadFromSharePoint()` und legt `window._kpiSections` für die Startseite ab. Die folgenden Angaben gelten unverändert für diesen Code.
- Zeigt immer das laufende Kalenderjahr (`new Date().getFullYear()`), Jahr per `getYearFromProjectNumber()`, Daten aus `window.allProjects`. Aufruf in `showView('dashboardKpi')` und in `loadFromSharePoint()` direkt nach `renderDashboard()`.
- **Kacheln** (`#kpiTiles`, Flex mit Umbruch): VK Umsatz lfd. Jahr (mit Abgerechnet/Offen über `hasInvoice`), Deckungsbeitrag nur nachkalkulierter Projekte (`hasPostCalc`; grün nur bei DB > 0, sonst rot), Aktive Projekte (`!hasInvoice`).
- **Meine offenen Aufgaben** (`#kpiMyTasks`): Member-ID = `email.split('.')[0]` aus `msalInstance.getAllAccounts()[0].username`, Abgleich mit `TEAM_MEMBERS`. **Bewusste Entscheidung des Entwicklers: kein Mapping-Objekt einführen, auch nicht bei zukünftigen Änderungen.** Ohne Treffer in `TEAM_MEMBERS` wird die Zone ausgeblendet. Angezeigt werden `project.tasks` und `project.purchasePositions` mit `assignedTo === Member-ID` und Status `open`. Je Zeile steht neben der Projektnummer der Kunde (`project.customer`), bei Einkaufspositionen zusätzlich die Stückzahl (`quantity`, als „5× Beschreibung“); `project.tasks` haben kein Mengenfeld.
- **Aktionsliste** (`#kpiActions`): ohne Nachkalkulation (`!hasPostCalc`), geliefert aber nicht abgerechnet, ohne AB (`!hasAB && !hasInvoice`), offene Aufgaben je Mitglied (`project.tasks` mit Status ≠ `done`), Liefertermine der nächsten 14 Tage (ohne `hasDelivered`). Projektnummern öffnen das Projekt per `openProject()`.

### Kalkulationsvarianten — `quotesView` (ab v1.6.58)
- Kalkulationen („Vorkalkulation“) sind **nicht** Teil der Projekte, sondern eigene Einträge der SharePoint-Liste `DodekVorkalkulation` (`guidQuotes`, Felder `QuoteTitle`, `Customer`, `QuoteData`). Die Varianten liegen im bestehenden JSON-Feld `QuoteData`; es gibt kein neues Feld und keine neue Liste.
- **Speicherformat:** `{ id, title, customer, date, activeVariant, variants: [{ id, label, createdAt, positions, factorReseller, factorEndcustomer, discount }] }`. Positionen, beide Faktoren und Projektrabatt gelten je Variante; Bezeichnung, Kunde und Datum gemeinsam.
- **Arbeitskopie:** `window.currentQuote` enthält zusätzlich die Felder `positions`, `factorReseller`, `factorEndcustomer`, `discount` der aktiven Variante. Alle bestehenden Positions-Funktionen arbeiten weiter auf `currentQuote.positions`. Beim Speichern entfernt `buildQuoteForStorage()` diese Arbeitsfelder.
- **Migration:** `migrateQuoteToVariants()` packt Altdaten (flaches Objekt) im Speicher als `v1` („V1 – Erstkalkulation“) ein; `createdAt` von v1 = Kalkulationsdatum (Annahme). Das passiert in `loadQuotesFromSharePoint()` und in `openQuoteEditor()`; zurückgeschrieben wird erst beim nächsten Klick auf „Speichern“.
- **Variantenwechsel** (`switchQuoteVariant()`) speichert zuerst die gesamte Kalkulation nach SharePoint (`saveQuote({ silent: true, activateVariant: id })`, die neue Variante wird als `activeVariant` mitgeschrieben) und lädt dann die gewählte Variante. Schlägt das Speichern fehl (Netzwerk, fehlende Bezeichnung), bleibt die Ansicht unverändert und die Fehlermeldung erscheint. `saveQuote()` liefert `true`/`false` zurück.
- **Löschen** (`deleteQuoteVariant()`): das × erscheint nur bei mindestens zwei Varianten und nur auf nicht aktiven Tabs; die aktive Variante bleibt aktiv. Gelöscht wird nur im Speicher, geschrieben wird beim nächsten Speichern oder Variantenwechsel.
- **„+ Variante“** kopiert im Speicher und macht die Kopie aktiv; es speichert nicht.
- `renderQuoteList()` zeigt EK/Rabatt/VK der aktiven Variante (`quoteActiveVariant()`).

### Kalkulation: Titel-Positionen und Variantenvergleich (ab v1.6.59)
- **Titel-Positionen (Gewerke):** Eintrag in `positions` mit `type: 'title'` (`{ id, type, description, totalEK: 0 }`); alle anderen Positionen sind implizit `type: 'item'`. `totalEK: 0` sichert Summenschleifen ab. `isQuoteTitle(p)` prüft den Typ. Titel liegen in der Variante und werden beim Kopieren mitgenommen.
- **Abschnitt** = Titel bis zum nächsten Titel bzw. Listenende. Positionen vor dem ersten Titel gehören zu keinem Abschnitt. `renderQuotePositions()` zeigt unter der letzten Position eines Abschnitts eine Zwischensumme (EK, WV, End; VK je Position gerundet wie in `renderQuoteSummary()`; ab v1.6.120 zusätzlich Angebotspreis in Orange: Summe von `quoteOfferPrice()` über einbezogene Positionen mit Angebotspreis, bei fehlenden Angebotspreisen der Hinweis „x ohne Angebotspreis“; kein DB in den Zwischensummen). Titel verschieben und löschen wie Positionen (`moveQuotePosition()`, `deleteQuotePosition()`); „+ Titel“ → `addQuoteTitle()`, Text ändern → `updateQuoteTitle()`.
- **Titel-sicher:** Summen (`renderQuoteSummary()`, Summen in `printQuote()`) und Umwandlung in ein Projekt (`convertQuoteToProject()`) ignorieren Titel; bei der Umwandlung werden Titel bisher nicht übernommen (offen). Neue Schleifen über `positions` müssen Titel überspringen.
- **Grundsatzregel (Franek): Ausdruck einer Kalkulation zeigt ausschließlich den Angebotspreis (`vkHand`). WV und Endkunde bleiben für Artikelstamm und interne Ansicht.**
- **Druck (ab v1.6.118):** Der Ausdruck ist intern und enthält immer EK, DB, Faktoren und Stücklisten. `printQuote()` druckt direkt (`writeQuotePrint()`); nur wenn einbezogene Positionen keinen Angebotspreis haben (`quoteOfferPrice()`: leer oder 0), erscheint vorher „x von y Positionen haben keinen Angebotspreis“ (Abbrechen / Trotzdem drucken). Diese Positionen stehen ohne Preis im Ausdruck; kein Rückgriff auf WV/Endkunde. DB gesamt nur aus Positionen mit Angebotspreis (mit Hinweis). Keine Rabattzeile. Titel als hervorgehobene Zeile (`.pos-title`), nach der letzten Position eines Abschnitts eine Zwischensumme-Zeile (`.pos-subtotal`); Positionen vor dem ersten Titel und Titel ohne Positionen erhalten keine.
- **Variantenvergleich:** `renderQuoteCompareBar()` (Leiste unter den Varianten-Tabs, wird am Ende von `renderQuoteSummary()` und `renderQuoteVariantBar()` aktualisiert) und `openQuoteCompare()` (Modal `#quoteCompareModal`, schließt per ×, Klick außerhalb und Escape). Datenquelle: alle Varianten in `window.currentQuote`, die aktive mit dem Live-Stand des Editors (`quoteCompareVariants()`); Summen aus `quoteVariantTotals()`. Es wird kein SharePoint-Call ausgeführt.
- **Alternativpositionen (ab v1.6.61):** Feld `included` an Positionen (nur `item`); fehlt es oder ist es nicht `false`, gilt die Position als einbezogen (`isQuoteIncluded(p)`). `included: false` schließt die Position aus EK/VK/DB, Abschnitts-Zwischensummen, Vergleichsleiste/-modal und Druck-Summen aus; sie bleibt sichtbar, editierbar (gelber Zeilenhintergrund) und im Druck mit „Alt."-Label und Gelbton. Checkbox ganz links (`toggleQuotePositionIncluded()`), Zustand je Variante. `convertQuoteToProject()` wurde nicht angepasst (übernimmt weiterhin alle Positionen, auch nicht einbezogene — offen). Pfeil-Buttons ↑/↓ je Position und Titel (`moveQuotePosition()`); an Listenanfang/-ende entfällt der jeweilige Pfeil.
- **Kopieren und Versetzen von Zeilen (ab v1.6.115):** „⧉“ setzt die Kopie direkt hinter das Original, „⧉↓“ ans Ende der aktiven Variante (`copyQuotePosition(index, toEnd)`); „⤒“/„⤓“ versetzen Positionen und Titel an den Anfang bzw. ans Ende (`moveQuotePositionTo()`). **Die Ansicht springt nicht (ab v1.6.116):** Hinzufügen (Position, Titel), Kopieren und Verschieben laufen über `keepQuoteView()` (Textfelder sofort anpassen, Tabellenanfang an gleicher Bildschirmhöhe halten); kein `scrollIntoView`, die neue Titelzeile erhält den Fokus nur, wenn sie schon sichtbar ist; die Kopiermeldung ist eine feste Einblendung (`.message.toast`).
- Anzeige je Variante: EK, Rabatt, VK Wiederverkauf und VK Endkunde mit DB € und DB %, bei Titeln zusätzlich VK-Zwischensummen je Abschnitt (Zuordnung über den Titeltext). Differenz zur vorherigen Variante absolut und prozentual; Farbe aus Kundensicht: VK höher = rot, VK niedriger = grün, Rabatt höher = grün; EK und DB bewusst neutral grau.
- **Artikelnummer an der Position (ab v1.6.106):** optionaler Key `articleId` (String) an Positionen; gesetzt beim Hinzufügen aus dem Stamm (`addQuotePosition()` über `selectedId`, Dropdown und Suchdialog), im Editor über der Beschreibung von Hand änderbar (`updateQuotePosition(i, 'articleId', v)`, getrimmt), im Druck klein und grau über der Beschreibung. Titelzeilen haben kein Feld; Vergleichsmodal, „In Projekt umwandeln“ und „Als Artikel speichern“ ignorieren den Key; keine Nachpflege bestehender Positionen.
- **Kalkulation kopieren (ab v1.6.107):** „⧉ Kopieren“ in der Liste und im Editor (`openQuoteCopyDialog(id)`, ohne `id` = geöffnete Kalkulation mit ungespeicherten Änderungen; gearbeitet wird auf einer tiefen Kopie, das Original bleibt unverändert). Dialog mit Bezeichnung (`… (Kopie)`) und Kunde; Kopie 1:1 inkl. aller Varianten, `articleId` und `_vkHandSource`, neu: `id`, Bezeichnung, Kunde, Datum (heute) und Positions-IDs (`qpos_/qtitle_<Zeit>_<n>`). `createQuoteCopy()` legt per `saveQuoteToSharePoint()` (POST) einen neuen Eintrag an und trägt die Kopie erst nach Erfolg in `quoteDatabase` ein, danach öffnet sie per `openExistingQuote()`. Keine Rollenprüfung (die Kalkulation ist für Reader insgesamt nicht gesperrt).


### Basiskalkulationen — `basiskalkulationView` (ab v1.6.108)
- Wiederverwendbare Rechenvorlagen, je Baustein ein Eintrag der Liste `DodekBasiskalkulation` (`guidBasiskalkulation`; `Title` = Schlüssel, `BasisData` = mehrzeiliger Nur-Text mit JSON, `schemaVersion: 2`). Erster Baustein: `rohrleitung` (Wickelfalzrohr, Lieferung und Montage). **Preise und Parameter stehen nur in der Liste, im Code gibt es keine Standardwerte.**
- `loadBasiskalkulation()` liest bei jedem Öffnen neu (Spaltenprüfung `Title`/`BasisData`, `basisValidate()`). Fehlt nur der Eintrag, können admin/editor ihn aus einer JSON-Datei anlegen (`importBasiskalkulation()`); ein vorhandener Eintrag wird nie überschrieben.
- Nennweiten sind Daten: Tabelle, Rechner und Herleitung entstehen aus `nennweiten`, sortiert nach DN; `festpreise` stehen in einer eigenen Tabelle (nur VK). Je Nennweite ein optionales Textfeld `artikelNr` (entspricht der Artikel-ID im Stamm; doppelte Nummern verhindern Speichern und Import). Excel-Verkaufspreise (`vkProM` je Nennweite) gibt es ab v1.6.110 nicht mehr.
- **Faktoren (ab v1.6.110):** `basisFactors()` liest ausschließlich `quote_factors` aus `DodekEinstellungen` (`window.settingsCache`), **nicht** `getQuoteFactors()` (das liefert die Editor-Felder der zuletzt geöffneten Kalkulation). Fehlt der Eintrag, erscheint eine Meldung statt Preisen; kein Ersatzwert.
- Rechnung je Satz (`basisRowCalc()`), für WV und Endkunde: Material-EK = Menge × Listenpreis × (1 − Rabatt), Material-VK je Zeile = EK × Faktor auf ganze Euro, Lohn = Satzlänge × `lohnProM` ohne Aufschlag, Befestigung = Anteil vom Material-VK (EK 0). VK je m auf ganze Euro. `kolonnensatzProStunde` und `minProM` sind nur Information. Marge = (VK − EK) / VK.
- **Rohr-Listenpreis (ab v1.6.111):** optionaler Parameter `rohrLPLaengeM` („Rohr-Listenpreis gilt für … m“, größer 0; fehlt er, gilt 1 = Meterpreis, `basisRohrLen()`). Rohr-Zeile = (`satzLaengeM` ÷ `rohrLPLaengeM`) × `rohrLP`. Die Seed-Datei enthält Meterpreise ohne diesen Schlüssel.
- **Bearbeiten (ab v1.6.109, admin/editor):** Preise und Parameter werden in der App gepflegt (`startBasisEdit()`, Entwurf als Text in `basisDraft`; Prozentwerte in der Eingabe 82 ↔ 0.82). Eingaben mit Komma; `1.250` ohne Komma wird als mehrdeutig abgelehnt. Gerechnet wird mit `lohnProM`; `minProM` × Kolonnensatz wird nur als „aus Min“ angezeigt und nicht übernommen (die Rundungsregel der Excel ist nicht einheitlich). Speichern aktualisiert den vorhandenen Eintrag mit `IF-MATCH` auf den beim Laden gelesenen ETag (`minimalmetadata`), bei 412 Meldung statt Überschreiben; unbekannte JSON-Schlüssel bleiben erhalten. Ein ungespeicherter Entwurf bleibt beim Ansichtswechsel erhalten, geht aber beim Neuladen der Seite verloren.
- **Schema:** gelesen und importiert werden Version 1 und 2 (`parameter.aufschlagEK` und `nennweiten[].vkProM` werden ignoriert), gespeichert wird immer Version 2 ohne diese Schlüssel (`basisToV2()`).
- **In Kalkulation übernehmen (ab v1.6.113):** eine Position je Nennweite, Menge in Metern; `basisPositionData()` ist die einzige Stelle für Artikelsuche und Übernahme-Knopf (`openBasisTake()`, nicht bei Festpreisen). `unitPrice` = Material-EK je m × (1 + Befestigung) + `lohnProM` (EK liegt damit über dem der Basiskalkulation-Ansicht), `unitEKfix` = `lohnProM`, `articleId` = `artikelNr`. Die Artikelsuche der Kalkulation („Basiskalkulation: Rohrleitung“) lädt den Eintrag einmal je Sitzung (`basisPickData()`, `basisPickCache`; neu nach Laden/Import in der Basiskalkulation). Die Zwei-Positionen-Lösung aus v1.6.112 ist entfallen.
- **Positionsfeld `unitEKfix` (ab v1.6.113):** Anteil des EK je Einheit ohne Faktoraufschlag. `quoteVK()`: VK = ((EK − Fix) × Faktor + Fix) × (1 − Projektrabatt), Rundung wie bisher; Fix höchstens so groß wie `unitPrice`, bei Stückliste wirkungslos. **Jede VK-Rechnung läuft über `quoteVK()`.** **Rundung (ab v1.6.119): der Einzelpreis wird auf 0,25 gerundet (`quoteUnitPrice()`), der Positionsgesamtpreis ist Einzelpreis × Menge auf Cent (`quotePosVK()`); alle Summen (Leiste, Vergleich, Kalkulationsliste, Umwandlung) addieren diese Gesamtpreise, es gibt keine zweite Rundung auf Summenebene. „↗ WV/End“ übernimmt den Gesamtpreis auf Cent. Gespeicherte `vkHand` bleiben unverändert.** `noFactor` (v1.6.112, VK = EK) wird nicht mehr erzeugt, aber weiter ausgewertet.
- **In Projekt umwandeln (ab v1.6.113):** Dialog mit Preisbasis (WV / Endkunde / Handpreis, sonst Endkunde), Projektrabatt ja/nein, Alternativpositionen ja/nein (Standard nein), Live-Summe; Preise je Position auf 0,25 (`quoteConvertPrice()`). Handpreise werden unverändert übernommen (ab v1.6.114). Projekte haben kein Rabattfeld.
- **Handpreis = fester, unabhängig berechneter Endpreis (`vkHand`, ab v1.6.114); der Projektrabatt wird darauf nirgends angewendet** (Summenleiste, Ausdruck, Umwandlung). „↗ WV/End“ übernimmt den bereits rabattierten Wert als festen Preis. Positionen mit `unitEKfix` > 0 sind für „Als Artikel speichern“ gesperrt.
- **Bekannte Einschränkung (bestehend, offen):** Die Summenleiste (Kachel „Angebotspreis“) stellt nur die Handpreise dem EK aller Positionen gegenüber (DB stimmt nur, wenn jede Position einen Handpreis hat). Kalkulationsliste und Variantenvergleich ignorieren `vkHand`; „In Projekt umwandeln“ verwendet ihn nur bei der Basis „Handpreise“.

### Anlagen — `anlagenView` (ab v1.6.63)
- Daten aus SharePoint-Liste `DodekAnlagen` (`guidAnlagen`); `guidUVVPruefungen` und `guidUVVModule` werden ab v1.6.67 für das UVV-Prüfformular verwendet (siehe unten). `window.anlagenDatabase` (Schlüssel = SharePoint-Id), geladen von `loadAnlagenFromSharePoint()` in `initAppAfterLogin()`.
- **Annahme (nicht gegen die Liste geprüft):** interne Spaltennamen `AnlagenNr`, `Bezeichnung`, `Kunde`, `Standort`, `Ursprungsprojekt`, `Inbetriebnahme`, `AktiveModule`, `Notizen`, `VerknuepfteProjekte`. Gibt es keine Spalte `AnlagenNr`, wird die Standardspalte `Title` verwendet; ist `Title` zusätzlich zu `AnlagenNr` vorhanden, wird sie mit derselben Nummer befüllt. Fehlt eine andere Spalte, bricht das Speichern mit einer Fehlermeldung ab (`buildAnlagePayload()`, liest die Spalten einmalig über `/fields`). Ist `Inbetriebnahme` vom Typ DateTime, wird `YYYY-MM-DDT00:00:00Z` geschrieben.
- `AktiveModule` und `VerknuepfteProjekte` liegen als JSON-Text in der Liste: `[0,1,2,14]` (ab v1.6.79 keine feste Vorbelegung von 0 und 14 mehr; gespeichert wird, was im Modal angehakt ist) bzw. `[{ "projektnr": "…", "typ": "Erstverkauf|UVV-Prüfung|Ersatzteile|Sonstiges" }]`. Modulnamen in `ANLAGEN_MODULE_NAMES` (0 = „Deckblatt / Prüfzertifikat“, 14 = „Allgemeine Angaben“).
- **Anlagentyp:** Werte aus `DodekEinstellungen` (`SettingKey: "anlagenTypen"`, JSON-Array; `getAnlagenTypen()`), Fallback `DTL, DTZ, DTS, DTM`. Verwaltung in `settingsView` (Abschnitt „Anlagentypen“, `addAnlagenTyp()`/`removeAnlagenTyp()`, speichert sofort über `saveSetting()`; Typen dürfen keinen Bindestrich enthalten; eine leere Liste fällt auf den Fallback zurück). Der Typ wird zusätzlich in der Spalte `AnlagenTyp` gespeichert. **Diese Spalte muss in `DodekAnlagen` angelegt werden (einzeilig Text); die App legt sie nicht an.** Fehlt sie, wird ohne sie gespeichert (Hinweismeldung), und der Typ wird beim Laden aus der Nummer (`DT-…-TYP-n`) abgeleitet (`anlagenTypFromNr()`). Die Spaltenliste wird pro Sitzung einmal gelesen — nach dem Anlegen der Spalte Seite neu laden.
- Easter Egg: In den Jahres-Subnavs (Projektübersicht, Anlagen) steht vor jeder Jahreszahl das chinesische Tierkreiszeichen (`getZodiacEmoji(year)`, 12-Jahres-Zyklus, 2020 = 🐭). Neue Subnavs mit Jahreszahlen sollen es ebenfalls verwenden.
- Sidebar: „🏭 Anlagen“ mit Subnav „📋 Alle“ + Inbetriebnahmejahre (`updateAnlagenSubnav()`, `navToAnlagenYear()`, Filter in `window._anlagenYearFilter`). `showView('anlagen')` zeigt immer die Liste; Detail ist eine Unteransicht innerhalb der View (`#anlagenDetailPane`).
- Liste: AnlagenNr, Bezeichnung, Kunde, Standort, Ursprungsprojekt, Inbetriebnahme, Prüfungen (Anzahl aus `window.uvvPruefungen`). Modal (`openAnlageModal(originProject, editId)`): Pflichtfeld Anlagentyp (Dropdown) über der Anlagen-Nr.; Nummernvorschlag `DT-[Ursprungsprojekt]-[Typ]-[lfd. Nr.]`, ohne Projekt `DT-[Typ]-[lfd. Nr.]` (lfd. Nr. = max(Anzahl vorhandener Anlagen mit gleicher Projekt/Typ-Kombination, größte Nummer mit gleichem Präfix) + 1; wird nach Typ-/Projektwechsel neu vorgeschlagen, solange die Nummer nicht von Hand geändert wurde). Doppelte Nummern werden abgelehnt. Mit `editId` (Button „✏️ Bearbeiten“ im Detail) wird die Anlage per PATCH aktualisiert; die Anlagen-Nr. bleibt änderbar (Tippfehler), die Eindeutigkeit gegenüber allen anderen Anlagen wird geprüft, Verknüpfungen bleiben unberührt. Button „Anlage erfassen“ im `editorView` (nur admin/editor) öffnet dasselbe Modal mit vorbefülltem Ursprungsprojekt (und Kunde, falls das Projekt geladen ist); beim Speichern einer so gestarteten Neuanlage fragt `confirm` „Projekt … als Erstverkauf verknüpfen?“, bei Ja steht das Projekt als `Erstverkauf` sofort in `VerknuepfteProjekte` (`window._anlageOriginProject`). Button „Mit Anlage verknüpfen“ (ab v1.6.80, `anlageLinkBtn`, nur admin/editor, `openProjektAnlageLinkModal()`/`saveProjektAnlageLink()`) verknüpft das geöffnete Projekt mit einer bestehenden Anlage (Typ Erstverkauf, UVV-Prüfung, Ersatzteile, Sonstiges).
- Detail: Stammdaten, aktive Module, „Verknüpfte Projekte“ (Projektnummer öffnet per `openProject()`, nur wenn das Projekt geladen ist), „Prüfungen“ (Liste, „＋ Neue Prüfung“). Verknüpfungen lassen sich per × (nach Bestätigung, PATCH) entfernen. „🗑️ Anlage löschen“ (nur admin, `deleteAnlage()`): Bestätigung durch Eintippen der Anlagen-Nr., DELETE auf den SharePoint-Eintrag, Rückkehr zur Liste; Prüfungen in `DodekUVVPruefungen` werden nicht mitgelöscht (Hinweis im Dialog).
- **Standort (ab v1.6.101):** ein Freitextfeld. „Adresse aus Kontakten“ im Modal (`openStandortPicker()`, Aufbau wie `openContactPicker()` in `spedition.html`, nur aktive Kontakte) schreibt `Straße, PLZ Ort[, Land]` (`contactStandortText()`), bei vorhandenem Text mit Rückfrage; eine Kontakt-Id wird nicht gespeichert. „Karte“ und „Route“ (`standortLinksHtml()`, Google Maps) im Modal und im Detail, ohne Standort deaktiviert.

### UVV-Prüfformular (ab v1.6.67)
- **Annahmen (nicht gegen die Listen geprüft):** `DodekUVVModule` (Einzelspalten ab v1.6.69, keine Spalte `ModulData`): `Title` (= ModulNr als String), `ModulNr` (Zahl), `ModulName`, `Aktiv` (Ja/Nein), `Pflicht` (Ja/Nein), `Pruefpunkte` (Mehrzeilentext, JSON-Array `[{ nr, bezeichnung, typ, optionen, einheit }]`, ab v1.6.70; ältere Einträge `{ id, text, intervall, position }` bleiben lesbar). `DodekUVVPruefungen` (Spaltennamen ab v1.6.68 an die Liste angepasst): `Title`, `AnlagenNr`, `PruefDatum`, `Pruefer`, `Status` (Choice `Offen` / `In Bearbeitung` / `Abgeschlossen`), `Ergebnisse` (Mehrzeilentext). `AnlagenNr` enthält weiterhin die SharePoint-Id der Anlage (Text oder Zahl, Lookup nicht unterstützt), nicht die Anlagen-Nr. selbst — Entscheidung offen. Fehlt eine Spalte, bricht das Speichern mit Fehlermeldung ab (`buildUvvPayload()`, liest die Spalten einmalig über `/fields`).
- **Module:** `getUVVModule()` lädt einmal pro Sitzung (`uvvModuleCache`). Standarddaten in `UVV_MODULE_DEFAULTS` (Module 0–14 mit Prüfpunkt-Eingabetypen, aus `korrektur_pruefpunkt_typen.md`). `settingsView` → „📝 UVV-Module“: Button „DodekUVVModule initialisieren“ (`initUVVModule()`, nur admin; bei vorhandenen Modulen Bestätigung; fehlende Module werden angelegt, bei vorhandenen (per ModulNr) werden nur die `Pruefpunkte` überschrieben, Name/Aktiv/Pflicht bleiben; nicht enthaltene Module wie 15 bleiben unberührt) und Modulliste mit Aktiv-Toggle (`toggleUVVModulAktiv()`, PATCH auf die Spalte `Aktiv`); Pflichtmodule (`Pflicht: true`, 0 und 14) sind nicht abschaltbar.
- **Prüfungen:** `window.uvvPruefungen` (Schlüssel = SharePoint-Id), geladen von `loadUVVPruefungenFromSharePoint()` in `initAppAfterLogin()`. Im Anlagendetail „Prüfungen“ mit „＋ Neue Prüfung“ (Datum, Prüfer; legt Status `Offen` an). Öffnen: `Offen` → Modulauswahl (Pflichtmodule fest, ausschließlich nach `Pflicht` in `DodekUVVModule`, keine Hardcodierung von 0 und 14 mehr ab v1.6.78; `pfStart()` bricht mit Fehlermeldung ab, wenn Modul 0 nicht in der Liste ist (ab v1.6.79); Vorauswahl = aktive Module der Anlage), `In Bearbeitung` → Formular mit gespeichertem Stand, `Abgeschlossen` → Read-only. Leser sehen immer Read-only.
- **Formular:** je Modul ein `<details>`-Abschnitt, je Prüfpunkt nach `typ`: `freitext` (Textfeld, bei „Bemerkung…“ Textarea), `auswahl` / `ja_nein` (Schaltflächen aus `optionen` plus „entfällt“, erneuter Klick hebt auf; ohne `typ` Fallback i.O./n.i.O.) und `messwert` (Zahlenfeld mit `einheit`); Bemerkung zu Auswahl- und Messwert-Punkten (bei „n.i.O.“ automatisch sichtbar). Der Wert steht als Text im bisherigen Feld `bewertung` (alte Codes `io`/`nio`/`entfaellt` werden beim Laden in „i.O.“/„n.i.O.“/„entfällt“ umgesetzt), je Modul freie Bemerkung. State in `window._pf`. `Ergebnisse`: `{ module, ergebnisse:[{ modulNr, pruefpunktId, bewertung, bemerkung }], modulBemerkungen:{ "<ModulNr>": text }, abgeschlossenAm, pruefer }` (`modulBemerkungen` ist eine Ergänzung gegenüber der Vorgabe, `ergebnisse` enthält nur bearbeitete Prüfpunkte). „Zwischenspeichern“ → `In Bearbeitung`; „Prüfung abschließen“ verlangt je Pflichtmodul mindestens eine Bewertung → `Abgeschlossen` (+ `abgeschlossenAm`). „Prüfung wieder öffnen“ nur für admin (zurück auf `In Bearbeitung`).
- **Prüfung löschen (ab v1.6.71):** Papierkorb-Button je Zeile der Prüfungsliste im Anlagendetail (`deletePruefung()`), Bestätigungsdialog, DELETE auf den SharePoint-Eintrag, danach Neuladen der Prüfungen. Bewusst ohne Rollenprüfung (jeder angemeldete Nutzer, auch Leser).
- **Vorjahreswerte (ab v1.6.71):** `pfFindVorjahr()` nimmt die zuletzt abgeschlossene, frühere Prüfung derselben Anlage (nach `PruefDatum` absteigend; die aktuelle und nicht abgeschlossene Prüfungen zählen nicht). Ohne Treffer gibt es keinen Vorjahresbereich und keine Buttons. Je Prüfpunkt zeigt „↩ Vorjahr: Wert“ (nur für Module, die in der Vorjahresprüfung enthalten waren). „✓ übernommen“ (grüner linker Rand) wird ausschließlich durch „Aus Vorjahr übernehmen“ gesetzt (nur im bearbeitbaren Formular sichtbar, in abgeschlossenen/Read-only-Prüfungen nie) und verschwindet für einen Prüfpunkt, sobald der Nutzer ihn manuell anfasst (Auswahl-Klick, Text- oder Messwert-Eingabe), unabhängig davon, ob der Wert dem Vorjahreswert entspricht. Je Modul (nur bearbeitbar): „↩ Aus Vorjahr übernehmen“ (setzt alle Prüfpunkte mit Vorjahreswert, nur Werte, keine Bemerkungen) und „Markierungen entfernen“ (Werte bleiben). Die Markierung wird als optionales Feld `uebernommen: true` im Eintrag von `Ergebnisse` gespeichert.
- **Unterschriften + PDF-Export (ab v1.6.73, Layout ab v1.6.74, Kopfbalken und Prüfsiegel ab v1.6.75, Siegel ab v1.6.76, Kopfbalken ab v1.6.77):** In Modul 0 zwei Canvas-Felder (Auftraggeber / Prüfer), `pfSignaturesHtml()`, `pfInitSignatures()` (Pointer-Events, Finger/Stift), `pfClearSig()`; Base64-PNG in `window._pf.sigKunde` / `sigPruefer`, gespeichert in den Spalten `Unterschrift_Kunde` / `Unterschrift_Pruefer` von `DodekUVVPruefungen` (**Annahme: Spalten existieren, Mehrzeilentext; nicht gegen die Liste geprüft**; geschrieben werden sie nur, wenn eine Unterschrift vorhanden ist oder zuvor gespeichert war). `pfSave(true)` verlangt zusätzlich beide Unterschriften. Button „PDF exportieren“ nur bei Status `Abgeschlossen` (`pfExportPdf()` → `buildPruefbuchPdf()`): A4 hoch im Dodek-Corporate-Design (roter Kopfbalken über volle Seitenbreite, Höhe am senkrechten Strich des „D“ im Logo ausgerichtet (Bildzeilen 173–513 von 1328, ausgemessen), keine Trennlinie darunter; roter Fußbalken #CC0000, Grautöne), Prüfsiegel als schwarzer Stempelkreis (gebogener Text „DODEK TECHNIK“ / „PRÜFSIEGEL“, graue Schraffur, Unterschrift Prüfer zwischen zwei Linien, Datum darunter), Seite 1 Prüfzertifikat mit Schreiblinien-Feldern (Felder aus Modul 0 per Bezeichnungs-Präfix „Auftraggeber“, „Angaben zur Anlage“/„Interne Angaben“, „Nächster…“), danach je Modul eine Seite: von Hand gezeichnetes Zeilenraster (Nr, Bezeichnung, Ergebnis/Wert, Bemerkung), auswahl/ja_nein als Checkboxen, freitext/messwert als Schreiblinie mit Wert darüber; Modul 14 als Formular (Gruppen nach Präfix vor „ – “, Folgeprüfungen dreispaltig), Fußzeile = erstes Wort des Modulnamens in Großbuchstaben (Annahme, kein eigenes Feld). jsPDF 2.5.1 wird erst beim Export von cdnjs geladen (mit SRI-Hash); `DT-Logo.png` wird relativ zur App geladen und auf 800 px verkleinert. Kein Mailversand, keine Unterschrift-Validierung über „nicht leer“ hinaus.
- Nicht enthalten (Phase 3 Rest): Prüfpunkt-Bearbeitung im UI, Statistiken, E-Mail.

### Stundenlohn-Nachweise (ab v1.6.86)
- Listen `DodekStundennachweise` (`SP_CONFIG.stundennachweiseListId`) und `DodekStundenzeilen` (`SP_CONFIG.stundenZeilenListId`); Spalten wie im Datenmodell der Anforderung (**Annahme: nicht gegen die Listen geprüft**, es gibt keine Spaltenprüfung wie bei der UVV-Liste). `AnlageId` = SharePoint-Id der Anlage, Nachweise laden pro Anlage (`slLoadList()`, `$filter=AnlageId eq …&$top=50`, ohne Signatur-Felder, Cache `window.slNachweise`).
- Abschnitt „Stundenlohn-Nachweise“ im Anlagendetail nach den Prüfungen (`renderStundenSection()`), Detail/Formular rendern in `#anlagenPruefPane` (`window._sl`). Detail `openStundennachweis(id)` (lädt Nachweis + Zeilen, `trackRecentItem('stunden', …)`), Formular `slOpenForm(n)` (neu/bearbeiten, nur admin/editor), `slSave()`: POST/PATCH Nachweis, bei Bearbeiten werden die Zeilen gelöscht und neu angelegt. Status automatisch `Unterschrieben` (mind. eine Unterschrift) sonst `Entwurf`; `Abgerechnet` bleibt beim Bearbeiten erhalten, ist aber sonst nicht setzbar. 
- **Löschen (ab v1.6.102, `slDelete()`, nur admin/editor):** 🗑️ in der Liste und „Löschen“ im Detail, mit Rückfrage. Zuerst alle Zeilen (in 200er-Blöcken), dann der Kopfeintrag; schlägt eine Zeile fehl, bleibt der Kopfeintrag. Ab v1.6.103 gehen Zeilen und Kopf in den SharePoint-Papierkorb (`POST …/items(id)/recycle()`, kein Rückfall auf DELETE); beim Wiederherstellen müssen Kopf und Zeilen einzeln zurückgeholt werden. Das Ersetzen der Zeilen beim Bearbeiten (`slSave()`) löscht weiterhin endgültig. Der Eintrag wird aus `dodek_recent_items` entfernt (`removeRecentItem()`).
- **Adresse aus Kontakten (ab v1.6.102):** „Aus Kontakten wählen“ bei „Adresse Auftraggeber“ (`slPickAuftraggeber()`: Firma → Auftraggeber, Straße / PLZ Ort zweizeilig → Adresse), Auswahlfenster `openStandortPicker(onPick)`, Rückfrage vor dem Überschreiben, keine Kontakt-Id. „Baustelle“ ist ab v1.6.103 keine Adresse, sondern die Werk-Angabe (Placeholder „Werk / Halle …“), ohne Kontaktauswahl; neue Nachweise beginnen ab v1.6.104 leer (kein Anlagen-Standort mehr); im PDF erscheint davon nur die erste Zeile.
- **Spaltenbreiten Personaleinsatz (ab v1.6.105):** Klasse `.sl-pers-wrap` an Formular- und Detailtabelle; Datum fest 120 px (Eingabefeld 108 px), Leistung bekommt den Rest, Name/Besonderheiten per `cqw`-Formel wie zuvor.
- Unterschrift-Pads `signatureCanvasDodek` / `signatureCanvasAuftraggeber` (Pointer-Events statt Touch/Mouse-Einzelevents, `isCanvasBlank()`), Base64-PNG in `SignaturDodek` / `SignaturAuftraggeber`, ab v1.6.88 ohne `data:image/png;base64,`-Prefix gespeichert (`slSigSrc()`/`slSigRaw()` ergänzen/entfernen ihn beim Anzeigen bzw. im PDF; ältere Einträge mit Prefix bleiben lesbar). Fahrzeit-Summe aus „davon X h Fz“ in den Besonderheiten.
- PDF: `buildStundenPdf()` (A4 hoch, jsPDF wie beim Prüfbuch), ab v1.6.87 nach der Excel-Vorlage `Stundenlohn-Nachweis DT 26-05-29 Schmitz Gotha H64 Kom. 26029.xls` (Überschriften, Std als „10 h“, „Summe Stunden :“, „davon X h Fz“, Fußzeile Ort | Datum | Unterschrift | Unterschrift - Auftraggeber, Leerzeilen in den Tabellen, eine Seite); Firmendaten des Auftragnehmers (Tel., Fax, E-Mail) in `SL_FIRMA` aus der Vorlage. Zusätzliches Formularfeld „Adresse Auftraggeber“ (`AuftraggeberAdresse`).
---

## Bekannte offene Punkte (Stand 2026-11-05)

- Aktionsliste „Offene Aufgaben“ zählt nur `project.tasks` (Status ≠ `done`); die Zone „Meine offenen Aufgaben“ zeigt `project.tasks` und Einkaufspositionen mit Status `open`. Die beiden Zählungen sind nicht angeglichen — Entscheidung offen.
- Suchbegriff geht beim Neuaufbau der Projektliste (`renderDashboard()`) verloren.
- Unter 900 px Breite gibt es Seitenscroll, weil `#appLayout` und `body` `min-width: 900px` haben (Tablet im Hochformat — nicht auf echtem Gerät geprüft).
- README: Die SharePoint-Listen-Tabelle enthält die Kontakte-Liste (`guidContacts`) nicht; ihre übrigen Listennamen wurden nicht gegen den Code geprüft.
- Auf dem Entwicklungsrechner sind weder `python3` noch `node` installiert; der Syntax-Diagnose-Workflow unten lief in diesen Sitzungen nicht. Änderungen wurden im Browser getestet.

---

## Syntax-Diagnose-Workflow

Bei JS-Syntaxfehlern (passiert durch unbalancierte geschweifte Klammern):

```bash
# 1. Script-Block extrahieren
python3 -c "
content = open('Projektuebersicht_APP.html').read()
start = content.find('<script>')
end = content.rfind('</script>')
open('/tmp/check.js', 'w').write(content[start+8:end])
"

# 2. Syntax prüfen
node --check /tmp/check.js

# 3. Klammer-Tiefe zählen (bei Fehler ohne Zeilennummer)
python3 -c "
content = open('/tmp/check.js').read()
depth = 0
for i, c in enumerate(content):
    if c == '{': depth += 1
    elif c == '}': depth -= 1
    if depth < 0:
        print(f'Unerwartete }} an Position {i}')
        print(repr(content[max(0,i-50):i+50]))
        break
print(f'Endtiefe: {depth}')
"
```

---

## Module / Views

| View-ID | Inhalt |
|---|---|
| `dashboardKpiView` | Startseite (ab v1.6.81: Schnellzugriff-Kacheln, Handlungsbedarf, Zuletzt geöffnet; Startansicht) |
| `dashboardView` | Projektübersicht (Projektliste nach Jahren) |
| `tasksView` | Aufgabenverwaltung nach Mitglied |
| `stockView` | Lagerverwaltung |
| `quotesView` | Kalkulation (BOM, VK/EK-Positionen) |
| `basiskalkulationView` | Basiskalkulationen (Unterpunkt von Kalkulation; ab v1.6.108) |
| `contactsView` | Kunden & Lieferanten |
| `articlesView` | Artikelstamm |
| `anlagenView` | Anlagen (Liste, Detail, Neuanlage; ab v1.6.63) |
| `toolsView` | iframe-Einbettung spedition.html / bestellung.html / mz_bestellblatt.html |
| `editorView` | Projektbearbeitung (admin/editor) |
| `settingsView` | Einstellungen (admin only) |
| `statisticsView` | Statistiken |

---

## Rollenmodell

Drei Rollen: `admin`, `editor`, `reader`
Fallback-Berechtigungen sind im Code hardcodiert (`PERMISSIONS`-Objekt).
Produktiv-Berechtigungen kommen aus SharePoint-Liste `DodekEinstellungen` (SettingKey: `"permissions"`).

---

## Was der Entwickler (Franek) erwartet

- Klare, nüchterne Kommunikation — keine Wohlfühlsprache
- Risiken und Unsicherheiten offen benennen
- Nichts annehmen, was nicht im Code belegt ist — Unsicherheiten markieren
- Keine Verschönerungen, die nicht explizit angefordert wurden
- Ergebnisse sollen direkt deploybar sein (committen + fertig)
