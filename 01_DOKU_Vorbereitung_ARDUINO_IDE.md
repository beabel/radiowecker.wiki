# Arduino IDE Setup für ESP32 und benötigte Bibliotheken

Nachdem die Arduino IDE installiert ist, folgen die Schritte zur Integration des ESP32 Boards und der benötigten Bibliotheken.

## 1. ESP32 Boardverwalter-URL hinzufügen

1. Öffne die **Arduino IDE**.
2. Gehe zu `Datei` > `Voreinstellungen` (oder drücke `Strg + ,`).
3. Im Fenster **Voreinstellungen** findest du das Feld **Zusätzliche Boardverwalter-URLs**. Füge die folgende URL in dieses Feld ein:
```
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
```
4. Falls bereits andere URLs vorhanden sind, trenne sie mit einem Komma.
5. Klicke auf **OK**, um die Einstellungen zu speichern.

## 2. ESP32 Board installieren

1. Gehe zu `Werkzeuge` > `Board` > `Boardverwalter`.
2. Suche nach **ESP32** im Suchfeld.
3. Wähle **ESP32 by Espressif Systems** aus und klicke auf **Installieren**.

> [!IMPORTANT]  
> **Hinweis:** Stelle sicher, dass du je nach radiowecker Version die richtige **Version 2.0.17 oder > 3.0** auswählst, da es zu Problemen kommen kann.~~

|Radio Version|Boardverwalter|Partition|
| ------------- | ------------- | ------------- |
|<= 4.0.3|2.0.17|default|
|>= 5.x|3.3.7|No FS 4MB|


4. Warte, bis die Installation abgeschlossen ist.

Nach der Installation sollte **ESP32** unter `Werkzeuge` > `Board` auswählbar sein.


## 3. Benötigte Bibliotheken installieren

Um die benötigten Bibliotheken zu installieren, befolge diese Schritte:

1. Gehe zu `Sketch` > `Include Library` > `Library Manager`.
2. Suche nach **Bibliothek Name**.
3. Wähle die **Version xxx** aus dem Dropdown-Menü und klicke auf **Installieren**.

| Bibliothek |Radio Version <= v4.0.3 |Radio Version >= v5.x |
|------------|-----------|--------|
| Adafruit_ILI9341 | 1.6.2 | 1.6.3 |
| Adafruit_GFX | 1.12.1 | 1.12.5 |
| XPT2046_Touchscreen | 1.4 | 1.4 |
| ESP8266Audio by Earle F. Philhower | 2.0.0 | 2.4.1 |
| Touchevent by Gerald-Lechner | 1.3.0 | :x: |
| lvgl | :x: | 9.5.0 |


## 4. Abschluss

Nach der Installation der Board-Verwaltung und Bibliotheken kannst du nun dein ESP32-Projekt starten. Wähle unter `Werkzeuge` > `Board` das ESP32-Board aus, das du verwendest, und beginne mit der Entwicklung!

---

Für weitere Informationen und Unterstützung kannst du die offiziellen Dokumentationen der jeweiligen Bibliotheken oder das Arduino-Forum besuchen.
