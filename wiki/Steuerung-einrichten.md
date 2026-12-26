# Steuerung einrichten

Nur nötig, wenn der Flugagent fliegen soll. Für Karte, Warnungen, Stream und Handy reicht die Telemetrie.

> **Propeller ab.** Alles auf dieser Seite passiert am Boden, mit unscharfem Flugzeug und zuerst an einer Kopie des
> Modells in der Funke.

## Wie es funktioniert

```mermaid
flowchart LR
    P["tangokilo-gcs"] -- "USB" --> E["ESP32"] -- "SBUS" --> T["Trainer-Eingang der Funke"]
    T --> Q{"Signal gültig und Schalter unten?"}
    Q -- "nein" --> H["du fliegst"]
    Q -- "ja" --> M["Flugagent fliegt"]
```

Die Entscheidung trifft die Funke. Legst du den Schalter zurück, gehört das Flugzeug sofort dir, auch wenn der Laptop
abgestürzt ist.

## 1. ESP32

| ESP32-DevKitC | AUX-Port der Funke |
|---|---|
| GPIO17 | RX |
| GND | GND |

GPIO17 heißt auf manchen Boards 17, G17, IO17 oder TX2.

**Kein 5 V von der Funke anschließen.** Der ESP32 bekommt seinen Strom über USB vom Laptop. In der Einrichtung unter
**ESP32** suchen, **Firmware aufspielen**, dann **Prüfen**.

## 2. INAV

Im INAV Configurator unter CLI `diff all` eingeben und die Ausgabe in der Einrichtung einfügen. Daraus liest das Programm
Modus-Schalter und einige Navigationswerte und sagt, wenn etwas nicht zusammenpasst.

In INAV muss außerdem stehen:

- Failsafe-Prozedur **RTH**, am Boden getestet (Funke aus)
- Modi ANGLE, NAV CRUISE, NAV LOITER und NAV RTH auf Schaltern

## 3. EdgeTX

Die Einrichtung erzeugt eine Anleitung für deine Kanalbelegung. Im Kern:

1. SYS → Hardware: AUX-Port auf **SBUS Trainer**.
2. Modell → Setup: Trainer-Modus **Master/Serial**.
3. Logikschalter **L01**: `a>x`, `TR8`, `90`, UND-Schalter = dein Schalter unten.
4. Je Kanal eine neue Mischerzeile ganz unten: Quelle `TR…`, Gewicht 100, Multiplex **Ersetzen**, Schalter L01.
   Bei umgedrehten Ausgängen Gewicht −100.
5. `tkping.lua` über die Einrichtung auf die SD-Karte kopieren und als Sonderfunktion auf L01 legen.

Den Kanal zum Scharfschalten nie anfassen.

## 4. Einschalten

Unter **Steuerung** die Freigabestufe wählen:

| Was darf der Flugagent? | Stufe |
|---|---|
| nur zuschauen und rechnen | k0 |
| Kurs, Höhe und Tempo korrigieren | k1 |
| auch Routen, Modi, Manöver und Follow | k2 |

Ab Werk gelten 500 m Umkreis und 120 m Höhe. Zum Abschalten der Grenzen gehören beide Schalter. Oben auf der Seite steht
immer, was gerade gilt, **Ausschalten** nimmt dem Flugagenten die Steuerung wieder. Änderungen gelten nach dem nächsten
Programmstart.

Vor dem ersten Flug einmal [kalibrieren](#5-kalibrieren), dann geht es mit dem [Flugtest](Flugtest.md).

## 5. Kalibrieren

Schickt das Programm 1500 µs, muss INAV auch 1500 sehen. Im Cockpit unter **System → Kalibrieren** erst **1000**, dann
**2000** drücken und die Werte im INAV Configurator (Receiver) ablesen. Im **Rechner** daneben eintragen, **Rechnen**,
**Übernehmen**, tk-pilot neu starten und mit **1500** nachprüfen.

## TKSoar und Linkverlust

Reißt die Funkverbindung ab, während SOARING mit Motor-Stopp an ist, schaltet INAV nach dem Quellcode von 8.0.1 möglicherweise
unscharf, statt heimzufliegen. Am Flugzeug ist das noch nicht geprüft. Benutze TKSoar deshalb nur bei sicherem Link.
