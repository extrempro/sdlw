# Versionshinweise

Hier stehen alle Änderungen am Entdeckerheft, die neueste Version zuerst.
Jede Version steht genauso auch auf der Webseite unter „✦ Neu in …“.
Die Versionsnummern folgen dem Schema MAJOR.MINOR.PATCH: PATCH für Fehlerkorrekturen, MINOR für neue Kapitel, Übungen oder Funktionen, MAJOR für einen grundlegenden Umbau.

## [1.19.0] – 2026-12-20

### Neu

- **Deutsch: neues Kapitel „Das Komma“** (`#komma`, Übungen ko1–ko6). Fünf Regeln für Klasse 5: Aufzählung (kein Komma vor und/oder), Gegensatz mit aber/sondern/doch, zwei Hauptsätze, Haupt- und Nebensatz (mit Verb-Probe und Einleitewörtern), Anrede und Ausruf. Dazu Satzzeichen bei der wörtlichen Rede (Begleitsatz vorn: Doppelpunkt; hinten: Komma nach dem Anführungszeichen; in der Mitte: zwei Kommas).
- „Ein Komma kann alles ändern“: zwei Sätze zum Umschalten („Komm, wir essen, Opa!“, „Lisa, sagt Tom, kann gut malen.“).
- Komma-Lupe: Tippen auf ein Komma zeigt die Regel und markiert Einleitewort und Verb.
- Übungen: Komma oder kein Komma, Komma-Detektiv (Komma nach einem Wort setzen, drei Texte), Welche Regel?, Wo gehört das Komma hin?, Satz-Werkstatt (zwei Sätze mit weil, wenn, dass, obwohl, aber oder sondern verbinden; Wortkarten antippen, beide Satzstellungen werden erkannt). Wörtliche Rede: richtig gesetzte Satzzeichen erkennen (ko6). Komma-Lupe, Komma-Detektiv und „Welche Regel?“ kennen die wörtliche Rede als sechste Regel.
- Gucki-Blitzrunde: Komma-Fragen im Fach Deutsch.

## [1.18.1] – 2026-11-28

### Verbessert

- **Längen, Aufgabe 5:** ruhigere Anordnung (Rückmeldung der Lehrkraft: „zu unruhig“). Am Computer eine Liste mit festen Spalten (Frage | Antwort), alle Antwortfelder untereinander bündig; auf Handy und Tablet steht die Antwort bei allen Aufgaben unter der Frage. Auf dem Handy sind die Felder schmaler, damit zwei Felder (z. B. ☐ m ☐ cm) nebeneinander passen. Geprüft je 30 Runden bei 360 px mit 22 px und 19 px Schrift und bei 390 px: nichts abgeschnitten, Einheiten nie getrennt, kein seitliches Scrollen.

## [1.18.0] – 2026-11-28

### Neu

- **Längen, Aufgabe 5 – Sprung-Aufgaben** (Wunsch der Lehrkraft): sechs neue Aufgabentypen mit gemischten Angaben über mehrere Stufen der Einheitentreppe – km + cm → cm (z. B. 234 km 346 cm), m + mm → mm, dm + mm → mm, m + dm + cm → cm, km + m + cm → cm und umgekehrt cm → km + cm. In jeder Runde sind mindestens drei Sprung-Aufgaben dabei (geprüft über 500 Runden, im Schnitt 3,6). Die Breite der Eingabefelder richtet sich nach der Länge der Lösung (mindestens 5 Zeichen).

### Behoben

- **Längen, Aufgabe 5:** Auf Handys mit großer Schrift rutschten die Einheiten (cm, dm, km …) von ihren Eingabefeldern weg in die nächste Zeile (Rückmeldung der Lehrkraft mit Bildschirmfoto). Eingabefeld und Einheit sind jetzt ein Paar, das nie getrennt umbricht (`.pair`); reicht der Platz nicht, rutscht die ganze Antwort unter die Frage. Auf dem Handy sind die Felder etwas schmaler, damit einfache Aufgaben in eine Zeile passen. Geprüft bei 360 px mit 22 px Schrift, 412 px mit 19 px und 390 px mit 16 px.

## [1.17.0] – 2026-11-28

### Neu

- **Längen, Aufgabe 5 „Vermischte Aufgaben zum Umrechnen“** (`#l8`, zählt für die Kapitel-Party): acht zufällige Umrechnungen mit Eingabe der Zahl, gemischt aus 13 Aufgabentypen (Komma → Einheit, Einheit → Komma, gemischt → Einheit, Einheit → gemischt mit zwei Feldern, km/m/dm/cm/mm). Zwei Aufgaben mit gemischter Schreibweise als Ergebnis sind immer dabei. Punkt statt Komma, Leerzeichen und eine mitgetippte Einheit werden akzeptiert. Falsche Aufgaben werden rot und bekommen einen Tipp. Die folgenden Aufgaben heißen jetzt 6 bis 8.

## [1.16.1] – 2026-11-27

### Verbessert

- **Sicherheitsprüfung nach OWASP ASVS 5.0 (Level 2)**, Ergebnisse in `docs/sicherheit.md`.
- **Content-Security-Policy** in `index.html` (erzeugt von `scripts/build.mjs`): Skripte nur mit SHA-256-Prüfsumme, kein `unsafe-inline`/`unsafe-eval`, `object-src`, `base-uri`, `form-action` gesperrt.
- **nginx:** alle Sicherheits-Header zentral im `server`-Block (auch auf Fehlerseiten): `frame-ancestors 'none'`, `X-Frame-Options`, `Permissions-Policy`, `Strict-Transport-Security`, COOP/CORP; `server_tokens off`; nur `GET`/`HEAD`.
- **Container gehärtet:** `no-new-privileges`, schreibgeschütztes Dateisystem mit `tmpfs`, nur nötige Linux-Rechte.
- **GitHub Actions** auf feste Commit-Prüfsummen gesetzt; die Prüfung läuft jetzt auch bei jedem Push auf `naechste-version`.
- **Neue Tests:** `scripts/test-sicherheit.mjs` (CSP, Links, nginx- und Compose-Einstellungen) und `scripts/test-nginx.sh` (Live-Test des echten Containers in GitHub Actions).

### Behoben

- **Karteikasten und Sammelalbum** stürzen bei kaputten oder manipulierten gespeicherten Werten nicht mehr ab (`vokBox` nur Fächer 1–3, `guckiSpecial` nur bekannte Tricks).
- **Service Worker:** Weiterleitungen und Antworten wie 404 kommen jetzt vom Server; die gespeicherte Seite gibt es nur für die Startadresse (offline, bei Serverfehlern oder nach 4 s). Notschalter in `docs/sicherheit.md`.
- **nginx:** folgt keinen Symlinks mehr, unter `/icons/` nur noch `icon-….png`.
- **GitHub Actions:** `persist-credentials: false`, das Token liegt nicht mehr auf der Platte.
- `Referrer-Policy` zusätzlich als `<meta>` in `index.html`.

## [1.16.0] – 2026-11-27

### Neu

- **120 Gucki-Tricks beim fünfmal Antippen** (Wunsch der Lehrkraft): 100, bei denen Gucki etwas macht, und 20, bei denen die ganze Seite mitmacht.
  - Neuer Baukasten `G(name, Sprüche, Aussehen, Hut, Teilchen, Muster, Anzahl, Dauer)`: Kopfbewegungen (`gh-…`, z. B. Sprung, Drehung, Riese, Zwerg, Roboter, unsichtbar), Augen (`ge-…`), Mund (`gm-…`), Hände (`gd-…`), Hut auf dem Kopf und Teilchen mit den Mustern steigen, fallen, Regen, platzen, vorbeifliegen, erscheinen, Bogen und kreisen. 84 neue Tricks, z. B. Pizza, König, Astronaut, Regenwolke, Nikolaus, Detektiv, Mathe-Genie, Einmaleins, Englisch, Kompass, Moin moin, Möwen-Alarm, Schietwetter, Dino, Roboter, Vulkan, Kleeblatt, Tannenbaum.
  - 15 neue Seiten-Tricks: Wackelpudding, Wirbelwind, Schneefall, Herbstlaub, Unterwasser, Spiegel, Gummi-Zoom, Sturm, La-Ola-Welle, Luftballons, Schwerelos, Domino, Schmelzen, Gucki-Parade, Altes Foto. Bewegt werden nur Elemente in `.wrap` (einzeln über `.pfx-el`) oder Ebenen (`.pfx-flug`); nichts blinkt, alles kehrt zurück.
- **5 besondere Tricks, selten (etwa 1 von 30)**: Goldener Gucki, Feuerwerk mit „S.D.L.W.“ in Sternen (Canvas, ohne Blitzen), Gucki-Chor mit „Ode an die Freude“ (Beethoven, Ton über die Web-Audio-Töne der Seite), Gucki-Express (Zug mit Fächer-Waggons), Riesen-Gucki. Gefundene besondere Tricks werden nur auf dem Gerät gezählt (`localStorage` „guckiSpecial“), Gucki sagt „3 von 5 gefunden“.
- Bei „Bewegung reduzieren“ und im Vollbild kommen keine Seiten-Tricks (außer „Licht aus“ und „Altes Foto“); von den besonderen dann nur der Goldene Gucki.
- Vorführen: `GuckiTricks.play("pizza")`, Liste in `GuckiTricks`, besondere in `GuckiTricks.special`.

## [1.15.0] – 2026-11-27

### Neu

- **Fang die Farben mit 10 Stufen** (Wunsch der Lehrkraft): je 3 Mischungen pro Stufe (Tabelle `LV`). Stufe 1–3 Mischfarben 1. Ordnung (ab 3 fallen auch Mischfarben als Störer), 4–5 Mischfarben 2. Ordnung, 6 beides, 7 alle 12 Farben fallen, 8 Tropfen schaukeln, 9 oft zwei Tropfen gleichzeitig, 10 Tropfen ohne Namen. Tempo und Abstand werden mit jeder Stufe enger. Beim Aufstieg ein Schild „Stufe X!“ mit Farbstrahlen (bei „Bewegung reduzieren“ ohne Animation), Konfetti, Gucki-Spruch und +1 Herz (höchstens 3). Nach Stufe 10 erscheint „Alle 10 Stufen geschafft!“ mit Party. Punkte steigen mit der Stufe. Testzugang `FangDieFarben.state()`.

### Behoben

- **Gucki im Hafen:** Beim Wechsel zum nächsten Schiff fuhr das alte Schiff rückwärts wieder ins Bild, während schon die neuen Kisten erschienen, und das Wasser fuhr mit. Jetzt: Wasser steht still (`.hf-sea`), das Schiff fährt nach rechts hinaus (`.out`) und das neue von links herein (`.in`). „Neues Spiel“ während der Ausfahrt bricht den Wechsel sauber ab (gilt auch für Zahlenmauer und Zielzahl-Jagd).

### Verbessert

- **Zielzahl-Jagd** war zu schwer: drei Stufen. Leicht = 3 Zahlen (1–9), plus/minus und höchstens einmal mal, Ziel 5–40; Mittel = 3 Zahlen mit mal oder geteilt, Ziel 10–90; Schwer = 4 Zahlen wie bisher. Neuer Tipp-Knopf zeigt den ersten Rechenschritt (danach höchstens 5 Punkte). Rekord je Stufe (`zielBest2`).

## [1.14.0] – 2026-11-27

### Neu

- **Vier Mathe-Spiele** (im Spiele-Verzeichnis `#gameReg`, mit Vollbild und Rekord auf dem Gerät):
  - **Gucki im Hafen** (`#hafen`): Ein Laderaum mit fester Länge muss genau gefüllt werden. Sechs Kisten mit Längen in verschiedenen Schreibweisen (Stufe 1 nur cm, Stufe 2 mit m und gemischt, Stufe 3 auch dm und mm); Antippen lädt/entlädt, das Schiff zeigt die Kisten maßstäblich, zu viel wird rot. Bei falscher Ladung steht da, wie viel fehlt oder zu viel ist. 8 Schiffe, 10 Punkte beim ersten Versuch, sonst 5. Rekord `hafenBest`.
  - **Zahlenmauer** (`#mauer`): Mauer mit 4 Reihen, 4 vorgegebene Steine (eindeutig lösbar, auch mit Minus-Rechnen), drei Stufen bis zu vierstelligen Zahlen, Tipp-Knopf markiert einen lösbaren Stein. 5 Mauern pro Runde. Rekord je Stufe `mauerBest`.
  - **Zielzahl-Jagd** (`#zielzahl`): Vier Zahlen (1–10) und eine Zielzahl (10–150); mit +, −, ·, : und Klammern eine Rechnung bauen, die alle vier Zahlen genau einmal nutzt. Live-Ergebnis und Rechenbaum, „Lösung zeigen“ (dann ohne Punkte). Jede richtige Lösung zählt. Rekord `zielBest`.
  - **Längen-Memory** (`#lmemory`): 6 Paare gleicher Längen in verschiedenen Schreibweisen; „Knifflig“ mit Zwillingen wie 3 m 5 cm / 3 m 50 cm. Rekord `lmemBest`.
- Alle Generatoren automatisch geprüft (jeweils mehrere hundert Durchläufe: lösbar, Paare gleich lang, Lösungen ergeben die Zielzahl).

## [1.13.2] – 2026-11-27

### Verbessert

- **Längen, „Schätzen mit Merkgrößen“:** neue Beispiele aus dem Schulalltag, die die Kinder selbst nachprüfen können (Wunsch der Lehrkraft): 1 mm = Strich-Abstand auf dem Lineal, 1 cm = 2 Kästchen im Matheheft, 1 dm = Lineal von 0 bis 10, 1 m ≈ ganz großer Schritt, 10 m ≈ Klassenzimmer, 100 m = 100‑m‑Lauf, 1 km ≈ 4 Minuten mit dem Fahrrad. Jede Karte mit eigener Zeichnung und einer Messklammer in der Mathe-Farbe. Michel und Elbphilharmonie stehen in einer eigenen Reihe „Große Längen in Hamburg“. In der Schätz-Übung ersetzt „Kästchen im Matheheft (5 mm)“ die Bankkarte.

## [1.13.1] – 2026-11-27

### Verbessert

- **Längen, „Warum mal 10?“:** Die Lupe (Leisten mit Vergrößerungskeil) war schwer zu verstehen und ist ersetzt durch ein Lineal von 0 bis 10 cm: Der erste Zentimeter ist markiert (10 kleine Abstände = 10 mm), eine Klammer unter dem Lineal zeigt 10 cm = 1 dm, darunter eine Reihe aus 10 Dezimeter-Stücken = 1 m und der Satz zum Kilometer.

## [1.13.0] – 2026-11-27

### Neu

- **Neues Fach Mathe (Klasse 5)** mit eigener Farbe (Token `--mathe`) und zwei Kapiteln, passend zur Klassenarbeit „Natürliche Zahlen und Längen“.
- **Kapitel „Rechnen mit natürlichen Zahlen“** (`#zahlen`): schriftliches Addieren und Subtrahieren (Ergänzungsverfahren mit Übertrag) mit Beispielen, die Probe mit der Umkehraufgabe, Klammer vor Punkt vor Strich, der Rechenbaum. Zum Ausprobieren: ein Schreib-Trainer (Eingabe Stelle für Stelle, Tipp-Knopf erklärt die nächste Stelle) und ein Rechenbaum, der wächst, wenn man die richtige Rechnung antippt (bei falscher Wahl steht die Regel dabei). Übungen z1–z6: schriftlich rechnen, Probe, Was rechnest du zuerst?, Rechne aus, Rechenbaum und Term, Fehlerdetektiv (Übertrag vergessen, Punkt vor Strich, Klammer, verrutschte Stellen, alles richtig).
- **Kapitel „Längen“** (`#laengen`): Maßzahl und Einheit, Einheitentreppe km–m–dm–cm–mm als echte Treppe (auf jeder Stufe „1 m = 10 dm“ usw., zwei Karten „Die Treppe runter: mal 10“ / „Die Treppe rauf: geteilt durch 10“ mit Begründung in Worten, ein Beispiel in allen fünf Einheiten mit „Anderes Beispiel“), eine Lupe „Warum mal 10?“ (1 m aus 10 dm, 1 dm aus 10 cm, 1 cm aus 10 mm) und der Merksatz „Je kleiner die Einheit, desto größer die Zahl“, Merkgrößen (u. a. Michel 132 m, Elbphilharmonie 110 m), Messen am Geodreieck (0 in der Mitte; Strecke zum Ziehen), Umrechnungs-Maschine mit Stellenwerttafel, Komma- und gemischte Schreibweise, Rechnen mit Längen, Sachaufgaben in vier Schritten. Übungen l1–l7: Schätzen, Messen (auch Strecken, die nicht bei 0 beginnen), Umrechnen, Vergleichen, Rechnen mit Längen, Sachaufgabe in vier Schritten (Frage finden, Angaben markieren, Rechnung wählen, Antwortsatz), Fehlerdetektiv.
- Alle Mathe-Aufgaben werden mit Zufallszahlen erzeugt; „Neu beginnen“ bringt neue Aufgaben.
- **Gucki-Blitzrunde:** neues Fach Mathe (Terme, Umrechnen, Plus/Minus).
- **Quellen:** Höhen von Michel und Elbphilharmonie (hamburg.de).

## [1.12.0] – 2026-11-16

### Neu

- **Neue Gucki-Tricks:** Fünfmal schnell auf Gucki tippen zeigt jetzt zufällig einen von 21 Tricks (nie zweimal derselbe hintereinander): Kichern (wie bisher), Schwindel (Kopf wackelt, Pupillen kreisen), Niesen (Luft holen, „HATSCHI!“, Tröpfchen), Einschlafen (Augen fallen zu, Zs steigen auf), Winken, Kuckuck (abtauchen, nur die Augen gucken raus), Disco (Farben wechseln, Noten fliegen), Zaubertrick (weg mit Funkeln, „Tadaa!“), Erschrecken (Sprung, Kulleraugen, Hände hoch, „!“), Rakete (zittern, abheben, zurückplumpsen) und Jonglieren (drei bunte Bälle). Jeder Trick hat eigene Sprechblasen. Bei „Bewegungen reduzieren“ bleibt nur die Sprechblase.
- **Zehn weitere Tricks, insgesamt 21:** Seifenblasen, Sonnenbrille (fällt von oben auf die Nase, Gucki nickt, Daumen hoch), Idee (Glühbirne geht an … und wieder aus: „ach nee, vergessen“), Herzen und Schluckauf („hicks!“).
- **Fünf übertriebene Tricks für die ganze Seite** (Gucki bleibt in seiner Ecke): Erdbeben (alles wackelt), Kopfstand (die Seite dreht sich um 180° und zurück), Gucki-Regen (32 kleine Guckis fallen vom Himmel), Schwerkraft kaputt (Kopfzeile, Menü, Überschriften und Kästen im Bild fallen runter und hüpfen zurück) und Licht aus (alles dunkel, nur Gucki im Lichtkegel). Alles kehrt danach von selbst zurück, nichts blinkt, Klicks auf die Seite gehen weiter. Bei „Bewegungen reduzieren“ und im Vollbild fallen die Seiten-Tricks weg (nur „Licht aus“, ein sanftes Abdunkeln, bleibt).
- Für Lehrkräfte zum Vorführen in der Browser-Konsole: `GuckiTricks.play("fx-regen")` (Namen in `GuckiTricks`).

## [1.11.0] – 2026-11-16

Gucki macht beim Vokabellernen mit.

### Neu

- **Aufgabe 3 · Gucki fragt ab** (`#vk3`, zählt für das Kapitel): Hörverstehen – Gucki spricht ein englisches Wort (Sprechblase „🎧 Hör gut zu!“, das Wort wird nicht gezeigt), vier deutsche Bedeutungen zur Wahl, „🔊 Nochmal hören“, zehn Wörter pro Runde, nur der erste Versuch zählt. Start über „▶ Los geht's“ (Vorlesen braucht ein Antippen). Ohne Sprachausgabe zeigt Gucki das Wort.
- **Gucki spricht vor:** Bei jedem Vorlesen bewegt Gucki den Mund (Klasse `.gucki.talk`) und zeigt das Wort in der Sprechblase.
- **Gucki-Tipp in „Vokabeln schreiben“** (Tastatur und Stift): „💡 Gucki, hilf mir!“ zeigt den ersten Buchstaben und die Länge (z. B. „d _ _“). Ein Wort mit Tipp zählt als richtig, aber die Runde nicht als fehlerfrei, und das Wort rückt im Karteikasten nicht vor.
- **Mutmachen im Karteikasten:** bei „Noch nicht“ ein aufmunternder Satz (ohne Weinen), bei 5, 10, 20, 30 „Gewusst“ in Folge und bei je 25 gekonnten Wörtern Jubel.

## [1.10.1] – 2026-11-16

### Verbessert

- **Vorlesen (Vokabeln) klingt natürlicher:** Die Stimme wird nach Qualität ausgewählt – britisches Englisch zuerst, „Natural/Neural/Premium/Enhanced“- und Google-Stimmen bevorzugt, Spaß- und Roboterstimmen (z. B. eSpeak, Fred, Eloquence-Stimmen wie Eddy) nie. Ohne Internet nur Stimmen, die auf dem Gerät liegen. Etwas natürlicheres Tempo (0,9).
- **Stimmenwahl im Wörterbuch** (Zeile „Stimme“ unter der Suche, immer sichtbar): zeigt die benutzte Stimme, bei mehreren englischen Stimmen auswählbar (gespeichert in `localStorage` „vokVoice“), mit Hörprobe und Hinweis, wenn das Gerät nur eine oder keine englische Stimme meldet. Stimmen werden bis 10 Sekunden nach dem Laden und bei Antippen nachgefragt, weil manche Browser sie spät melden.
- **Hilfe „Klingt die Stimme wie ein Roboter?“** im Wörterbuch: wie man auf iPhone/iPad, Android, Mac und Windows bessere englische Stimmen lädt; Hinweis zu Firefox. Erkennt die Seite Firefox am Computer mit einer einfachen Stimme, steht unter „Stimme“ der Tipp, Edge oder Chrome zu nehmen (Firefox bringt keine eigenen natürlichen Stimmen mit).
- **Zweimal schnell auf 🔊** spricht das Wort langsam (0,62). Der Knopf pulsiert, solange gesprochen wird.
- **Aussprache:** „Mr/Mrs“ als „Mister/Missus“, Auslassungspunkte und „/“ werden nicht mitgesprochen.
- **Menü aufgeräumt:** Der unterstrichene Link „Übersicht …“ im Menü entfällt; Fächer klappen im Menü nur auf und zu, zur Fach-Übersicht geht es über die Fach-Kacheln der Startseite. Abstände in der Computer-Leiste und im Handy-Menü vereinheitlicht.
- **Vokabel-Kapitel einheitlicher:** Das Wörterbuch steht wie die Ausprobier-Teile der anderen Kapitel in einem weißen Kasten (Suche, darunter Teile und Anzahl in einer Zeile, dann die Liste). Stimmenwahl und Tipps stecken im aufklappbaren Bereich „🔊 Vorlesen: Stimme wählen und Tipps“ darunter. Die drei Fach-Karten sind auf dem Handy kompakter.
- **Zuverlässiger:** Stimmen werden nachgeladen, wenn das Gerät sie spät meldet; nach einem Abbruch kurze Pause vor dem Sprechen (Safari); Hinweis von Gucki, wenn gar keine englische Stimme installiert ist.

## [1.10.0] – 2026-11-16

Navigation in drei Stufen: Klasse → Fach → Kapitel, vorbereitet für etwa zehn Fächer und weitere Klassenstufen.

### Neu

- **Fach-Übersichtsseiten** `#fach-<id>` (z. B. `#fach-erdkunde`), automatisch aus der Navigation erzeugt: Kapitelkarten mit Fortschritt; im Wegweiser „Fach · Übersicht“.
- **Klassenstufen:** Jedes Kapitel hat eine Klasse (`data-kl` am Link oder am Fach, sonst 5; `alle` = jede Klasse, z. B. Lernen). Menü, Startseite und Übersichten zeigen nur Kapitel der gewählten Klasse; Fächer ohne Kapitel werden ausgeblendet. Die Wahl merkt sich das Gerät (`localStorage` „klasse“). Gibt es mehr als eine Klasse, wird „Klasse 5“ oben zum Umschalter (auch im Handy-Menü); bisher ist es ein Schild. Ein direkter Link auf ein Kapitel einer anderen Klasse stellt die Klasse um.
- **Startseite:** „Deine Fächer“ als Kacheln (Fachfarbe, Kapitelsymbole, Anzahl, Fortschritt) statt der Liste aller Kapitel; Einleitung ohne feste Fächerliste.

### Verbessert

- **Menü je Gerät:** Handy – „☰ Themen“ öffnet Fach-Kacheln, ein Tipp zeigt die Kapitel mit „‹ Alle Fächer“ und Link zur Übersicht (öffnet direkt beim aktuellen Fach). Tablet und kleiner Computer – eine Zeile Fach-Knöpfe; ein Tipp klappt darunter die Kapitelzeile des Fachs auf und wieder zu (immer ein Fach offen, beim Öffnen das aktuelle), mit Link „Übersicht …“. Auf allen Geräten gleich: Ein Tipp auf ein Fach zeigt nur dessen Kapitel, die Übersicht ist ein eigener Link. Computer ab 1240 px – Leiste links neben dem Inhalt; ein Klick auf ein Fach klappt dessen Kapitel auf und zu (mehrere gleichzeitig möglich, das aktuelle Fach ist beim Öffnen aufgeklappt und unterstrichen), die Fach-Übersicht ist ein eigener Link „Übersicht …“ unter den Kapiteln. Der Inhalt beginnt dadurch deutlich weiter oben.

## [1.9.2] – 2026-11-16

### Verbessert

- **Fach-Navigation auf dem Handy** (bis 600 px Breite): Statt aller Fächer und Kapitel (fast eine Bildschirmhöhe) steht oben nur noch ein Knopf mit dem aktuellen Kapitel (Symbol und Name) und „☰ Themen“. Antippen klappt die Fächer kompakt in zwei Spalten auf; Erdkunde mit vier Kapiteln über die ganze Breite. Schließt sich beim Kapitelwechsel, bei Esc und beim Tippen daneben. Auf Spiel-, Start-, Neuigkeiten- und Quellenseite zeigt der Knopf deren Namen. Tablet und Computer unverändert.

## [1.9.1] – 2026-11-16

### Behoben

- **Karteikasten:** Dieselbe Karte kam oft zweimal hintereinander, wenn die erste als „Gewusst“ allein in Fach 2 lag und danach Fach 2 gezogen wurde. Die zuletzt gezeigte Karte wird jetzt über alle Fächer hinweg ausgeschlossen.
- **Vokabeln schreiben, Stift-Modus:** Das Wort wurde bei „Lösung zeigen“ und noch einmal bei „Richtig geschrieben“/„Noch nicht“ vorgelesen. Jetzt nur noch beim Zeigen der Lösung.

### Verbessert

- **Vokabeln auf dem Handy:** Wörterbuch-Zeilen einzeilig (Englisch | Deutsch | 🔊), Liste höher (bis 62 % der Bildschirmhöhe). Fach-Kästen ohne „Fach N ·“, Karteikarte flacher.
- **Ausrollen mit Docker/Arcane:** `docker-compose.yml` und `nginx.conf` liegen jetzt im Repository (Hauptordner), damit die Git-Synchronisierung von Arcane den Stack direkt ausrollen kann. nginx bindet das Repository nur lesend ein und liefert ausschließlich `/`, `/index.html`, `/manifest.webmanifest`, `/sw.js` und `/icons/` aus, alles andere gibt 404. Seite, Manifest und Service Worker mit `Cache-Control: no-cache`, damit Updates sofort ankommen; Symbole einen Tag. Anleitung in der README.
- **Auswahl-Leiste (Vokabeln):** immer sichtbar statt aufklappbarem Kasten. Teile als Häkchen-Knöpfe (✓ Welcome, ✓ Theme 1; abgewählt gestrichelt), Richtung als ein Knopf, der bei jedem Tipp wechselt („Englisch → Deutsch ⇄“, auf dem Handy „EN → DE ⇄“), bei „Vokabeln schreiben“ in derselben Leiste der Umschalter Stift/Tastatur als Emoji-Knöpfe ✏️ ⌨️ (auf dem Handy nur Emoji). Das Wörterbuch nutzt dieselben Häkchen-Knöpfe.
- **Vokabeln schreiben:** Stift ist jetzt auf allen Touch-Geräten Standard (Handy und Tablet, `pointer:coarse`), am Computer die Tastatur. Das automatische Vollbild beim Wechsel zum Stift auf dem Handy entfällt.
- **Aufgabenkopf auf dem Handy (alle Kapitel):** Überschrift in eigener Zeile, darunter „⛶ Vollbild“ und „↺ Neu beginnen“ linksbündig in gleicher Größe, Punktestand rechts.

## [1.9.0] – 2026-11-16

Neues Fach Englisch mit dem Kapitel „Vokabeln“.

### Neu

- **Kapitel „Vokabeln“** (`#vokabeln`, Fach Englisch, Farbe `--engl`): 210 Einträge zu Welcome und Theme 1 des Englischbuchs (192 Wörter, 18 Redewendungen). Übernommen sind nur Wort und Bedeutung – keine Beispielsätze, Bilder, Lautschrift oder Seitenzahlen aus dem Buch. Mit ° markierte Einträge (nur zum Verstehen) und Arbeitsanweisungen fehlen.
- **Wörterbuch** mit Suche (Englisch und Deutsch), Auswahl Welcome/Theme 1, alphabetisch mit Buchstaben-Überschriften, Vorlesen per 🔊 (Sprachausgabe des Geräts, britisches Englisch, wenn vorhanden).
- **Aufgabe 1 · Karteikasten:** Karten zum Umdrehen, „Gewusst“/„Noch nicht“, drei Fächer (Neu, Fast, Gekonnt), Richtung Englisch → Deutsch oder Deutsch → Englisch. Der Stand wird auf dem Gerät gespeichert (`localStorage` „vokBox“), „Karteikasten leeren“ mit zweitem Tippen zur Sicherheit. Zählt nicht für die Kapitel-Party (`data-train`, im Wegweiser ohne ✎).
- **Aufgabe 2 · Vokabeln schreiben:** zehn Wörter pro Runde (ohne Redewendungen), beide Richtungen, zählt für die Kapitel-Party. Großzügig bei „to“ vor Verben, Klammern, Kurzformen und „Freund/in“; Groß-/Kleinschreibung und ae/oe/ue/ss statt Umlauten gelten als richtig mit Hinweis; „Fast!“ bei einem falschen Buchstaben. Ergebnisse wandern auch in den Karteikasten. Knöpfe für ä, ö, ü, ß. Umschalter „⌨️ Tastatur / ✏️ Stift“: Im Stift-Modus schreibt das Kind auf eine Zeichenfläche mit Hilfslinien (Stift, Finger oder Maus), tippt „Lösung zeigen“ und bewertet selbst („Richtig geschrieben“ / „Noch nicht“) – keine Handschrifterkennung, läuft offline. Auf Tablets (Touch, ab 700 px) ist der Stift voreingestellt; auf dem Handy öffnet sich die Aufgabe beim Wechsel zum Stift im Vollbild.
- **Gucki-Blitzrunde:** neuer Fragen-Generator „Englisch“.
- **Vollbild für Übungen und Spiele:** Jede Aufgabe (`.task`) bekommt im Kopf einen Knopf „⛶ Vollbild“, die vier Spiele einen über der Spielfläche. Die Fläche liegt dann über der ganzen Seite (Gucki bleibt sichtbar, „Nach oben“ ist ausgeblendet), mit Leiste „✕ Schließen“. Wo der Browser es erlaubt, schaltet sich zusätzlich echtes Vollbild ein; Esc, Seitenwechsel oder das Beenden des Browser-Vollbilds schließen es wieder.

## [1.8.0] – 2026-11-11

S.D.L.W. ist jetzt eine Progressive Web App.

### Neu

- **Als App installierbar:** `manifest.webmanifest` mit Name „S.D.L.W.“, Farben und App-Symbolen (Gucki, 192 und 512 px, dazu eine „maskable“-Variante für Android). Chrome und Edge bieten „App installieren“ an, auf iPhone/iPad geht es über Teilen → „Zum Home-Bildschirm“.
- **Startet offline:** Der Service Worker `sw.js` speichert Seite, Manifest und Symbole auf dem Gerät. Mit Internet kommt die Seite immer frisch vom Server (nach höchstens 4 Sekunden Warten die gespeicherte), ohne Internet die gespeicherte.
- **Hinweis für die Kinder auf der Startseite** („Zu Hause lernen – mit der S.D.L.W.-App“): kurze Anleitung für iPhone/iPad und für Android/Windows/Chromebook, Hinweis „Frag vorher deine Eltern“. In Chrome und Edge erscheint zusätzlich ein Knopf „App installieren“. Der Hinweis verschwindet, wenn die Seite schon als App läuft oder als Datei geöffnet ist.
- **Automatische Updates:** Der Speichername in `sw.js` enthält Version und Prüfsumme. Nach jedem Release holen sich die Geräte die neue Version von selbst.

- **Quellenverzeichnis** als eigene Seite `#quellen` (nicht in der Navigation): amtliches Regelwerk der Rechtschreibung, Itten (*Kunst der Farbe*, Biografie der Bauhaus Kooperation, Farbstern 1921 bei MoMA), Newton, Goethe, NOAA zu den fünf Ozeanen, Kartendaten (ECharts 4.9.0), Natural-Earth-Projektion (Šavrič u. a. 2011) und Schriften. Erreichbar über einen kleinen grauen Link „Quellen“ ganz unten auf der Startseite und auf der Seite mit den Versionshinweisen.

### Geändert

- **Aufträge für Heft und Schule entfernt**, weil die App vor allem zum Lernen außerhalb der Schule gedacht ist: Farbkreis malen (Kunst, t5), Kontinent-Steckbrief (k4), Atlas-Auftrag Containerschiff (m5), Experiment Tag und Nacht (n4), Kompass-Rallye (c5), eigene Melodie (u5) und Schreibauftrag Signalwörter (d5). „Mein Lernplan“ im Kapitel „Fit für die Klassenarbeit“ bleibt. Der Tuschfarben-Tipp am Ende des Farbkreis-Kapitels ist durch einen allgemeinen Hinweis ersetzt.

### Verbessert

- `scripts/build.mjs` erzeugt jetzt auch `manifest.webmanifest` und `sw.js`, `scripts/check-release.mjs` prüft sie mit. Die App-Symbole entstehen einmalig mit `scripts/make-icons.mjs` (braucht Playwright).
- Alle Adressen sind relativ: Die App funktioniert in der Hauptadresse und in einem Unterordner. Beim Öffnen als Datei und in der claude.ai-Vorschau bleibt alles wie bisher.
- Die Projektbeschreibung (CLAUDE.md) liegt nicht mehr im Repository, sondern im claude.ai-Projekt.

## [1.7.0] – 2026-11-09

Farbkreis mit Namen, dazu Itten und die Geschichte des Farbkreises.

### Neu

- **Farbarten im Farbkreis sichtbar** (Kapitel Farbkreis): Jedes Feld im Ring und jedes Feld im Stern trägt ein rundes Abzeichen **P** (Primärfarbe/Grundfarbe), **S** (Sekundärfarbe/Mischfarbe 1. Ordnung) oder **T** (Tertiärfarbe/Mischfarbe 2. Ordnung). So sieht man auch, dass das Dreieck in der Mitte aus den P-Farben besteht und die Spitzen aus den S-Farben.
  - **Legende zum Antippen:** Die drei Farbarten stehen mit deutschem und internationalem Begriff in einer Liste. Ein Tipp hebt genau diese Farben im Kreis hervor und zählt sie mit Kurzerklärung auf.
  - **Ansichten** über die Knöpfe „Im Kreis zeigen“: „P · S · T“ (Standard), „Namen“ (alle 12 Farbnamen, zusammengesetzte zweizeilig) oder „Nichts“ zum Üben.
  - Beim Antippen einer Farbe steht im Infofeld jetzt auch der internationale Begriff, z. B. „Primärfarbe (Grundfarbe)“. Der Kreis startet ohne Auswahl in voller Farbe.
  - Der Ring ist etwas breiter, und auf dem Handy ist der Kreis größer (bis 360 px).
- **Abschnitt „Wer war Johannes Itten?“** mit Zeitleiste: 1888 geboren in Südern-Linden (Schweiz), Ausbildung zum Grundschullehrer, Studium u. a. bei Adolf Hölzel, ab 1919 Lehrer am Bauhaus in Weimar (Vorkurs), später Kunstschulen in Berlin, Krefeld und Zürich, 1961 „Kunst der Farbe“, 1967 gestorben in Zürich. Dazu ein Merkkasten zu den sieben Farbkontrasten.
- **Abschnitt „Wie ist der Farbkreis entstanden?“** mit Zeitleiste: Newton 1704 („Opticks“), Goethe 1810 („Zur Farbenlehre“, sechs Farben), Hölzel um 1900, Ittens Farbstern 1921 (12 Farben, 7 Helligkeitsstufen, Bauhaus-Mappe „Utopia“), Ittens Farbkreis 1961.

### Verbessert

- Zeitleisten im Farbkreis-Kapitel auf dem Handy kompakter (Jahr und Text nebeneinander, weniger Abstand).
- Fünfmal schnell auf Gucki tippen: Gucki kichert („Hihihi!“) und streckt die Zunge raus, statt die große Party zu starten.
- Projekt-Kontext: Das Repository heißt jetzt `extrempro/sdlw`. Die Historie wurde ohne private E-Mail-Adresse übernommen.

## [1.6.0] – 2026-11-08

Zwei neue Touren für Guckis Weltreise.

### Neu

- **Mittelmeer-Runde** (6 Etappen): Hamburg → Lissabon (SW) → Valencia (O) → Marseille (NO) → Istanbul (O) → Alexandria (S) → Hamburg (NW). Seewege durch die Straße von Gibraltar, an Sardinien und Sizilien vorbei, durch die Dardanellen.
- **Amerika-Runde** (6 Etappen): Hamburg → Halifax (W) → Miami (SW) → Panama (S) → Los Angeles (NW) → Lissabon (O) → Hamburg (NO). Seewege um Kuba herum und durch den Panamakanal.
- Neue Hafenfragen zu Valencia, Marseille, Istanbul (zwei Kontinente), Alexandria (Nil), Halifax, Miami, Panama (Panamakanal verbindet Atlantik und Pazifik) und Los Angeles (Uhrzeit ohne Sommerzeit).
- Alle Etappenrichtungen weichen auf der Karte höchstens 9° von der Hauptrichtung ab. Mit „Neue Reise“ geht es reihum durch alle vier Touren.

## [1.5.0] – 2026-11-08

Spiele-Bereich mit vier Spielen: „Fang die Farben“, „Guckis Weltreise“, „Gucki-Blitzrunde“ und „Notenmemory“.

### Neu

- **Spiele-Seite** (`#spiele`): erreichbar über den neuen runden 🎮-Knopf oben rechts (`#gameBtn`) und über den Abschnitt „Spiele“ auf der Startseite. Spiele stehen bewusst **nicht** in der Hauptnavigation; sie sind im versteckten Spiele-Verzeichnis `#gameReg` eingetragen, aus dem Spiele-Seite, Startseite und Wegweiser lesen. Das Farbkreis-Kapitel verweist vor den Übungen auf das Spiel.
- **Spiel „Fang die Farben“** (`#farbfang`, Farbe `--spiel`). Gucki fängt mit einem Eimer fallende Farbtropfen. Gesucht sind genau die zwei Farben, aus denen die angezeigte Zielfarbe gemischt wird.
  - **Stufen:** Stufe 1 hat Mischfarben 1. Ordnung (es fallen nur Grundfarben). Ab sechs gemischten Farben folgt Stufe 2 mit Mischfarben 2. Ordnung (es fallen Grundfarben und Mischfarben 1. Ordnung), mit wachsendem Tempo.
  - **Punkte und Herzen:** 10 Punkte je Mischung plus Serienbonus. Eine falsche Farbe kostet ein Herz, nach drei Herzen ist das Spiel vorbei.
  - **Gut sichtbar:** Die Zielfarbe steht als Banner oben im Spielfeld, mit zwei Fangplätzen. Vor jeder neuen Zielfarbe gibt es eine Ansage von 1,6 s, in der keine Tropfen fallen. Gucki trägt den Eimer auf dem Kopf, damit kein Tropfen vor dem Fangen verdeckt wird, und schaut wie am Bildschirmrand nur ein Stück aus dem Boden. Das Spielfeld wird in der Auflösung des Geräts gezeichnet und ist dadurch auch auf Handys und Tablets scharf. Stufe 1 startet langsam.
  - **Rückmeldung:** Jede Mischung erscheint als „Blau + Gelb = Grün!“. Am Ende stehen alle gemischten Farben als Übersicht da.
  - **Daten aus dem Farbkreis:** Farben, Namen und Mischregeln kommen aus dem Farbkreis-Kapitel (`C`). Die Seite zeigt alle Mischregeln zum Nachlesen.
  - **Steuerung:** Finger/Maus (ziehen), Pfeiltasten, Knöpfe ◀ ▶. Pause per Knopf; das Spiel pausiert auch beim Seitenwechsel oder wenn der Tab im Hintergrund ist.
  - **Rekord** pro Gerät in `localStorage` („ffBest“). Gucki jubelt bei einem neuen Rekord.
- **Spiel „Guckis Weltreise“** (`#weltreise`): Gucki fährt mit einem Containerschiff von Hamburg um die Welt, auf zwei Touren mit je fünf Etappen:
  - **Atlantik-Runde:** Hamburg → Lissabon → New York → Buenos Aires → Kapstadt → Hamburg
  - **Asien-Runde:** Hamburg → Kapstadt → Mumbai → Sydney → Tokio → Hamburg (Rückweg durch den Suezkanal)

  Ablauf je Etappe:
  - **Richtung:** Die Kinder bestimmen auf einer Kompassrose (N, NO, O, SO, S, SW, W, NW), in welcher Himmelsrichtung das Ziel auf der Karte liegt. Die Etappen sind so gewählt, dass die Richtung auf der Karte höchstens 11° von der Hauptrichtung abweicht.
  - **Fahrt:** Das Schiff fährt animiert über Seewege; die Karte zoomt auf die Etappe.
  - **Hafen:** Im Hafen gibt es einen kurzen Steckbrief und eine Frage zu Kontinent, Ozean, Land oder Uhrzeit (ohne Sommerzeit). Richtige Antwort = ein Container.

  Eine ganze Reise ohne Fehler startet Guckis große Party. Das Kompass-Kapitel verweist vor den Übungen auf das Spiel.
- **Spiel „Gucki-Blitzrunde“** (`#blitz`): 60 Sekunden, schnelle Fragen mit 2–4 Antworten aus Deutsch, Kunst, Erdkunde, Musik und Lernen; Fächer vorher wählbar.
  - **Fragen:** Viele werden aus den Kapiteldaten erzeugt (Mischfarben und Gegenfarben aus `C`, Kontinent- und Ozeangrößen aus `CK`/`OK`, Uhrzeiten aus `TZC`, Himmelsrichtungen), dazu feste Fragen zu Groß-/Kleinschreibung, Arbeitswörtern, Notenwerten und Lerntipps. Innerhalb einer Runde wiederholt sich keine Frage.
  - **Punkte:** 10 Punkte je richtige Antwort, Serienbonus bis +20; Gucki ruft bei 5 und 10 in Folge.
  - **Auswertung:** Am Ende steht die Liste „Das übst du noch“ mit allen falsch beantworteten Fragen und ihrer Lösung. Rekord pro Gerät („blitzBest“). Tasten 1–4 funktionieren auch.
- **Spiel „Notenmemory“** (`#memory`): 12 Karten, 6 Paare. Drei Kartensätze:
  - **Notennamen:** Note im Notensystem ↔ Name, z. B. g'. Jeder Buchstabe kommt nur einmal vor, damit Paare eindeutig sind.
  - **Noten & Pausen:** Noten- oder Pausenzeichen ↔ Bezeichnung
  - **Gemischt**

  Die Karten nutzen die Zeichenfunktionen des Noten-Kapitels (`staffSVG`, `nHead`, `nRest`, `VALS`). Beim Aufdecken erklingt die Note (abschaltbar). Gezählt werden die Züge, mit einem Rekord je Kartensatz pro Gerät („memoBest“). Die Kartenrückseite zeigt Guckis Augen. Das Noten-Kapitel verweist vor den Übungen auf das Spiel.
- **Farbe der Spiele:** Pink/Magenta (`--spiel`: hell `#B01E78`, dunkel `#F27BC0`) statt Orange, damit sie sich klar von Deutsch (Rotorange) unterscheiden.
- **Lesbarkeit geprüft** (alle Seiten und Spielzustände, Handy und PC, hell und dunkel; Prüfung auf Schrift unter 12 px, abgeschnittene Texte und Kontrast nach WCAG):
  - Fachname in der Wegweiser-Leiste in Textfarbe statt Fachfarbe; Farbe bleibt am Symbol und am Fortschrittsbalken.
  - Größer: Fach-Etiketten der Startseiten-Karten, „Erklärungen/Übungen“ in der Sprungliste, Tastennamen der Klaviatur auf dem Handy (12 px).
  - Aufregungs-Thermometer auf dem Handy als Liste statt fünf schmaler Spalten.
  - `--lern` hell dunkler (`#237A3A`), damit grüne Schrift genug Kontrast hat.
  - Weiße Schrift auf Grün/Rot/Pink (Spiel-Antworten, Weltreise-Häfen, „neu“ bei den Versionshinweisen) jetzt in `--sheet`, damit sie auch in der dunklen Ansicht lesbar ist.
  - Blitzrunde: Fragen mit Zusatz (z. B. „Ohne Sommerzeit gerechnet“) stehen sauber untereinander; Lücken in Groß/klein-Sätzen als Unterstrich.
- Kopfzeile: Symbol-Knöpfe sind rund. Unter 400 px Breite werden sie kleiner und das Schild „Klasse 5“ entfällt, damit das Logo ganz sichtbar bleibt.

## [1.4.0] – 2026-11-08

Übung „Tag oder Nacht?“ neu aufgebaut, Seite komplett ohne Internet nutzbar, Weltzeituhr aufgeräumt.

### Verbessert

- **Globus (Tag und Nacht, Meere):** Die grob als Rechtecke eingezeichneten Wüsten (gelblich: Sahara/Arabien, Mitte Australiens) sind entfernt. Sie waren nirgends erklärt und lenkten vom Thema ab. Land ist jetzt einheitlich grün, Eis weiß, Meer blau.
- **Schriften ohne Internet:** Bricolage Grotesque (Stärke 600–800) und Atkinson Hyperlegible (400, 700) sind eingebettet statt von Google Fonts geladen, gekürzt auf die nötigen Zeichen (zusammen rund 140 KB). Damit lädt die Seite nichts mehr aus dem Internet. Neu im Repository: `fonts/` (WOFF-Dateien, Lizenztexte SIL OFL 1.1) und `scripts/make-fonts.py`.
- **Weltkarte ohne Internet:** Die Kartendaten (Apache ECharts 4.9.0, `map/js/world.js`, Apache-Lizenz 2.0) sind jetzt direkt in die Seite eingebaut, statt beim Öffnen von jsdelivr geladen zu werden. Kontinente, Meere, Globen und Weltzeituhr zeigen auch offline die echte Karte. Die Datei wird dadurch etwa 100 KB größer.
- **Aufgabe 1 „Tag oder Nacht?“ (n1, Kapitel Tag und Nacht):** Vorher kamen sechsmal dieselbe Frage, ob der Punkt auf der hellen Seite liegt; die Erklärung nannte nur die Uhrzeit. Jetzt gibt es drei Stufen:
  - **Erkennen:** eine Frage am Globus-Bild, Tag oder Nacht, mit Begründung
  - **Ablesen:** drei Fragen zur Ansicht von oben: Morgen, Mittag, Abend oder Mitternacht? Lösbar nur mit dem Drehpfeil; bei Fehlern gibt es einen Hinweis darauf.
  - **Verstehen:** zwei von fünf Fragen, z. B. warum es Tag und Nacht gibt (mit dem häufigen Irrtum „Die Erde kreist um die Sonne“ als Falle), warum nur eine Hälfte hell ist, Neuseeland gegenüber, Sonnenaufgang im Osten, was beim Sonnenuntergang wirklich passiert

### Behoben

- **Weltzeituhr (Kapitel Tag und Nacht):** In den Stadt-Kärtchen ragten „Sonnenuntergang“, „Sonnenaufgang“ und „nächster Tag“ je nach Bildschirmbreite und Uhrzeit über den Rand hinaus. Die Kärtchen haben jetzt zwei Zeilen: oben Stadt und Uhrzeit, darunter Tag/Nacht und gegebenenfalls „nächster Tag“ oder „Vortag“. Geprüft für alle Uhrzeiten bei 360 bis 1300 px Breite.

## [1.3.1] – 2026-11-08

Freundlichere Erklärung der Aufregung.

### Verbessert

- **„Woran merkst du starke Aufregung?“** (Kapitel Klassenarbeit) ist positiver formuliert. Aufregung wird als Zeichen erklärt, dass einem die Arbeit wichtig ist, und Stresshormone als Energie, wie bei Sport oder einem Auftritt. Die Anzeichen heißen jetzt „Signale“ und sind sanfter beschrieben. Jede Karte nennt gleich, was hilft. Ein Merkkasten sagt, dass die Signale ungefährlich sind, vorbeigehen und jeder sie kennt.

## [1.3.0] – 2026-11-08

Neuer Bereich „Lernen“ mit dem Kapitel „Fit für die Klassenarbeit“.

### Neu

- **Kapitel „Fit für die Klassenarbeit“** (`#klassenarbeit`) im neuen Navigationsbereich **Lernen** (Farbe `--lern`). Inhalte:
  - rechtzeitig anfangen und verteilt lernen
  - Lernmethoden: selbst abfragen, Karteikarten, Lernzettel, jemandem erklären, Aufgaben üben, Lernplatz, Pausen
  - Tag vorher und Morgen der Arbeit
  - acht Schritte in der Arbeit
  - Arbeitsanweisungen (Operatoren: nennen, beschreiben, erklären, begründen, vergleichen, zuordnen)
  - Tipps gegen Aufregung
  - Berichtigung nach der Arbeit
- **Starke Aufregung:** Ein Teil erklärt Anzeichen in Körper, Kopf und Verhalten (mit kindgerechter Erklärung von Stresshormonen). Dazu kommen:
  - **Aufregungs-Thermometer** mit fünf Stufen, die je passende Tipps zeigen; bei „Panik“ der Rat, der Lehrkraft Bescheid zu sagen
  - **Atem-Kreis** zum Mitatmen: 4 s ein, 2 s halten, 6 s aus, 5 Runden
  - leise Tricks für die Arbeit: Fäuste-Trick, 5-4-3-2-1, Stopp und Mut-Satz, lockern und trinken
  - Vorbeugen: vorbereitet, ausgeschlafen und satt in die Arbeit, Bewegung am Tag vorher
- **Lernplan zum Ausprobieren:** Schieberegler für 3 bis 10 Tage bis zur Arbeit. Daraus entsteht ein Tagesplan mit echten Daten zum Abhaken. Fällt die Arbeit aufs Wochenende, erscheint ein Hinweis.
- **Packliste** zum Abhaken. Gucki freut sich, wenn alles erledigt ist.
- **Übungen:**
  - ka1: Was ist schlau? (6 Situationen)
  - ka2: Was sollst du tun? (Operatoren)
  - ka3: Schritt für Schritt (Reihenfolge in der Arbeit)
  - ka4: Stimmt das? (richtig/falsch)
  - ka6: Was hilft jetzt? (Anzeichen und Hilfen bei Aufregung)
  - ka5: Auftrag „Mein Lernplan“

  ka1 bis ka4 und ka6 zählen für Guckis Kapitel-Party.

### Verbessert

- Die Startseite erwähnt den neuen Bereich und zeigt das Kapitel automatisch als Karte.

## [1.2.0] – 2026-11-08

Eine Startseite mit Haus-Knopf, ein Favicon und Verbesserungen für Handys und Tablets.

### Neu

- **Startseite** (`#start`, auch ohne Adresszusatz): Begrüßung, alle Kapitel als Karten mit Fach, Symbol, Kurzbeschreibung und Fortschritt („2 von 5 fehlerfrei“), dazu „So lernst du hier“ in drei Schritten. Die Karten entstehen automatisch aus der Navigation; die Kurzbeschreibung steht im Attribut `data-desc` des Navigationslinks. Gucki sagt beim ersten Öffnen „Hallo!“.
- **Haus-Knopf** oben rechts neben dem ✦: führt von überall zur Startseite und ist dort hervorgehoben.
- **Favicon:** Gucki mit Augen als SVG-Symbol im Browser-Tab und als App-Symbol (`apple-touch-icon`, 180 × 180 px) für den Startbildschirm von Tablets und Handys.

### Verbessert

- Unter dem Logo „S.D.L.W.“ steht nicht mehr ausgeschrieben „Super Duper Lern Webseite“. Die Bedeutung erscheint weiterhin als Hinweis beim Darüberfahren mit der Maus, wird von Screenreadern vorgelesen und Gucki ruft sie beim Klick aufs Logo.
- **Pfeile ‹ › in der Wegweiser-Leiste** sind jetzt gezeichnete SVG-Pfeile. Auf manchen Android-Handys fehlte das Zeichen in der Schrift und erschien als Anführungszeichen.
- **Farbkreis auf dem Handy:** Der Kreis ist auf schmalen Bildschirmen kleiner, damit Kreis und Erklärung zusammen sichtbar sind. Ist die Erklärung nach dem Antippen nicht ganz zu sehen, scrollt die Seite ein Stück dorthin. Antippen reagiert sofort (`touch-action: manipulation`), ohne grauen Tipp-Rahmen von Chrome.
- Die Wegweiser-Leiste zeigt auf Seiten ohne Abschnitte (Startseite) nur den Seitennamen, ohne Pfeile und leeren Zähler.

### Behoben

- **Farbkreis in Chrome auf Android-Handys zerstückelt:** Beim Antippen wurden die übrigen Farbfelder mit einem `opacity`-Übergang abgedunkelt. Chrome auf Android hat diese SVG-Flächen dabei zerstückelt und mit Bildrauschen gezeichnet, der Farbkreis war nicht benutzbar. Das Abdunkeln läuft jetzt über `fill-opacity`, ebenso auf den Karten der Kapitel Kontinente und Meere.
- **Gucki in Firefox auf Tablets/Android:** Firefox schiebt Elemente, die unten am Bildschirm kleben, beim Hochscrollen manchmal um die Höhe der Adressleiste nach oben (bekannter Firefox-Fehler, Mozilla-Bugs 1797964 und 2012733). Guckis Körper reicht jetzt unter den Bildschirmrand, sodass er dann höchstens etwas weiter herausschaut, statt in der Luft zu schweben.
- Das ✦-Symbol für die Versionshinweise war kein runder Knopf mehr und der rote Punkt für ungesehene Versionen fehlte (Stile gingen verloren). Beides ist wieder da, gemeinsam mit dem Haus-Knopf in der Klasse `.iconbtn`.

## [1.1.0] – 2026-11-08

Neuer Name und besser zurechtfinden.

### Neu

- **Neuer Name: S.D.L.W. – Super Duper Lern Webseite.** Der Name steht als Logo oben links, die Schrift läuft in Regenbogenfarben. Ein Klick auf das Logo lässt es hüpfen, Gucki macht einen Salto, leuchtet golden, ruft „Super Duper Lern Webseite!“ und es regnet ein wenig Konfetti. Auch der Seitentitel heißt jetzt „S.D.L.W.“. Das Projekt und das Repository heißen weiterhin Entdeckerheft.
- **Wegweiser-Leiste:** Eine Leiste unter der Navigation bleibt beim Scrollen oben stehen. Sie zeigt das Symbol und die Farbe des Fachs, „Fach · Kapitel“ und groß den aktuellen Abschnitt, dazu „3/13“ als Position und unten einen Fortschrittsbalken durch das Kapitel. Mit ‹ › geht es zum vorherigen oder nächsten Abschnitt, mit ☰ öffnet sich die Liste aller Abschnitte, getrennt nach „Erklärungen“ und „Übungen“, nummeriert, mit grünem Haken für fehlerfrei geschaffte Übungen und ✎ für Aufträge fürs Heft.
- **Inhaltsverzeichnis:** Auf breiten Bildschirmen (ab 1240 px) steht rechts neben dem Inhalt dieselbe Liste mit Fortschrittsbalken; der aktuelle Abschnitt ist markiert.
- **Nach oben:** Ein Knopf unten links bringt zurück an den Seitenanfang, sobald man etwas gescrollt hat.
- **Eigene Seite für Versionshinweise:** Ein kleines ✦-Symbol oben rechts öffnet die Seite `#neuigkeiten`. Ein roter Punkt am Symbol zeigt, dass es eine Version gibt, die man sich noch nicht angesehen hat. Die neuesten Versionen stehen dort ausführlich. Je zehn ältere Versionen werden zu einem Block zusammengefasst, die Einzelheiten lassen sich aufklappen.

### Verbessert

- Versionshinweise der Webseite (`releaseData`) haben jetzt die Form `{"releases": […], "summaries": […]}`. `scripts/check-release.mjs` verlangt für jeden abgeschlossenen Zehnerblock eine Zusammenfassung.
- Der mitlaufende Lageplan im Kompass-Kapitel bleibt unter der neuen Leiste sichtbar.

## [1.0.0] – 2026-11-08

Die erste Version des Entdeckerhefts für Klasse 5.

### Neu

- **Deutsch – Groß- und Kleinschreibung:** vier Grundregeln, Nomen erkennen (Artikelprobe, Begleiter, Endungen), Nominalisierung mit Signalwörtern, Tageszeiten. Wort-Lupe zum Antippen, Übungen „Groß oder klein?“, Fehlerdetektiv, „Finde das Nomen“, „Warum groß?“ und ein Schreibauftrag.
- **Kunst – Farbkreis nach Itten:** anklickbarer 12-teiliger Farbkreis, Grund- und Mischfarben, Komplementärfarben, warme und kalte Farben. Übungen: Mischmaschine, Ordne zu, Gegenfarbe, warm oder kalt, Malauftrag.
- **Erdkunde – Die sieben Kontinente:** Weltkarte zum Antippen mit Steckbriefen, Größenvergleich, Kartenrätsel, Reihenfolge, Quiz, Steckbrief-Auftrag.
- **Erdkunde – Die Meere der Welt:** Weltkarte und drehbarer 3D-Globus mit den fünf Ozeanen, Nordsee und Ostsee im Vergleich, Kartenrätsel, Reihenfolge, Richtig/Falsch, Quiz, Atlas-Auftrag.
- **Erdkunde – Tag und Nacht:** 3D-Globus mit Jahreszeiten, Ansicht von oben, Weltzeituhr mit Zeitzonen und Datumsgrenze, sechs Übungen inklusive Zeitzonen-Rechnen und Experiment.
- **Erdkunde – Der Kompass:** Windrose, Kompass zum Drehen, Karte lesen in drei Schritten, Einnorden zum Ausprobieren, Übungen mit Lageplan und verdrehter Karte, Schulhof-Rallye.
- **Musik – Noten lesen:** Notensystem und klingende Klaviatur, Notennamen mit Merksätzen, Notenwerte, Pausen im Takt mit Takt-Baukasten, Übungen zu Notennamen, Klaviatur, Notenwerten, Pausen (mit Hörübung) und Notenwörtern.
- **Gucki, das Maskottchen:** klatscht bei richtigen Antworten, weint bei Fehlern, setzt nach zwei fehlerfreien Übungen eine Sonnenbrille auf, sagt „Aura!“ und „Cringe!“ und feiert ein fehlerfreies Kapitel mit einer großen Konfetti-Party samt Flugzeug.
- **Bedienung:** Navigation nach Jahrgang und Fach, helle und dunkle Ansicht, „Neu beginnen“ für jede Übung und für ganze Kapitel, Versionshinweise auf der Webseite.
