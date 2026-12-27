# ABUS HomeTec Pro CFA3100 lokal in Home Assistant (ESPHome)

Das ABUS-Türschloss **CFA3100** hat keine lokale Schnittstelle: Die Bridge One geht nur über die Cloud,
und das Bluetooth-Protokoll ist verschlüsselt. Dieses Projekt nimmt einen anderen Weg. Eine
**Funk-Fernbedienung CFF3100** wird umgebaut, und ein **ESP32-C3** „drückt“ deren Tasten über
Optokoppler und liest die Status-LEDs mit.

Das Ergebnis ist ein normales `lock` in Home Assistant, ganz ohne Cloud. Dazu kommen Automationen,
die das Handy per Bluetooth an der Tür erkennen:

- **Sofort zusperren beim Weggehen:** Tür zu, und das Handy entfernt sich (z. B. Richtung Lift).
  Das Schloss sperrt dann nach ca. 8 s zu, man hört es noch im Gang.
- **Zusperren, sobald eine Person weg ist,** auch wenn die andere daheim bleibt. Innen lässt sich jederzeit aufsperren.
- **Umkehren, weil man etwas vergessen hat:** Wer innerhalb von 5 min zurück an die Tür kommt, dem wird wieder aufgesperrt.
  Voraussetzung: Das Handy war nach dem Zusperren wirklich weg (mindestens 15 s gar kein Signal). Ein Handy, das drinnen weiter
  weg liegt, schwankt oft um die Schwellen. Ohne diese Prüfung sperrte es nach einem Fehl-„Weggehen“ wieder auf.
- **Aufsperren bei Heimkehr:** Voraussetzung sind mindestens 10 min Abwesenheit. In der Nachtzeit (`nacht_zusperren_von/bis`) wird nie automatisch aufgesperrt, und beim GPS-Wechsel darf das Handy noch nicht an der Tür zu sehen sein (sonst würde ein GPS-Aussetzer daheim die Tür aufsperren). Danach bleiben 45 min Zeit, weil GPS „daheim“ oft lange vor der Ankunft an der Tür meldet. Geht die Tür vorher auf, endet das Warten.
  Aufgesperrt wird, wenn das Handy direkt vor der Tür stark ist (≥ −80) oder wenn der Türspion Bewegung meldet und das Signal ≥ −87 ist.
  Achtung: Die `last_changed` eines Companion-App-Trackers ändert sich bei jedem GPS-Punkt. Darum gibt es einen eigenen „weg seit“-Sensor.
- **Nachts zusperren** (z. B. 20–8 Uhr) als Ersatz für die Auto-Verriegelung der ABUS-App. Die kennt keine
  offene Tür und sperrt dann den Riegel ins Leere. Hier wird erst abgesperrt, wenn die Tür einige Minuten zu ist
  (einstellbar), zu Beginn der Nachtzeit und nach jedem Schließen bzw. Aufsperren per HA. In der ABUS-App die Auto-Verriegelung dann ausschalten.
- **Nie zusperren, solange die Tür offen ist** (Türkontakt).
- **Meldung nur, wenn das Absperren scheitert:** Die Fernbedienung blinkt dann rot-grün. Es gibt einen Wiederholversuch, danach eine Handy-Meldung.
- **Eigener Verlauf am Schloss:** Jeder Zu-/Aufsperr-Befehl („automatisch“ oder „von Hand“), Zustandswechsel und Fehlschläge stehen als Einträge im Logbuch des Schlosses. Dazu im Dashboard eine Logbuch-Karte mit Schloss und Türkontakt.
- **Status regelmäßig abfragen:** Alle 30 min und kurz nach dem Öffnen der Tür werden beide Tasten gedrückt. Die Anzeige stimmt so auch nach Sperren mit Schlüssel oder ABUS-App. Nie innerhalb von 2 min nach einem Sperr-Befehl und nie innerhalb von 5 min nach dem Türschließen.

> Status: läuft im Alltag (Testphase seit Dezember 2026). Schwellen und Zeiten sind auf eine Wohnung
> mit Gang/Lift abgestimmt, bitte selbst nachmessen.

## Hardware

| Teil | Hinweis |
|---|---|
| ABUS CFF3100 (Funk-Fernbedienung, an das Schloss angelernt) | Knopfzelle entfernt, wird vom ESP mit 3,3 V versorgt |
| ESP32-C3 Super Mini | billig und klein, aber **schwache Antenne** (siehe unten) |
| 2× PC817-Optokoppler + 2× Vorwiderstand (z. B. 330 Ω–1 kΩ) | je einer parallel zu den Tastern Verriegeln/Entriegeln |
| Türkontakt (z. B. Aqara über Zigbee) | Pflicht für die Automatik |
| optional Türspion/Kamera mit Bewegungsmelder | für das Aufsperren bei Heimkehr |

![Aufbau auf dem Steckbrett](bilder/aufbau-breadboard.jpg)

*Aufbau auf dem Steckbrett: oben der ESP32-C3, darunter die beiden PC817 mit Vorwiderständen,
unten die ausgebaute Fernbedienungs-Platine (Knopfzelle entfernt). Die Kabel zu den LEDs haben
die Farbe der LED: das rote Kabel geht zur linken, roten LED (GPIO0), das grüne zur rechten, grünen LED (GPIO1). Auf dem Foto fehlt noch die
Drahtantenne. Sie kam später dazu (31 mm, senkrecht nach oben, siehe Erkenntnis 4).*

### Verdrahtung

```
ESP GPIO3 ──R── PC817 (Anode)      PC817 Kollektor/Emitter ── parallel zum Taster VERRIEGELN
ESP GPIO4 ──R── PC817 (Anode)      PC817 Kollektor/Emitter ── parallel zum Taster ENTRIEGELN
ESP GND ──────── Kathoden beider PC817

ESP 3V3 ─────── Plus der Fernbedienung (statt Knopfzelle)
ESP GND ─────── Minus der Fernbedienung
ESP GPIO0 ───── rote LED der Fernbedienung (Kathodenseite)   ADC: Ruhe ~2 V, an < 1,65 V
ESP GPIO1 ───── grüne LED der Fernbedienung (Kathodenseite)  ADC: Ruhe ~2–2,9 V, an < 1,0 V
```

Bei jedem Taster ist ein Kontakt das Signal und der andere Masse. Mit dem Multimeter prüfen, welcher
Kontakt welcher ist, und den Optokoppler-Emitter an die Masseseite.

## Erkenntnisse (die wichtigsten Fallen)

1. **Kurz drücken: 200 ms.** Die Fernbedienung ignoriert beim Entriegeln lange Drücke (≥ 500 ms)
   kommentarlos. Die Drückdauer lässt sich in HA einstellen (`number` „Tastendruck Dauer“).
2. **Status abfragen = beide Tasten gleichzeitig.** Zuerst leuchten dabei immer **beide** LEDs (bis ca. 2,3 s),
   erst danach kommt die Antwort: nur grün heißt zugesperrt, nur rot heißt aufgesperrt. Die Firmware wertet
   deshalb erst 2,5–9 s nach dem Tastendruck aus; bei beiden oder keiner LED (Fehler, Reichweite) bleibt die Anzeige, wie sie war.
3. **LED-Übersprechen:** Blitzt die grüne LED, sinkt auch die Spannung an der roten kurz ab (auf ~1,85 V).
   Darum sammelt der ESP 400 ms lang, und grün hat Vorrang. Danach gilt eine 8-s-Sperre, damit das Fehlerblinken
   den Zustand nicht umwirft.
4. **Antenne des C3 Super Mini:** WLAN und Bluetooth teilen sich die winzige Keramikantenne.
   - Mit WLAN und BLE-Scan gleichzeitig war der ESP an der Tür kaum erreichbar.
   - `output_power` zu senken machte es schlimmer: Der ESP war danach ganz offline.
   - Die Lösung ist ein **31 mm Draht** (z. B. AWG22, isoliert) an das **Ende des Antennenchips, das zur Leiterbahn vom ESP-Chip führt**
     (beim gängigen Board die Seite von Pin 0), senkrecht weg vom Board.
   - Lötpunkt siehe Skizze unten.
   - Ergebnis: WLAN von −80 auf ca. −60 dBm, Handy auf 20 cm Abstand von −75 auf −51 dBm.

   ![Lötpunkt der Drahtantenne](bilder/antenne-loetpunkt.svg)

5. **Handy-Erkennung per iBeacon:**
   - Sender ist die HA-Companion-App (Einstellungen → Companion-App → Sensoren → *BLE Transmitter*).
   - Sendeleistung **Hoch**, Modus **Ausgewogen**. Mit „Ultra low“ ist das Handy schon 20 cm neben dem ESP kaum zu sehen.
   - **Die UUID aus der richtigen App-Registrierung nehmen.** Alte, nicht mehr genutzte Registrierungen
     haben eine andere UUID, und dann wird nie etwas empfangen.
6. **Signal-Filter zeitbasiert, nicht nach Anzahl:**
   - Ein „Maximum der letzten N Werte“ oder ein langer Timeout hält bei seltenen Paketen
     minutenlang alte, starke Werte fest. Die Folge: Es wird aufgesperrt, obwohl man noch 20 m weg ist.
   - Jetzt gilt das stärkste Signal der letzten 3 **Sekunden**, höchstens 1 Wert pro Sekunde. Nach 5 s ohne Paket meldet der Sensor −100.
7. **Drinnen und draußen lassen sich per RSSI nicht unterscheiden**, beide liegen bei −50…−80 dBm. Darum gilt:
   - Zum Aufsperren braucht es zusätzlich Türspion-Bewegung oder einen kurz vorher erkannten Weggang.
   - Zum Zusperren braucht es den Türkontakt (Tür in den letzten 3 min geschlossen).
8. **Funklöcher:** Ein Handy in der Tasche oder auf dem Schoß verschwindet oft für einige Sekunden.
   Erst 8 s unter der Weggeh-Schwelle gelten als „weggegangen“, und das nur einmal pro Türschließen.
9. **Aufsperren kann die Falle ziehen,** dann springt die Tür auf. Die Automatik sperrt deshalb nur auf, wenn
   jemand nachweislich vor der Tür steht. Bei offener Tür sperrt sie nie zu.
10. Die **eingebaute Auto-Verriegelung** des Schlosses (ABUS-App) und manuelles Sperren sieht HA nicht.
    Der Zustand in HA kann dann veraltet sein. Bei Bedarf „Status abfragen“ drücken.

Gemessen in einer Wohnung mit Gang (Handy-iBeacon, nach dem Filter):

| Ort | Signal |
|---|---|
| Handy 20 cm neben ESP | ≈ −51 dBm |
| draußen direkt vor der Tür | ≈ −79 dBm |
| 4 m den Gang entlang | ≈ −88 dBm |
| Lift, 8–9 m | ≈ −93 dBm |
| 20 m, um Ecken | kein Empfang |

## Einrichtung

1. **ESPHome:**
   1. `esphome/tuerschloss.yaml` übernehmen und `secrets.yaml` nach `secrets.yaml.beispiel` anlegen.
   2. `UUID-HANDY-1/2` sowie major/minor aus der Companion-App eintragen.
   3. Flashen.
2. **Home Assistant:**
   1. Das Gerät über die ESPHome-Integration hinzufügen. Es entstehen `lock.turschloss_turschloss`,
      `sensor.turschloss_handy_person_1/2`, die LEDs, die Buttons und anderes.
   2. `homeassistant/helfer.yaml` in die `configuration.yaml` übernehmen.
   3. `homeassistant/automationen-schloss.yaml` daneben legen und die Platzhalter in GROSSBUCHSTABEN ersetzen:

      | Platzhalter | Ersetzen durch |
      |---|---|
      | `device_tracker.HANDY_1/2` | Tracker der Companion-App |
      | `binary_sensor.TUERKONTAKT` | Türkontakt |
      | `binary_sensor.TUERSPION_BEWEGUNG` | Bewegungsmelder an der Tür |
      | `notify.mobile_app_HANDY_1` | Handy für die Fehlermeldung |

3. **Kalibrieren:**
   1. Mit dem Handy vor der Tür, ein paar Meter weg und beim Lift den Sensor `Handy Person 1` ablesen.
   2. Danach die Schwellen setzen. `schloss_handy_schwelle` (Aufsperren) liegt knapp unter dem Wert vor der Tür.
      `schloss_weggeh_schwelle` (Zusperren) liegt unter dem Wert 2–4 m vor der Tür.
   3. Erst dann `Auto-Zusperren` / `Auto-Aufsperren` einschalten.

Der ESP steht am besten **innen direkt neben der Tür**. Durch eine Wand und über 9 m kam die Fernbedienung
nicht mehr zuverlässig beim Schloss an.

## Dateien

| Datei | Inhalt |
|---|---|
| `esphome/tuerschloss.yaml` | Firmware: Tasten, LED-Auswertung, Lock, BLE-Handy-Sensoren, Schalter für den BLE-Scan |
| `homeassistant/helfer.yaml` | Schalter, Schwellen, Merker |
| `homeassistant/automationen-schloss.yaml` | die acht Automationen (Vorlage) |

Ohne Gewähr: Es geht um eine Haustür. Wer sich darauf verlässt, sollte immer einen Schlüssel dabeihaben.

Lizenz: MIT
