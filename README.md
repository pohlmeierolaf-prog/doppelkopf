# Doppelkopf

Doppelkopf im Browser: Du spielst gegen drei Computer. Alles steckt in einer einzigen Datei (`index.html`), ohne Internet und ohne Installation.

## Spielen
- **Als Datei:** `index.html` herunterladen und im Browser öffnen, oder per Mail/Messenger verschicken.
- **Als Link (GitHub Pages):** Repository auf *öffentlich* stellen (Settings → General → Danger Zone → Change visibility),
  dann Settings → Pages → „Deploy from a branch“ → `main` / `(root)`. Der Link lautet dann
  `https://pohlmeierolaf-prog.github.io/doppelkopf/`. (Mit einem privaten Repository geht Pages nur mit GitHub Pro.)

## Hausregeln
- 40 Karten (ohne Neunen), 10 pro Spieler, 240 Augen. As 11, Zehn 10, König 4, Dame 3, Bube 2.
- Trümpfe: Karo König, Kreuz/Pik/Herz/Karo Dame, Kreuz/Pik/Herz/Karo Bube, Karo As (Fuchs), Karo Zehn.
  Fehl: As, Zehn, König. Bei zwei gleichen Karten sticht die erste. Trumpf und Fehl bedienen.
  Wer Fehl nicht bedienen kann, muss stechen (Fehl abwerfen ist nicht erlaubt).
- Re = Spieler mit Kreuz Dame („die Alten“). Re gewinnt ab 121 Augen.
- **Hochzeit:** Wer beide Kreuz Damen hat, sagt Hochzeit an. Der erste Fehlstich eines anderen Spielers (innerhalb
  der ersten 3 Stiche) macht ihn zum Partner, sonst spielt der Hochzeiter allein (Wertung wie ein Solo).
- **Solos:** Damensolo, Bubensolo, Fleischlos. Keine Ansagen, keine Sonderpunkte. Wertung fest: Solist ±15, jeder Gegner ∓5
  (gilt auch für eine Hochzeit ohne Partner).
- **Ansage:** Nur Ansage auf Sieg (Re oder Kontra) bis zur 2. eigenen Karte (bei Hochzeit ab dem Klärungsstich), +1 Punkt für die Gewinner.
- **Wertung:** 1 Punkt für gewonnen, je 1 für keine 90/60/30/schwarz, +1 je Ansage,
  ± 1 je Sonderpunkt (Doppelkopf ≥ 40 Augen, Fuchs gefangen, Karlchen = Kreuz Bube macht den letzten Stich,
  gegen die Alten).
- **Bockrunde:** Holt die Verliererpartei keine Augen (auch „schwarz“), zählen die nächsten 4 Spiele doppelt.
  Weitere Bockrunden werden hinten angehängt.

## Schwierigkeitsgrade
| Stufe | Verhalten |
|---|---|
| Anfänger | zufällige erlaubte Karte |
| Normal | einfache Faustregeln (Asse vorziehen, Partner schmieren, billig stechen) |
| Gut | zusätzlich Kartengedächtnis, Fehlfarben merken, Ansagen und Solos nach Handstärke |
| Profi | spielt tausende Restspiele in Gedanken durch (Monte-Carlo-Simulation) für Karten, Ansagen und Solos |

Der Spielstand wird im Browser gespeichert (localStorage, nur einfache Daten, beim Laden geprüft).
