# Minenfeld

Das klassische Minen-Räumspiel im knallbunten Retro-Look – als einzelnes
HTML-Dokument, ohne Server, ohne Tracking, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/Minenfeld/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Stufen** | Leicht 9 × 9 Felder mit 10 Minen, Mittel 12 × 16 mit 30 Minen, Schwer 14 × 24 mit 69 Minen |
| **Spiel** | Erster Zug immer sicher, leere Felder decken ihre Umgebung selbst auf, Zähler der noch nicht markierten Minen |
| **Chef kommt!** | Roter Knopf: sofort eine Tabelle statt des Spiels, das Spiel steht still; zurück mit „Zurück“ oder Esc |
| **Bedienung** | Umschalter „Aufdecken / Markieren“ für Touch, rechte Maustaste zum Markieren, vollständig per Tastatur spielbar |
| **Darstellung** | Tag im knallbunten Retro-Look, Nacht in Schwarz mit Neonfarben; folgt der Geräteeinstellung, im Zahnrad umschaltbar |

---

## Bedienung

Stufe wählen und ein beliebiges Feld antippen – der erste Zug und die Felder
rundherum sind immer frei. Zahlen zeigen, wie viele Minen in den bis zu acht
Nachbarfeldern liegen. Zum Markieren den Umschalter auf „Markieren“ stellen
oder am Rechner die rechte Maustaste nutzen. Tastatur: Pfeiltasten wählen ein
Feld, Enter oder Leertaste führen den gewählten Modus aus, F markiert.
„Neu“ startet ein neues Spiel. Das Zahnrad oben rechts schaltet zwischen
Auto, Tag und Nacht um; die Auswahl gilt nur bis zum Neuladen.

Das Spiel läuft ausschließlich im Browser; es wird nichts gespeichert und
nichts übertragen.

---

## Annahmen & Grenzen

- Spielregeln wie beim bekannten Minen-Räumspiel, bewusst ohne Zeitmessung,
  Bestenliste oder Zusatzfunktionen.
- Die Spielfelder sind hochkant angelegt, damit sie auf das Handy passen. Die
  Minendichte entspricht den klassischen Stufen: 10 / 81 = 12,3 %,
  30 / 192 = 15,6 %, 69 / 336 = 20,5 %.
- Die Minen werden erst nach dem ersten Zug zufällig verteilt
  (`crypto.getRandomValues` des Browsers, gleichverteilt per
  Verwerfungsverfahren, Auswahl nach Fisher–Yates); das erste Feld und seine
  Nachbarn bleiben frei. Wie beim Vorbild kann es Stellungen geben, die sich nur durch
  Raten lösen lassen.
- Auf sehr schmalen Bildschirmen (320 px) sind die Felder der Stufe „Schwer“
  nur rund 20 px groß.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Symbole (Mine, Fahne) als selbst gezeichnete SVG-Grafiken; vollständig
  offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- Web-App-Manifest für „Zum Home-Bildschirm“.
- `index.html` ist minifiziert.

---

## Schriften

- Shrikhand – © 2015 Jonny Pinhorn, SIL Open Font License 1.1.
- Bungee – © 2023 The Bungee Project Authors, SIL Open Font License 1.1.
- Silkscreen – © 2001 The Silkscreen Project Authors, SIL Open Font License 1.1.

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Privates, nicht kommerzielles Angebot. Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
