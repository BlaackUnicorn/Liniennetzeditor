# Liniennetzeditor 0.2.0
Reiner Liniennetzeditor ohne Simulation. Neue helle Oberfläche mit Werkzeugen, Linien-/Stationsverzeichnis und Eigenschaften. Stationsgebundene Linien mit automatisch erzeugten Endstationen, Einfügen von Stationen und Knickpunkten, Verlängern, Ziehen von Stationen, 45-Grad/Frei, Kurvenradius, Raster, Zoom, Pan, Undo/Redo, JSON und SVG. Eckige DVB-inspirierte Symbole, Teilendstellen je Linie, Status, Beschriftung, Farbpalette und EyeDropper mit HEX-Fallback. Release-Workflow baut ohne automatischen Upload und veröffentlicht drei Assets gemeinsam über gh release create. Bestehender Electron-Updater bleibt erhalten.
Offen: automatische Parallelführung, komfortable gemeinsame Stationszuordnung, echte Durchfahrt-Darstellung, PDF/PNG, Legende, weitere Beschriftungsoptionen, Altprojektimport. Symbolgestaltung noch nicht exakt mit DVB-PDF abgeglichen. Windows-Build, UI, Pipette und Update nicht praktisch getestet. Syntaxprüfung im Workflow vorgesehen. Release 0.1.0 hatte getrennte Entwürfe; 0.2.0 soll dies vermeiden.

## 0.2.1
Update-Menü mit Status, Version, Fortschritt im Fenstertitel, manueller Prüfung, Installationsdialog und dauerhaftem updater.log im userData/logs. Expliziter öffentlicher GitHub-Feed. Automatischer Download, Installation nach Bestätigung. 0.2.0 Build und gemeinsamer Release laut Nutzer-Screenshots erfolgreich; Update von 0.1.0 nicht erfolgt, Ursache unbekannt. 0.2.1 noch nicht gebaut oder praktisch getestet; 0.2.2 als Update-Test vorgesehen.

## 0.2.2
Automatische Release-Erstellung bei Änderungen an package.json auf main. Bereits vorhandene Versions-Releases werden übersprungen; manueller Start bleibt als Notfalloption. Versionsnummer zuletzt erhöhen, nachdem alle Änderungen hochgeladen sind. Zusätzliche Syntaxprüfung main.js. 0.2.2 dient als Update-Test; automatischer Build und Installation noch nicht bestätigt.

## 0.2.3
Zwischenhaltestellen einzelner Linien: schwarzer Außenrand, direkt angrenzende Linienfarbe, weißer Kern. Teilendstellen-Nummernschild ohne weißen Zwischenrand; reguläre Endstellen vorläufig mit vollfarbigem Nummernschild und Kontrastschrift. Durchfahrt unterdrückt Endstellenschild. Gemeinsame Haltestellen behalten bisheriges Symbol. Original-DVB-PDF nicht abgeglichen; genaue Endstellengestaltung und praktische Tests offen. Automatischer Release über Versionsanhebung.

## 0.2.4
NSIS erstellt Desktopverknüpfung immer, auch bei Updates, und Startmenüverknüpfung. Eigenes blau-grün-weißes Liniennetzsymbol wird im Windows-Build als ICO generiert und in die EXE eingebettet. Explizite Windows AppUserModelId. Ursache des bisherigen fehlenden Symbols nicht bestätigt. Build, Symbol und Verknüpfung noch nicht praktisch getestet.

## 0.2.5
Nutzerprotokoll bestätigt erfolgreiche Erkennung von 0.2.3, aber HTTP 404 für Bindestrich-Dateinamen. GitHub-API bestätigt tatsächlich veröffentlichte Punkt-Dateinamen bei 0.2.3 und 0.2.4. Expliziter artifactName mit Bindestrichen; Workflow prüft EXE, Blockmap und Metadaten vor Veröffentlichung. Bestehende Releases unverändert. Automatisches Update von 0.2.2 auf 0.2.5 noch zu testen.

## 0.2.6
Offene Zwischenhaltestellen wieder weiß mit schwarzem Rand ohne Farbring. Endstellen- und Teilendstellen-Liniennummern im Auswahlmodus frei per Maus verschiebbar, unabhängig vom Raster und je Linie separat gespeichert; numerische Versätze und Rücksetzen in Eigenschaften. Alte gemeinsame Versätze bleiben als Standard erhalten. Undo/Redo und JSON nutzen die gespeicherten Versätze. Praktischer UI-Test offen.

## 0.2.7
Automatische Parallelführung auf geometrisch deckungsgleichen geraden Teilabschnitten (auch teilweise überlappend und entgegengesetzte Richtung). Stabile Reihenfolge nach Linienliste, Breiten und 2 Einheiten Abstand zwischen Außenrändern. Versetzte Pfade mit Eckverbindungen und vorhandener Rundung. Stationssymbole bleiben zunächst unverändert; gemeinsame Stationsbalken, optimierte Verzweigungen und praktische Tests offen. Berechnung nur Darstellung, gespeicherte Knoten unverändert.

## Verbindliche grafische Referenz
Vor jeder grafischen Änderung den originalen DVB-Liniennetzplan direkt visuell prüfen: https://www.dvb.de/-/media/files/liniennetz/dvb_lnp_0501_st_2026_pdf.pdf . Linienabstände (sichtbare weiße Lücken zwischen schwarzen Außenrändern), Stationssymbole, Liniennummern, Endstellen, Kurven und Verzweigungen am Original orientieren. Bei fehlendem Zugriff ausdrücklich darauf hinweisen und keine vermeintlich originalgetreue Darstellung erfinden. Nutzerwünsche haben Vorrang. Offene Aufgabe: Parallelabstand anhand Original prüfen und anpassen.

## 0.2.8
Stationsnamen im Auswahlmodus frei ziehen; Einrasten an vier Seiten der Liniennummer derselben Station, 8 Einheiten horizontaler Abstand, vertikale Textausrichtung näherungsweise. Alt unterdrückt Einrasten. Positionen relativ zur Station gespeichert; eingerastete Namen folgen der Liniennummer. Auswahl der Standard-Beschriftungsseite setzt freie Position zurück. Interaktionsänderung nach Nutzerwunsch; kein visueller DVB-Abgleich durchgeführt, keine Änderung der Linienabstände. UI-Test offen.

## 0.2.9
Schwarze Rasterpunkte, Standardradius 3 für neue Pläne, einstellbarer Parallelabstand (Standard 4), erste gemeinsame rechteckige Stationssymbole, umschaltbare unsichtbare Verzweigungspunkte (im Export ausgeblendet), Abschnittsreihenfolge über Auswahl eines Liniensegments. Einschränkungen: Reihenfolge an geometrische Segmentkoordinaten gebunden, nicht robust bei Verschieben oder unterschiedlich unterteilten Linien; Parallelführung weiterhin nur bei deckungsgleichen Teilabschnitten, Stationsbalken nur näherungsweise horizontal/vertikal. DVB-PDF konnte nicht geöffnet werden, Maße vorläufig. UI-Test offen.

## 0.2.10
NSIS Desktopverknüpfung always war bereits gesetzt. Zusätzlich erstellt die installierte Windows-App beim Start über Electron shell.writeShortcutLink eine fehlende oder falsch verknüpfte Liniennetzeditor.lnk im tatsächlichen Benutzer-Desktop (app.getPath), mit EXE als Icon. Installer startet App nach Abschluss standardmäßig. Ergebnis im updater.log. Bestehende korrekte Verknüpfung bleibt erhalten; bewusst gelöschte Verknüpfung wird beim nächsten Start neu erstellt. Windows-Praxistest offen.

## 0.2.11
Gemeinsame Stationsbalken senkrecht zur lokalen gezeichneten Linienrichtung gedreht (auch 45 Grad). Abschnittsreihenfolge auf kollineare überlappende Segmente übertragen, damit unterschiedlich unterteilte Linien dieselbe Sortierung verwenden. Bei mehreren überlappenden Reihenfolgevorgaben gewinnt die zuletzt iterierte Vorgabe; komplexe Verzweigungen und UI-Test offen. Nutzer-Screenshot als Fehlerreferenz, DVB-PDF nicht geprüft.

## 0.2.12
Separates Werkzeug Sperrstrecke verbindet zwei bestehende Knoten mit orangefarbenen kurzen Strichen, ohne Linienverzeichnis-Eintrag. Breite einstellbar, separat löschbar, JSON/SVG und Undo über Dokumentmodell. Gesperrte Station orange umrandet und gekreuzt, Name grau ohne Durchstreichen, keine Endstellennummer. Vorlage Nutzer-DVB-Ausschnitt; Maße angenähert. Bestehende aktive Linien werden nicht automatisch entfernt, Stationsstatus separat setzen. UI-Test offen.

## 0.2.13
Haltestelleneigenschaft Bedienungsrichtung: beide, rechts/entlang der Achse, links/entgegen der Achse. Schwarzes Dreieck im weißen Stationssymbol, lokale Streckenachse auch bei einzelnen Linien berücksichtigt und auf -90 bis unter 90 Grad normalisiert. Gesperrte Stationen behalten Kreuz ohne Pfeil. Einstellung im JSON gespeichert und im SVG dargestellt. Nutzer-DVB-Ausschnitt als Vorlage; bei Verzweigungen erste bedienende Linie als Richtungsreferenz. UI-Test offen.

## 0.2.14
Stationswerkzeug platziert frei auf Raster bzw. ohne Raster; direkter Klick auf Linie fügt wie bisher Zwischenstation ein. Klick auf vorhandene Station wählt diese aus. Stationseigenschaften enthalten Checkbox je vorhandener Linie; Aktivierung fügt Station am nächstgelegenen Segment ein, Durchfahrt wird zu Halt. Deaktivierung entfernt Knoten aus Linien mit mehr als zwei Knoten; bei minimaler Zweiknotenlinie bleibt Geometrie als Durchfahrt erhalten, damit Linie nicht verschwindet. Station bleibt bestehen. Automatische Einfügung kann bei Schleifen/nahen Strecken falschen Abschnitt wählen; UI-Test offen.

## 0.2.15
Bei kollinearen Abschnitten mit wechselndem Parallelversatz wird der abrupte seitliche Sprung bei ausreichender Segmentlänge durch einen diagonalen Übergang vor der Abschnittsgrenze ersetzt. Raster/Knoten bleiben unverändert. Screenshot als Fehlerreferenz. Vollständig bündige Verzweigungen und kurze Abschnitte weiterhin offen; UI-Test offen.

## 0.2.16
Sperrstrecken an aktiven Endknoten um Symbolhalbe plus 7 Einheiten gekürzt, an gesperrten Knoten durchgehend. Orange Striche breiter (1,5-fache bisherige Breite), Muster 2/1,4. Gesperrte Station quadratisch weiß mit grauem Rahmen, orange Kreuz r=0,68*Symbolgröße über Ecken hinaus, grauer Name. DVB-Vergleich anhand Nutzer-Screenshots; Abstand bei großen gemeinsamen Stationsbalken nur näherungsweise. UI-Test offen.

## 0.2.17
45-Grad-Routing richtungsunabhängig kanonisiert, sodass dieselben Knoten bei umgekehrter Zeichenrichtung dieselbe Geometrie erzeugen. Automatischer Stationswinkel bevorzugt diagonale Nachbarsegmente; manuelle Winkelwahl Auto/0/45/90/-45 ergänzt. Bestehende nicht deckungsgleiche Linien und komplexe Verzweigungen weiterhin nicht garantiert korrigiert; Änderung kann bisherige Knicklage umgekehrt gezeichneter Linien verändern. Nutzer-Screenshot als Referenz, UI-Test offen.

## 0.2.18
Automatische stille Updates: Editor beim Start bis zu 12 Sekunden verborgen; bei vollständig geladenem Update während dieser Phase quitAndInstall(true,true), sonst Editor anzeigen und Download fortsetzen. Nach sichtbarem Start keine automatische Unterbrechung; autoInstallOnAppQuit=true installiert beim regulären Beenden. Keine automatische Installationsabfrage mehr. Manueller Menüpunkt bleibt. Windows-Praxistest offen; erstmaliger Wechsel von älterer Version kann noch alte Dialoge zeigen. Langsame Downloads werden erst beim Beenden installiert.

## 0.2.19
Auswahlmodus: Ziehen eines Linienabschnitts ab 5 Bildschirmpixeln erzeugt einen verschiebbaren unsichtbaren Stützpunkt; einfacher Klick behält Abschnittsauswahl. Parallelberechnung numerische Breiten/Abstände, expliziter Parallelitätstest, ID-Vergleich; Auswahlhervorhebung schmaler. Ursache der gemeldeten Überlagerung auf Geraden nicht abschließend reproduziert, keine Garantie der Behebung. UI-Test offen; Nutzer-Screenshot als Referenz.

## 0.2.20
Stations-Linienzuordnung als vier Spalten eckiger farbiger Nummernfelder statt Checkboxen. Aktive Zuordnung kräftige Linienfarbe mit schwarzem Rahmen, inaktive blass, Durchfahrt gestrichelter Rahmen. Kontrasttext und aria-pressed, bisherige Zuordnungslogik und Rollenmenüs erhalten. Vorlage Nutzer-Screenshot Linienwerk. UI-Test offen.

## 0.2.21
Ursache der waagerechten Überlagerung reproduziert: Kollinearitätstest hatte nx und ny vertauscht. Korrigiert. JavaScript-Geometrietest mit zwei Linien waagerecht-diagonal-waagerecht: vorher beide horizontal y=0/80, nachher 14 Einheiten Mittellinienabstand (4 freie Lücke bei Breite 8 plus Rand); umgekehrte Zeichenrichtung ebenfalls bestanden. Windows-UI-Test offen.

## 0.2.22
Liniennummernfelder in Stationseigenschaften zeigen immer die volle individuell eingestellte Linienfarbe, auch ohne Zuordnung. Schwarzer Rahmen kennzeichnet Halt, gestrichelter Rahmen Durchfahrt. Kontrasttext unabhängig vom Auswahlstatus. UI-Test offen.

## 0.2.23
Neue Linie im Seitenfenster legt sofort leere Linie an, wählt sie aus und öffnet Eigenschaften. Erste freie positive Liniennummer als Standard. Liste zeigt Ohne Verlauf und Stationszahl. Zeichnen über ausgewählte Linie oder Streckenverlauf zeichnen; Stationszuordnung funktioniert auch ohne bisherige Knoten. Löschen von Stationen entfernt nicht mehr automatisch die Linie. JavaScript-Syntaxprüfung bestanden; Windows-UI-Test offen.

## 0.2.24
Endstellennummern standardmäßig nach tatsächlichen versetzten Linienkoordinaten sortiert (vertikal, bei Gleichstand horizontal); manuelle Versätze bleiben erhalten. Endstellen automatisch aus erstem/letztem Knoten bestimmt, alte explizite Endrollen beim Verlängern entfernt, Teilendstellen bleiben. Syntaxprüfung bestanden, Windows-UI-Test offen. Bei komplexen Verzweigungen ist die Sortierung anhand des nächstgelegenen Pfadpunkts eine Näherung.

## 0.2.25
Stationsnamen an End- und Teilendstellen automatisch hellgrau rechteckig hinterlegt, anhand Text-Boundingbox inklusive Zusatztext; normale und gesperrte Stationen unverändert. DVB-PDF nicht abrufbar, Grauton und Randabstand vorläufig. Syntaxprüfung bestanden, UI-/Exporttest offen.

## 0.2.26
Gleichnamige aktive Stationen (Name getrimmt, Groß-/Kleinschreibung ignoriert) automatisch als Kombihaltestelle verbunden: graue rechtwinklige Balken mit schwarzer Kontur, kürzester Verbindungsbaum, graue Einzelsymbole, einmaliger Name. Option getrennt darstellen je Station. Linienzuordnung bleibt unabhängig. Nutzer-DVB-Ausschnitt als Vorlage; Konturübergänge und Knicklage vorläufig, keine Distanzgrenze. Syntaxprüfung bestanden, UI-/Exporttest offen.

## 0.2.27
Abschnittsmenü mit farbigen eckigen Nummern, nur Linien am Segmentmittelpunkt. Gemeinsame Sortierfunktion für Menü und Geometrie, neueste Vorgabe gewinnt. Syntax und Geometrietest mit zwei gegenläufigen Linien und dritter separater Linie bestanden. Komplexe Verzweigungen und unterschiedlich unterteilte Abschnitte weiterhin nicht vollständig gelöst; Windows-Test offen.

## 0.2.28
Kombiverbindungen standardmäßig hinter Linien, Ebene umschaltbar, Verlauf horizontal zuerst/vertikal zuerst/direkt und Breite einstellbar. Eckige Pfade unabhängig vom globalen Kurvenradius. Einstellungen am Gruppenführer gespeichert. Einzelstationskonturen bleiben bestehen; freie Stützpunkte noch nicht umgesetzt. Syntaxprüfung bestanden, UI-Test offen.

## 0.2.29
Kombisymbol als durchgehende zweilagige Kontur mit eckigen Enden und ohne separate Stationsrahmen; Breite automatisch aus Symbolgröße des Gruppenführers, Standard zuerst senkrecht und vor Linien, vorhandene explizite Einstellungen bleiben. Bei unterschiedlichen Stationsgrößen oder mehrgleisigen Stationsbalken noch keine individuelle Konturanpassung. Syntaxprüfung bestanden, UI-Test offen.

## 0.2.30
Verkehrsmittel Bus nutzt konturlose Linien, runde Nummern (Teilendstelle weiß mit farbigem Rand), runde bzw. kapselförmige Stationssymbole bei ausschließlich Busbedienung. Bestehende Richtungshaltestellen-Dreiecke bleiben. Abschnittsmenü erzeugt frei verschiebbare farbgebundene Richtungspfeile mit Winkel, Umkehr und Löschen. Gemischte Bus/Tram-Stationen bleiben eckig, Kombisymbole unverändert; PDF nicht geprüft, Nutzerbilder als Referenz. Syntaxprüfung bestanden, UI/Exporttest offen.

## 0.2.31
Beim Wechsel des Verkehrsmittels auf Bus wird automatisch Breite 5 statt Straßenbahnstandard 8 gesetzt; beim Wechsel von Bus zurück auf andere Verkehrsmittel Breite 8. Individuelle Breite danach weiterhin einstellbar. Bestehende Buslinien unverändert. Gemischte Bus-/Bahn-Haltestellen bleiben ausdrücklich eckig. Syntaxprüfung bestanden, Windows-Test offen.

## 0.2.32
Automatische lokale Entwurfssicherung per localStorage bei Render und beforeunload, Wiederherstellung beim Start inklusive Raster/Schema. Kein Ersatz für JSON-Backups; Windows-Update-Persistenz nicht praktisch geprüft. Kollineare Teilbündel übernehmen Versatz größerer Bündel mit gleicher Linienmitgliedschaft als Teilmenge; Stationssymbol samt Beschriftung visuell quer zur Achse zentriert, Rasterkoordinaten unverändert. Geometrietest zwei durchgehende Linien plus dritte ab Mitte und Syntax bestanden. Komplexe konkurrierende Bündel und UI-Test offen.

## 0.2.33
Busnummern bis drei Zeichen einheitlicher Kreis 24 Einheiten, ab vier Zeichen horizontale Kapselform mit 7 Einheiten Mehrbreite je Zeichen. Schrift 15 bei ein/zwei, 12 ab drei Zeichen, vertikal angepasst. Teilendstellen analog; Straßenbahn unverändert. Syntax und SVG-Attributtest bestanden; visuelle Windows-Prüfung offen. Nutzer-DVB-Ausschnitt als Vorlage.

## 0.2.34
Gestrichelte Linien ohne schwarze durchgehende Unterkontur: ausschließlich farbige Striche mit transparenten Lücken. Durchgezogene Linien unverändert. Syntaxprüfung bestanden, Windows-UI-Test offen.

## 0.2.35
Beschriftungsposition als 3x3 Pfeiltastenfeld mit acht Positionen und Auto (derzeit bisherige Standardposition oben), vier zusätzliche schräge Beschriftungspositionen ±45 Grad. Auswahl setzt freie Position und Nummern-Snap zurück; freies Ziehen weiterhin möglich. Aktive Auswahl farblich markiert. Syntaxprüfung bestanden, visuelle Prüfung und echte automatische Kollisionsvermeidung offen.

## 0.2.36
Beschriftungspfeile als dunkelgraue SVG-Symbole statt Emoji, Auswahl neutral grau. Doppelklick auf Stationsbeschriftung im Auswahlmodus öffnet direktes Textfeld; Enter oder Fokusverlust speichert, Escape verwirft. Leere Namen werden nicht übernommen. Syntaxprüfung bestanden, Doppelklick/Drag im Windows-UI noch zu prüfen.

## 0.2.37
Doppelklick auf Stationsnamen nicht mehr über PointerEvent.detail (bei pointerdown unzuverlässig), sondern zwei kurze Pointerup-Klicks derselben Station innerhalb 500 ms und 10 Pixel. Ziehen beginnt erst ab 5 Pixel, kein Neurendern beim einfachen Klick. Syntaxprüfung bestanden, Windows-UI-Test offen.

## 0.2.38
Mehrzeilige Stationsnamen im direkten Editor und Eigenschaften per Textarea. Shift+Enter Zeilenumbruch, Enter übernimmt; Leerzeichen bleiben unverändert, nur komplett leere Namen abgelehnt. SVG-tspan mit white-space:pre und xml:space preserve, leere Zeilen mit NBSP. Syntaxprüfung bestanden, Windows- und Exportdarstellung noch zu prüfen.

## 0.2.39
Links/rechts ausgerichtete Stationsnamen vertikal als gesamter Textblock zentriert: erste Grundlinie um halbe zusätzliche Zeilenhöhe angehoben, inklusive Zusatztext. Freie Positionen und Nummern-Snap unverändert. Syntax und Positionsberechnung für 1–4 Zeilen getestet; visuelle Windows-Prüfung offen.

## 0.2.40
Stationsname und Zusatz als getrennte SVG-Texte in derselben verschiebbaren Gruppe. Grauer Endstellenhintergrund nur hinter dem Namen; Zusatz immer normalgewichtig, darunter mit bisherigem Zeilenabstand. Gemeinsame Ausrichtung bleibt. Syntaxprüfung bestanden, visuelle Windows-/Exportprüfung offen.

## 0.2.41
Manuelle Option großer Umsteigepunkt: weißes rechteckiges Symbol mit schwarzer Kontur, Standardwinkel 45°, Breite/Höhe separat einstellbar, Standardgröße abhängig von Linienbündel. Bestehende Winkelwahl überschreibt Standard. Keine automatische Kombiverbindung für markierte Stationen. Grauer Namenshintergrund auch bei Umsteigepunkten. Syntaxprüfung bestanden, visuelle Prüfung offen; Beschriftungsposition weiterhin manuell anpassbar.

## 0.2.42
Große Umsteigepunkte erhalten keinen grauen Namenshintergrund allein aufgrund ihrer Knotenfunktion. Hintergrund nur nach bisheriger End-/Teilendstellenlogik. Symbol unverändert. Syntaxprüfung bestanden, visueller Test offen.

## 0.2.43
Liniennummer-Schriftfarbe Auto/Weiß/Schwarz je Linie, Teilendstellen weiterhin Linienfarbe. Zwei benannte Weiterzeichnen-Schaltflächen für Anfang und Ende; Einfügen per unshift bzw. push ohne Umkehr bestehender Reihenfolge, Vorschau am gewählten Ende. Syntaxprüfung bestanden, interaktiver Windows-Test offen.

## 0.2.44
Beim Weiterzeichnen bestehender Linien erzeugt Shift+Klick einen Stützpunkt ohne Haltestelle. Auf einer vorhandenen Linie wird auf deren unversetzte Mittelachse projiziert (nearest), unabhängig vom Raster, damit die bestehende Parallelberechnung gemeinsame Teilstrecken erkennt. Shift+Klick auf Station kopiert deren Koordinate ohne Stationsmitgliedschaft; freie Fläche nutzt Raster. Beide Verlängerungsrichtungen unterstützt. Bedienhinweis ergänzt. Syntaxprüfung bestanden; interaktiver Test und komplexe Abzweiggeometrie offen.

## 0.2.45
Im 45°-Rastermodus werden nahezu horizontale/vertikale Stationsfolgen (Querabweichung bis 3 Einheiten, Längsabstand mindestens 10) visuell auf gemeinsame Achse gebracht. Gemeinsame Stationen und Stützpunkte bleiben feste Anker; widersprüchliche Anker verhindern Korrektur. Originalkoordinaten bleiben erhalten, Symbolwinkel nutzt korrigierten Pfad. Syntax und horizontale/vertikale Geometriebeispiele getestet; tatsächlicher Nutzerplan und Windows-UI offen. Freier Modus unverändert.

## 0.2.46
Busbreiten 2,5/5/8 global und abschnittsweise, Standard 5. Abschnittsüberschreibungen geometrisch gespeichert wie Abschnittsreihenfolge; nach Verschieben ggf. neu zu setzen. Parallelabstände berücksichtigen lokale Breite ohne Buskontur; Stationsbündelbreite berücksichtigt angrenzende Breiten. Separate SVG-Breitenläufe; komplexe Kurven, Hohlstrich und Übergänge noch visuell zu prüfen. Syntax und Breitenlookup getestet.

## 0.2.47
Fehler beim Weiterzeichnen behoben: tatsächlicher Karten-Klick nutzte immer push, obwohl Vorschau und Auswahl extendSide berücksichtigten. Jetzt extendLine mit unshift/push; versehentliche Abhängigkeit der Stationszuordnung von extendSide entfernt. Syntax und wiederholtes Verlängern beider Enden getestet. Bereits falsch sortierte Linien werden nicht automatisch umsortiert; Windows-Test offen.

## 0.2.48
Raster-Schaltfläche wechselt zwischen ganzem Raster (20), halbem Raster (10) und aus. Sichtbares Punktraster unverändert. Gilt für alle grid()-Operationen, insbesondere Stationsverschiebung und Platzierung. Autosave speichert Modus; alte Daten bleiben kompatibel. Syntax und drei Rastermodi getestet; Windows-UI offen.

## 0.2.49
Bus-Breitenläufe verwenden jetzt den tatsächlich verbundenen Parallelpfad statt roher Teilsegment-Endpunkte; Breitenwechsel teilen diesen Pfad an gemeinsamen Verbindungspunkten. Übernommener Parallelversatz wird auch im offset-Feld aktualisiert. Syntaxprüfung bestanden. Konkreter Nutzerplan und Windows-Darstellung noch nicht getestet; weitere Versatzprobleme möglich.

## 0.2.50
Im Schema-Modus übernehmen gerade alleinige Bus-Folgeabschnitte kleine Querabweichungen (bis 6 Einheiten) eines angrenzenden Bündels. Widersprüchliche Bündelanker verhindern Korrektur. Keine Änderung gespeicherter Koordinaten oder Bündelabstände. Syntax und synthetischer gerader Übergang getestet; konkreter ElbePark-Plan und Windows-Test offen.
