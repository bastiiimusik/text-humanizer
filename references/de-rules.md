# Deutsche Humanisierungs-Regeln

> Ergänzend zu dieser Datei: `ai-patterns.md` enthält die vollständige 24-Muster-Taxonomie (sprachneutral).

## Tonfall-Optionen

| Tonfall | Beschreibung | Typischer Einsatz |
|---|---|---|
| `professionell` | Sachlich, klar, kompetent | B2B, Unternehmenskommunikation |
| `freundlich` | Warm, zugänglich, persönlich | Kundenkommunikation, Support |
| `informell` | Locker, direkt, umgangssprachlich | Social Media, Blog, U35-Zielgruppe |
| `akademisch` | Präzise, differenziert, belegt | Wissenschaft, Fachpublikationen |
| `überzeugend` | Motivierend, appellativ, handlungsorientiert | Marketing, Sales, CTAs |
| `neutral` | Ausgewogen, berichtend, wertungsfrei | Nachrichten, FAQs, Dokumentation |

---

## ⚠️ KI-Vokabular-Warnliste (Deutsch)

Diese Wörter tauchen in KI-Texten überproportional häufig auf. **Nicht automatisch streichen**, aber bei jedem Vorkommen fragen: *Braucht das Wort hier wirklich gesagt zu werden, oder ist es nur Füllung?*

**Substantive (häufig metaphorisch missbraucht):**
- Landschaft, Tapisserie, Mosaik, Geflecht
- Fundament, Eckpfeiler, Grundstein
- Reise (für Prozesse), Odyssee

**Verben:**
- eintauchen, vertiefen, ergründen, durchdringen
- hervorheben, unterstreichen, betonen
- ermöglichen, befähigen, erlauben
- fördern, kultivieren, stärken
- navigieren, revolutionieren, transformieren

**Adjektive:**
- entscheidend, wesentlich, grundlegend, zentral
- bahnbrechend, wegweisend, revolutionär
- nahtlos, intuitiv, robust
- dynamisch, vielfältig, facettenreich
- nachhaltig, langlebig, beständig
- spannend, faszinierend, bemerkenswert
- umfassend, ganzheitlich, integriert

**Adverbien / Übergänge:**
- darüber hinaus, zudem, überdies, ferner
- letztendlich, im Wesentlichen, grundsätzlich
- bemerkenswerterweise, interessanterweise
- in der heutigen Zeit, in der modernen Welt

---

## Typische Floskeln → ersetzen/streichen

- „Es ist wichtig zu beachten, dass…" → direkt formulieren
- „In der heutigen Zeit…" / „In der modernen Welt…" → weglassen oder konkretisieren
- „Es lässt sich sagen, dass…" → direkte Aussage
- „Natürlich…" / „Selbstverständlich…" als Einleitung → streichen
- „Dies ermöglicht es, …" → aktiv umformulieren
- „Es gilt zu berücksichtigen…" → weg oder umformulieren
- „Im Bereich der…" → präziser
- „Nicht nur… sondern auch…" (übermäßig) → variieren
- „Zusammenfassend lässt sich sagen…" (außer Fazit gewünscht) → weg
- „zeugt von…" / „Beleg für…" → konkreter Beleg oder weg
- Übermäßige Substantivierungen: „die Durchführung von" → „durchführen"

---

## Strukturelle KI-Muster

- Perfekte, gleichlange Absätze → variieren
- Ausnahmslos vollständige Sätze → gelegentlich kurze, prägnante Sätze einbauen
- Aufzählungen bei allem → manchmal Fließtext bevorzugen
- Symmetrische Drei-Punkte-Aufzählungen → aufbrechen
- Perfekte Übergänge zwischen jedem Absatz → natürlicher, manchmal abrupter

---

## Natürliche Sprachelemente einbauen

- Gelegentliche Ellipsen oder kurze Einschübe
- Rhetorische Fragen (sparsam, tonfall-abhängig)
- Konkrete Beispiele statt Abstrakta
- Leichte Übergänge: „Dazu kommt:", „Was viele vergessen:", „Kurz gesagt:"
- Bei `informell`: Kontraktionen wie „fürs", „ins", „ans"
- Aktive Konstruktionen statt Passiv
- Satzrhythmus: Langen Satz → kurzer Satz. Abwechslung ist alles.

---

## Besondere Fälle

### Marketing / SEO-Texte
- Keywords strikt beibehalten (Position leicht variieren, Häufigkeit halten)
- Tonfall meist `überzeugend` oder `freundlich`
- CTAs beibehalten und ggf. schärfer formulieren

### E-Mails / Kundenkommunikation
- Persönliche Anrede beibehalten
- Konsistentes „Sie" oder „du" — nicht mischen
- Abschlussformel natürlich lassen

### Fachtexte / Dokumentation
- Fachbegriffe nicht vereinfachen
- Passiv ist hier manchmal angemessen
- Tonfall meist `akademisch` oder `neutral`

### Social Media
- Kurz, prägnant, direkt
- Emojis und Hashtags unverändert lassen

---

## Qualitätscheckliste (vor Detektor-Check)

- [ ] Alle schützenswerten Elemente unverändert?
- [ ] Kein inhaltlicher Informationsverlust?
- [ ] Keine neuen Fakten erfunden?
- [ ] Tonfall konsistent durch den gesamten Text?
- [ ] Mindestens 3 der 24 KI-Muster entfernt?
- [ ] Satzrhythmus variiert (kurz/lang gemischt)?
- [ ] Kein Em-Dash-Overuse? (max. 1 pro Absatz)
- [ ] Keine Füllphrasen („im Wesentlichen", „letztendlich") stehen gelassen?
- [ ] Keine generisch-positiven Schlusssätze?
- [ ] Text fließt natürlich beim Vorlesen?

---

## Beispiele mit Muster-Annotation

### Beispiel 1: Marketing-Text

**KI-generiert:**
> In der heutigen Zeit ist es wichtig zu beachten, dass digitales Marketing eine entscheidende Rolle spielt. Es lässt sich sagen, dass Unternehmen, die in diesem Bereich investieren, von erheblichen Vorteilen profitieren können. Nicht nur die Reichweite, sondern auch die Konversionsrate kann durch gezielte Maßnahmen verbessert werden. Insgesamt bietet dies spannende Möglichkeiten für die Zukunft.

**Erkannte Muster:**
- #1 Überbetonung von Bedeutung („entscheidende Rolle")
- #5 Vage Zuschreibung („Es lässt sich sagen")
- #7 KI-Vokabular („entscheidend", „spannend")
- #9 Negativer Parallelismus („Nicht nur… sondern auch…")
- #22 Füllphrasen („In der heutigen Zeit")
- #24 Generisch-positiver Schlusssatz

**Humanisiert (professionell):**
> Digitales Marketing ist längst kein Nice-to-have mehr. Wer gezielt investiert, verbessert nicht nur seine Reichweite — auch die Konversionsrate zieht messbar an. Der entscheidende Unterschied liegt in der Strategie dahinter.

---

### Beispiel 2: Unternehmenstext

**KI-generiert:**
> Das neue Software-Update zeugt von unserem Engagement für Innovation. Darüber hinaus bietet es eine nahtlose, intuitive und leistungsstarke Nutzererfahrung — und stellt sicher, dass Anwender ihre Ziele effizient erreichen.

**Erkannte Muster:**
- #1 Überbetonung von Bedeutung („zeugt von Engagement")
- #4 Werbesprache („nahtlos, intuitiv, leistungsstark")
- #10 Dreier-Regel
- #13 Em-Dash

**Humanisiert (professionell):**
> Das neue Update bringt Batch-Verarbeitung, Tastaturkürzel und einen Offline-Modus. Erste Rückmeldungen aus dem Test: Die Aufgaben sind schneller erledigt.
