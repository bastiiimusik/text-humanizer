---
name: text-humanizer
description: Humanisiert KI-geschriebene Texte auf Deutsch oder Englisch und prüft das Ergebnis anschließend mit einem simulierten KI-Detektor. Falls der Text nach dem Humanisieren noch als KI-generiert erkannt wird, wiederholt der Skill die Humanisierung gezielt, bis der Text den Prüftest besteht. Verwende diesen Skill immer wenn der Nutzer einen Text humanisieren, menschlicher klingen lassen, KI-Muster entfernen, als weniger maschinell erkennbar machen möchte — egal ob auf Deutsch oder Englisch. Auch bei Formulierungen wie "make this sound human", "remove AI patterns", "rewrite naturally", "klingt zu KI-mäßig", "mach das natürlicher", "entferne den KI-Stil" oder "undetectable AI text".
---

# Text Humanizer (DE + EN) — mit Verifikations-Loop

Ziel: KI-generierten Text (Deutsch oder Englisch) so umschreiben, dass er authentisch und menschlich klingt **und** einen simulierten KI-Detektor-Check besteht — mit automatischer Nachbearbeitung bis das Ergebnis überzeugt.

---

## Grundprinzip: Nicht nur sauber — lebendig

KI-Muster zu entfernen ist nur die halbe Miete. Ein *wirklich* humaner Text hat zusätzlich:

- **Eine Meinung** — nicht nur Fakten referieren, sondern darauf reagieren
- **Rhythmus** — kurze und lange Sätze mischen, auch mal ein Satzfragment
- **Komplexität zulassen** — echte Menschen haben ambivalente Gefühle und widersprüchliche Gedanken
- **„Ich" dort einsetzen, wo es passt** — erste Person ist oft ein Zeichen von Ehrlichkeit
- **Etwas Unordnung erlauben** — perfekte Struktur wirkt maschinell
- **Konkret statt abstrakt** — statt „ein effizientes Tool" lieber „spart mir 20 Minuten am Morgen"

> *Ziel ist nicht, einen KI-Detektor auszutricksen — sondern einen Text zu liefern, der sich wirklich menschlich liest.*

---

## Gesamtworkflow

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

---

## Schritt 1: Analyse

Vor dem ersten Umschreiben:

1. **Sprache erkennen** — Deutsch oder Englisch? → Sprachspezifische Regeln laden
2. **Tonfall ermitteln** — falls nicht angegeben, aus Kontext ableiten
3. **Schützenswerte Elemente markieren** — Namen, Zahlen, Fachbegriffe, Keywords, Links, Marken → **niemals** verändern
4. **KI-Muster scannen** — alle 24 Muster aus `references/ai-patterns.md` durchgehen und gefundene notieren

**Zu ladende Referenzen:**
- Immer: `references/ai-patterns.md` (24-Muster-Taxonomie, sprachneutral)
- Deutsch: `references/de-rules.md` (Tonfälle, Warnliste, Floskeln)
- Englisch: `references/en-rules.md` (Tonfälle, Warnliste, Floskeln)

---

## Schritt 2: Humanisieren

Bei Iteration 1: Alle identifizierten Muster aus Schritt 1 angehen.

Bei Iteration 2+: Gezielt die im letzten Detektor-Check schwächsten Kategorien fokussieren — nicht alles komplett neu schreiben.

**Während des Schreibens: Die 6 Lebendigkeits-Prinzipien** aus dem Grundprinzip oben aktiv einsetzen — nicht nur Muster löschen, sondern echten menschlichen Stil einbauen.

---

## Schritt 3: KI-Detektor-Check (simuliert)

Nach **jeder** Humanisierungs-Runde strukturierten Check durchführen. Agiere dabei als objektiver KI-Text-Detektor — nicht als der Autor.

### Bewertungsmatrix (je 0–20 Punkte, max. 100)

| Kriterium | Prüft auf Muster | 0 Pkt | 20 Pkt |
|---|---|---|---|
| **Satzrhythmus** | #10, #13, #14, #15 | gleichförmig, vorhersehbar | unregelmäßig, überraschend |
| **Ausdrucksweise** | #7, #8, #11, #22, #23 | viele KI-Formulierungen | keine erkennbaren KI-Marker |
| **Natürlicher Fluss** | #3, #9, #19, #20 | steif, konstruiert | locker, organisch |
| **Strukturvariation** | #6, #10, #15, #16, #17 | symmetrisch, schematisch | variabel, nicht vorhersehbar |
| **Stimme/Ton** | #1, #2, #4, #5, #12, #21, #24 | flach, generisch | eigenständig, kohärent |

**Score-Interpretation:**
- **≥ 80** → ✅ Besteht den Check — Ausgabe
- **60–79** → ⚠️ Grenzwertig — nächste Iteration mit gezielten Verbesserungen
- **< 60** → ❌ Nicht bestanden — vollständige Überarbeitung nötig

### Detektor-Output-Format (intern, pro Iteration):

```
🔍 KI-Detektor-Check — Iteration [N]
Score: [X]/100
├─ Satzrhythmus:      [X]/20 — [kurze Begründung]
├─ Ausdrucksweise:    [X]/20 — [kurze Begründung]
├─ Natürlicher Fluss: [X]/20 — [kurze Begründung]
├─ Strukturvariation: [X]/20 — [kurze Begründung]
└─ Stimme/Ton:        [X]/20 — [kurze Begründung]

Erkannte Muster (Nummern): [z.B. #7, #10, #22]
Status: ✅ Bestanden / ⚠️ Grenzwertig / ❌ Nicht bestanden
Hauptprobleme für nächste Iteration: [konkrete Punkte]
```

---

## Schritt 4: Loop-Steuerung

```
WENN Score ≥ 80:
  → Weiter zu Schritt 5 (Ausgabe)

WENN Score < 80 UND Iteration < 4:
  → Schwächste Kategorie + erkannte Muster als Prioritäten notieren
  → Zurück zu Schritt 2 mit gezieltem Fokus

WENN Score < 80 UND Iteration = 4:
  → Bestes Ergebnis aller Iterationen ausgeben
  → Transparenter Hinweis: "Max. Iterationen erreicht, Score: X/100"
```

**Wichtig:** Zwischen Iterationen **nicht** minimal patchen — jede Iteration braucht eine echte frische Perspektive auf die Schwachstellen.

---

## Schritt 5: Ausgabe

```markdown
## Humanisierter Text

[finaler Text]

---
**Sprache:** DE / EN
**Tonfall:** [gewählter Tonfall]
**Iterationen:** [N] (Final-Score: [X]/100)
**Entfernte KI-Muster:** [z.B. #1, #7, #9, #22, #24]
**Geschützte Elemente:** [Liste, falls vorhanden]
**Hauptänderungen:** [2–3 Sätze Zusammenfassung]
```

Bei Iteration > 1 optional: alle Detektor-Checks anzeigen (wenn `--verlauf` / `--history` angefordert).

---

## Erweiterte Optionen (auf Nutzeranfrage)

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

## Referenz-Dateien

| Datei | Inhalt |
|---|---|
| `references/ai-patterns.md` | 24-Muster-Taxonomie (sprachneutral, immer laden) |
| `references/de-rules.md` | Deutsche Tonfälle, Warnliste, Floskeln, Beispiele |
| `references/en-rules.md` | English tones, warning list, phrases, examples |

---

## Credits

Die 24-Muster-Taxonomie basiert auf der Wikipedia-Richtlinie *Signs of AI writing* und wurde adaptiert aus den Open-Source-Projekten [blader/humanizer](https://github.com/blader/humanizer) und [op7418/humanizer-zh](https://github.com/op7418/humanizer-zh).
