# VOICE FACEBOOK TEXT (VFT)

**KONZEPT UND ARCHITEKTUR — VOR ENTWICKLUNGSBEGINN**

> Maximale Intelligenz im Inneren. Minimale Komplexität bei der Bedienung.  
> Einfach auf Wiedergabe drücken und zuhören.

VFT ist ein Entwurf für eine kostenlose, mehrsprachige Open-Source-Vorlesesoftware. Natürliche neuronale Stimmen sollen einzelne Facebook-Beiträge, Webartikel, markierten Text und Videountertitel offline vorlesen. Dieses Repository enthält ausschließlich Dokumentation. Sämtliche Funktionen und Pakete sind geplant. Es gibt noch keine verfügbare Software.

[English](README.md) · [Română](README.ro.md)

## So soll die Wiedergabe funktionieren

Bei einem unterstützten Beitrag würde **Wiedergabe** den Beitragstext vorlesen und am Ende dieses Beitrags anhalten. Menüs, Reaktionen, Kommentare und benachbarte Beiträge würden übersprungen. Falls die Grenzen unklar sind, könntest du den gewünschten Abschnitt selbst markieren. Bei Videos würde sich die Sprachausgabe nach der aktuellen Wiedergabeposition richten.

Geplant sind ein eigener Chromium-basierter Desktop-Browser, ein Android-Browser und Erweiterungen für Chrome, Edge und Firefox. Über die Stimmenverwaltung ließen sich Stimmen mit einem Klick installieren. Die automatische Spracherkennung würde eine Stimme für Rumänisch, Deutsch oder Englisch vorschlagen. Du könntest die Auswahl jederzeit ändern.

Nach der Installation der Stimmen würde Piper die Sprache lokal erzeugen. Das Laden von Online-Inhalten und das Herunterladen von Stimmen würden weiterhin eine Internetverbindung erfordern.

## Geplante Pakete

Windows-EXE und portables ZIP-Archiv, Android-APK, Linux-Pakete als DEB und TAR.GZ, Python-WHL, eine Chromium-Erweiterung für Chrome und Edge sowie eine Firefox-Erweiterung.

Englischsprachige Dokumentation · [Architektur](docs/ARCHITECTURE.md) · [Entwicklungsplan](docs/ROADMAP.md) · [Datenschutz](docs/PRIVACY.md)

VFT ist ein unabhängiges Projekt. Es besteht keine Verbindung zu Meta oder Facebook. Das Projekt wird von diesen Unternehmen weder unterstützt noch gesponsert.
