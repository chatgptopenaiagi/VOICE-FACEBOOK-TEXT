![VFT-Konzeptbild. Ein schwebendes blaues Auge mit einer Wiedergabetaste in der Pupille liest einen rumänischen Facebook-Beitrag vor.](docs/assets/vft-banner.png)

# VOICE FACEBOOK TEXT (VFT)

**KONZEPT UND ARCHITEKTUR — VOR ENTWICKLUNGSBEGINN**

> **EINE TASTE. EINFACH ZUHÖREN.**  
> Eine einzige Taste — automatische Erkennung — Wiedergabe.

VFT ist ein Entwurf für eine kostenlose, mehrsprachige Open-Source-Software zum Vorlesen von Facebook-Beiträgen, Webartikeln und Videountertiteln. Das Bild oben zeigt den geplanten interaktiven Begleiter im Browser. Dieses Repository enthält ausschließlich das Konzeptbild und die Dokumentation. Sämtliche Funktionen und Pakete sind geplant.

[English](README.md) · [Română](README.ro.md)

## Das schwebende blaue Auge

Das eigens für VFT entworfene Maskottchen soll im Browser auch beim Scrollen stets erreichbar bleiben. **Die Pupille ist die Wiedergabetaste.** Der Mund würde sich im Takt der gesprochenen Wörter bewegen.

1. **Einmal drücken zum Vorlesen.** VFT würde den Facebook-Beitrag im Fokus erkennen, den Beitragstext herausfiltern, die Sprache bestimmen, eine passende neuronale Offline-Stimme wählen und sofort vorlesen. Menüs, Reaktionen, Kommentare und benachbarte Beiträge würden übersprungen.
2. **Erneut drücken zum Pausieren.** Stimme und Mundbewegung würden gleichzeitig anhalten.
3. **Noch einmal drücken zum Fortsetzen.** VFT würde denselben Beitrag an der pausierten Stelle weiterlesen, auch wenn du weitergescrollt hast.

Beim abgebildeten Beitrag „Bună dimineața!“ würde ein Tastendruck genügen, um den Text auf Rumänisch zu hören. Du müsstest weder Text markieren, kopieren oder einfügen noch Einstellungen vornehmen.

**Maximale Intelligenz im Inneren. Minimale Komplexität bei der Bedienung.** Dieselbe Taste ist für die eigenen Desktop- und Android-Browser sowie für die Erweiterungen für Chrome, Edge und Firefox geplant. Die ersten vorgesehenen Sprachen sind Rumänisch, Deutsch und Englisch. Weitere Stimmen ließen sich über die optionale Stimmenverwaltung installieren.

## Geplante Pakete

Windows-EXE und portables ZIP-Archiv, Android-APK, Linux-Pakete als DEB und TAR.GZ, Python-WHL, eine Chromium-Erweiterung für Chrome und Edge sowie eine Firefox-Erweiterung.

Englischsprachige Dokumentation · [Architektur](docs/ARCHITECTURE.md) · [Entwicklungsplan](docs/ROADMAP.md) · [Datenschutz](docs/PRIVACY.md)

VFT ist ein unabhängiges Projekt. Es besteht keine Verbindung zu Meta oder Facebook. Das Projekt wird von diesen Unternehmen weder unterstützt noch gesponsert.
