# Angebotsvideo-Seite

Version 1.4 vom 15.12.2026

Ein Skill für KI-Agenten, der aus einem Angebot drei Elemente für ein [Sendr](https://sendr.cello.so/s0xjHXOogu0)-Template baut:

1. Überschrift (persönlicher Gruss) als Text für die Video-Sektion
2. Subtitel (eine kurze Aussage) als Text für die Video-Sektion
3. Embedded Code für «Add section → Custom Embed»

Das Video nimmst du selbst per Webcam in der Sendr Chrome Extension auf.

Läuft mit Claude (claude.ai, Claude Code), Codex, Cursor, Gemini CLI, Windsurf und anderen Agenten, die das SKILL.md-Format lesen.

## Was der Block enthält

1. Logo (optional, als URL oder hochgeladene Datei)
2. Starker Einstieg mit grosser Headline, persönlicher Notiz und Kennzahlen, danach Ablauf, Nutzen, Leistungen, optionaler Zeitplan, Varianten mit Preis-Umschalter und häufige Fragen, jeder Punkt in 2 bis 4 Sätzen erklärt, wie in einem Infogespräch
3. Design im Stil einer Designagentur statt KI-Vorlage: Farben, Schriften und Ecken von der Webseite des Empfängers, aus deinem Profil oder aus dem Standard-Theme. Schriften kommen über Bunny Fonts (EU) statt Google Fonts, damit keine Besucherdaten an Google gehen
4. PDF zum Download mit Vorschau: per öffentlichem Link (z. B. Dropbox, OneDrive, iCloud, eigene Webseite oder Google Drive) oder als Platzhalter
5. Call-to-Action: Anruf, E-Mail, Termin oder Link
6. Kontaktzeile, Impressum und Datenschutz des Absenders

Der Block ergänzt das Angebots-PDF, statt es zu kopieren. Optional personalisiert der Skill ihn mit der Webseite des Empfängers, einer Zusammenfassung des Angebotsmeetings oder dem Link zum Meeting-Protokoll (z. B. tl;dv). Der Code ist auf Sendr abgestimmt: nur ASCII, passt seine Höhe selbst an, unter 60 KB.

## Was du erwarten kannst

Du bekommst dein Angebot als Webseite als einen fertigen HTML-Block für deine Sendr-Seite. Dein Angebot steht damit nicht nur im PDF, sondern ist in einem Video mit Ablauf, Nutzen und Preisen übersichtlich zusammengefasst auf einer Seite. 

| | Schnelle Variante | Beste Variante |
| --- | --- | --- |
| Video | spontan per Webcam in der Sendr Extension | mit gutem Licht, Mikrofon und kurzem Stichwortzettel |
| Angebot | Text oder Stichworte | fertiges PDF als Link |
| Personalisierung | ohne | Webseite des Empfängers und Zusammenfassung des Angebotsmeetings |
| Auftritt | Standardfarben | Logo und Markenfarben im Profil |

## Installation

Claude (claude.ai): [angebotsvideo-seite.zip](https://github.com/AiBoris/angebotsvideo-sendr/raw/download/angebotsvideo-seite.zip) herunterladen und unverändert auf der Skills-Seite von claude.ai hochladen (vorher unter Einstellungen > Funktionen «Artefakte» und «Dateien erstellen und bearbeiten» einschalten). Bitte nicht «Code > Download ZIP» verwenden: Dieses Paket enthält das ganze Repo und lässt sich nicht als Skill hochladen.

Claude Code, Codex, Cursor, Gemini CLI, Windsurf:

```bash
npx skills add AiBoris/angebotsvideo-sendr --global --copy --all
```

## Ablauf

1. Angebot an die KI geben, optional mit Webseite des Empfängers, Meeting-Zusammenfassung oder Protokoll-Link.
2. In der Sendr Chrome Extension ein Video mit der Webcam aufnehmen.
3. Überschrift und Subtitel in die Video-Sektion, den HTML-Block als Custom Embed einfügen.
4. Die URL der Sendr-Seite in E-Mail oder Nachricht einfügen.

## Voraussetzungen

1. Ein Konto bei [Sendr](https://sendr.cello.so/s0xjHXOogu0)

Google Drive brauchst du nicht. Beim ersten Einsatz legt der Skill die Datei `angebotsvideo-profil.md` an: mit Google Drive im Ordner «Angebotsvideo», in Claude Code im Arbeitsordner, in einem claude.ai-Projekt als Projektdatei. Ohne das gibt er dir den Profiltext zum Kopieren aus, den du beim nächsten Mal einfügst (Name, Firma, Logo, Farben, Kontakt, Impressum, Datenschutz). Danach fragt er nur noch die Angaben zum jeweiligen Angebot ab.

Mit Video aus deinem eigenen Tool (YouTube, Vimeo, Loom, Drive) statt der Sendr Extension: [angebotsvideo](https://github.com/AiBoris/angebotsvideo).

## Lizenz

[CC BY 4.0](LICENSE) · Skill präsentiert von [Boris Tomasi](https://boristomasi.com)

## Brauchst du Unterstützung?

Im [Videoselling Club](https://askboristomasi.com/skool-de) gibt es:

- 1:1-Support bei der Einrichtung
- weitere Skills und Tipps
- einen Done-for-You-Service

Du kannst kostenlos Mitglied werden.
