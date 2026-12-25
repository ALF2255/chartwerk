# Chartwerk

Kerzencharts für Bitcoin, Ethereum, Solana, Gold und Silber mit Zeichenwerkzeugen,
Echtzeitkursen und Abgleich zwischen Geräten. Installierbar als App (PWA).

## v240 – Dochte wieder dünn

Die Kerzendochte bekamen keine eigene Strichstärke und übernahmen die zuletzt benutzte. Je nach eingeschalteten Anzeigen wurden sie so breit wie der Körper. Jetzt immer höchstens 1 Pixel.

## v239 – Fib-Bilanz für Bitcoin ab 2011

Die ★ Fib-Bilanz rechnet bei Bitcoin mit Kursen ab 03.01.2011 (Regel aktiv ab 07/2011) und zeigt daneben weiter den Abschnitt ab 2018 aus dem Chart. Die 345 Wochenkerzen vor dem Chartbeginn (14.08.2017) sind fest eingebaut: ab 2012 Bitstamp mit echten Hochs/Tiefs (ff137/bitstamp-btcusd-minute-data, MIT), 2011 nur aus Tagesschlüssen (Coin Metrics). Regel, Marken und Fibs im Chart unverändert.

Achtung bei Tests: Die Fib-Regel braucht echte Dochte. Mit reinen Schlusskursen entstehen andere Fibs und andere Trades (z. B. ein Scheintrade 04/2018 → 01/2019 mit −50 %).

## v238 – „Ähnliche Lage“ ehrlicher gerechnet

Prüfung mit echten Kursen (Coin Metrics, 16 Märkte, Einstellung auf Daten bis 2019, Test 2020–05/2026): Die alten Prozentwerte waren zu extrem. Woche/13 W: bei Anzeige ab 75 % (hoch oder tief) nur 45 % richtig. Andere Merkmale und nächste Nachbarn (kNN) brachten keine bessere Richtung.

Neu: jede Phase zählt gleich viel (nicht jede Kerze); dazu die ganze Geschichte des Marktes mit dem Gewicht von 20 Phasen, gedämpft mit 10 Fällen 50/50 (auch in Band und Mitte, sonst zieht der alte Bullenmarkt die Linie zu hoch); nur fertige Kerzen (kein Kippen innerhalb der Kerze), Grafik ab dem letzten Schluss; Anzeige „x von y Phasen höher“ und Spanne. Brier-Wert (kleiner = besser, 0,25 = Münzwurf) Woche 4/13/52 W: 0,257/0,273/0,311 → 0,250/0,252/0,252; Tag 5/20/60 T: 0,259/0,266/0,282 → 0,252/0,252/0,254. Die Richtung bleibt mit rund 50–52 % Zufall.

## v237 – Ethereum: RP-Bänder, Delta Price, Boden-Check, Kauf-Stufen, Verkaufszonen

Eigene Werte für ETH, Bitcoin unverändert (getrennter Speicher `RPE`, `chartwerk:rpeth`). Quelle Coin Metrics, gratis: Realized Price = Kurs ÷ MVRV; Delta Price = Realized Price − Ø Marktwert ÷ Menge. LTH und True Market Mean gibt es für ETH nicht kostenlos → ausgeblendet.

- RP-Bänder −20/−40/−60 % (Tiefs nach Tagesschluss: 2016 −21 %, 2022 −40 %, 2018 −70 %).
- Kauf-Stufen −75/−85/−92 % unter dem Rekord-Wochenschluss. Im Rückblick aus nur 2 Bärenmärkten gewählt.
- Boden-Check: Grenze 1/2 = RP −20 % (Ersatz für den LTH-Einstand), Typisch = RP −40 % / Kauf-Stufe 1, Extrem = RP −60 % / Delta Price.
- Verkaufszonen 4.700–4.956 und 5.300–5.700, Linie 5.900 (Fib 1,236), Zeitfenster Juni–Okt. 2029.
- Gesamtbild/Gesamt-Indikator: MVRV-Hinweis bei ETH unter 0,8 bzw. über 2 (gleich selten wie 1 und 3 bei Bitcoin).

## v236 – Verkaufszonen (Bitcoin)

Schalter „Verkaufszonen“ (Standard: aus, nur Bitcoin): Plan vom 24.12.2026 für das nächste Hoch. Zone 1 = altes Rekordhoch (120.000–126.200), Zone 2 = kurz vor dem erwarteten Hoch (135.000–145.000), gestrichelte Linie = Ziel 150.000, senkrecht das erwartete Zeitfenster (29.08.–05.11.2029). Die Legende zeigt den Abstand zur nächsten Zone, auch wenn die Zonen außerhalb des Bildes liegen. Feste Werte (`vpCfg`), Euro-Anzeige wird umgerechnet. Nur Orientierung, kein Verkaufssignal; Grundsatz ist halten.

## v235 – Treffer-Spanne (80-%-Bereich für den Schlusskurs)

Schalter „Treffer-Spanne“ (Standard: aus), alle Märkte und Zeitrahmen. Zeigt, in welchem Bereich die laufende Kerze mit rund 80 % Trefferquote schließt. Die Spanne steht fest, sobald die Kerze beginnt; orange Punkte = Schluss lag außerhalb. Die Legende zeigt die gemessene Trefferquote für den gewählten Markt und Zeitrahmen (nur fertige Kerzen). Sagt, wie weit der Kurs üblicherweise läuft, nicht die Richtung – kein Kauf- oder Verkaufssignal.

Rechnung (`tsBand`): Schwankung = Mittel aus 7/30/90 Kerzen (Woche 4/13/52), Grenzen = 10-%- und 90-%-Quantil der bisherigen Änderungen in Einheiten dieser Schwankung (letzte 1000 Kerzen, Woche 260). Je Kerze nur Daten von davor.

Prüfung (24.12.2026, Coin Metrics, 16 Märkte inkl. PAXG, Einstellung nur auf Daten bis 2019 gewählt): 2020 bis 05/2026 im Tag 79,4 % Treffer (Hälften 79,5 / 79,4), Woche 78,1 % (79,0 / 77,3); BTC Tag 79,3 %, Woche 80,2 %. 4 Std, 1 Std und Monat nicht vorab geprüft.

## v234 – ECHO wieder eingebaut (Prognose aus dem ähnlichsten Abschnitt)

Knopf „ECHO“ (unter „Weitere“) mit Einstellungs-Knopf daneben – nachgebaut nach der Idee des TradingView-Indikators LuxAlgo „ECHO“, selbst geschrieben.
Die letzten Kerzen (Prognosefenster) werden mit allen gleich langen Abschnitten davor verglichen (Auswertungsfenster = Anzahl der Verschiebungen).
Der Abschnitt mit der höchsten Korrelation (Modus „Ähnlichkeit“) bzw. der niedrigsten („Gegenteil“) wird gewählt; die Kursänderungen, die danach kamen,
werden als gepunktete Linie nach rechts fortgeschrieben. Aufbau: Kumulativ (letzter Kurs + Änderungen), Mittelwert (Ø der letzten Kerzen + Änderung),
Lineare Regression (Trendlinie der letzten Kerzen + Änderung). Quelle wählbar (Schluss, Eröffnung, Hoch, Tief, Mittelwerte). Stil: Farbe, Linienart, Stärke,
dazu drei Flächen: Referenz (orange), ähnlichster Abschnitt (grün), Suchfenster (grau). Am Ende der Linie steht die Korrelation r. Standard: 55 / 34, Ähnlichkeit, Kumulativ, Schlusskurs.
Nur Anzeige.

Knopf „Test“ im ECHO-Fenster: Rückblick-Test für den gewählten Markt und Zeitrahmen. Alle ¼ Prognosefenster wird ECHO nur mit den Kerzen bis dahin gerechnet und nach ¼, ½ und ganzem Prognosefenster mit dem echten Schlusskurs verglichen – für alle 6 Fassungen (Ähnlichkeit/Gegenteil × Kumulativ/Mittelwert/Lineare Regression). Spalten: Treffer der Richtung, Zufall (erwartete Quote ohne Zusammenhang), t-Wert (Überlappung berücksichtigt), beide Hälften, Fehler gegenüber „Kurs bleibt gleich“, Ø Kursänderung nach ↑- bzw. ↓-Prognose. Beleg = t ab 2 und beide Hälften über Zufall. Gegenprobe mit simulierten Kursen: kein Beleg (wie es sein muss).

## v232 – Sweep-Test wieder entfernt

Ergebnis (20.12.2026, 55 Märkte): Tag – alle Varianten im Mittel rund −1,7 % je Trade; Hauptregel t 1,66 gegen Zufall, nur Docht 2,43, Ziel 2 R 3,08 nur durch die Wochenmittelung (je Trade unter dem Zufall, keine Hälfte ≥ 2,5, eine von vier Varianten). Woche – alle Varianten |t| < 1,5 gegen Zufall, Kauf nach jedem Bruch schlechter als Zufall (−2,75). Die Rückeroberung ist etwas besser als ein beliebiger Bruch, schlägt aber den Zufall nicht. Kein Beleg, Knöpfe und Code entfernt (im Git-Verlauf, v231).

## v231 – Sweep-Test

Knöpfe „Sweep Tag“ und „Sweep Woche“ im Fenster Nachfrage (Test aus Instagram-Bildern, „Liquidity Sweep / Fakeout“): Ein bestätigtes Tief (je 5 Kerzen, Woche 3) wird kurz unterschritten, der Kurs schließt aber in derselben oder einer der 2 folgenden Kerzen wieder darüber → Kauf zum Schluss. Stopp knapp unter dem Sweep-Tief, Ziel das alte Hoch dazwischen (Variante 2 R), Variante „nur Docht“. Vergleich gegen Zufall (gleiche Abstände) und gegen „Kauf nach jedem Bruch“ ohne Rückeroberung. Alle Coins und Gold, nur Käufe, 0,1 % Gebühr je Seite, t je Woche gemittelt. Gegenprobe an Zufallskursen ruhig (alle |t| < 2,5). Nur Test, nichts im Chart.

## v230 – Kästen nur auf Antippen

Die Kästen „Gesamtbild“ und „Ähnliche Lage“ oben rechts klappen nicht mehr auf, sobald Maus, Stift oder Fadenkreuz über den Chart fahren. Sie öffnen und schließen sich nur noch durch bewusstes Antippen bzw. Anklicken des Kastens selbst.

## v229 – LED an der Log-Taste

Die Log-Taste hat jetzt dieselbe LED wie die Schalter: grün, wenn die Log-Skala an ist, grauer Ring, wenn aus. Sie zählt dabei nicht als Anzeige (bleibt beim Zuklappen der Leiste sichtbar und erscheint nicht in „Alle … an“).

## v228 – Angst-&-Gier-Test wieder entfernt

Ergebnis (20.12.2026, Bitcoin seit 2018): Kaufen am ersten Tag extremer Angst (≤ 20, 17 Fälle) war schlechter als ein zufälliger Tag – nach 90 Tagen −4 % statt +14 %, nach 180 Tagen +1 % statt +32 % (Zufall in 86–95 % der Ziehungen besser). Extreme Angst kommt meist früh im Abschwung. ≤ 10 (12 Fälle) gemischt, getragen von März 2020. Extreme Gier (≥ 80, 7 Fälle) kein Verkaufssignal – danach meist weiter hoch. Kein nutzbarer Beleg, Knopf entfernt.

## v227 – Angst-&-Gier-Test

Knopf „Angst & Gier“ im Fenster Nachfrage: Lädt den Crypto Fear & Greed Index (alternative.me, kostenlos, seit 2018) und prüft, was Bitcoin 30/90/180/365 Tage nach dem ersten Tag extremer Angst (≤ 20 bzw. ≤ 10) bzw. extremer Gier (≥ 80 bzw. ≥ 90) machte – gegen alle Tage und gegen 5.000 Zufallsziehungen gleich vieler Tage. Dazu die Liste aller Ereignisse und der heutige Wert.

## v226 – Liquidations-Test wieder entfernt

Ergebnis (19.12.2026, 56 Märkte, Tageskerzen der Binance-Futures): Die stärkere offene Liquidationszone wurde nicht öfter zuerst erreicht als nach den Abständen erwartet – eher minimal seltener (14 Tage 40 % gegen 42 %, t −2,6; 30 Tage 41 % gegen 42 %), Gegenprobe ruhig. Unterschied von 1 Punkt praktisch bedeutungslos: kein Magnet. Die stärkere Zone ist nur in 41 % die nähere. Heatmap bleibt als Bild, wird aber nicht in „Ähnliche Lage“ eingebaut.

## v225 – Liquidations-Test

Knopf „Liquidations-Test“ im Fenster Nachfrage: Prüft über alle Märkte mit Binance-Futures (Tageskerzen, bis rund 4 Jahre), ob der Kurs zuerst zur stärkeren offenen Liquidationszone läuft (Schätzung wie die Langfrist-Heatmap). Jeden 7. Tag wird die stärkste offene Zone über und unter dem Kurs bestimmt; gezählt wird, welche innerhalb von 14 bzw. 30 Tagen zuerst berührt wird – gegen die Erwartung aus den Abständen (die nähere wird auch ohne Magnet öfter zuerst erreicht). Mit Gegenprobe auf Zufallskursen. Nichts an Heatmap oder „Ähnliche Lage“ geändert.

## v224 – Liquidationen: nur offene Zonen, stärkste Zonen an der Achse

Die Liquidations-Heatmap zeigt standardmäßig nur noch Zonen, die heute noch offen sind (Positionen, die bisher nicht liquidiert wurden – vom Eröffnen bis heute). Schon abgeräumte Blöcke verschwinden. Der Knopf „Liq: offen / alle“ schaltet zurück auf die volle Karte. An der rechten Achse stehen die bis zu 3 stärksten offenen Zonen über (▲, gelb) und unter dem Kurs (▼, grün) mit Preis und Stärke im Verhältnis zur stärksten Zone.

## v223 – Liquidations-Heatmap für Tag, Woche, Monat

Im Tages-, Wochen- und Monatschart zeigt die Liquidations-Heatmap jetzt einen langen Zeitraum (bis rund 2,7 Jahre Tageskerzen der Binance-Futures). Weil Binance das offene Interesse nur 30 Tage zurück liefert, ist das eine Schätzung: Jede Tageskerze eröffnet Positionen im Verhältnis zu ihrem Futures-Umsatz (Hebel 10/25/50/100×, halb long, halb short), Positionen verschwinden, wenn der Kurs ihre Liquidationsmarke erreicht, und laufen sonst mit 45 Tagen Halbwertszeit aus. In 1 Std und 4 Std bleibt die genauere 20-Tage-Karte aus dem offenen Interesse.

## v222 – Wiederholen

Neben „Rückgängig“ gibt es den Knopf „Wiederholen“ (Pfeil nach rechts, Strg+Y bzw. Strg+Umschalt+Z). Er holt zurückgenommene Schritte wieder – z. B. wenn man beim Zurücknehmen eines versehentlichen Löschens einen Schritt zu weit gegangen ist. Jede neue Änderung leert die Wiederholen-Liste.

## v221 – Zeichnungen bleiben an ihren Punkten

Eine Zeichnung lässt sich nur noch verschieben, wenn sie bereits ausgewählt ist: Das erste Antippen wählt sie aus, Ziehen verschiebt dabei den Chart. Erst ein zweites Anfassen der ausgewählten Zeichnung verschiebt sie bzw. ihre Punkte. Außerdem werden Zeichnungen bei Log-Skala im Verhältnis verschoben, damit sich die Steigung nicht verbiegt.

## v220 – EMA-RSI-Test wieder entfernt

Ergebnis (19.12.2026, alle Coins, Gold; 4 Std, Tag, Woche): Long löst praktisch nie aus (4 Std 17–18 Trades, Tag 2, Woche 1) und war negativ (Ziel 2 R: −0,58 R je Trade). Short ohne Vorteil (4 Std +0,08 R, t ≈ 0; Tag −0,42 R je Trade, −53 R in Summe). Gegen Einstiege nur mit Trendfilter nirgends besser, Zufalls-Gegenprobe ähnlich. Kein Beleg, Knopf entfernt.

## v219 – EMA-RSI-Test

Knopf „EMA-RSI-Test“ im Fenster Nachfrage prüft eine fremde Strategie: Long über steigender EMA 200, wenn der RSI 21 unter 30 nach oben dreht (Short gespiegelt über 70 unter fallender EMA 200). Einstieg zur nächsten Eröffnung, Stop am letzten Swing (10 Kerzen), Ausstieg bei 2 R oder bei Schluss jenseits der EMA 50. Ergebnis in R nach Gebühren, über alle Coins, Gold und Silber in 4 Std, Tag und Woche; Vergleich mit Einstiegen nur nach Trendfilter, Gegenprobe auf Zufallskursen, Beleg erst ab 30 Trades.

## v218 – Strahlen laufen durch

Fehler behoben: Strahlen und verlängerte Linien wurden nur um ein festes Stück (3 × Bildbreite + Bildhöhe) über ihren zweiten Punkt hinaus verlängert. Lagen die Ankerpunkte weit außerhalb – z. B. Zyklustiefs 2018/2022 im Tageschart –, endete die Linie dadurch mitten im Bild oder war gar nicht zu sehen. Die Verlängerung reicht jetzt immer über den Bildrand.

## v217 – Lange gestrichelte Linien

Linien werden vor dem Zeichnen auf den sichtbaren Bereich zugeschnitten. Sehr lange Linien mit Ankerpunkten weit außerhalb (z. B. Zyklustiefs 2018/2022 im Tageschart) wurden auf dem Tablet gestrichelt nur stückweise gezeichnet. Das Strichmuster bleibt dabei an derselben Stelle.

## v216 – Kreuzpunkt-Test wieder entfernt

Ergebnis (17.12.2026, 55 Märkte, Woche): Der Kurs trifft Kreuzpunkte nicht öfter als bei Zufallskursen (16–17 % gegen 16–20 %), wendet dort nicht öfter (46–51 % gegen 45–52 % bei den anderen Märkten) und bewegt sich danach nicht stärker – nur ein Einzelwert (große Wellen, Log, 4 Wochen, t 2,71) ohne Bestätigung nach 13 Wochen; die Zufalls-Gegenprobe lieferte ebenfalls einen Haken. Kein Beleg, Knopf entfernt.

## v215 – Kreuzpunkt-Test

Neuer Knopf „Kreuzpunkt-Test“ im Fenster Nachfrage. Chartwerk zieht automatisch Trendlinien durch die Zickzack-Tiefs und -Hochs (jeder Punkt mit dem nächsten und übernächsten gleicher Art, Log und linear, Zickzack wie eingestellt und große Wellen ab 25 %). Gewertet werden Kreuzungen zweier Linien, die vorher bekannt waren (beide Punkte bestätigt, Kreuzung bis 2 Jahre in der Zukunft) und die der Kurs dann trifft (±3 %). Geprüft wird, ob der Kurs dort öfter wendet (Richtung 13 Wochen davor/danach) oder sich danach stärker bewegt (4 und 13 Wochen) als die anderen Märkte in derselben Woche – über alle Coins, Gold und Silber, t über Halbjahres-Blöcke mit Hälften, Gegenprobe auf Zufallskursen. Dazu eine Liste der kommenden Kreuzpunkte des aktuellen Marktes.

## v214 – Schwebende Fenster

Alle Fenster (Strategie-Layouts, Meine Ansicht, Abgleich, Zickzack, Fibonacci, Nachfrage usw.) lassen sich an ihrer Überschrift (Griff ⠿) mit Maus, Finger oder Stift verschieben. Der Platz wird je Fenster und Gerät gemerkt und beim nächsten Öffnen wieder eingenommen; Doppelklick oder Doppeltipp auf die Überschrift setzt das Fenster an seinen Standardplatz zurück.

## v213 – Profile von „Meine Ansicht“ im Abgleich

Die Profile von „Meine Ansicht“ (Name, Haken, Zeiteinheit) gehen jetzt mit dem GitHub-Abgleich auf alle Geräte. Jedes Profil wird einzeln zusammengeführt: Das neuere gewinnt, Gelöschtes bleibt gelöscht. Welches Profil gerade aktiv ist, bleibt je Gerät.

## v212 – Speicher-Warnung

Ab 80 % belegtem Browser-Speicher (geteilt mit dem BTC-Dashboard unter alf2255.github.io) oder wenn Speichern fehlschlägt, zeigt Chartwerk einen Hinweis mit den drei größten Einträgen – höchstens alle 6 Stunden. Das Dashboard (ab v3.19.0) warnt ebenso und verkleinert sein Marktwetten-Protokoll.

## v211 – Alte Jarvis-Daten löschen

Chartwerk teilt sich den Browser-Speicher mit anderen Apps unter alf2255.github.io. Am PC war er voll, unter anderem durch alte „jarvis…“-Einträge einer früheren App. Im Abgleich-Fenster erscheint deshalb, solange solche Einträge da sind, der Knopf „Alte Jarvis-Daten löschen“. Nach zweimaligem Tippen werden nur Schlüssel gelöscht, die mit „jarvis“ beginnen; Dashboard-Daten (z. B. btcjournal) bleiben unberührt. Danach wird sofort abgeglichen.

## v210 – Speicher-Schutz

Ist der Browser-Speicher voll, scheitert das Speichern von Zeichnungen, Layouts und Abgleich bisher stumm. Jetzt löscht Chartwerk in diesem Fall zuerst seine eigenen Zwischenspeicher (abrufbare Daten wie On-Chain-, COT- und ETF-Reihen) und versucht es erneut. Reicht das nicht, meldet der Abgleich „Browser-Speicher voll“. „Abgleich prüfen“ zeigt zusätzlich die Belegung des Speichers (auch durch andere Apps unter derselben Adresse), die größten Einträge und einen Schreibtest.

## v209 – Abgleich prüfen

Im Fenster für den GitHub-Abgleich gibt es den Knopf „Abgleich prüfen“. Er zeigt für den aktuellen Markt nebeneinander, welche Layouts mit wie vielen Zeichnungen auf diesem Gerät und im Gist liegen, dazu Version, Gist-Kennung, Dateigröße, Zeitpunkte und den letzten Fehler. So lässt sich erkennen, wo der Abgleich hängt.

## v208 – Layouts einzeln abgleichen

Der Abgleich zwischen Geräten (GitHub-Gist) hat die Layout-Liste bisher als Ganzes übernommen: Die zuletzt geänderte Liste gewann. Weil jedes Layout bei jeder Änderung an Indikatoren oder Zeiteinheit gespeichert wird, konnte z. B. der PC die auf dem Tablet neu angelegten Layouts (MO6, MO7) wieder aus der Liste werfen. Ihre Zeichnungen gingen dabei nicht verloren, waren aber auf dem anderen Gerät nicht zu sehen. Jetzt hat jedes Layout eine eigene Änderungszeit, gelöschte Layouts einen Grabstein: Neue Layouts beider Geräte bleiben erhalten, Umbenennungen und Einstellungen gewinnen je Layout, Gelöschtes bleibt gelöscht. Zeichnungen wurden schon vorher einzeln abgeglichen.

## Marktwetten (Kalshi)

Knopf „Marktwetten“ (alle Instrumente: Bitcoin, Ethereum, Solana, Zcash, Gold, Silber, Brent-Öl, EUR/USD – und künftige Kryptowährungen automatisch, soweit Kalshi Kursmärkte dafür hat): zeigt, was Händler auf der US-Prognosebörse Kalshi für den
Kurs zu festen Terminen einpreisen – nächste Stunde, heute/morgen, Woche, Monat, länger. Im Chart erscheint am
Termin eine senkrechte Spanne (80 %-Bereich, Punkt = Mitte), im Kasten zusätzlich die Chance „höher als jetzt“.
Kasten antippen klappt ihn ein und aus. Nur Anzeige. Blockiert der Browser den Abruf, im Kasten eine
Umweg-Adresse eintragen (z. B. ein kleiner Weiterleiter auf dem NAS).

## Quelle Kalshi / Polymarket

In den Kästen „Marktwetten“ und „Hoch/Tief-Wetten“ lässt sich unten die Quelle wählen: Kalshi, Polymarket oder beide. Bei „beide“ stehen die Werte untereinander; im Chart sind Kalshi-Spannen rosa, Polymarket-Spannen blau (leicht versetzt), Polymarket-Hoch/Tief-Linien gestrichelt. Polymarket-Daten kommen aus der öffentlichen Gamma-API, abgerufen über denselben Cloudflare-Weiterleiter.

## Hoch/Tief-Wetten (Kalshi)

Eigener Knopf „Hoch/Tief-Wetten“: Kalshi-Wetten darauf, ob der Kurs **bis** zum Termin **irgendwann** eine Marke
erreicht (Höchst- bzw. Tiefststand bis Tag/Woche/Monat/Jahr). Kasten rechts oben mit den Marken für 90 %, 50 % und
10 % Wahrscheinlichkeit; im Chart gepunktete Linie auf der 50:50-Marke bis zum Termin (grün = Hoch, rot = Tief).

## Gaps (Kurslücken)

Knopf „Gaps“: Binance handelt rund um die Uhr, die Börse nicht (Fr 17 Uhr bis So 18 Uhr New Yorker Zeit geschlossen,
also etwa Fr 23 bis So 24 Uhr deutscher Zeit). Mit eingeschaltetem Knopf werden die Wochenend-Kerzen weggelassen – dann
entsteht zwischen Freitagsschluss und Wochenstart die Lücke wie bei TradingView (bei Bitcoin & Co. die bekannte „CME-Lücke“).
Woche und Monat werden dafür aus Tageskerzen gebaut. Offene Lücken erscheinen als Zone (blau = Lücke nach oben,
orange = nach unten), teilweise gefüllte Lücken schrumpfen, geschlossene bleiben als umrandete Fläche „Gap ✓“ sichtbar (vom Entstehen bis zum Schließen). Der Kasten zeigt die
nächsten offenen Lücken mit Abstand zum Kurs und wie oft Lücken innerhalb von 1 Woche, 4 Wochen und 3 Monaten geschlossen
wurden (geschlossen = Kurs wieder auf dem Schluss vor der Lücke). Mindestgröße einstellbar. Feiertage werden nicht
berücksichtigt. Für die Statistik am besten den Zeitrahmen „Tag“ nehmen.

Schalter „Wende nach dem Schließen“ im Gaps-Kasten: wie oft der Kurs 1 W / 4 W / 3 M nach dem Schließen wieder auf der Seite
liegt, von der er in die Lücke kam (also an der Lücke gedreht hat) – im Vergleich zum Zufall (wie oft der Kurs nach derselben
Zeit überhaupt höher bzw. tiefer liegt). Im Chart ein Punkt am Schließ-Niveau: grün = nach 4 Wochen gewendet, rot = weitergelaufen.

## Divergenzen

Knopf **„Divergenzen“** (abschaltbar) und **„Div: RSI / MACD“**: Kurs macht ein höheres Hoch, der Indikator ein tieferes (▼ bärisch, rot) bzw. Kurs tieferes Tief, Indikator höheres (▲ bullisch, grün).
Wendepunkte mit 5 Kerzen links/rechts, Abstand 5–60 Kerzen, erst 5 Kerzen nach dem zweiten Punkt bestätigt (kein Blick in die Zukunft). RSI: bärisch nur ab 50 aufwärts, bullisch nur bis 50; MACD: über bzw. unter null.
Linien im Kurschart und im RSI- bzw. MACD-Fenster. Check in der Kopfzeile: wie oft der Kurs 10 Kerzen nach der Bestätigung in Richtung der Divergenz lag – verglichen mit der Grundrate aller Kerzen („sonst“) – und Ø Veränderung.

## Prognose-Test (v54)

Knopf **„Prognose-Test“** neben „Prognose“: prüft für den gewählten Markt und Zeitrahmen im Rückblick, ob die Prognose stimmt – an
bis zu 150 vergangenen Zeitpunkten, jeweils nur mit den Kursen bis dahin (λ und Trend-Länge aus der aktuellen Einstellung).
- **Ziel-Rechner:** vorhergesagte Chance für ±5/10/20/30/50 % in 1 Woche / 1 Monat / 3 Monaten / 1 Jahr gegen das, was wirklich
  passiert ist (Hoch/Tief der folgenden Kerzen). Rot = trat deutlich öfter ein (zu vorsichtig), grün = deutlich seltener (zu mutig).
  Dazu eine Kalibrierungstabelle („wenn die Prognose X % sagte, trat es so oft ein“) und der Vergleich für große Bewegungen (≥ 30 %).
- **Trichter:** Anteil der Schlusskurse nach 1 / 4 / 12 Kerzen innerhalb der 68 %- bzw. 95 %-Spanne.
- **Höher/Tiefer:** Richtung der nächsten Kerze gegen den Münzwurf.
- **Szenarien (v55):** vorhergesagte Anteile Bullisch / Seitwärts / Bärisch für die nächste Kerze gegen das Eingetretene, dazu wie oft der
  Kurs in der grünen bzw. roten Zone landete (ideal ≈ 80 %), und ob die lila Bestätigungslinien (Schluss über 20-Kerzen-Hoch / unter
  20-Kerzen-Tief) danach wirklich weiterlaufen – verglichen mit allen Kerzen, t ab 2,5.
- An Zufallskursen geprüft: vorhergesagt ≈ eingetreten (Ø 44 % / 43 %).

Knopf **„Gegenprobe ↑ alle Coins“** im Prognose-Test (v56): prüft die lila „Bestätigung ↑“ (erster Wochenschluss über dem 20-Wochen-Hoch)
an rund 50 Coins – Mehrertrag 4 und 12 Wochen danach gegenüber dem Durchschnitt desselben Coins, mit t-Wert, gesamt und ohne Bitcoin.

Seit v54 rechnet auch der **Trichter** mit der Rückkehr der Schwankung zum langjährigen Mittel (wie der Ziel-Rechner).

## Pi Cycle (alle Märkte) und Hash Ribbons (nur Bitcoin)

Zwei Schalter, standardmäßig aus. „Pi Cycle“ gibt es für alle Märkte, „Hash Ribbons“ nur für Bitcoin. Bei allen anderen Märkten wird Pi Cycle aus den Kerzen des Charts gerechnet (350 Tage = 50 Wochenkerzen; Gold & Co. auf Tag/Std. mit 5 Handelstagen je Woche) – am besten im Wochenchart ansehen. Beide rechnen immer auf **Tageswerten**, egal welcher Zeitrahmen
eingestellt ist, und werden auf die Kerzen übertragen (Wochenkerze = Wert am letzten Tag der Woche). Bekannte, öffentliche
Formeln, selbst nachgebaut – keine fremden Scripts.

- **„Pi Cycle“**: grüne Linie = 111-Tage-Schnitt, rote Linie = 2 × 350-Tage-Schnitt. Kreuzt die grüne über die rote →
  **▼ Pi-Top** (hat die Zyklushochs 2013, 2017 und 2021 recht genau getroffen). Gestrichelt der Boden-Teil:
  150-Tage-EMA (blau) fällt unter 0,745 × 471-Tage-Schnitt (lila) → **▲ Pi-Boden**. Legende: wie weit der 111er noch bis
  zum Top-Signal steigen müsste, ob der Kurs in der Boden-Zone ist, alle Signale mit dem weiteren Verlauf (2 Jahre).
- **„Hash Ribbons“**: 30- und 60-Tage-Schnitt der Bitcoin-Hashrate (vorher auf 7 Tage geglättet, weil die Tageswerte stark zufällig schwanken; Unterbrechungen unter 14 Tagen zählen zur selben Kapitulation, Kapitulationen unter 7 Tagen gar nicht). Liegt der 30er unter dem 60er, geben Miner auf
  (**orange Fläche „Kapitulation“**). Ist sie vorbei und liegt der 10-Tage-Schnitt des Kurses über dem 20er → **▲ Hash-Kauf**.
  Legende: aktueller Zustand, letztes Kaufsignal und wie oft der Kurs 1 Jahr nach einem Kaufsignal höher lag.

Daten: Kurse von Binance (Tageskerzen ab 08/2017), davor Tagespreis von blockchain.com; Hashrate immer von blockchain.com (bei Abruf-Fehler die zuletzt
geladene Reihe, bis 14 Tage alt); mempool.space nur als letzter Ausweg – dann steht „Ersatzquelle“ in der Legende, weil die Signale
etwas abweichen können. Blockiert der Browser den Abruf, geht er über dieselben Weiterleiter wie die Marktwetten. Alle 6 Stunden neu.
Nur Anzeige – mit 3–4 bzw. gut einem Dutzend Signalen zu wenige Fälle für die Edge-Prüfung.

## Kreuzungs-Test

Knopf **„Kreuzungs-Test“**: prüft an rund 50 Coins (Binance-Wochenkerzen), ob der Kurs an Kreuzungen von Zickzack und roter
Pi-Cycle-Linie (2 × 50-Wochen-Schnitt) häufiger dreht als anderswo. Kreuzung = Stelle, an der ein Zickzack-Schenkel die rote Linie
schneidet (erst ab Bestätigung des Schenkels bekannt). Berührung = Kurs fällt von oben bis an die Marke; Wende = danach innerhalb
von 52 Wochen 30 % über der Marke, bevor eine Woche 15 % darunter schließt. Vergleich: dieselbe Prüfung an Kreuzungen mit
Vergleichslinien (1,0 bis 3,0 × Schnitt statt 2,0) – an Zufallskursen geprüft, dort ohne Unterschied. Urteil ab z ≥ 2,5.

## Fib-Test

Knopf **„Fib-Test“** (bei den Spot-Knöpfen): rechnet die eingebaute ★-Fib-Regel mit den festen Einstellungen (Woche · Zickzack ·
Zyklus · Stopp 1,236 · 3 Wochen · ohne 200 T · Nach Boden wie bisher) für rund 50 Coins durch und vergleicht sie mit derselben Regel
mit verschobenen Marken (0,4/0,55/1,15 · 0,45/0,6/1,18 · 0,55/0,7/1,3 · 0,6/0,75/1,38 statt 0,5/0,65/1,236). Urteil über die
Log-Rendite je Trade (z ≥ 2,5 = belegt), dazu je Coin Strategie gegen Halten und größter Rückgang. Darüber eine Tabelle mit allen Spot-Regeln (Überverkauft, Trendfolge, Rücksetzer, Bewertung, ★ Fib) über dieselben Coins: Trades, Ø, t, Edge, Hälften, wie oft besser als Halten, Median-Ergebnis und Median-Rückgang. Sortiert nach t auf Log-Renditen aller Trades, auch der offenen (zum letzten Kurs bewertet). Grund: die bisherige Prüfung (Prozent-Renditen, nur abgeschlossene Trades) ist bei reinen Kaufregeln geschönt – an reinen Zufallskursen bekamen damit 4 von 5 Regeln „Edge ✓“. An Zufallskursen geprüft: kein
Scheinvorteil.

## 200-Tage-Linie

Schalter „MA 200 T“: Durchschnitt der letzten 200 Tage (bei Gold, Silber, Öl und Devisen 200 Handelstage), passend zum Zeitrahmen
umgerechnet – im Wochenchart z. B. 29 Wochen bei Krypto, 40 Wochen bei Gold. Die Legende zeigt den Wert und wie weit der Kurs
darüber oder darunter liegt. Auf 1 Std und 4 Std reichen die Daten oft nicht für die volle Länge.

## Vergleich alle Märkte

Knopf **„Vergleich alle Märkte“** (sichtbar, wenn MACD-Signale oder Divergenzen an sind): rechnet die aktuelle Einstellung (Zeiteinheit, MACD-TF, Signale, Ausstieg, Divergenzen) für jeden Markt durch und zeigt eine Tabelle –
bei „Gegensignal“ Anzahl, Ø je Signal, „Zusammen“ (alle Trades hintereinander), „Halten“ (einfach kaufen ab dem ersten Signal), bestes/schlechtestes; bei „Ziel/Stop“ Ziel/Stop und Trefferquote; Divergenzen mit Trefferquote gegen die Grundrate.
Kurse: Twelve Data (falls Schlüssel) bzw. Binance, bis 1000 Kerzen, 15 Minuten zwischengespeichert. Ohne Gebühren, nur Rückblick.

## Edge-Prüfung (wie beim Bot)

**Seit v50:** t wird auf Log-Renditen ln(1 + r) gerechnet, und der noch offene Trade zählt zum letzten Kurs mit (angezeigt wird
weiter der einfache Ø je Trade). Grund: Die frühere Rechnung (Prozent-Renditen, nur abgeschlossene Trades) war bei Kaufregeln
geschönt – an reinen Zufallskursen bekamen damit 4 von 5 Spot-Regeln „Edge ✓“ (t 2,7–6,6), mit der neuen Rechnung keine.

Alle Checks zeigen zusätzlich ein Urteil nach denselben Regeln wie beim Bot: jeder abgeschlossene Trade **nach 0,1 % Gebühr je
Ein- und Ausstieg**, mindestens **30 Trades** und **t ≥ 2,5** (t = Ø je Trade geteilt durch Streuung/√Anzahl – wie deutlich der
Durchschnitt über null liegt). Anzeige: **Edge ✓** (belegt), **kein Beleg** bzw. ✗, **zu wenige Trades**.
- EMA-Kasten: Ø je Trade und Edge-Prüfung.
- MACD-Signale: bei „Ziel/Stop“ zählen auch Trades, die vor Ziel oder Stop durch ein neues Signal beendet wurden (Ausstieg zum
  Schlusskurs) – die Trefferquote „Ziel / Stop“ allein wäre geschönt. Gewinnschwelle bei Ziel 3 / Stop 2 ATR: 40 %.
- Divergenzen: als Trade gelesen (Einstieg bei Bestätigung, Ausstieg 10 Kerzen später), dazu Ø-Veränderung im Vergleich zur Grundrate.
- Vergleich alle Märkte: Spalte „Edge“, Spalte „1. | 2. Hälfte“ (t-Wert getrennt für die ältere und die neuere Hälfte der
  Kerzen – eine echte Edge sollte in beiden bestehen) und Zeile „Alle zusammen“ (Trades aller Märkte gemeinsam geprüft).
  Der Vergleich lädt je Markt bis zu 5000 Kerzen.

## Strategie-Suche

Im Fenster „Vergleich alle Märkte“ spielt **„Alle Strategien durchspielen“** 48 Varianten durch: Chart 1 Std / 4 Std / Tag /
Woche × MACD auf Chart- oder nächsthöherem Zeitrahmen × Signale alle / mit Trend / Nulllinie × Ausstieg Ziel/Stop / Gegensignal,
jeweils mit den Trades aller Märkte zusammen, nach Gebühren, sortiert nach t. „robust ✓“ nur, wenn Gesamt und beide Hälften die
Edge-Prüfung bestehen. Eine Zeile antippen stellt die Variante im Chart ein. Dauert etwa 1–2 Minuten (Twelve Data höchstens
alle 10 Sekunden abgefragt, Gratis-Limit 8/Min.).

**Seit v52:** Spot-Regel „Trendfolge“ mit Notbremse 2 × ATR – damit identisch mit der getesteten Kaufregel „Tag · Chart · Nulllinie · Gegensignal“ (nur Käufe: t 3,4 an BTC/ETH/SOL/ZEC, Gegenprobe an 16 anderen Kryptos t 3,1, neuere Hälfte schwächer). Nutzen: Zeitrahmen **Tag**, „Spot“ an, „Spot: Trendfolge“.

Seit v51 zeigt die Strategie-Suche zusätzlich **„nur Kauf“**: t-Wert, Hälften, Anzahl und Ø nur der LONG-Trades – ob die Variante auch ohne Shorts (für eigene Käufe) einen Vorteil hätte.

## Spot-Strategie (nur Kaufen und Verkaufen)

**Strategie-Knöpfe (v53)** vorn in der Leiste: **„★ Fib“** (grüne LED) stellt deine Fib-Strategie mit einem Tipp ein (Woche · Spot ★ Fib ·
Zickzack · Zyklus · Stopp 1,236 · 3 Wochen · Nach Boden A · ohne 200 T · ohne Staffel), **„MACD-Kauf“** (blaue LED) die getestete
MACD-Kaufregel (Tag · Spot Trendfolge · MACD-Fenster an · ohne Staffel). Beide schalten „MACD-Signale“ (mit Shorts) aus. Die LED leuchtet,
solange alles genau so eingestellt ist; wird etwas verstellt, geht sie aus.

Knopf **„Spot“** (für eigene Käufe, keine Shorts) zeigt KAUF- und VERKAUF-Schilder im Chart, **„Spot: …“** wählt die Regel:
- **Überverkauft:** Kauf, wenn RSI 14 von unter 30 wieder darüber dreht; Verkauf, wenn er von über 70 wieder darunter dreht.
- **Trendfolge:** Kauf, wenn die MACD-Linie über null kreuzt; Verkauf, wenn sie unter null kreuzt.
- **Rücksetzer:** nur über EMA 200 (EMA 50 über EMA 200): Kauf, wenn RSI von unter 40 wieder darüber dreht; Verkauf bei RSI von über 70
  nach unten oder Schluss unter EMA 200.
- **Zyklus** (nur Bitcoin): Kauf ab dem Tief-Fenster des Halving-Zyklus, wenn RSI von unter 40 wieder darüber dreht; Verkauf nur im
  Hoch-Fenster (bei RSI von über 70 nach unten, spätestens am Fensterende), dazwischen halten. Nur zwei vollständige Zyklen in den
  Daten – Orientierung, kein Beleg.
- **Bewertung:** Mayer-Multiple (Kurs ÷ Durchschnitt 200 Tage) im Vergleich zu seinen eigenen Werten der letzten bis zu 4 Jahre:
  Kauf, wenn es zu den tiefsten 10 % gehört und wieder steigt; Verkauf bei den höchsten 5 %, wenn es wieder fällt. Passt sich an
  schwächer werdende Zyklen an, für alle Märkte (am besten Tag oder Woche).
- **★ Fib (eigene Strategie):** die eigene Fib-Methode des Nutzers als Regel. Fib vom Hoch zum ersten großen Tief danach, gültig bis
  zum nächsten Fib (gestrichelt im Chart: Fib 0, Fib 1, 0,5, 0,65 von unten, 1,236). **Fallen:** Verkauf beim Abverkauf unter die 0,5
  (nachdem der Kurs darüber war), wenn die erste Erholung unter der 0,5 scheitert oder die 1,236 bricht. **Steigen:** Kauf, wenn der
  Kurs nach einem Rutsch unter das erste Tief wieder darüber schließt (KAUF · Boden) oder 4 Wochen über der 0,65 schließt
  (KAUF · bestätigt). Hoch und Tief sucht ein Zickzack ohne Blick in die Zukunft, Schwelle 3,5 × Wochen-Schwankung (12–45 %).
  Schalter „Fib-Boden: nur über 200 T“: der Boden-Kauf zählt erst, wenn der Kurs zusätzlich über der 200-Tage-Linie schließt.
  Schalter „Nach Boden“ (Vergleich, Standard „wie bisher“): A = nach einem Boden-Kauf wird der 0,5-Verkauf erst nach einem Schluss über der 0,65 scharf; B = bis zur 0,65 nur verkaufen, wenn Fib 1 bricht; C = nach einem 0,5-Verkauf wieder kaufen, sobald der Kurs über der 0,5 schließt. Der Spot-Check zeigt alle vier Varianten untereinander. Linie „1,236 ↑“ = gleiche Ausdehnung über Fib 0, nur Anzeige.
  Schalter „Fibs: Zickzack / meine“: statt des Zickzacks rechnet die Regel mit den selbst gezogenen Fibonacci-Zeichnungen dieses
  Marktes (Hoch vor Tief); jeder gilt ab der Kerze nach seinem Tief. Im Rückblick geschönt (nachträglich gezogen), für den aktuellen
  Plan aber genau richtig. Der Zickzack verlangt nach dem ersten Tief eine Erholung von mindestens 15 % (Gold 2026: 3.944 statt 4.404).
  Schalter „Fib-Größe: Zyklus / Chart“: Zyklus (Standard) = nur große Bewegungen, Schwelle nach Wochen-Schwankung, Fristen in Wochen –
  im Tageschart dieselben Fibs wie im Wochenchart. Chart = eigene, kleinere Fibs je Zeitrahmen (Schwelle 3,5 × Tages-Schwankung,
  4–45 %), Fristen in Kerzen – mehr Fibs und mehr Trades, eher Swing-Trading.
  Schalter „Stopp-Linie: 1,236 / 1,618“: verkauft wird beim Bruch der 1,236 (Standard) oder erst der 1,618 – mehr Luft für
  stärker schwankende Charts wie den Tageschart.
  Schalter „Fib-Stopp: 1 / 2 / 3 / 4 Wochen“ (Standard 3 Wochen): verkauft wird erst nach so vielen Wochenschlüssen in Folge unter der 1,236 –
  ein knapper einzelner Schluss darunter ist oft nur ein Test der Marke (Gold Nov. 2026: 3.533 unter 3.554, Woche darauf 3.654).

**„Staffel“** (Schalter, gilt für alle Spot-Regeln): beim Kaufsignal nur 1/3 kaufen, je 1/3 per Limit bei −15 % und −30 % unter dem
ersten Kaufkurs nachkaufen (Schild NACHKAUF), verkauft wird alles. Dritte Stufe „Rest bei +10 %“: nicht gekaufte Teile werden
gekauft, sobald der Kurs 10 % über dem ersten Kauf schließt (Schild REST) – damit bleibt bei sofortigem Anstieg kein Geld liegen. Legende zeigt gekaufte Teile und Ø-Einstandspreis.

**„Spot-Check“** vergleicht alle Regeln für den aktuellen Markt und Zeitrahmen mit „einfach halten“ (Rendite, Zeit im Markt, größter
Rückgang, Edge-Prüfung nach Gebühren). Zeile antippen stellt die Regel ein.

## Handy

Die Legende oben im Chart ist auf dem Handy kompakt (Kurs, EMA, MACD-Signal mit Edge-Urteil, letzte Divergenz);
„Details ▸“ klappt alle Angaben auf (Einstellung je Gerät). Indikatoren und ihre Einstellungen (Signale, Ausstieg, TF, Zahnräder,
Vergleich) stecken auf dem Handy im Menü **„Indikatoren ▾“** in der Legende, der Zeitrahmen unter **„Tag ▾“** – so bleibt
mehr Platz für den Chart.

## PC

Der Kurs steht oben neben den Märkten, alle Indikator-Knöpfe sind sichtbar (sie brechen in eine zweite Zeile um, statt seitlich
zu scrollen). Auf niedrigen Bildschirmen (z. B. 1366 × 768) ist die Werkzeugleiste etwas kleiner, damit alles ohne Scrollen passt.
Tastenkürzel: **1–5** Zeitrahmen (1 Std bis Monat), **← →** verschieben (mit Umschalt größere Schritte), **+ −** bzw. **↑ ↓** zoomen,
**R** Ansicht zurücksetzen, **F** Vollbild, **D** Legende mit/ohne Details, **Entf** Auswahl löschen, **Strg+Z** rückgängig.

## Zeichenleiste

Die Werkzeuge stecken in Gruppen (Zeiger, Linien, Fibonacci, Formen, „⋯“ Weitere): antippen wählt das zuletzt benutzte
Werkzeug der Gruppe, nochmal antippen oder lange drücken klappt die Gruppe aus. Am PC und Tablet nur noch eine schmale
Spalte, am Handy eine kurze Leiste unten. Beim Fib-Fächer lassen sich die Werte der Ebenen frei eintragen (z. B. 0,786).

## Einstellungen für alle Märkte

Im Layout-Fenster („Standard“ oben rechts): Häkchen **„Indikatoren & Zeiteinheit für alle Märkte gleich“** – beim Marktwechsel werden die aktuellen Indikatoren (RSI, MACD, Signale, Zickzack, MA …) und die Zeiteinheit mitgenommen; Zeichnungen bleiben je Markt. Knopf **„Jetzt auf alle Märkte übertragen“** für eine einmalige Übernahme. Einstellung gilt je Gerät.

## RSI, MACD und MACD-Signale (Fenster unter dem Chart)

Drei Knöpfe, jeder einzeln abschaltbar (auch im Objektbaum, in „Indikatoren ▾“ und in Layouts gespeichert):
- **RSI** – Ultimate RSI (Länge 14, Glättung TMA, Signal EMA 14) mit Zonen 80 / 50 / 20, über 50 grün, unter 50 rot gefüllt.
- **MACD** – 12/26/9, Linie grün über / rot unter der Signallinie, Histogramm 4-farbig (steigend/fallend über/unter null).
  Knopf „TF“: wie Chart oder **nächsthöherer Zeitrahmen** (z. B. Woche auf dem Tageschart); der laufende Abschnitt wird mit dem aktuellen Kurs gerechnet.
- **MACD-Signale** – BUY/SELL im Chart bei MACD-Kreuzung (aus demselben MACD wie im Fenster, also auch im höheren Zeitrahmen, wenn „TF“ umgestellt ist); im höheren Zeitrahmen zählen nur abgeschlossene Kerzen (Signal erst nach Monats- bzw. Wochenschluss, kein Hin und Her innerhalb des Monats), aktuelle Position mit Einstieg,
  Ziel (3× ATR 14) und Stop (2× ATR 14, ATR im Zeitrahmen des Signals) als Linien, in der Kopfzeile MACD über/unter 0, Schwung steigt/fällt, letztes Signal mit Ziel/Stop in % und ein Check (wie oft Ziel vor Stop).
  Knopf „Ausstieg“: Ziel/Stop (wie oben) oder **Gegensignal** – Position halten bis zur Kreuzung in die andere Richtung (Ausstieg ohne Filter, auch wenn daraus kein neuer Einstieg wird; im Chart „EXIT ±x %“ bzw. „STOP“), Stop bleibt als Notbremse;
  der Check zeigt dann Anzahl, Ø Gewinn/Verlust je Signal in %, bestes und schlechtestes (offene Position zum aktuellen Kurs mitgezählt, ohne Gebühren).
  Knopf „Signale“: alle Kreuzungen / mit Trend (BUY nur bei MACD über null, SELL nur unter null; Wackler mit kleinem Histogramm davor zählen nicht) / nur Nulllinien-Durchgänge (wenigste Signale).
Nachgerechnet nach den bekannten Formeln, angelehnt an die TradingView-Indikatoren von LuxAlgo, ChrisMoody und blackcat (kein Originalcode).

## Vollbild

Im Vollbild ist die Knopfleiste ausgeblendet. Oben im Chart neben Instrument und Zeitrahmen gibt es dann „Indikatoren ▾“: eine Liste aller Indikatoren zum An- und Ausschalten (Häkchen = an). Die Liste bleibt offen, bis man daneben tippt.

## Einrichten auf GitHub Pages

1. Auf github.com ein neues Repository anlegen, Name `chartwerk`, Sichtbarkeit **Public**.
2. Im Repository „Add file → Upload files“ und alle Dateien aus diesem Ordner hochladen
   (nicht den Ordner selbst, sondern seinen Inhalt). „Commit changes“.
3. „Settings → Pages“: unter „Branch“ `main` und `/ (root)` wählen, „Save“.
4. Nach ein bis zwei Minuten läuft die App unter `https://DEIN-NAME.github.io/chartwerk/`.

## Installieren

- Android: Adresse in Chrome öffnen, Menü (⋮) → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.
- PC: Adresse in Chrome oder Edge öffnen, in der Adressleiste auf das Installieren-Symbol klicken.

## Abgleich zwischen Handy und PC

1. github.com → Profilbild → Settings → Developer settings → Personal access tokens → Tokens (classic)
   → „Generate new token (classic)“.
2. Name z. B. `Chartwerk`, Ablauf nach Wunsch, **nur** das Häkchen bei `gist` setzen, erstellen und den Schlüssel kopieren.
3. In Chartwerk: Backup-Symbol (Pfeil nach unten) → Schlüssel einfügen → „Verbinden“.
4. Auf dem zweiten Gerät denselben Schlüssel eintragen. Ab dann gleicht die App automatisch ab.

Der Schlüssel bleibt nur auf deinen Geräten. Die Zeichnungen liegen in einem geheimen Gist in deinem GitHub-Konto.
Abgeglichen werden Zeichnungen, Layouts und Einstellungen – auch RSI/MACD/Signale, die Spot-Regel mit allen Schaltern
(Staffel, Fibs, Fib-Größe, Stopp-Linie, Fib-Stopp, Fib-Boden, Nach Boden), die übrigen Indikator-Schalter (EMA, Zonen, Trend, Szenarien,
Prognose, Marktwetten, Liquidationen, Hoch/Tief-Wetten, Gaps, Zyklus), die eigene EMA-Strategie je Markt und „für alle Märkte gleich“. Es gilt jeweils die zuletzt geänderte Einstellung.

## Silber

Für Echtzeitkurse bei Silber einen kostenlosen Schlüssel von twelvedata.com im Datenquellen-Fenster
(Knopf „Live“/„Simuliert“ über dem Chart) eintragen.

## Updates

Neue Version von `index.html` im Repository hochladen und ersetzen. Die App holt sie sich beim nächsten Start.
Die Versionsnummer steht klein neben „Chartwerk“ (antippen zeigt Version und Stand). Bei jeder Änderung `VERSION` in
`index.html` und den Cache-Namen `chartwerk-vNN` in `sw.js` auf dieselbe Zahl hochzählen – so sieht man nach dem Neuladen sofort,
ob die neue Version läuft.

## Anordnung wie TradingView am Handy (v57)
- Unten: **Stift** (kurz: Zeichenleiste rechts am Chart ein/aus, lang: alle Werkzeuge), **Alle Werkzeuge** (Raster), **Objektbaum**, danach Magnet, Alle sperren, Ausblenden, Farben, Rückgängig.
- Rechts am Chart: schwebende Leiste mit den Lieblingswerkzeugen (Auswählen + Favoriten, ⋮ öffnet alle Werkzeuge). Am Griff oben frei verschiebbar (`chartwerk:favpos`), doppelt tippen = zurück nach rechts (v59).
- Menü „Zeichnungen“ mit Reitern Favoriten / Linien / Fibonacci / Formen / Tools; ★ legt ein Werkzeug in die Leiste (seit v61 auch die Tools wie Magnet, Ausblenden, Rückgängig) (`chartwerk:fav`, `chartwerk:favon`, `chartwerk:drtab`).
- Gilt auf Handy und allen Touch-Geräten (v58); PC mit Maus unverändert.
- Linke Leiste einklappbar (v60): Knopf „Leiste einklappen“ ganz unten, aufklappen über die Lasche am linken Chartrand (`chartwerk:navoff`).
- Handy kompakter (v62): Kurs und Knöpfe in einer scrollbaren Zeile, flachere Kopf-, Knopf- und Werkzeugleisten, kleine Fußzeile → rund 80 px mehr Chart.

## Watchlist (v63)
- Knopf ☰ oben neben „Layouts“: alle Märkte mit Kurs und 24-Std-Änderung (Binance, Gold = PAXG, Silber/Öl = Futures), alle 30 s aktualisiert. Antippen öffnet den Chart.
- Eigene Coins hinzufügen (Kürzel, z. B. XRP → Binance XRP/USDT, wird geprüft) und mit ✕ entfernen (`chartwerk:wlx`). Eigene Coins stehen nicht in der Kopfleiste und laufen nicht in „Vergleich alle Märkte“ / Strategie-Suche mit, damit die bisherigen Tests vergleichbar bleiben. Erreichbar auch über das Markt-Menü in der Legende.

## Momentum-Test und Funding-Test (v64, in v65 wieder entfernt)
- Beide Tests liefen einmal mit echten Daten (03.12.), keins der Signale belegt. Ergebnisse in den Projekt-Notizen; Knöpfe und Code in v65 entfernt, damit die Knopfleiste übersichtlich bleibt (Code im Git-Verlauf, Commit 170529f).

## MA 100 T (v66)
- Schalter „MA 100 T“ (blau, ab v68) neben „MA 200 T“: Durchschnitt der letzten 100 Tage (Gold: 100 Handelstage), je Zeitrahmen umgerechnet. Legende mit Abstand Kurs zur Linie. Standard aus; wird mit Layouts und Geräte-Abgleich gespeichert.

## Preisachse mit dem Mausrad zoomen (v69)
- Mausrad über der Preisachse rechts zoomt nur die Preis-Skala (wie TradingView), um den Preis unter der Maus. Hoch = strecken, runter = stauchen. „Auto“ stellt die automatische Skala wieder her. Im Chart selbst zoomt das Mausrad weiter die Zeitachse.

## CSV-Export (v71)
- Knopf „CSV“ in Fib-/Kreuzungs-Test, Prognose-Test, Spot-Check und Vergleich alle Märkte: Überschrift, alle Texte (eine Zeile je Absatz-Zeile) und alle Tabellen in Reihenfolge; Semikolon, UTF-8 mit BOM (Excel). Am Handy über „Teilen“, sonst Download.

## MACD-Kauf nachprüfen (v72)
- Knopf „MACD-Kauf nachprüfen“ im Fenster „Vergleich alle Märkte“ (neben „Alle Strategien durchspielen“): Regel wie gefunden (Tag, MACD 12/26, Kauf bei MACD-Linie über 0, Verkauf unter 0, nur Käufe, 0,1 % Gebühr, keine Notbremse) an 54 Coins. Ertrag je Kalenderwoche über die Coins gemittelt, t über die Wochen (Hälften); dazu „Timing gegen Halten“ (gegen gleich hohen Dauer-Anteil) und zum Vergleich die alte Zählung über alle Trades. Gruppen: nur BTC, BTC/ETH/SOL/ZEC, 50 andere, alle. Zufallstest mit gemeinsam laufenden Coins: Wochen-t ruhig, alte Zählung bis −6,5.

## Aufgeräumt: „Weitere ▾“ (v73)
- Unter „Weitere ▾“ (aufklappbar, gemerkt in `chartwerk:more`, am Handy unten im Menü „Indikatoren“): MA 20/50, EMA 12 (+ Einstellungen), RSI, Divergenzen (+ Div-Quelle), Pi Cycle, Hash Ribbons, Marktwetten und alle Tests (Kreuzungs-, Fib-, Prognose-Test, Spot-Check, Vergleich alle Märkte). Vorne bleiben u. a. ★ Fib, MACD-Kauf, MA 100/200 T, Zickzack, MACD, Prognose, Trend, Zonen, Szenarien, Gaps, Liquidationen, Zyklus, Hoch/Tief-Wetten, Spot. Am Knopf steht, wie viele versteckte Anzeigen noch eingeschaltet sind.

## ★ Fib: Tag gegen Woche, Stopp 1,236 gegen 1,618 (v74)
- Knopf „Tag gegen Woche“ im Fib-Test-Fenster: ★ Fib mit den Einstellungen des Strategie-Knopfs (Zickzack, Zyklus, 3 Wochen, Nach Boden A) in vier Fassungen – Woche 1,236 (Grundlage), Woche 1,618, Tag 1,236, Tag 1,618 – an 54 Coins im gemeinsamen Zeitraum. Je Fassung: besser als Grundlage / Rückgang kleiner (Anzahl Coins), Trades, t Woche für Woche (über die Coins gemittelt) mit Hälften, BTC einzeln; dazu Tabelle je Coin. Zufallstest (Tag und Woche aus denselben Zufallskursen) ruhig.
- v75: fünfte Fassung „Kauf Tag · Verkauf Woche (1,236)“ – Kaufsignale aus dem Tageschart, Verkaufssignale aus dem Wochenchart (am letzten Tag der Woche). Zufallstest ruhig.

## Regel-Zonen (v76)
- Schalter „Regel-Zonen“ (neben „Zonen“): Hintergrund grün, solange die ★ Fib-Regel (mit den eingestellten Spot-Schaltern) investiert war; für den laufenden Fib drei Preisbereiche ab dessen Beginn: KAUF · Wochenschluss über Fib 1 (Zone Fib 1 bis 0,5), KAUF bestätigt · 4 Wochen über 0,65 (Zone 0,65 bis Fib 0), VERKAUF · N Wochenschlüsse unter der Stopp-Linie (rote Zone darunter). Hinweis, ob du gerade investiert bist. Gilt unabhängig vom Spot-Schalter; gespeichert in `chartwerk:rz`, Layouts und Geräte-Abgleich.
- v77: Knopf heißt jetzt „Varianten vergleichen“; sechste Fassung „Woche · 1,236 + Wiederkauf über 1,236“ – nach einem Stopp-Verkauf wieder kaufen, sobald ein Wochenschluss zurück über der Stopp-Linie liegt (nur Test, Schalter `spRB`). Zufallstest ruhig.
- v78: Fassungen „Top-Verkauf A“ (Wochenhoch über 1,236 ↑, Schluss darunter, solange nicht per Schluss durchbrochen → Verkauf; nach Durchbruch halten) und „Top-Verkauf B“ (zusätzlich Verkauf beim Rückfall unter 1,236 ↑ nach Durchbruch). Nach Top-Verkauf kein Rückkauf über „bestätigt“, erst Boden-Kauf oder neuer Fib. Nur Test (`spTP`). Zufallstest ruhig.
- v79: Regel-Zonen zeigen zusätzlich die blaue GEWINNZONE an der 1,236 ↑ (Fib 0 + 0,236 × Spanne), nur Hinweis: Rückfall darunter = Teilgewinn erwägen. Keine Handelsregel (Top-Verkauf B senkte Rückgänge bei 28 von 54 Coins, brachte aber keinen Mehrertrag).
- v80: blaue Zone an der 1,236 ↑ auch für die früheren Fibs (über den Zeitraum, in dem der Fib galt) – zeigt das Muster über die Zyklen (2024: Seitwärts unter 77.577, dann Durchbruch; 2025: Seitwärts um 109.588–117.867, Durchbruch bis 126.200, Rückfall = Top).
- v82: Knopf „Nur Wertspeicher“ im Fib-Test: dieselben Fassungen nur für Bitcoin und Gold (Gold mit Twelve Data als XAU/USD, sonst PAXG; Gold mit 5 Handelstagen), je Markt Ergebnis, größter Rückgang, Halten und alle Trades (Kauf → Verkauf, Ergebnis, Grund). Kein t (nur zwei Märkte).
- v83: Wertspeicher-Test zeigt auch Trades, die vor dem gemeinsamen Zeitraum gekauft wurden (Gold 2008–2011 fehlte in der Liste, war aber im Ergebnis).
- v84: Neue Fassungen im Variantenvergleich und bei „Nur Wertspeicher“: Kauf an der 1,236 (Tief berührt die Linie, einmal je Fib), Stopp an der 1,618 – im Wochen- und im Tageschart.
- v85: Regel-Zonen: Zähler in der VERKAUF-Zone („Schlüsse darunter: n von 3“, laufende Kerze extra). Wertspeicher-Test: Spalten „aus Trades vor Steuer“, „nach Steuer (30 %)“ (Privatanleger DE, Gewinne bis 1 Jahr Haltedauer versteuert, Verlustverrechnung, danach steuerfrei) und Zahl der unter 1 Jahr verkauften Trades.
- v86: Schalter „Tage H/T“ (auch im Indikator-Menü): gestrichelte Linien Hoch → Tief (rot) und Tief → Hoch (grün) mit Tagen und Prozent, aus den ★ Fib-Zyklen (Hoch = Fib-Hoch, Tief = tiefstes Tief bis zum nächsten Fib); unten rechts Ø Tage beider Richtungen und Tage seit dem letzten Wendepunkt.
- v87: „Tage H/T“ zeigt beim letzten Fib auch ein neues Hoch, das noch keinen eigenen Fib hat (z. B. ZEC 1.698), und das bisherige Tief danach.
- v88: Zusatzschalter „H/T: alle / ab 30 % / ab 50 %“ (nur sichtbar mit „Tage H/T“): fasst kleine Zwischenbewegungen zusammen, Durchschnitte dann nur über große Bewegungen.
- v89: „Tage H/T“ mit Filter ab 30/50 %: Abschnitte innerhalb jeder großen Bewegung (feiner Zickzack ab halber Schwelle), z. B. „Abstieg 2 · −27 % · 95 T“; Zahl der Abstiege/Anstiege je großer Bewegung in der Beschriftung und unten rechts.
- v90: Neue Fassung „Top C“ im Variantenvergleich und bei „Nur Wertspeicher“: Hoch über das alte Hoch (Fib 0 = 100 %), Wochenschluss wieder darunter → Verkauf (Doppel-Top wie 2021).
- v91: Neue Fassung „Hälfte an der 1,236 ↑“: erste Berührung der 1,236 ↑ während eines Trades → Hälfte zum Linienpreis verkaufen, Rest nach der Regel; in der Trade-Liste mit Datum und Preis.
- v92: Knopf „Nachfrage“ (auch unter „Weitere“): ETF-Flüsse der US-Bitcoin-ETFs (SoSoValue, eigener Schlüssel `chartwerk:soso`, Speicher `chartwerk:etf` wächst weiter) und Coinbase-Aufschlag aus Tageskerzen seit 2017; Tabelle der letzten 30 Tage und „Vorlauf prüfen“ (Woche für Woche: läuft die Spur dem Kurs voraus oder folgt sie?); CSV.
- v93: Nachfrage: USDT-Kurs in Dollar (Coinbase USDT-USD) aus dem Coinbase-Aufschlag herausgerechnet, fehlerhafte Tage (über ±3 %) weggelassen; Schlüssel-Eingabe während eines Abrufs wird nachgeholt.
- v94: Nachfrage: Knopf „Speichern“ neben dem SoSoValue-Schlüssel (am Handy löste das Verlassen des Feldes nicht zuverlässig aus).
- v95: Nachfrage lädt einmalig die ganze ETF-Geschichte seit 11.01.2024 (TFTC data.json, direkt oder über den eigenen Cloudflare-Worker, Version 3) und ergänzt fehlende Tage.
- v96: Nachfrage-Fenster: Knopf „Gold ↔ Bitcoin“ – Korrelation der Wochenerträge (gesamt, gleitend 52 Wochen, je Jahr) und Vorlauf in Blöcken von 1/4/12/26 Wochen in beide Richtungen (ohne Überlappung, t und Hälften).
- v97: Nachfrage-Fenster: Knopf „Dollar-Index“ – US-Dollar-Index (Twelve Data DXY, sonst Kehrwert von EUR/USD) gegen Bitcoin und gegen Gold, gleicher Paar-Test wie „Gold ↔ Bitcoin“.
- v98: Knopfleisten in den Fenstern brechen in die nächste Zeile um, statt sich zu überlappen (Nachfrage-Fenster am Handy).
- v99: Nachfrage: „Vorlauf prüfen“, „Gold ↔ Bitcoin“ und „Dollar-Index“ warten, bis ein laufender Abruf fertig ist (vorher taten sie dann still nichts).
- v100: Nachfrage: Testergebnisse stehen oben (unter der Statuszeile, vor der Tagestabelle), das Fenster scrollt beim Tippen dorthin.
- v101: Nachfrage: Testergebnisse direkt über den Knöpfen (dort, wo man getippt hat).
- v102: Nachfrage: Knopf „Rückenwind“ – vorher festgelegte Kombination Dollar fällt + ETF-Zufluss (Rückenwind) bzw. Dollar steigt + ETF-Abfluss (Gegenwind), Bitcoin-Ertrag der nächsten 1 und 4 Wochen gegen alle übrigen Wochen (Welch-t, Hälften, 4 Wochen mit n/4).
- v103: Richtungs-Ampel (Knopf „Richtung“ und im Nachfrage-Fenster): Chance, dass Bitcoin in 4 Wochen höher steht, aus fünf vorher festgelegten Hinweisen (MACD über Signal, Ausbruch über 20-Wochen-Hoch, Momentum 4 W, Dollar 4 W, ETF-Flüsse 4 W) per logistischer Regression; Rückprüfung nur mit Daten von davor (Brier gegen Grundrate, Hälften, Trefferkurve).
- v104: Nachfrage-Fenster: Test „200 W + RSI“ – bullische RSI-Divergenz (Woche) unter bzw. über der 200-Wochen-Linie und erster Wochenschluss unter der Linie; alle Coins mit mind. 230 Wochen und Gold; Mehrertrag nach 4/12/26 Wochen, je Monat gemittelt; Stand BTC/Gold. Nur Test, keine Änderung an Regeln oder Anzeige.
- v105: Knopf „Kerzen: normal / Heikin Ashi / Glatt“ (nur Anzeige, ▲▼ beim Farbwechsel; Glatt = Heikin Ashi aus EMA-5-geglätteten Kursen, eigene Variante nach der Idee „Arithmetic Candlesticks“) und Test „Glatte Kerzen“ im Nachfrage-Fenster (drinnen bei grüner, draußen bei roter Wochenkerze; gegen Halten und gegen ★ Fib, alle Coins und Gold).
- v106: „Nur Wertspeicher“ zeigt zusätzlich Heikin Ashi und Glatte Kerzen (grün kaufen, rot raus, Wochenschluss) mit allen Trades und Ergebnis nach Steuer neben der ★ Fib-Regel.
- v107: Schalter „Kerzen-Regel“ (eigene Regel für neues Kapital, getrennt von ★ Fib): grüne Heikin-Ashi- bzw. glatte Kerze = drinnen, rote = draußen; Zonen hinterlegt, KAUF/VERKAUF mit Ergebnis, Kopfzeile mit Stand und der Schwelle für den Schluss der laufenden Kerze (gestrichelte Linie). Kerzenart über „Kerzen“ (normal = Glatt).
- v108: Kerzen-Regel: Schwelle für den laufenden Schluss korrekt gesucht (ein Schluss über dem Hoch hebt das Hoch mit an); ist sie unrealistisch weit weg (über ±35 %), steht „Kauf/Verkauf in dieser Kerze unwahrscheinlich“ statt einer Linie.
- v109: Aufgeräumt – vorne nur noch ★ Fib, MACD-Kauf, MA 200 T, Zickzack, Liquidationen, Zyklus, Kerzen, Kerzen-Regel, Trend, Zonen, Regel-Zonen, Tage H/T, Nachfrage, Szenarien, Hoch/Tief-Wetten, Spot, Gaps; alles andere (MA 20/50, MA 100 T, EMA, Prognose, RSI, MACD, MACD-Signale, Divergenzen, Pi Cycle, Hash Ribbons, Marktwetten, Tests, Richtung, Spot-Einstellungen) unter „Weitere ▾“. Nichts gelöscht.
- v110: Schalter „Hintergrund“: farbige Hintergründe von Regel-Zonen (investiert) und Kerzen-Regel (drinnen/draußen) ein- und ausblenden; Linien, Marken und Texte bleiben.
- v111: Statuszeile der Kerzen-Regel weicht der rechten Werkzeugleiste aus und bricht bei Platzmangel in zwei Zeilen um
- v112: Nachfrage → „Bärenmärkte“: alle Bitcoin-Bärenmärkte seit 2011 (Tagesschlüsse) mit Verlauf (Schwünge ab 30 %), Dauer und Übertrag auf den jetzigen Fall
- v113: „Bärenmärkte“ gilt für den gewählten Markt – Bitcoin mit Tagesschlüssen seit 2010 (Schwelle 75 %), Gold/Silber/Öl/EUR mit Wochenschlüssen (Schwelle 25 %, Schwünge ab 10 %), andere Coins 75 %
- v114: Bärenmärkte – Marktwahl direkt im Ergebnis (Bitcoin, Gold, Silber, Ethereum), ohne oben den Markt zu wechseln
- v115: Bärenmärkte – Sonderfälle über 10 Jahre (Gold 1980–99) bleiben in der Liste, zählen aber nicht zum Maßstab
- v116: Bärenmärkte – Kauf-Test für neues Kapital: 3 Stufen unter dem Hoch (BTC −70/−77/−81 %, Gold −33/−39/−45 %) plus Rest bei Bestätigung (★ Fib-Kauf bzw. Kerzen-Regel, erst nachdem Stufe 1 erreicht ist) gegen „alles bei Bestätigung“; Ø-Einstand über dem Tief und Ergebnis nach 2 Jahren
- v117: Schalter „Kauf-Stufen“ – 3 Stufen unter dem Rekordhoch (BTC −70/−77/−81 %, Gold −33/−39/−45 %) als Linien mit ✓, Marken „Stufe n“ und „REST ▲“ (erste grüne Glatt-Kerze nach Stufe 1) in allen Bärenmärkten, Statuszeile
- v118: Strategie-Knopf „Neues Kapital“ (gelbe LED) stellt mit einem Tipp Woche · Kerzen: Glatt · Kerzen-Regel · Kauf-Stufen ein
- v119: Kerzen-Regel – KAUF/VERKAUF mit echtem Schlusskurs (Punkt + Zahl), weil die geglätteten Kerzen deutlich vom echten Kurs abweichen
- v120: Strategie-Knöpfe ★ Fib, MACD-Kauf, Neues Kapital – zweiter Tipp schaltet die Regel aus
- v121: Nachfrage → „Kerzen-Ausstieg“: Test früherer Ausstiege der Kerzen-Regel (rote Heikin-Ashi-Kerze, Schluss unter Vorwochen-Tief, Nachlauf-Stopp) gegen die rote Glatt-Kerze, 55 Märkte
- v122: Nachfrage → „Kerzen 4 Std“: Test Heikin Ashi / Glatte Kerzen im 4-Stunden-Chart (alle Coins und Gold, gegen Halten)
- v123: Marken mit Herkunft – „★ KAUF/VERKAUF … · Grund“ (Fib-Regel), „Kerzen-KAUF/-VERKAUF“ (Kerzen-Regel), „Kauf-Stufe n“ / „Kauf-Stufen: REST ▲“
- v124: Kauf-Stufen – mehrere Stufen-Marken in derselben Kerze stehen untereinander statt übereinander
- v130: Nachfrage → „Termine (Fed/Inflation)“: Bewegung von Bitcoin und Gold rund um Fed-Zinsentscheide und US-Inflationsdaten gegen normale Tage (Stärke und Richtung, mit t), nächste Termine mit üblicher Spanne

## Preisfahne: Trend-Schalter

Preisfahne antippen → Einstellungen-Knopf (Regler-Symbol): „Rechnung“ neutral, mit Trend oder beides. Trend = Steigung
des neuesten sichtbaren Parallelkanals; ohne Kanal der Langfrist-Trend aus dem letzten Jahr (gekappt bei etwa ±300 %/−75 % pro Jahr).
Bei „beides“ steht vorne neutral, hinten mit Trend (z. B. 1W 32/41 %). Ohne ausgewählte Fahne gilt die Einstellung für neue Fahnen.
Dasselbe gibt es bei den Fibonacci-Wahrscheinlichkeiten: Fibonacci-Einstellungen → „Rechnung“ (gleicher Trend wie bei der Preisfahne).
- v133: Kauf-Stufen nur noch bei Bitcoin und Gold (getestet); bei anderen Märkten (z. B. Silber: −68 % in 2026, Daten erst ab 2026) Hinweis statt falscher Stufen

## Test Fib + FVG (v150)

Im Fenster „Nachfrage“ die Knöpfe „Fib + FVG 4 Std“ und „Fib + FVG Tag“: prüft die Strategie aus einem Instagram-Reel
(Fibonacci-Zone plus Fair Value Gap) über rund 54 Coins und Gold. Regeln: Impuls vom letzten Wendepunkt-Tief zum neuen
Wendepunkt-Hoch (je 5 Kerzen davor und danach, mindestens 4 × ATR); im Impuls eine Fair Value Gap (Tief der dritten Kerze
über dem Hoch der ersten), die in der Zone 0,618–0,786 (vom Hoch gemessen) liegt. Kauf mit Limit an der Oberkante der
Überlappung, Stopp bei 0,85, Ziel altes Hoch (Variante: 1,272). Vergleich „nur Fib 0,618 ohne FVG“ und Zufall (dieselben
Abstände zu zufälligen Zeitpunkten). t je Woche gemittelt, Urteil ab t ≥ 2,5. Nur Test, keine Anzeige im Chart.

## Test Volumen-Ausbruch (v153, in v154 wieder entfernt)

Volumen-Ausbruch aus einem X-Post (Volumen ≥ 2,5 × Ø, BTC-Filter, Stopp auf Einstieg; Long und Short, 1 Std und 4 Std, 54 Coins)
geprüft: kein Vorteil gegen Zufall, Volumenfilter t ≈ −0,5. Knöpfe und Code in v154 entfernt (Git-Verlauf, Commit babbcdd).

## Test SuperTrend (v155, in v156 wieder entfernt)

SuperTrend 10 / 3 und 10 / 2 im Tages- und Wochenchart gegen Halten, MACD-Kauf und ★ Fib geprüft: kein Vorteil
(gegen MACD-Kauf schlechter, gegen Halten nicht belegt). Knöpfe und Code in v156 entfernt (Git-Verlauf, Commit bf8e2ae).

## Tests Fib-Rücksetzer (v157) und 0,786 überwunden (v158), in v159 wieder entfernt

Fib-Rücksetzer nach Anstiegen (0,5 angelaufen / hält; stark bis 0,236, schwach bis 0) und „zwei Schlüsse über der 0,786“
(nach Fall und nach Anstieg) in 4 Std, Tag und Woche geprüft: keine Häufung der Wendepunkte an den Fib-Marken, kein
Vorteil gegen Zufall, 0,786 nicht besser als 0,618 / 0,5. Knöpfe und Code in v159 entfernt (Git-Verlauf, Commits 5e89cbf, 52832f1).

## Test Risiko-Steuerung (v160, in v161 wieder entfernt)

★ Fib-Regel (Woche) mit schwankungsabhängigem Einsatz (12 / 26 Wochen) gegen ohne, dazu Halten mit und ohne Steuerung:
Rückgang meist etwas kleiner, Ertrag je Risiko aber nicht besser (z −1,91 / −0,27). Knopf und Code in v161 entfernt (Commit 3c0b7af).

## Test neues Kapital (v162)

Im Fenster „Nachfrage“ der Knopf „Test neues Kapital“: jeden Monat derselbe Betrag, Bitcoin (Tageskurse seit 2010 →
Wochenschlüsse) und Gold (Wochenkurse). Vergleich: Sparplan (sofort kaufen), Kauf-Stufen (wartet immer bzw. nach der
Bestätigung sofort), unter der 200-Wochen-Linie, unter der 200-Tage-Linie (Mayer < 1). Start jedes Jahr bis heute und
alle 4-Jahres- (Gold 8-Jahres-) Zeiträume: Endwert ÷ eingezahlt, gegen Sparplan, ungenutztes Geld. Nur Test.

## Test Zyklus-Boden (v164, in v165 wieder entfernt)

Böden von Rücksetzern im Zyklus-Fib: „entweder über 0,5 oder 0,786–0,887“ trifft 46 %, bei Zufallskursen 48 %; Zone
0,786–0,887 bei echten und Zufallskursen je 5 %. Große Bärenmärkte: Fib-Lage streut nicht enger als der Rückgang in %.
Knopf und Code in v165 entfernt (Commit d8fd04e).

## ★ Fib-Käufe (v166)

Eigener Schalter „★ Fib-Käufe“ in der Indikator-Leiste: zeichnet die Käufe und Verkäufe der ★ Fib-Regel mit den festen
Einstellungen des Nutzers (Zickzack · Zyklus · Stopp 1,236 · 3 Wochen · Nach Boden A · ohne 200 T · ohne Staffel) ein,
unabhängig von der Spot-Auswahl – nur im Wochenchart. Legende: „★ Fib investiert seit … / warten auf Kauf“. Zeigt die
Spot-Regel bereits ★ Fib, entfallen die doppelten Marken. Wird mit Layouts und zwischen Geräten abgeglichen.

v167: Dazu die **zukünftigen Signale**: gestrichelte Linien ab der letzten Kerze mit der Bedingung für den nächsten Kauf
(nicht investiert: 4 Wochenschlüsse über 0,65 = bestätigt; Schluss unter Fib 1 und wieder darüber = Boden) bzw. Verkauf
(investiert: 3 Wochenschlüsse in Folge unter 0,5 – nach einem Boden-Kauf erst nach einem Schluss über 0,65 –, oder unter
der 1,236). Legende nennt den laufenden Fib mit 0,5 und 0,65.

## Meine Ansicht (v168)

Knopf „Meine Ansicht“ neben den Strategie-Knöpfen: schaltet mit einem Tipp nur Wochenchart, ★ Fib-Käufe, Kauf-Stufen und
Boden-Check ein und alle anderen Anzeigen aus. Die vorherige Ansicht (Zeitrahmen und eingeschaltete Anzeigen) wird
gespeichert (`chartwerk:myv`); nochmal tippen stellt sie wieder her. LED leuchtet, solange „Meine Ansicht“ aktiv ist.

## Markt-Scanner (v169)

Im Fenster „Nachfrage“ der Knopf „Markt-Scanner“: für alle Coins und Gold der Ist-Stand der eigenen Regeln – ★ Fib
(Woche, eigene Einstellungen: investiert/wartet, nächstes Signal mit Kurs und Abstand, Ergebnis der Regel gegen Halten),
MACD-Kauf (Tag: MACD-Linie über/unter 0 und seit wie vielen Tagen) und Kauf-Stufen (Rückgang vom Rekord-Wochenschluss,
erreichte Stufe, nächste Stufe). Sortiert: nahe an einem ★ Fib-Kauf, MACD neu über 0, Kauf-Stufe erreicht. Nur Information.

## Meine Fibs / Regel-Fibs (v172)

Zwei Schalter neben „★ Fib-Käufe“: „Meine Fibs“ blendet die eigenen Fibonacci-Zeichnungen aus und ein (andere
Zeichnungen bleiben; ausgeblendete Fibs lassen sich auch nicht anklicken). „Regel-Fibs“ (nur sichtbar, wenn ★ Fib-Käufe an
ist) zeichnet die Fibs der ★ Fib-Regel gestrichelt ein: Fib 0, 0,65 ↑, 0,5, Fib 1, 1,236 – nur im Wochenchart. Beide
Schalter werden gespeichert und abgeglichen; „Meine Ansicht“ lässt sie unverändert.

## Fib-Bilanz (v174)

Schalter „Fib-Bilanz“ (sichtbar mit ★ Fib-Käufe, nur Wochenchart): Zeile in der Legende mit dem Rückblick-Ergebnis der
★ Fib-Regel gegen Halten, größtem Rückgang beider und allen Trades (Jahr Kauf → Jahr Verkauf, Ergebnis; offener Trade zum
aktuellen Kurs). Hinweis „Rückblick, nicht dein echtes Ergebnis“.

## Stopp ruht unter RP · aufgeräumte Beschriftungen (v175)

Schalter „Stopp ruht unter RP“ (nur Bitcoin, sichtbar mit ★ Fib-Käufe oder Spot ★ Fib, Standard an): Der Stopp-Verkauf
an der 1,236 zählt nur Wochenschlüsse über dem Realized Price. Unter dem Realized Price (MVRV < 1) – dort, wo Boden-Check
und Kauf-Stufen kaufen wollen – ruht er. Abverkauf unter 0,5 und gescheiterte Erholung bleiben unverändert. Ungetestet: in
den Daten seit 2018 lag der Kurs nie zugleich unter 1,236 und Realized Price, während die Regel investiert war. Ohne
Realized-Price-Daten gilt der Stopp wie bisher. Aus = „Stopp immer“. Fib-Test und Varianten-Vergleich rechnen ohne.

Kauf-Stufen-Marken im Chart: nahe beieinander liegende Marken eines Bärenmarkts werden zu einem Schild zusammengefasst
(z. B. „Kauf-Stufen 1+2+3 · REST ▲“) und weichen den Kauf-/Verkaufsschildern aus. Regel-Fibs: Beschriftungen, die
sich überdecken würden, entfallen (neuester Fib zuerst), die Linien bleiben. Fib-Bilanz nennt die 0,1 % Gebühr je Kauf
und Verkauf.

## Wellen (v176)

Schalter „Wellen“ neben MACD: eigenes Fenster mit WaveTrend 10/21 (Prinzip wie Market Cipher B bzw. der „Wellenanker“
aus einem Livestream). Blaue Fläche = schnelle Welle, helle Linie = langsame Welle, rote/grüne Balken = Geldfluss
((Schluss − Eröffnung) / Spanne × 150, Schnitt 60 Kerzen). Kleine Punkte = jede Kreuzung, große Punkte = Kreuzung nach
oben unter −60 (Kauf) bzw. nach unten über +60 (Verkauf). Legende mit Check wie bei den Divergenzen: wie oft der Kurs
10 Kerzen nach einem großen Punkt höher bzw. tiefer war, gegen alle Kerzen, und als Trade mit 2 × Gebühr (Edge ab 30
Trades). Nur Anzeige, keine Handelsregel.

## Wellen-Test (v177)

Knopf „Wellen-Test“ (sichtbar mit Wellen an): dieselben Wellen-Signale über alle 54 Coins des Strategie-Tests (Binance,
gegen USDT) in 4 Std (bis 2000 Kerzen), Tag (bis 3000) und Woche (bis 1000). Je Signal-Art: Anzahl, „richtig“ (Kurs
10 Kerzen später in Signalrichtung) gegen „sonst“ (alle Kerzen desselben Coins), „Vorsprung“ (Log-Rendite minus
Durchschnitt aller Kerzen desselben Coins, bei Verkauf umgekehrt), t, ältere | neuere Hälfte, Ergebnis als Trade mit
Gebühren. „besser als Zufall ✓“ ab 30 Signalen, t > 2 und beide Hälften positiv. Darunter dieselbe Tabelle nur für Bitcoin.

## Wellen-Bereiche (v178)

Im Wellen-Fenster sind die Bereiche farbig markiert: rote Linie bei +60 mit leicht roter Fläche darüber (überkauft,
großer Verkaufspunkt), grüne Linie bei −60 mit leicht grüner Fläche darunter (überverkauft, großer Kaufpunkt). Die
Nulllinie bleibt grau gestrichelt.

## Test Top-Ausstieg an Fib 1 (v179)

Fenster „Nachfrage“ → „Top-Ausstieg Fib 1“: Idee des Nutzers – das Hoch ist unbekannt, also nicht die volle 1,236
abwarten. Während eines ★ Fib-Trades gilt das letzte große Zwischenhoch nach dem Kauf als Fib 1 (Zickzack mit 3,5 × bzw.
2,5 × Wochen-Schwankung, 12–45 %). Schließt eine Woche über der Fib 1 und später wieder darunter, wird verkauft (ganz oder
zur Hälfte), der Rest folgt ★ Fib. Gegen ★ Fib und Halten, alle Coins und Gold, Wochenrenditen je Kalenderwoche gemittelt,
Beleg ab t ≥ 2,5 und beide Hälften positiv. Detail für BTC, ETH, Gold mit allen Verkäufen. Nur Test.

## Top-Ausstieg-Test entfernt (v180)

Test „Top-Ausstieg Fib 1“ (v179) ohne Vorteil (alle Varianten t −1,4 bis −2,0; BTC +243 %/+558 % statt +913 %, Gold
+109 %/+401 % statt +965 %) – Knopf und Code entfernt, im Git-Verlauf (4839be2). ★ Fib unverändert.

## Favoriten ausblenden (v181)

Die Favoriten-Leiste (Lieblingswerkzeuge am Chart, Handy/Tablet) hat oben unter dem Griff ein ×: blendet sie aus, damit
der Chart mehr Platz hat. Zurück über die kleine Stift-Lasche an dem Rand, an dem die Leiste stand (links oder rechts),
oder wie bisher über den Stift in der linken Leiste. Zustand bleibt gespeichert (`chartwerk:favon`).

## Fib-Level-Suche (v182)

Fenster „Nachfrage“ → „Fib-Level-Suche“: ★ Fib-Regel (Woche, übrige Einstellungen fest) mit 110 Kombinationen aus
Verkaufslinie (0,382–0,618), Kauf-Bestätigung (0,55–0,786, über der Verkaufslinie) und Stopp (1,13–1,618) über alle
Coins und Gold. Rangliste nach typischem Ergebnis (Mittel der Log-Ergebnisse, Märkte gleich gewichtet; bei Gleichstand
weniger Käufe vorn), Platz der eigenen 0,5 / 0,65 / 1,236. Ehrliche Gegenprobe: beste Kombination aus Coin-Gruppe A an
Gruppe B geprüft und umgekehrt. Dazu die Bitcoin-Bestkombination an den übrigen Märkten. Nur Test.

## Fib-Level Hauptmärkte (v183)

Zweiter Knopf „Fib-Level Hauptmärkte“: dieselbe Suche (110 Kombinationen) nur für Bitcoin, Ethereum, Gold, Silber,
Solana, Zcash. Je Markt: deine 0,5 / 0,65 / 1,236 mit Platz, die beste Kombination nur für diesen Markt (Rückblick) und
die Gegenprobe „ohne diesen Markt“ (beste Kombination der übrigen Hauptmärkte, an diesem Markt geprüft). Knopf
„Fib-Level-Suche“ (alle Coins) bleibt.

## Fib-Lage (v184)

Schalter „Fib-Lage“ (neben Wellen, nur Wochenchart): eigener Indikator im eigenen Fenster nach der ★ Fib-Regel. Kurve =
Lage des Wochenschlusses im jeweils gültigen Regel-Fib (0 = Fib 1/Tief, 1 = Fib 0/Hoch, über 1 = neues Hoch). Grüne Zone
über 0,65 ↑ (Kauf-Bestätigung), rote Zone unter 0,5 (Verkaufszone), dunkelrot unter 1,236 (Stopp). Linie grün = ★ Fib
investiert, grau = wartet; Punkte = ★ Fib-Käufe (grün) und -Verkäufe (rot). Beschriftung mit Wert und Hinweis zur Regel.

## Test Fib + Wellen (v185)

Fenster „Nachfrage“ → „Fib + Wellen“: Kombination aus Fib-Lage und Wellen, Regeln vorher festgelegt. (1) Teilverkauf
oben: ★ Fib investiert, Wochenschluss über Fib 0 des Regel-Fibs und großer roter Wellen-Punkt → Hälfte verkaufen.
(2) Früher Kauf unten: ★ Fib wartet, Wochenschluss unter Fib 1 und großer grüner Wellen-Punkt → kaufen; raus mit dem
Verkauf des nächsten ★ Fib-Trades oder nach 3 Wochenschlüssen unter der 1,236 (bzw. 1,618). Gegen ★ Fib, alle Coins,
Gold, Silber und getrennt die Hauptmärkte, mit Signal-Liste je Hauptmarkt. Nur Test.

## Fib + Wellen als Indikator (v186)

Schalter „Fib + Wellen“ (nur Wochenchart): eigenes Fenster mit den Wellen-Linien (WaveTrend 10/21), grün hinterlegt,
solange der Wochenschluss unter Fib 1 des Regel-Fibs liegt. Grüner Stern = großer grüner Wellen-Punkt (Kreuzung unter
−60) unter Fib 1, während ★ Fib wartet – die Regel 2 aus dem Test v185; grauer Stern = gleiche Lage, aber ★ Fib
investiert. Beschriftung zeigt, welche Bedingungen gerade erfüllt sind. Nur Hinweis, kein Beleg.

## Rote Sterne und klarere Fenster (v187)

Fib + Wellen: roter Stern = großer roter Wellen-Punkt (Kreuzung über +60), während der Wochenschluss über Fib 0 liegt
(neues Hoch, rot hinterlegt) – Hinweis auf Hoch-Gegend; blasser, wenn ★ Fib nicht investiert ist. Als Verkaufsregel im
Test v185 schlechter, daher nur zur Orientierung. Alle Indikator-Fenster unter dem Chart sind jetzt durch einen dunklen
Trennstreifen mit heller Kante getrennt, jedes zweite leicht hinterlegt, Beschriftungen mit Hintergrund; in der
Fib-Lage überlappen sich die Achsen-Marken nicht mehr.

## Fensterhöhe (v188)

Knopf „Fenster: normal / groß / sehr groß“ (sichtbar, sobald ein Indikator-Fenster offen ist): Höhe der Fenster unter
dem Chart ×1 / ×1,6 / ×2,3; der Chart bleibt mindestens 170 px hoch (`chartwerk:panez`). Fib + Wellen: Sterne werden
nach der Beschriftung gezeichnet, damit rote Sterne oben nicht verdeckt werden.

## Fib-Lage und Fib + Wellen in allen Zeitrahmen (v189)

Beide Fenster jetzt auch im Tages-, 4-Std- und 1-Std-Chart – zur Orientierung immer mit den Wochen-Fibs der ★ Fib-Regel
und den Wochen-Wellen (dort getestet). Fib-Lage = Schluss der jeweiligen Kerze im gültigen Wochen-Fib; Wellen-Werte,
Hinterlegung und Sterne gelten für alle Kerzen der Woche, Sterne und ★ Fib-Punkte an der letzten Kerze der Woche.
Beschriftung „Wochen-Fib“ bzw. „(Woche)“. Wochenkerzen werden wie bei den Kauf-Stufen nachgeladen.

## Kurze Beschriftung in den Fenstern (v190)

Wellen, Fib-Lage und Fib + Wellen zeigen oben nur noch eine kurze Zeile (Wert und Lage). Mit dem Fadenkreuz
(Drüberfahren mit Maus oder Stift, Antippen) erscheint die ausführliche Beschriftung mit allen Hinweisen.

## Gesamtbild (v191)

Schalter „Gesamtbild“: Kasten oben rechts mit allen Hinweisen aus dem Wochenchart (in jedem Zeitrahmen): Fib-Lage,
Wellen, RSI, MACD (Schwung), Kauf-Stufen, bei Bitcoin Realized Price/MVRV. ✓ grün = spricht für Boden-Gegend, ▲ rot =
spricht für Hoch-Gegend, – = neutral; oben die Zählung „Boden-Hinweise x von n · Hoch-Hinweise y von n“. Auch im Text
von „Frag Claude“. Nur Übersicht zur Orientierung, keine Kaufregel.

## Gesamt-Indikator (v192)

Schalter „Gesamt-Indikator“: eigenes Fenster mit allen Hinweisen des Gesamtbilds als Kurve über die Zeit
(Wochenwerte, in jedem Zeitrahmen). Je Woche +1 je Hinweis auf Boden-Gegend, −1 je Hinweis auf Hoch-Gegend
(Fib-Lage, Wellen, RSI, MACD-Schwung, Kauf-Stufen, bei Bitcoin MVRV), nur Daten bis zur jeweiligen Woche. Grüne Balken
= Boden-Gegend überwiegt (kräftig ab +3), rote = Hoch-Gegend (kräftig ab −3). Nicht getestet, nur zum Anschauen.

## RSI-Schwellen im Gesamtbild (v193)

Gesamtbild und Gesamt-Indikator nutzen beim RSI jetzt dieselben Schwellen wie das RSI-Fenster des Charts (Ultimate RSI,
Linien 80 / 20) statt 70 / 30.

## Gesamtbild eingeklappt (v194)

Der Gesamtbild-Kasten zeigt nur noch eine Zeile („Gesamtbild · Boden x von n · Hoch y von n ▸“). Die ausführliche Liste
erscheint, solange das Fadenkreuz da ist (Drüberfahren mit Maus oder Stift, Antippen).

## Gesamtbild: Kauf-Stufen nur wo getestet (v195)

Gesamtbild und Gesamt-Indikator zählen die Kauf-Stufen nur bei Bitcoin und Gold (wie die Kauf-Stufen im Chart). Bei
weniger als 3 Jahren Kursgeschichte (z. B. Silber von Binance seit 2026) steht ein gelber Hinweis im Kasten.

## Langfrist-Trend und klarere Beschriftung (v196)

Gesamtbild: neue Zeile „Langfrist-Trend“ (Kurs über der 200-Wochen-Linie und Linie steigend = aufwärts, darunter und
fallend = abwärts, sonst unklar; bei weniger als 230 Wochen Geschichte 50-Wochen-Linie) – wird nicht gezählt, nur
Einordnung; im Aufwärtstrend Hinweis, dass rote Hinweise „heiß“ und nicht „Hoch“ bedeuten. Eingeklappt mit „Trend …“.
Gesamt-Indikator: Streifen am unteren Rand (blau aufwärts, orange abwärts, grau unklar). Rote Sterne und rote Balken
heißen jetzt ausdrücklich „überhitzt – kein Verkaufssignal“.

## Trend-Welle und Gesamt-Test (v197)

Gesamt-Indikator: statt des Streifens eine Welle im Hintergrund – Abstand des Kurses zur 200-Wochen-Linie (log, über
4 Wochen geglättet), blau darüber, orange darunter, auf den sichtbaren Bereich skaliert. Fenster „Nachfrage“ →
„Gesamt-Test“: Rendite 4/13/26/52 Wochen nach dem ersten grünen (+2/+3) bzw. kräftig roten (−3) Wert, getrennt nach
Langfrist-Trend, gegenüber allen anderen Märkten über dieselben Wochen; je Markt nur nicht überlappende Signale, gemittelt
in Zeitblöcken der doppelten Laufzeit (frühere Fassung mit Vergleich zum eigenen Durchschnitt gab an Zufallskursen
Scheinsignale). Detail für Bitcoin und Gold. Nur Test.

## Trend-Linie im Chart (v198)

Ist der Gesamt-Indikator an, steht die Langfrist-Trendlinie (200-Wochen-Linie, bei kurzer Geschichte 50 Wochen) als
gestrichelte Linie im Chart – blau, wenn sie steigt, orange, wenn sie fällt – mit Beschriftung (Wert, Richtung, Abstand
des Kurses). In jedem Zeitrahmen; ist „200W“ schon an, wird die Linie nicht doppelt gezeichnet.

## Meine Ansicht neu und „Ansicht merken“ (v199)

„Meine Ansicht“ schaltet jetzt standardmäßig die Ansicht vom 16.12.2026 ein: Woche, Zickzack, Kauf-Stufen, 200W,
Wellen, Fib-Lage, Fib + Wellen, Gesamt-Indikator, ★ Fib-Käufe mit Fib-Bilanz – alles andere aus (die neuen Schalter
Wellen, Fib-Lage, Fib + Wellen, Gesamt-Indikator, Gesamtbild, Fib-Bilanz, Regel-Fibs gehören jetzt dazu). Neuer Knopf
„Ansicht merken“: speichert die gerade eingeschalteten Anzeigen und den Zeitrahmen als eigene „Meine Ansicht“
(`chartwerk:myvset`). Nochmal tippen auf „Meine Ansicht“ stellt wie bisher die vorherige Ansicht her.

## Meine Ansicht ⚙ – Auswahl mit Haken (v200)

Knopf „Meine Ansicht ⚙“ (statt „Ansicht merken“) öffnet ein Fenster mit allen Anzeigen als Haken-Liste und dem
Zeitrahmen. Haken = wird mit „Meine Ansicht“ eingeschaltet, ohne Haken = ausgeblendet. Knöpfe: „Speichern und
einschalten“, „Jetzt eingeschaltete übernehmen“, „Standard“ (Auswahl vom 16.12.2026), „Schließen“.

## Ähnliche Lage (v201)

Schalter „Ähnliche Lage“: Kasten oben rechts (unter dem Gesamtbild). Sucht alle früheren Wochen, die der jetzigen ähneln
– gleicher Langfrist-Trend, gleiche Fib-Lage-Zone (unter Fib 1 / Fib 1–0,5 / 0,5–Fib 0 / über Fib 0), Gesamt-Wert ±1;
bei weniger als 20 Fällen mit 52-Wochen-Ergebnis schrittweise gelockert – und zeigt, wie oft der Kurs nach 4 / 13 / 52
Wochen höher war (im Vergleich zu allen Wochen), die mittlere Veränderung, Fallzahl und Zahl der Phasen. Grün ab 60 %,
rot bis 40 %. Eingeklappt eine Zeile (13 Wochen), ausführlich mit Fadenkreuz. Nur Statistik, keine Vorhersage.

## Grafik „Ähnliche Lage“ (v202)

Im Wochenchart zeichnet „Ähnliche Lage“ rechts der letzten Kerze die Verläufe nach den früheren ähnlichen Phasen (dünne
Linien, grün = nach 52 Wochen höher, rot = tiefer), das mittlere Band (25–75 %) und die Mitte (gestrichelt) – auf den
jetzigen Kurs umgerechnet. Reicht der Platz nicht für 52 Wochen, wird die Grafik zusammengeschoben (Marken 13 / 26 / 52 W);
bei zu wenig Platz Hinweis „Chart nach links schieben“. Beschriftung unten rechts.

## Ähnliche Lage in allen Zeitrahmen (v203)

„Ähnliche Lage“ (Kasten und Grafik) jetzt auch im Tages-, 4-Std-, 1-Std- und Monatschart – mit den Kerzen des
Zeitrahmens: ähnlich = gleicher Trend (Kurs zur 200-Kerzen-Linie und deren Richtung), gleiche Wellen-Zone (−60/0/60),
gleiche RSI-Zone (20/50/80), bei zu wenigen Fällen gelockert. Laufzeiten: Tag 5/20/60 Tage, 4 Std 6/30/90 Kerzen,
1 Std 24/120/360, Monat 3/6/12. Gilt für jeden Markt (Gold, Silber usw.); Wochenchart wie bisher (braucht ≥ 80 Wochen).

## Profile für Meine Ansicht (v204)

„Meine Ansicht ⚙“ hat jetzt Profile: Auswahl oben, Knöpfe „Einschalten“ (gewähltes Profil so einschalten, wie es
gespeichert ist), „Neu“ (mit den gerade eingeschalteten Anzeigen), „Umbenennen“, „Löschen“ (das letzte bleibt).
„Speichern und einschalten“ speichert die Haken und den Zeitrahmen ins gewählte Profil und macht es aktiv. Der Knopf
„Meine Ansicht“ zeigt das aktive Profil („Meine Ansicht · Name“) und schaltet es mit einem Tipp ein. Gespeichert in
`chartwerk:myvprof`; die bisherige Einzel-Auswahl wird als Profil „Meine Auswahl“ übernommen.

## Fenster ausblenden (v205)

Knopf „Fenster ausblenden“ / „Fenster einblenden (n)“: blendet alle Indikator-Fenster unter dem Chart (RSI, MACD,
Wellen, Fib-Lage, Fib + Wellen, Gesamt-Indikator) mit einem Tipp aus und wieder ein; welche an sind, bleibt erhalten
(`chartwerk:panesoff`). Sichtbar, sobald mindestens ein Fenster eingeschaltet ist.

## Fenster-Knöpfe ans Ende (v206)

„Fenster ausblenden/einblenden“ und „Fenster: normal/groß/sehr groß“ stehen jetzt am Ende der Knopfleiste direkt
hinter „↺ Ansicht“ und bleiben auch in der kompakten Leiste sichtbar.

## Log-Skala (v207)

Knopf „Log“ hinter „↺ Ansicht“: logarithmische Preisachse (gleiche Abstände = gleiche Prozent), Marken 1-2-5 je
Zehnerstufe (bei Platz auch 1,5 / 3 / 7), Einpassen mit 8 % Rand in Prozent. Zeichnungen, Fibs und alle Linien folgen
automatisch (gemeinsame Umrechnung y/pOf). Gespeichert in `chartwerk:log`. Vorher gab es keine Log-Skala.
