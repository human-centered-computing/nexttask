[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextTask

[Ablauf und Abnahmekriterien (Englisch)](docs/WORKFLOW.md)

> Dieses öffentliche Dokumentations-Repository basiert auf der Framework-Spezifikation. Implementierung, Veröffentlichung und Betriebsreife erfordern eine gesonderte Prüfung. Originalmaterial und Historie bleiben im Framework erhalten.
>
> [Quellspezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextTask/README.de.md) · [Planung und Analyse](https://github.com/human-centered-computing/nextroadmap/tree/main/NextTask)

> **README-Sprachstandard:** Englisch ist die maßgebliche Sprache und der Rückfall. Die acht README-Sprachen sind oben auswählbar. [HCC-Richtlinie](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Repository und Modulabhängigkeiten

- **Eigenständiges Produkt-Repository:** [NextTask](https://github.com/human-centered-computing/nexttask)
- [Framework-Repository-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.de.md)

**Verbundene Module und Repositories (Entwurfsreferenzen, kein Nachweis laufender Integrationen):**

- [NextID](https://github.com/human-centered-computing/nextid) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.de.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.de.md)
- [NextVoice](https://github.com/human-centered-computing/nextvoice) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextVoice/README.de.md)
- [NextProject](https://github.com/human-centered-computing/nextproject) · [Framework-Spezifikation](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextProject/README.de.md)

## Zweck

NextTask ist der NextLife-Anwendungsarbeitsbereich für Aufgabenzuweisung, Statusverfolgung, Fristen und Teamkoordination.

## Feedback-Integration und Aufgabenteilung

Jedes eingehende Feedback wird hinsichtlich **(1) Antwort**, **(2) operativer Aufgabe** und **(3) institutionellem Transformationsprojekt** bewertet. NextTask verwaltet **nur den operativen Aufgabenpfad**, wenn ein konkreter Auftrag gerechtfertigt ist. Jede Aufgabe verweist auf das auslösende Feedback, die verantwortliche Einheit, Frist, Aktualisierungen und Abschlussnachweise. Falls keine Aufgabe nötig ist, wird der Grund in der ursprünglichen Feedback-Bewertung erfasst, anstatt eine Scheinaufgabe anzulegen.

Wiederkehrende oder strukturelle Probleme können sowohl eine sofortige NextTask-Maßnahme als auch ein längerfristiges Projekt in [NextProject](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextProject/README.md) erfordern. Ein NextProject-Projekt kann auch verknüpfte Umsetzungsaufgaben erzeugen. Der Abschluss einer Aufgabe schließt das Feedback nicht automatisch ab und beweist keine nachhaltige institutionelle Verbesserung. Feedback-Erfassung und automatische Integrationen bleiben Vorschläge und sind in diesem Repository nicht bereitgestellt.

## Architektur

Anwendungsspezifische Konfiguration, Schnittstellen und Integrationen gehören hierher. Gemeinsame Open-Source-Core-Komponenten bleiben unabhängig versioniert und werden über den zentralen [Core-Katalog](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) referenziert, statt in dieses Modul kopiert zu werden.

## Bestehende Arbeiten

Das persönliche NextLife-Repository enthält einen [bestehenden NextTask-Anwendungsarbeitsbereich](https://github.com/muratdelen/NextLife/tree/main/apps/NextTask). Er dient als Referenz für spätere Bewertung und Migration; **sein Quellcode und seine Konfiguration wurden noch nicht hierher kopiert**. Prüfen Sie Abhängigkeiten, Lizenzen, Datenschutz und Geheimnisse vor jeder Migration.

**Status:** Nur Dokumentationsgerüst; dieses Repository enthält noch keine migrierte Anwendungsimplementierung.
