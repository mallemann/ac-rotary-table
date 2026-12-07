🇩🇪 **Deutsch** | 🇬🇧 [English](README.md)

# AC-Rundtisch – Rundtisch für 4./5. Achse (Trunnion) für 5-Achs-Bearbeitung auf der Eigenbau-CNC

![CAD-Rendering des AC-Rundtischs mit zwei Drehachsen für 5-Achs-CNC](images/ac-rotary-table-5-axis-cnc-rendering.png)

**Video: der AC-Rundtisch bei der 5-Achs-Bearbeitung** (zum Abspielen klicken, MP4, 12 s)

[![Video: AC-Rundtisch bei der 5-Achs-Bearbeitung auf der MyCNC-Fräse](images/ac-table-5-axis-machining-video.jpg)](https://masdrive.ch/myprojects/assets/media/2018/08/ac-rundtisch-5-achsen-bearbeitung.mp4)

Ein Open-Source-Hardware-**Rundtisch für die 4./5. Achse** einer **Eigenbau-CNC**-Fräse: ein kompakter **AC-Rundtisch** (Trunnion-Tisch mit zwei Drehachsen, A-Schwenken + C-Drehen), der eine 3-Achsen-Hobby-CNC-Fräse zur **4- und 5-Achs**-Bearbeitung erweitert. Er lässt sich als einzelne zusätzliche Drehachse (4. Achse) oder als Einheit mit zwei Drehachsen in AC- oder BC-Konfiguration einsetzen.

Ziel war eine kompakte und günstige Lösung, die bei Bedarf auf die bestehende CNC-Fräse montiert werden kann. Sie ermöglicht es, Werkstücke von mehreren Seiten zu bearbeiten, positionierte Merkmale herzustellen, zylindrische Teile zu gravieren und erste Erfahrungen mit simultaner Mehrachs-Bearbeitung zu sammeln. Das Projekt ist bewusst eine DIY-Entwicklungsplattform – kein kommerzielles Serienprodukt, sondern ein laufend weiterentwickeltes Konzept zum Lernen, Testen und Nachbauen.

Er entstand als Erweiterung meiner selbstgebauten CNC-Fräse **MyCNC** – siehe [github.com/mallemann/mycnc](https://github.com/mallemann/mycnc).

> **⚠️ Sicherheit und Haftung – bitte zuerst lesen.**
> Dies ist ein Hobbyprojekt, veröffentlicht wie es ist, zur Inspiration und für eigene Experimente. Es ist **kein** geprüftes oder zertifiziertes Produkt. Bau und Betrieb einer CNC-Maschine und eines Mehrachs-Rundtischs bringen Netzspannung, drehende Spindeln und starke Motoren mit sich, die schwere Verletzungen, Brand oder Schäden verursachen können. 5-Achs-Bewegungen erhöhen das Kollisionsrisiko stark. **Alles aus diesem Repository baust und nutzt du vollständig auf eigenes Risiko.** Es gibt **keine Gewährleistung und keine Haftung**. Siehe [DISCLAIMER.md](DISCLAIMER.md) (Englisch).

## 📋 Vollständige mehrstufige Stückliste mit Kosten

Jede Baugruppe und jedes Einzelteil des AC-Rundtischs, direkt aus dem CAD-Modell exportiert, mit Kosten (Total laut Stückliste: **$147.40**).

- **[Interaktive Ansicht auf masdrive](https://masdrive.ch/myprojects/projects/ac-table/#stueckliste)** — Struktur auf- und zuklappen, mit Vorschaubildern
- **[Markdown-Ansicht in diesem Repo](bom/ac-table-structured-bom.md)** (Englisch) — aufklappbare Struktur, direkt auf GitHub lesbar
- **[Excel-Download](bom/ABC%20Rotary%20Table%20-%20structured%20BOM%20with%20costs.xlsx)** — gruppierte Zeilen mit Kosten (Original: [ac-tisch-stueckliste-mehrstufig.xlsx](https://masdrive.ch/myprojects/assets/media/2026/10/ac-tisch-stueckliste-mehrstufig.xlsx))

## Inhalt

| Ordner / Datei | Inhalt |
|---|---|
| [docs/](docs/README.md) | Projektdokumentation (übersetzt von masdrive.ch) und vorgeschlagene GitHub-Topics (Englisch) |
| [bom/](bom/README.md) | Mehrstufige Stückliste mit Kosten (Excel und Markdown-Ansicht) |
| [cad/](cad/README.md) | CAD-Dateien: SolidWorks-/Fusion-360-Downloads, STEP-Export, GrabCAD-Link |
| [images/](images/) | Renderings |
| [CHANGELOG.md](CHANGELOG.md) | Versionsgeschichte von Tisch und Repository |
| [DISCLAIMER.md](DISCLAIMER.md) | Sicherheitshinweise, keine Gewährleistung, keine Haftung |
| [LICENSE](LICENSE) / [LICENSE-docs](LICENSE-docs) | CERN-OHL-S-2.0 / CC BY-SA 4.0 |

## Dokumentation

Vollständige Beschreibung (Konzept, Einsatz als 4. Achse, 5-Achs-Konfiguration, Hinweise für Nachbauer): **[docs/ac-rotary-table.md](docs/ac-rotary-table.md)** (Englisch). Das deutsche Original steht auf der [masdrive-Projektseite](https://masdrive.ch/myprojects/projects/ac-table/).

Die wichtigsten Punkte von der Projektseite:

- Einsatz als einzelne Drehachse (4. Achse, indexierte Bearbeitung) oder mit zwei Drehachsen (AC- oder BC-Konfiguration)
- Ausgelegt auf kompakte Abmessungen auf einer Hobby-CNC, genügend Steifigkeit für leichte Fräsarbeiten, gut erhältliche Komponenten und einfache Konstruktion
- Zusatzachsen angesteuert von meiner [6-Achsen-CNC-Steuerung](https://masdrive.ch/myprojects/projects/6-axis-controller/) (UC300ETH + UB1)
- Status: abgeschlossen (Prototyp gebaut und im Einsatz)

Die masdrive-Seite nennt keine Zahlenwerte (Verfahrwege, Abmessungen, Übersetzungen). Massgebend für alle Masse und Schnittstellen sind die CAD-Modelle.

![MyCNC V4 mit dem AC-Rundtisch auf dem Maschinenbett (CAD-Ansicht)](images/v4-overview-cad-with-ac-table.jpg)

## CAD-Dateien

**CAD-Dateien:** Das komplette Modell gibt es als neutralen [STEP-Export](cad/step/ABC-Table-BG.step) in diesem Repository und als native SolidWorks- und Fusion-360-Downloads (plus derselbe STEP) im [Release v1.0](https://github.com/mallemann/ac-rotary-table/releases/tag/v1.0). Downloads, Öffnen der Dateien und Hinweise zu Fremdteilen siehe [cad/README.md](cad/README.md) (Englisch). Auch auf GrabCAD: [Table for 5 Axis CNC with 2 Rotary Axis](https://grabcad.com/library/table-for-5-axis-cnc-with-2-rotary-axis-1).

## Videos

Videos des Tischs im Einsatz (Fräsen mit beiden Drehachsen) gibt es auf der [masdrive-Projektseite](https://masdrive.ch/myprojects/projects/ac-table/).

## Verwandte Projekte

- **MyCNC** – die Eigenbau-CNC-Fräse, für die dieser Tisch gebaut wurde: [GitHub](https://github.com/mallemann/mycnc) · [masdrive](https://masdrive.ch/myprojects/projects/cnc-platform/)
- **Mas5ACAM** – 5-Achs-CAM für X, Y, Z, A, C, entwickelt für den AC-Tisch: [GitHub](https://github.com/mallemann/Mas5ACAM) · [masdrive](https://masdrive.ch/myprojects/projects/mas5acam/)
- **MasViewer** – 3D-G-Code-Simulation, um Werkzeugwege zu prüfen, bevor sie auf der Maschine laufen: [GitHub](https://github.com/mallemann/MasViewer) · [masdrive](https://masdrive.ch/myprojects/projects/gcode-viewer/)
- **4. CNC-Achse** – einfachere einzelne Drehachse mit 80-mm-Futter: [masdrive](https://masdrive.ch/myprojects/projects/4th-cnc-axis/)

## Lizenzen

| Was | Lizenz |
|---|---|
| Hardware-Design (Konstruktion, CAD) | [CERN-OHL-S-2.0](LICENSE) – CERN Open Hardware Licence Version 2, Strongly Reciprocal |
| Dokumentation, Text und Bilder | [CC BY-SA 4.0](LICENSE-docs) – Creative Commons Namensnennung – Weitergabe unter gleichen Bedingungen 4.0 International |

Kurz gesagt: Du darfst das Design nachbauen, verändern und weitergeben, auch in veränderter Form, solange du das Original nennst und deine Änderungen unter denselben Bedingungen veröffentlichst. Beide Lizenzen schliessen jede Gewährleistung und Haftung aus. Die nativen CAD-Dateien werden als Release-Downloads und über GrabCAD verteilt (dort gelten die Bedingungen von GrabCAD). Modelle von Fremdherstellern in den CAD-Dateien bleiben Eigentum ihrer Inhaber und fallen nicht unter diese Lizenzen — siehe [cad/README.md](cad/README.md#third-party-parts) (Englisch).

## Autor

Martin Allemann, Schweiz – [masdrive.ch/myprojects](https://masdrive.ch/myprojects/) · [GrabCAD](https://grabcad.com/martin.allemann-1/models) · [GitHub](https://github.com/mallemann)
