# IR-Sender

> Dieses Projekt wurde mit Unterstützung von Claude (Anthropic) angefertigt.

Infrarot-Proxy für Home Assistant: ein Wemos D1 mini mit ESPHome sendet über IR-LEDs die Befehle, die Home Assistant vorgibt. Welche Geräte gesteuert werden, legen die Infrarot-Integrationen in Home Assistant fest (z. B. „LG Infrared“). Dafür muss der Sender nicht neu geflasht werden.

Die Konfiguration basiert auf `vorlage-d1.yaml` aus [HolliDolli/Vorlage](https://github.com/HolliDolli/Vorlage).

## Dateien

- `ir-sender.yaml`: ESPHome-Konfiguration
- `ir_sender_bestueckung_bauteilseite.png`: Plan von der **Bauteilseite**, zum Bestücken
- `ir_sender_biegeplan_loetseite.png`: Plan von der **Lötseite** mit nummerierter Biege- und Lötreihenfolge

## Schaltung

D2 (GPIO4) steuert über R3 den Transistor Q1. Dieser schaltet zwei LED-Stränge an 5 V, je zwei LEDs und ein Widerstand in Reihe:

- **vorn:** R1, LED2, LED4 (±27°), bestückt
- **außen:** LED1, R2, LED3 (±63°), zum Nachrüsten vorgesehen

| Bauteil | Wert | Hinweis |
|---|---|---|
| LED1–LED4 | TSAL6400 | langes Bein = Plus, abgeflachte Seite = Minus |
| R1, R2 | 15 Ω | je Strang rund 130 mA Pulsstrom |
| R3 | 220 Ω | Basiswiderstand |
| R4 | 10 kΩ | Pulldown, hält Q1 beim Booten aus |
| Q1 | BC337 (NPN) | flache Seite zur Reihe J, mittleres Bein (Basis) nach vorn auf H7 biegen |
| C1 | 100 µF / 10 V | Polung beachten, Beine auf 5 mm spreizen |
| D1 mini | auf zwei 8-poligen Buchsenleisten | ESP-Modul oben, USB zur Kante |

## Aufbau

- **Nicht spiegeln:** Bestücken nach dem Plan der Bauteilseite, biegen und löten nach dem Plan der Lötseite. Platine über die lange Kante wenden: Spalte 1 bleibt links, Reihe J liegt dann oben. Loch A1 vorher auf beiden Seiten markieren.
- **Beine statt Draht:** Jede Verbindung zwischen den Bauteilen ist ein umgebogenes Bein, das an einem Bein des Nachbarn angelötet wird. Die Reihenfolge steht im Biegeplan. Erst nach dem Löten abkneifen.
- Beine verschiedener Netze liegen auf der Lötseite mindestens 3 mm auseinander (Mitte zu Mitte).
- Isolierte Drähte gibt es nur zum D1 mini: B9–A24 (5 V), D9–A23 (GND), J11–A20 (D2).
- Spalte 4 auf der Bauteilseite für R2 frei lassen.
- Vor dem Löten alles lose stecken und den D1 mini probeweise aufsetzen: R3 (J11) steht nah an dessen Antennenkante.
- Die LEDs liegen flach am Rand. Beine auf ca. 5,7 mm spreizen und mindestens 3 mm vom Gehäuse entfernt biegen. Der Lochversatz 2:1 ergibt die Winkel von selbst.
- Die Linsen ragen rund 7,5 mm über die Platinenkante.

## LED1 und LED3 nachrüsten

Es wird nur dazugelötet, nichts ausgebaut:

1. R2 (15 Ω) liegend auf der Bauteilseite in B4–I4
2. LED1: langes Bein in A5, kurzes in B3
3. LED3: langes Bein in I3, kurzes in J5
4. Beine umbiegen und anlöten: A5 → B7 (R1), B3 → B4 (R2), I3 → I4 (R2), J5 → G6 (Q1 Kollektor)

**Achtung:** Das gilt nur für Platinen nach den aktuellen Plänen. Für eine Platine nach dem alten Plan (v3, Dezember 2026) gelten Pläne und Anleitung aus Commit [`2e5a8be`](https://github.com/HolliDolli/IR-Sender/tree/2e5a8be).

Die Software bleibt unverändert. Der Pulsstrom steigt auf rund 270 mA.

## Software

1. `secrets.example.yaml` aus dem Repo Vorlage als `secrets.yaml` in diesen Ordner kopieren und ausfüllen. Die Datei wird nicht eingecheckt.
2. Flashen: `esphome run ir-sender.yaml` (das erste Mal per USB, danach per OTA)
3. In Home Assistant das ESPHome-Gerät hinzufügen. Es stellt die Infrarot-Entität „IR“ bereit.
4. Passende Integration hinzufügen, z. B. **LG Infrared → TV**, und „IR“ als Sender wählen. Das Empfängerfeld bleibt leer.

Voraussetzung ist Home Assistant ab 2026.4. IR liefert keine Rückmeldung, Home Assistant nimmt den Zustand der Geräte nur an.

## Prüfen

- **Strom:** LEDs nie dauerhaft ungetaktet einschalten. Rund 130 mA sind nur im Puls zulässig, dauerhaft höchstens 100 mA.
- **Licht nachweisen:** Viele Handykameras filtern Infrarot weg. Sicherer ist eine lose TSAL6400 am Multimeter (DC 2 V, Rot am langen Bein), Linse an Linse vor die sendende LED gehalten: Die Anzeige steigt, wenn Licht ankommt.
