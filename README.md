# Text Humanizer (DE + EN)

> Ein Claude Skill, der KI-geschriebene Texte auf Deutsch oder Englisch humanisiert — mit integriertem Verifikations-Loop, der das Ergebnis selbst prüft und bei Bedarf nachbessert.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Skill](https://img.shields.io/badge/Claude-Skill-8A63D2)](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)

---

## Was dieser Skill kann

- **Zwei Sprachen:** Deutsch und Englisch — Sprache wird automatisch erkannt
- **24 KI-Muster:** Erkennt und entfernt systematisch 24 typische KI-Schreibmuster (basierend auf der Wikipedia-Richtlinie *Signs of AI writing*)
- **Verifikations-Loop:** Prüft das Ergebnis mit einem simulierten KI-Detektor (Score 0–100) und humanisiert bis zu 4 Mal nach, falls nötig
- **6 Tonfälle:** professionell, freundlich, informell, akademisch, überzeugend, neutral
- **Keyword-Schutz:** SEO-Keywords, Namen, Marken, Zahlen bleiben garantiert unverändert
- **Lebendigkeits-Fokus:** Nicht nur "KI-Muster weg", sondern echter menschlicher Schreibstil mit Meinung, Rhythmus und Konkretheit

---

## Installation

### Claude Code

```bash
# Variante 1: Direkt von GitHub klonen
git clone https://github.com/DEIN-USERNAME/text-humanizer.git ~/.claude/skills/text-humanizer

# Variante 2: Nur für ein bestimmtes Projekt
git clone https://github.com/DEIN-USERNAME/text-humanizer.git /pfad/zum/projekt/.claude/skills/text-humanizer
```

Danach Claude Code neu starten — der Skill wird automatisch erkannt.

### Claude.ai (Pro / Max / Team / Enterprise)

1. Repository als ZIP herunterladen oder klonen
2. Ordner als `.skill`-Datei verpacken:
   ```bash
   cd text-humanizer && zip -r ../text-humanizer.skill . -x ".git/*"
   ```
3. In Claude.ai unter **Einstellungen → Skills** hochladen

### Claude API

Siehe [Skills API Dokumentation](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) zum Upload via `/v1/skills` Endpoint.

---

## Verwendung

### Einfachster Fall

```
Humanisiere diesen Text: [Text einfügen]
```

oder auf Englisch:

```
Make this sound human: [Text einfügen]
```

### Mit Tonfall

```
Humanisiere diesen Text im Tonfall "informell": [Text]
```

### Mit Keyword-Schutz (SEO)

```
Humanisiere diesen Text, schütze die Keywords [Radiojingle, Stationvoice, Audioproduktion]:
[Text]
```

### Erweiterte Optionen

| Option | Funktion |
|---|---|
| `--vergleich` / `--compare` | Original und humanisierten Text nebeneinander |
| `--erklaerung` / `--explain` | Jede größere Änderung mit Muster-Nr. begründen |
| `--varianten` / `--variants` | 2 humanisierte Versionen zur Auswahl |
| `--verlauf` / `--history` | Alle Detektor-Checks aller Iterationen anzeigen |
| `--keywords [liste]` | Explizite Keyword-Schutzliste |
| `--score-only` | Nur Check-Score ohne Umschreiben (Diagnose) |
| `--tonfall [X]` / `--tone [X]` | Tonfall explizit setzen |
| `--muster-fokus [nummern]` | Nur bestimmte Muster-Nummern adressieren |

---

## Wie es funktioniert

```
[1] Analyse & Sprache erkennen
      ↓
[2] Humanisieren (Iteration N)
      ↓
[3] KI-Detektor-Check (Score 0–100)
      ↓
    Score ≥ 80?
    JA  → Ausgabe ✓
    NEIN → Schwachstellen identifizieren → zurück zu [2]
                                          (max. 4 Iterationen)
```

### Detektor-Bewertungsmatrix

Der interne Check bewertet 5 Dimensionen (je 0–20 Punkte):

| Kriterium | Was geprüft wird |
|---|---|
| **Satzrhythmus** | Varianz in Länge und Struktur |
| **Ausdrucksweise** | KI-Floskeln und Vokabular-Marker |
| **Natürlicher Fluss** | Liest sich der Text wie ein Mensch schreibt? |
| **Strukturvariation** | Absätze, Übergänge, Aufbau |
| **Stimme/Ton** | Konsistenz und Authentizität |

Ab **80/100** Punkten besteht der Text. Darunter wird eine weitere Iteration gestartet — gezielt auf die schwächsten Kategorien fokussiert.

---

## Die 24 KI-Muster

Der Skill erkennt und adressiert systematisch 24 typische KI-Schreibmuster in 4 Kategorien:

**📝 Inhaltsmuster** — Überbetonung von Bedeutung, Werbesprache, vage Zuschreibungen, schematische Ausblick-Abschnitte u.a.

**🔤 Sprach- und Grammatikmuster** — KI-Vokabular, negative Parallelismen, Dreier-Regel-Überdosis, elegant variation, falsche Bandbreiten u.a.

**🎨 Stilmuster** — Em-Dash-Overuse, Fettdruck-Overuse, Title-Case in Headlines, übermäßige Emoji-Nutzung u.a.

**💬 Kommunikations- und Füllmuster** — Sykophantie, Füllphrasen, übermäßige Qualifizierung, generische positive Schlusssätze u.a.

Die vollständige Liste mit Beispielen findest du in [`references/ai-patterns.md`](references/ai-patterns.md).

---

## Struktur

```
text-humanizer/
├── SKILL.md                      # Haupt-Skill-Definition mit Workflow
├── references/
│   ├── ai-patterns.md            # 24-Muster-Taxonomie (sprachneutral)
│   ├── de-rules.md               # Deutsche Regeln, Warnliste, Beispiele
│   └── en-rules.md               # English rules, warning list, examples
├── LICENSE
└── README.md
```

---

## Beispiel

**KI-generiert (Score: ~25/100):**
> In der heutigen Zeit ist es wichtig zu beachten, dass digitales Marketing eine entscheidende Rolle spielt. Es lässt sich sagen, dass Unternehmen, die in diesem Bereich investieren, von erheblichen Vorteilen profitieren können. Nicht nur die Reichweite, sondern auch die Konversionsrate kann durch gezielte Maßnahmen verbessert werden.

**Humanisiert (Score: ~85/100, Tonfall: professionell):**
> Digitales Marketing ist längst kein Nice-to-have mehr. Wer gezielt investiert, verbessert nicht nur seine Reichweite — auch die Konversionsrate zieht messbar an. Der entscheidende Unterschied liegt in der Strategie dahinter.

---

## Lizenz

MIT — siehe [LICENSE](LICENSE).

---

## Quellen und Inspiration

Die 24-Muster-Taxonomie basiert auf der Wikipedia-Richtlinie [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing). Einige Muster und Prinzipien wurden adaptiert aus:

- [blader/humanizer](https://github.com/blader/humanizer) — Englische Originalversion
- [op7418/humanizer-zh](https://github.com/op7418/humanizer-zh) — Chinesische Adaption mit erweiterter Muster-Systematik
- [hardikpandya/stop-slop](https://github.com/hardikpandya/stop-slop) — Qualitäts-Checkliste und Scoring-Ansatz

Der Verifikations-Loop und die sprachspezifischen Regelwerke (DE + EN) sind eigene Erweiterungen.
