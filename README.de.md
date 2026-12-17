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

## Optionale lokale KI

Das schwebende blaue Auge bliebe die einzige Wiedergabetaste. Piper würde die Stimme liefern. Als optionales lokales „Gehirn“ ist zunächst Qwen3-4B vorgesehen. Das Modell könnte helfen, Kommentare vom Beitragstext zu unterscheiden oder einen Sprachwechsel zu erkennen. Eindeutige Beiträge würden direkt vorgelesen. Die normale Wiedergabe würde auch ohne dieses Modell funktionieren.

Die Wiedergabetaste würde immer den Originaltext vorlesen lassen. Übersetzungen und Zusammenfassungen müssten ausdrücklich angefordert werden. Die Analyse würde auf dem Gerät stattfinden. Codex würde bei der Entwicklung und Überprüfung helfen und wäre am Vorlesen nicht beteiligt. Das Projekt enthält keine Modelle. Leistungsmessungen stehen noch aus.

Englischsprachige Dokumentation · [Die beiden Vorlesewege](docs/HYBRID-READING-PIPELINE.md) · [Lokale KI](docs/LOCAL-LLM-INTELLIGENCE.md) · [KI-Modellverwaltung](docs/AI-MODEL-MANAGER.md)

## Geplante Pakete

Windows-EXE und portables ZIP-Archiv, Android-APK, Linux-Pakete als DEB und TAR.GZ, Python-WHL, eine Chromium-Erweiterung für Chrome und Edge sowie eine Firefox-Erweiterung.

Englischsprachige Dokumentation · [Architektur](docs/ARCHITECTURE.md) · [Entwicklungsplan](docs/ROADMAP.md) · [Datenschutz](docs/PRIVACY.md)

## Urheberrecht, Lizenzen und Unabhängigkeit

> **© 2026 Mihai-Bogdan Simion**<br>
> Gründer des Projekts VOICE FACEBOOK TEXT (VFT) und Ideengeber für das ursprüngliche Konzept.<br>
> GitHub: [@chatgptopenaiagi](https://github.com/chatgptopenaiagi)<br>
> Entwickelt mit Unterstützung der KI-Werkzeuge ChatGPT und Codex von OpenAI.<br>
> Die ursprüngliche Dokumentation steht unter [CC BY-SA 4.0](LICENSE).

> Freie Software für die Menschheit.  
> Anerkennung für ihre Schöpfer.  
> Die Freiheit, Software zu studieren, zu verbessern und weiterzugeben.

Die ursprüngliche Dokumentation steht unter [CC BY-SA 4.0](LICENSE), soweit entsprechende Rechte bestehen und eingeräumt werden können. Siehe [Urheberrecht und Namensnennung](COPYRIGHT.md). Für künftige Software ist [GPL-3.0-or-later](docs/LICENSING-STRATEGY.md) vorgeschlagen. Die Lizenzkompatibilität der Abhängigkeiten ist noch zu prüfen. Für Sprachmodelle und Drittkomponenten gelten die jeweiligen Originallizenzen.

Menschen gaben die kreative Richtung vor. KI unterstützte die Erstellung der Dokumentation. Das KI-generierte Banner und die Maskottchengrafik sind von der Dokumentationslizenz ausgenommen. Vorbehalten bleiben nur gesetzlich bestehende Rechte. Siehe [KI-Einsatz](docs/AI-ATTRIBUTION.md) und [geistiges Eigentum und Projektgeschichte](docs/INTELLECTUAL-PROPERTY.md).

**VOICE FLOATING TEXT — VFT** ist als eigenständige Marke vorgeschlagen. VFT ist unabhängig und weder mit Meta Platforms, Facebook noch mit anderen Dritten verbunden. Diese unterstützen oder sponsern VFT nicht. Ihre Marken verbleiben bei den jeweiligen Inhabern. Siehe [Marken](TRADEMARKS.md) und [Hinweise zu Dritten](THIRD_PARTY_NOTICES.md).
