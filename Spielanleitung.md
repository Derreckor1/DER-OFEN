# DER OFEN · Vom ersten Barren zur automatischen Anlage

## Einen 5 × 5 × 5-Ofen bauen

Für den kleinsten Ofen brauchst du **44 Rahmen, 52 Gehäuse, eine Steuerung und einen FE-Eingang**. Die Skizze zeigt die Ebenen von oben. Vorne ist jeweils unten.

```text
Boden und Dach     Ebene 2 und 4     Ebene 3
RRRRR              RGGGR             RGGGR
RGGGR              G...G             G...G
RGGGR              G...G             G...G
RGGGR              G...G             G...G
RRRRR              RGGGR             RGSEG
```

**R** Rahmen · **G** Gehäuse · **S** Steuerung · **E** Energieeingang · **.** Luft oder Modul

1. Baue zuerst den Boden, dann die vier Eckpfeiler und die Wände. Alle zwölf Kanten bestehen aus Rahmen. Setze die Steuerung und den Energieeingang in die Vorderwand. Schließe das Dach.
2. Aktiviere den Ofen mit leerer Hand an der Steuerung. Schließe mit Umschalt + Rechtsklick eine FE-Quelle an. Ohne FE-Quelle baue vor dem Schließen ein Verbrennungsmodul innen ein und tausche ein weiteres Gehäuse gegen einen Brennstoffport. Fülle dort Kohle ein.
3. Öffne die Steuerung, lege Roheisen in den manuellen Eingang und prüfe die Ausgabe. Bei Stillstand kontrolliere Pause, Redstone, freie Ausgabe, Energiezufuhr und die Diagnose.
4. Für größere Öfen jede Außenlänge getrennt wählen. Standardmäßig sind 5 bis 64 Blöcke je Achse möglich. Mit dem Konfigurator und Umschalt + Rechtsklick in die Luft die Maße wählen. Vor dem Bauen Ausrichtung, Platz und Material in der Vorschau prüfen. JEI zeigt an der Steuerung den Aufbau Ebene für Ebene.

## Portgruppen einrichten

Ersetze zwei Gehäuse durch Item-Ports. Halte den Konfigurator und wechsle mit Umschalt + Mausrad den Modus.

| Modus | Bedienung |
| --- | --- |
| Eingang/Ausgang | Leeren, unverknüpften Port rechts anklicken, bis die Richtung stimmt. |
| Port | Alle gewünschten Ein- und Ausgänge rechts anklicken. Auswahl per Linksklick auf einen gewählten Port bestätigen. |
| Schmelzmodus | Bei leerer Gruppe ohne laufende Aufträge einen Gruppenport rechts anklicken. |
| Inspektion | Steuerung für die Strukturdiagnose anklicken. |
| Gruppe kopieren / Filter kopieren | Quelle mit Umschalt + Rechtsklick kopieren. Auf ein leeres Ziel mit passender Portanordnung rechtsklicken. |
| Erweitern | Normales Gehäuse an der gewünschten Seite rechts anklicken. Materialanzeige vor dem Bestätigen prüfen. |
| Rückbau | An der Steuerung planen. Vor der Bestätigung Inventare leeren und Platz für die zurückgegebenen Blöcke schaffen. |

Alle Eingänge einer Gruppe teilen ein Inventar, alle Ausgänge ein zweites. Ein weiterer Port vergrößert den Speicher nicht. Rechtsklick auf den Port öffnet die Gruppe. Zum Ansetzen von Kisten und Rohren Umschalt gedrückt halten. Import und Export sind getrennt einstellbar. Aktiv bewegt der Ofen Items selbst, passiv übernehmen externe Systeme den Transport.

## Rezepte und Sperren

Schmelzen nutzt Ofenrezepte. Für Hochofen, Räuchern oder Legieren das passende Modifikatorgehäuse in eine Fläche setzen und den Modus der Gruppe wechseln. Welche Legierungen verfügbar sind, hängt von den geladenen Rezepten ab.

Ziehe beim Legieren das **fertige Produkt** aus JEI in den Filter. Oben sind 27 erlaubte Produkte, unten 27 gesperrte. Bei leerer Positivliste sind alle nicht gesperrten Produkte möglich. Rechtsklick löscht einen Eintrag.

- **Aus** erlaubt die normale Befüllung.
- **Ein** begrenzt auf einen Rezeptdurchlauf zur Zeit.
- **Smart** setzt aktiven Import voraus. Stelle Quellkisten direkt an Eingänge derselben Gruppe. Bei einem 1:1-Rezept mit 128 Gold und 64 Silber werden insgesamt 64 Paare entnommen. 64 Gold bleiben für die nächste Silberlieferung übrig.

## Module auswählen

Innenraum frei lassen oder Module einbauen. Die sieben regulären Familien gibt es in Basic, Advanced, Elite und Ultimate. Jede Aufwertung benötigt drei Module der Vorstufe sowie weitere Zutaten. Die genauen Rezepte zeigt JEI für das jeweilige Modpack.

| Modul | Einsatz |
| --- | --- |
| Speed | Verkürzt die Laufzeit. Den Energiebedarf pro Item im Blick behalten. |
| Capacity | Erhöht die Zahl paralleler Aufträge. Bei zu geringer Zufuhr bleiben Plätze frei. |
| Efficiency | Senkt den Energieverbrauch pro Item bis zur Untergrenze. |
| Energy Storage | Puffert Energie für Versorgungslücken. |
| Energy Input | Hebt die gemeinsame Zufuhrgrenze aller FE-Ports an. |
| Combustion | Erzeugt mit dem Brennstoffport Energie aus Ofenbrennstoff. |
| Stack | Erhöht interne Stapelgrößen. Angeschlossene Inventare behalten ihre Grenzen. |
| Creative | Sondermodul ohne Vorstufen. Einmal pro Ofen, sofortige Verarbeitung ohne FE. Ausgabe und Transport bleiben begrenzt. |

Am Modulport schaltet Umschalt + Rechtsklick mit leeren Händen die Richtung um. Für einen Austausch Quick Upgrade aktivieren und eine höhere Stufe derselben Familie einlegen. Im Ausgang Platz für die alte Stufe lassen. Ohne Austausch werden freie Innenplätze belegt.
