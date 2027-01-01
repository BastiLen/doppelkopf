# Doppelkopf-Statistik-App

Dieses Repo enthält eine Doppelkopf-Statistik-PWA für eine Freundesgruppe von
7–10 Spielern. Entwickelt und gepflegt in enger Zusammenarbeit mit Claude
(sowohl über claude.ai als auch über Claude Code). Diese Datei gibt dir den
Hintergrund, damit du nahtlos anschließen kannst, egal von wo aus gearbeitet
wird.

## Kontext zur App

Eine Freundesgruppe von 7-10 Personen spielt regelmäßig Doppelkopf.
Doppelkopf wird immer zu genau 4 Spielern gespielt, aber die 4er-Besetzung
wechselt von Spiel zu Spiel. Die App erfasst, wer wann mit wem gespielt und
wie oft wer was geschafft hat.

## Grundbegriffe (wichtig, nicht verwechseln)

- **Spiel (Session):** Ein Spielabend/eine Sitzung mit genau 4 ausgewählten
  Spielern. Besteht aus beliebig vielen Runden.
- **Runde:** Eine Kartenverteilung samt Ausspielen. Führt zu Punkten für die
  4 Spieler. Pro Runde werden die Gewinner angetippt und EINE Punktzahl
  eingetragen: alle Gewinner bekommen diese Punkte, Verlierer 0 — KEINE
  Platzierung.
- **Solo:** Wird automatisch erkannt. Wenn in einer Runde nur 1 Spieler
  gewinnt oder nur 1 Spieler verliert, war es ein Solo. Sonst Normalspiel
  (meist 2 gegen 2).
- **Platzierung:** Gibt es nur am Ende eines Spiels, berechnet aus der
  Gesamtpunktzahl der Runden. Höchste Punkte = Platz 1 usw. Bei
  Punktgleichheit teilen sich Spieler die Platzierung.

## Punkte-Handling

Die App rechnet KEINE Doppelkopf-Punkte selbst aus. Die Spieler tragen
Punkte pro Runde manuell in Inputfelder ein. So können Regeländerungen
jederzeit umgesetzt werden, ohne die App anzupassen. Die App summiert und
wertet nur aus.

## Stack & Architektur

- Frontend: React 18 als **eine einzige `index.html`**, kein Build-Tool,
  kein npm/Bundler nötig.
- React + ReactDOM werden per `<script>`-Tag von unpkg geladen.
- Der App-Code liegt **vorkompiliert** (`React.createElement`-Aufrufe)
  direkt im `<script>`-Block der `index.html` — kein Babel-in-Browser mehr
  zur Laufzeit.
- Hosting: GitHub Pages (Branch `main`, Ordner `/ (root)`).
- Cloud-Speicher: Cloudflare Worker `doko-speicher` +
  KV-Namespace `doko-kv` (Binding `DOKO_KV`), Passwort-Secret `DOKO_SECRET`.
- Lokaler Fallback: `localStorage`, falls kein Netz.
- Sync-Status wird im Footer angezeigt: „synchronisiert" / „speichert…" /
  „offline – nur lokal".
- Live-URL: https://bastilen.github.io/doppelkopf/

## Kern-Features (Stand: alle 5 Phasen umgesetzt)

- Spielerverwaltung, neues Spiel starten (4 von 7–10 Spielern wählen)
- Rundenerfassung mit automatischer Solo-Erkennung
- Statistiken pro Spieler (Siege auf Runden- UND Spiel-Ebene getrennt,
  Ø-Platzierung + Platzierungs-Verteilung, Punkte inkl. Ø pro Runde und
  Ø pro Sieg-Runde, Serie, Solo-Quote). Aufbau der Detailansicht: Kopf mit
  Serie, dann Gruppen „Spiele", „Runden", „Punkte" mit je gerader
  Kachelzahl — keine doppelten Kennzahlen (z. B. kein „Ø / 100 Runden" mehr,
  keine „schlechteste Runde", da Verlierer immer 0 bekommen).
- Längste Runden-Serien pro Spieler (Kacheln „Siegesserie" / „Pechsträhne",
  Untertitel „Rekord: …"): SPIELÜBERGREIFEND, d. h. die laufende Serie wird beim
  Spielwechsel nicht zurückgesetzt (Spiele chronologisch nach finishedAt,
  Runden in Erfassungsreihenfolge; Spiele ohne den Spieler zählen nicht).
  Darunter steht, wann die Serie war (Datum + Runden bzw. Zeitraum + Anzahl
  Spiele); bei gleich langen Serien wird die jüngste angezeigt.
- **Entwicklung pro Kennzahl:** Jede Kachel der Spieler-Statistik ist
  antippbar (`tappable`, `TrendMark`) und öffnet `StatTrendDialog`: goldene
  Linie = Stand nach jedem Spiel (letzter Wert = Kachel), graue Punkte =
  Wert nur in diesem Spiel, dazu Tabelle aller Spiele. Kennzahlen stehen in
  `STAT_TRENDS`; gerechnet wird mit `computePlayerStats` auf die ersten n
  Spiele, damit Kachel und Verlauf nie auseinanderlaufen. Gilt für die
  gewählte Saison. Neue Kacheln brauchen dort einen Eintrag.
- **Patch Notes (Reiter im Spiel-Tab, `GameTab`/`PatchNotes`):** Bei JEDER
  für Nutzer sichtbaren Änderung oben in `PATCH_NOTES` ergänzen (Datum in
  deutscher Zeit; gleiches Datum -> gleicher Eintrag; Typen neu/besser/fix;
  kurz und ohne Technik). Goldener Punkt am Reiter = ungelesen, pro Gerät
  in localStorage (`doko:patchnotes`). Der Spiel-Reiter wird nur
  ausgeblendet, damit eine angefangene Runde erhalten bleibt.
- **Saisons = Kalenderjahre:** Ein Spiel gehört zur Saison des Jahres, in dem
  es BEGONNEN hat (`seasonOf`, nach `startedAt`; ein Silvesterabend zählt
  zur alten Saison). Statistik, Ranglisten und Duelle bekommen nur die Spiele
  der gewählten Saison (`filterSeason`), daher starten Serien, Gewichtung,
  Ranglisten usw. je Saison neu. Auswahl über `SeasonBar` oben in diesen drei
  Bereichen: jedes Jahr mit Spielen, das aktuelle Jahr (vorausgewählt) und
  „Alle Saisons". Nichts Zusätzliches gespeichert; Spiel- und Spieler-Tab
  zeigen weiterhin alles.
- **Battle Pass 2027 (seit 01.01.2027), ergänzt den Abschnitt „Battle Pass":**
  `PASS_2026` / `PASS_2027` (`passTrack(season)`). 2027er Belohnungen nur mit
  Leveln aus 2027. Level-Kosten ab 2027: 150 + 20 × (Level − 1), Level 30 bei
  12.470 XP (`BP.LEVEL_STEP_2027`, `levelStep(season)`); 2026 bleibt bei 12.
  Abgestimmt auf die 20 Spiele aus 2026 (ca. 47 Spiele/Jahr).
  **Stufen:** Feld `from` (Monat 0/3/6/9) und `released()`: Inhalte erscheinen
  am 1. Januar/April/Juli/Oktober von selbst, vorher „???" / „Kommend". Auch
  die Patch Notes dafür stehen schon drin und erscheinen an ihrem Datum.
  **Kapitel:** `CHAPTERS_2027`, 4 × 3 Aufgaben à 100 XP.
  **Sprichwort-Titel:** `SAYINGS` / `computeSayings`, immer aus den Spielen
  abgeleitet; nach Korrekturen kann ein Titel wieder wegfallen
  (`withValidTitles`, nur Anzeige, nichts wird gespeichert).
  **Bewegte Hintergründe:** Ordner `live/` (mp4 + webp-Standbild, Pixabay),
  Kartenregen ist reines CSS (`CardRain`).
- **Battle Pass (Tab „Pass"):** ein Pass pro Saison. XP werden aus den
  Spielen der Saison ABGELEITET (`computeBattlePass`, nie gespeichert):
  10 je Runde, +15 je Rundensieg, +40 gewonnenes Solo, +10 Mut-Bonus für
  ein verlorenes Solo, 50 je Spiel, Platzierung 100/60/30/10. Multiplikatoren:
  Runden-Siegesserie (spielübergreifend) ab 3 ×1,25, ab 5 ×1,5, ab 8 ×2 auf
  den Rundensieg; Spielsiege in Folge 2. ×1,5, ab 3. ×2 auf die Platzierung.
  12 Aufträge (`BP_CHALLENGES`) mit festen Bonus-XP. Level-Kosten
  150 + 12 × (Level − 1); Level 30 ist Maximum (bei 9.222 XP), danach je
  1.000 XP ein Prestige-Stern.
  **Aufhol-Bonus:** gerechnet wird immer die ganze Saison
  (`makeBattlePassEngine` → `computeSeason`, Spiele chronologisch). Vor jedem
  Spiel: Hat der Führende ≥ 3.000 Spiel-XP und liegt ein Teilnehmer unter
  85 % davon, werden dessen Spiel-XP (nicht Aufträge) multipliziert, linear
  bis ×1,75 (bei ≤ 45 %). Konstanten in `BP.CATCHUP`, Kurve in
  `BP.LEVEL_BASE/LEVEL_STEP`. **Abgestimmt per Simulation** (Dez. 2026, echte
  Mitspiel-Quoten: Moritz 93 %, Kleff 86 %, Basti/Tizian 64 %, Andre 57 %,
  Claudio 29 %, Linnard 7 %; ~40 Spiele/Jahr, ~10 Runden/Spiel; echte
  Runden-Gewinnquoten als Spielstärke): Andre erreicht Level 30 in ~90 % der
  Jahre (vorher 2 %), die anderen Kernspieler in 99–100 %; Führende
  erreichen es 2–3 Monate früher und sammeln Prestige-Sterne; Bonus greift
  etwa ab Monat 4. Claudio/Linnard (selten dabei) sind bewusst kein Ziel.
  Bei Regeländerungen die Simulation erneut laufen lassen. 34 Belohnungen (`BP_REWARDS`) in 5 Arten:
  Profilhintergrund, Rahmen, Namenshintergrund, Titel, Emblem.
  Alle 9 Profilhintergründe sind **Fotos** im Ordner `bg/` (`photo: true`),
  900 px breit, WebP (~7–230 KB), unten im Bild weich in die Grundfarbe
  `color` auslaufend (die Seite geht darunter in dieser Farbe weiter).
  Nachthimmel + Galaxien: Pexels, ins Hochformat gedreht; Grüne Galaxie =
  anderer Ausschnitt des blauen Bildes, gespiegelt und umgefärbt.
  Spieltisch (Filz, 941×1672 Original, nur leicht weich), Abendrot, Aurora, Glut (glühende Kohlen, Glut oben
  dunkel, Ausblendung nur 18 %, damit die Glut nicht verschwindet), Goldener Tisch (Blattgold):
  vom Nutzer geliefert, Landschaften als Hochformat-Ausschnitt (nicht
  gedreht) und weichgezeichnet (-blur 0x4…6), damit es nicht nach Foto
  aussieht; Gold NICHT weichzeichnen (Struktur soll sichtbar sein), nur
  -modulate 80. Bilder mit Wasserzeichen (iStock-Vorschau) nicht verwenden.
  Auf der Seite: Foto in voller Breite oben (`backdropStyle`), oben leicht
  abgedunkelt; in kleinen Flächen `cover` (`bgStyle`). Neue Fotos genauso
  aufbereiten (ImageMagick: crop, ggf. -rotate 90, -resize 900x, -blur,
  Ausblend-Verlauf unten 32 %, -quality 70 -define webp:method=6).
  Freigeschaltet = bestes Level aus IRGENDEINER Saison (`bestLevelEver`).
  Gespeichert wird nur die Ausrüstung: `players[].cosmetics = { banner,
  frame, plate, title, emblem }` (Item-IDs oder null). Rahmen + Emblem
  (`PlayerAvatar`) sind sichtbar in Pass-Übersicht, Pass-Seite,
  Spieler-Statistik (Kopf), Siegesbildschirm und Vorschau;
  Namenshintergrund (`PlayerName`) zusätzlich in Statistik-Liste, Rangliste
  und Spielergebnis. Avatar-Rahmen: Breite max(4, size/12) plus 2 px Spalt
  INNERHALB des Rahmens (sonst überdeckt der Spalt den Rahmen). Animierte Rahmen nutzen die Klasse `doko-spin` (respektiert
  „Bewegung reduzieren").
- **Belohnungs-Vorschau:** Jede Kachel der Belohnungsleiste lässt sich
  antippen (`RewardPreview`), auch gesperrte als Teaser: der Spieler mit
  der Belohnung (plus übriger Ausrüstung) vor dem Profilhintergrund mit
  Beispielkacheln; gesperrt mit „Ab Level X · noch N XP in dieser Saison"
  (`xpTotalForLevel`), freigeschaltet mit „Ausrüsten". Im Spind sehen die
  Knöpfe aus wie ihre Belohnung (`LockerChip`): Rahmen mit dem Rand des
  Rahmens (padding-box/border-box-Trick), Namenshintergründe mit ihrem
  Hintergrund, Embleme mit Symbol.
- **Profilhintergrund ganzseitig:** Spieler-Statistik, Pass-Seite eines
  Spielers und Spielergebnis melden per `useBackdrop` (useLayoutEffect,
  damit beim Verlassen nichts nachblitzt) eine Item-ID an die App; die App
  legt sie über `backdropStyle` hinter das ganze `<main>` (nach unten
  leicht abgedunkelt für Lesbarkeit) und setzt `data-backdrop` auf `<main>`.
  Nur dann bekommen Kacheln mit der Klasse `doko-card` einen Schatten,
  damit sie sich vom Hintergrund abheben (auf normalen Seiten bleibt es bei
  „Tiefe über hellere Flächen"). Neue Kachel-Arten auf diesen Seiten
  brauchen `className: "doko-card"`. Spieler-, Pass- und Ergebnisseite
  beginnen beim Öffnen immer oben.
- **Siegesbildschirm:** Oben im Spielergebnis zeigt `VictoryHero` den/die
  Sieger mit Avatar, Rahmen, Emblem, Namenshintergrund und Titel; die Seite
  bekommt den Profilhintergrund des (ersten) Siegers. Das Ergebnis beginnt
  immer oben (scrollTo beim Öffnen).
- Ranglisten: gleicher angezeigter Wert => geteilter Rang (1, 2, 2, 4)
- **Gewichtete Kennzahlen (Bayes-Durchschnitt):** Damit wenige Spiele nicht
  gleich viel zählen wie viele, startet jeder rechnerisch mit
  WEIGHT_GAMES = 5 ausgedachten Durchschnittsspielen:
  (Summe + 5 × Mittelwert) / (Spiele + 5). Mittelwerte: 2,5 Platz-Punkte
  (1. = 4 … 4. = 1) bzw. 25 % Win-Rate. Genutzt für „Platz-Punkte gewichtet"
  (Standard-Sortierung der Rangliste), „Win-Rate gewichtet" und die
  Gesamtverlauf-Ansicht „Platz-Punkte gewichtet (Ø)". Runden-Win-Rate wird
  bewusst NICHT gewichtet (100+ Runden pro Spieler, Zufall spielt kaum eine Rolle).
- Ranglisten (Kennzahl per gruppiertem Dropdown „Sortieren nach";
  Zusatzspalte zeigt Spiele bzw. Runden passend zur Kennzahl) + Graphen
  „Spielverlauf" (ein Spiel) und „Gesamtverlauf" (Spielerauswahl, vorbelegt
  mit den 4 Spielern mit den meisten Spielen; Modi Punkte / Spiel-Siege /
  Platz-Punkte). X-Achse mit Zwischenmarken.
- Runden nachträglich bearbeiten/löschen (im laufenden Spiel und in
  abgeschlossenen Spielen)
- Zusammenfassung nach Spielende (Platzierungen, Runden, Dauer, Solos, beste
  Runde) mit „Ergebnis teilen" (Teilen-Menü bzw. Zwischenablage), plus Liste
  „Vergangene Spiele" im Spiel-Tab, von der aus jedes Ergebnis erreichbar ist
- Datensicherung im Spieler-Tab: Backup als JSON herunterladen / einspielen
  (Einspielen ersetzt die Daten auf allen Geräten)
- „Duelle" (Head-to-Head): erst Spieler wählen („Bilanz von"), dann
  „Alle Spiele" oder „Einzelnes Spiel" (nur Spiele dieses Spielers).
  „gegen" (gegnerische Seiten) und „mit" (gleiches Team) als gewonnene :
  verlorene Runden, Quote farbig (>50 % grün, <50 % rot). Bei „Alle Spiele"
  oben „Auffälligkeiten": Lieblings-/Pechpartner, Lieblings-/Angstgegner
  (erst ab H2H_MIN_ROUNDS = 5 gemeinsamen Runden). Bei „Einzelnes Spiel"
  zeigt eine Karte „Endstand" das Ergebnis des gewählten Spiels (gewählter
  Spieler hervorgehoben, Runden/Solos/beste Runde darunter).

## Bekannte Learnings / Stolpersteine

- **Lesbare Quelle:** Der Kommentar in `index.html` verweist auf eine
  `app-source.jsx`. Die Features „Runden bearbeiten", „Zusammenfassung" und
  „Backup" wurden als JSX geschrieben, mit Babel (classic runtime) kompiliert
  und direkt in die `index.html` eingefügt — eine evtl. vorhandene
  `app-source.jsx` ist daher veraltet. Maßgeblich ist die `index.html`.
- **Testen in Claude Code (Cloud):** unpkg.com ist dort gesperrt. Für
  Playwright-Tests React per `npm i react@18 react-dom@18` lokal holen und
  die unpkg-URLs per `page.route` auf `node_modules/*/umd/*.production.min.js`
  umleiten; den Cloudflare-Worker ebenfalls per `page.route` simulieren.

- **Babel-Import-Bug (historisch, inzwischen umgangen):** Babel-standalone
  fügte beim In-Browser-Transform automatisch eine `import`-Zeile ein
  (automatic JSX runtime), die Browser außerhalb von ES-Modulen ablehnen →
  Blank Screen. Gelöst durch `{ presets: [["react", { runtime: "classic" }]] }`
  bzw. inzwischen durch komplettes Vorkompilieren, sodass zur Laufzeit gar
  kein Babel mehr läuft.
- **box-sizing-Falle:** Die App hatte lange keinen globalen
  `box-sizing: border-box`-Reset. Elemente mit `width: 100%` + Padding
  (z. B. die Zeilen in „Neue Runde") sprengten dadurch auf schmalen
  Handy-Displays den rechten Rand. Fix: globales
  `*, *::before, *::after { box-sizing: border-box; }` im `<style>`-Block,
  plus `overflow-x: hidden` auf `html, body` als Sicherheitsnetz.
- Bei Layout-Änderungen an flexiblen `width: 100%`-Elementen immer auf
  Handy-Breite (~375–390px) testen, nicht nur auf Desktop.
- **Rahmen-Falle (weißer Rest-Rahmen):** Ein Hervorhebungs-Style darf nie nur
  `borderColor` überschreiben, wenn der Grund-Style `border: "1px solid …"`
  setzt. Beim Abwählen entfernt React `borderColor` ersatzlos, der Rahmen
  fällt dann auf die Standardfarbe zurück (iPhone: weiß) und bleibt stehen.
  Immer den ganzen Rahmen setzen: `border: \`1px solid ${C.accent}\``.

## Design-Regeln

- **Rahmen:** `C.line` ist halbtransparent (`rgb(159 176 192 / 0.18)`), damit
  Rahmen auf jedem Untergrund gleich dezent wirken. Für Flächen, die nicht
  durchscheinen sollen, `C.lineSolid` nehmen.
- **Spielerfarben (`LINE_COLORS`):** in OKLCH mit gleicher Helligkeit
  (L = 0.76) erzeugt und als Hex hinterlegt. Neue Farben ebenso erzeugen,
  sonst wirkt eine Linie dunkler/auffälliger als die anderen.
- **Verschachtelte Rundungen:** Innenradius = Außenradius − Abstand
  (z. B. subNav 10 mit Padding 4 → Buttons 6).
- **Tiefe im Dark Mode:** über hellere Flächen (`C.panel2` für Dialoge und
  hervorgehobene Ebenen), nicht über Schatten.
- **Navigation:** fixierte Tab-Leiste UNTEN (Icon + kurzer Text), mit
  `env(safe-area-inset-bottom)` für den iPhone-Home-Balken; die App hat
  dafür unten Abstand (`paddingBottom` in `S.app`).
- **Icons:** Lucide-Icons als Inline-SVG über die Komponente `Icon`
  (Daten in `ICONS`), keine Bibliothek. Nur dort einsetzen, wo sie etwas
  erklären (Navigation, Bearbeiten/Löschen/Zurück/Teilen, wenige Akzente
  bei Serien und Duell-Auffälligkeiten) — nicht vor jede Kennzahl.
  Strichstärke an die Schrift daneben anpassen (ca. 1.9–2.4).
- **iPhone-Statusleiste:** Als Homescreen-App liegt die Seite unter der
  Statusleiste (`black-translucent`, `viewport-fit=cover`). Oben braucht
  deshalb der Header `env(safe-area-inset-top)` als Abstand, unten die
  Tab-Leiste `env(safe-area-inset-bottom)`. In Chromium-Tests sind beide 0,
  dort fällt ein fehlender Abstand nicht auf.
- **Volle Höhe:** `100dvh` (mit `100vh` als Fallback) im `<style>`-Block;
  `#root` ist eine Flex-Spalte, die App füllt sie mit `flex: 1`.

## Arbeitsweise in diesem Projekt

- **Testversion vor dem Hochladen:** Auf Wunsch eine Vorschau als privates
  claude.ai-Artifact bauen: Cloud-Speicher abgeschaltet (loadCloud/saveCloud
  liefern sofort null/false), eigener localStorage-Key, Start mit
  Testdaten, als „Testversion" gekennzeichnet. Änderungen dafür auf einem
  eigenen Branch halten und erst nach Freigabe nach `main` übernehmen.

- Bei Änderungswünschen die bestehende App iterativ erweitern, nicht bei
  null anfangen.
- Nachfragen, wenn ein neues Feature mehrdeutig ist, statt Annahmen zu
  treffen.
- Deutsch als Sprache der App und der Kommunikation.
- Vor dem Ausliefern: Rendering-Check (z. B. mit Playwright/Chromium)
  gegen echte Browser-Fehler, nicht nur Babel-Transform-Erfolg — frühere
  Bugs traten erst zur Laufzeit auf, nicht beim reinen Transpilieren.
- Deployment: `index.html` im Repo ersetzen (GitHub UI:
  „Add file → Upload files" → ersetzen → „Commit changes"), GitHub Pages
  baut automatisch neu (1–2 Min). Browser-Cache mit Strg+F5 umgehen.
