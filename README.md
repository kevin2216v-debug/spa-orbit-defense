# Orbit Defense – SPA / Sensus IHU 3.2
Version 0.1.0 · Paket-ID 0x000000E9 · private, nichtkommerzielle Test-App

Ein eigenständiges, neu gestaltetes Retro-Weltraumspiel für das Sensus-Hochformat.
Keine Originalgrafiken oder -sounds eines anderen Spiels.

## Spiel
- Gegnerformationen bewegen sich auf eigenen Orbitalbahnen und feuern zurück.
- Links/Rechts gedrückt halten oder auf dem Spielfeld seitlich ziehen. Das Schiff
  feuert automatisch, damit ein einzelner Finger zum Spielen genügt.
- Drei Hüllenpunkte, Punktesystem, Treffer-Serien, Reparaturboni, zunehmend
  schwierigere Wellen und Pausenmenü. Bestwert nur während des App-Prozesses.
- Das Spiel ist vollständig offline und stumm; keine Fahrzeugdatenabfragen,
  keine CAN-Anbindung, keine Hintergrunddienste oder persistenten Spielstände.
- Spielfreigabe ausschließlich in der nativen Vollbildansicht (Layout 4) und
  bei aktiver App. Eine HMI-Zustandsänderung pausiert unmittelbar; erneutes
  Bestätigen ist nötig. Keine automatische Fahrstufen- oder Bewegungserkennung.

**Ausschließlich im sicher abgestellten Fahrzeug (P) verwenden.** Die
Start-/Weiter-Taste bestätigt dies manuell, sie ist keine echte P-Erkennung.
Keine Fahrverriegelungen werden umgangen. Bei einer Fahrzeugsperre nicht
versuchen, sie zu umgehen. Nicht während der Fahrt testen oder benutzen.

## Neues SPAppstore-Repository (empfohlen)
1. Dieses äußere ZIP entpacken; ein neues öffentliches GitHub-Repository
   z. B. `spa-orbit-defense` anlegen (nur nichtkommerzielle Verwendung).
2. Im Hauptverzeichnis des GitHub-Repos die entpackte `spappstore.json`
   sowie den Ordner `packages/` mit dem darin liegenden inneren App-ZIP
   hochladen. Optional auch README, Quellcode, Screenshots und Lizenzdateien.
   Das innere Paket nicht entpacken, umbenennen oder verändern.
3. Im Sensus-SPAppstore: Repositories → Add repository →
   `DEIN-GITHUB-NAME/spa-orbit-defense`. Repository aktivieren/aktualisieren.
4. Kontrollieren, dass Orbit Defense, Version 0.1.0 und IHU 3.2 angezeigt
   werden. Paket-ID 0x000000E9 muss auf deinem Gerät noch frei sein. Die ID
   unterscheidet sich von den bisherigen Apps E7 (G-Meter) und E8
   (R-Design Home), wurde jedoch nicht gegen alle installierten, fremden
   oder zukünftigen Repositories abgeglichen. Bei Kollision keinesfalls
   installieren.
5. Installieren, im Sensus-Appmenü öffnen und Vollbild anfragen. Im Stand den
   Startknopf verwenden. Pause, Home-Taste, Rückkehr zur App testen.
6. Bei Fehler nicht erneut starten. Wenn das System normal bedienbar bleibt,
   unter Installed deinstallieren. Keine Firmware-Änderung oder Rescue nötig.
   
Das Repository wird nicht automatisch gelistet (discoverable=false).
Die ZIP-Dateien wurden nicht automatisch bei GitHub hochgeladen.

## Vorhandenes Repository erweitern (statt neuem Repo)
Nicht die existierende spappstore.json überschreiben. Kopiere das innere App-ZIP
in packages/ und füge den einzelnen App-Eintrag aus der mitgelieferten
spappstore.json zur vorhandenen apps-Liste hinzu, sofern die Paket-ID frei ist.
Alternativ den mitgelieferten Repo-Validator/-Editor verwenden:
```bash
python src/repo-tool.py add /pfad/zum/vorhandenen-repo packages/0x000000E9-0.1.0.zip --version 0.1.0 --author "SPA Orbit Lab" --summary "Offline Retro-Weltraumspiel mit Touch-Lenkung. Nur im Stand." --ihu 3.2
python src/repo-tool.py check /pfad/zum/vorhandenen-repo
```
Den bestehenden Index vorher sichern. Erst nach bestandener Prüfung die
aktualisierte Indexdatei und das neue App-Paket veröffentlichen.

## Entwicklungsstand und Tests
Eigenständige native ARM/Thumb-2-WinCE-Anwendung mit QtQuick-2.0-QML,
erstellt aus dem HMI-Grundgerüst des vorliegenden R-Design-Home-Projekts.
Der separate Launcher enthält keine Diagnose-/GPS-Funktionen. Keine
Originalbibliotheken der Headunit oder fremde Spiel-Assets sind enthalten.
Package manifest, Icons, ausführbare Datei und Repository-Hash wurden geprüft.

- ARM-/WinCE-Kompilierung, Link-/Relokationsprüfung: bestanden.
- SPAppstore repo-tool check (Manifest und Paket): bestanden.
- JavaScript-Logiktest: Bewegung, Treffer, Punkte, Schutzzeit, Ende,
  Reparaturbonus, Wellen, Zeichenpfad.
- Qt 5.15 QML-Modell/Imports: bestanden. Qt5-Desktop-Fenster-Rendering in
  dieser Umgebung nicht gelungen (Runtime-Absturz), daher Qt6 genutzt.
- Qt6 Desktop-Render und Touch-Test: Start, Halten zur Bewegung,
  HMI-Freigabeverlust, Pause ohne automatisch weiterzuspielen, Kachelansicht.
- Originales Sensus Qt 5.1 und native HMI-Brücke wurden nicht am Fahrzeug
  getestet. Insbesondere Vollbild-Zustand, Fokus, Bedienung und Canvas-
  Leistung müssen auf dem XC60 geprüft werden. Dies ist eine Testversion,
  keine garantierte Plug-and-play-Freigabe für beliebige Sensus-Geräte.

## Quellcode bauen
Python 3, ziglang und Pillow erforderlich. Aus diesem Ordner:
```
python src/build.py
node src/test_engine.js
```
Optional: `python src/test_qt5_model.py` (PyQt5) sowie
`python src/test_ui.py` (PySide6-Essentials, Qt6).
Lizenz und Herkunft: LICENSE.md, LICENSE-OpenIHU.txt,
src/THIRD-PARTY-upstream.md. Nur nichtkommerziell.
