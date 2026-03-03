# Minderheitenschutz

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Wie verhindert wird, dass Mehrheiten systematisch Minderheiten überstimmen

---

## 1. Problemstellung

Die Gap-Analyse der vier Grundlagentexte identifiziert Minderheitenschutz als eine der kritischsten konzeptionellen
Lücken. Kein Buch und keine bestehende Wiki-Seite adressiert die Frage: Was passiert, wenn eine Mehrheit der aktiven
Profile eine Entscheidung priorisiert, die Grundrechte einer Minderheit einschränkt?

Das ist kein theoretisches Problem. Die Schweizer Minarettverbotsinitiative (2009) ist das Standardbeispiel: 57,5% der
Abstimmenden stimmten für ein Bauverbot religiöser Bauten einer Minderheit. Das Ergebnis war formal demokratisch,
inhaltlich aber ein Grundrechtseingriff.

Jedes System, das Macht durch Aggregation von Stimmen erzeugt, muss erklären, wie es solche Szenarien handhabt. Das
lebende Stimmrecht hat dafür bisher keine Antwort.

---

## 2. Warum Aggregation allein nicht reicht

Die proportionale Priorisierung (siehe [[Aggregationsmodell]]) hat gegenüber binären Abstimmungen einen strukturellen
Vorteil: Minderheitenpositionen verschwinden nicht, sondern bleiben als Gewichtsanteil sichtbar. Wenn 15% der Profile
ein Thema hoch priorisieren, erscheint das im Legitimitätsindex.

Aber Sichtbarkeit ist kein Schutz. Auch ein sichtbares 15%-Gewicht kann von einem 60%-Gewicht überstimmt werden, wenn
das Aggregationsergebnis als Entscheidungsgrundlage dient.

Die Kernfrage lautet: Gibt es Entscheidungen, die auch bei Mehrheitspriorisierung nicht umgesetzt werden dürfen?

---

## 3. Drei Schutzmechanismen

### 3.1 Grundrechtsvorbehalt (Pflicht)

**Prinzip:** Bestimmte Themen sind der Priorisierung entzogen.

Das lebende Stimmrecht operiert innerhalb des Grundgesetzes. Art. 1 Abs. 1 GG ("Die Würde des Menschen ist unantastbar")
und die Grundrechte (Art. 1-19 GG) bilden eine nicht verhandelbare Grenze. Keine Priorisierung, unabhängig von der
Beteiligungsquote, darf zu Massnahmen führen, die Grundrechte verletzen.

**Umsetzung im System:**

- Jede Entscheidungsvorlage (siehe [[Informationsarchitektur]]) durchläuft eine Grundrechtsprüfung durch das
  Redaktionsgremium.
- Vorlagen, die erkennbar gegen Grundrechte verstossen, werden nicht zur Priorisierung zugelassen.
- Das Redaktionsgremium dokumentiert die Ablehnung mit Begründung.
- Gegen die Ablehnung kann Einspruch erhoben werden, über den ein erweitertes Gremium (mit juristischer Kompetenz)
  entscheidet.

**Beispiele für nicht zugelassene Vorlagen:**

- "Keine Moscheen in unserer Gemeinde" (Verstoss gegen Art. 4 GG, Religionsfreiheit)
- "Nur deutsche Staatsbürger dürfen im Park joggen" (Verstoss gegen Art. 3 GG, Gleichheitsgrundsatz)
- "Überwachungskameras in allen Wohnungen" (Verstoss gegen Art. 13 GG, Unverletzlichkeit der Wohnung)

**Grauzone:** Viele kommunale Entscheidungen berühren Grundrechte indirekt. Ein Bürgerhaushalt, der ausschliesslich
Projekte in wohlhabenden Vierteln priorisiert, verletzt kein Grundrecht, reproduziert aber strukturelle Ungleichheit.
Der Grundrechtsvorbehalt schützt vor offensichtlichen Verstössen, nicht vor subtiler Diskriminierung.

### 3.2 Qualifizierte Mehrheiten für sensible Themen (empfohlen)

**Prinzip:** Für Themen, die Minderheiten besonders betreffen, reicht eine einfache Priorisierungsmehrheit nicht aus.

**Mechanismus:**

Das Redaktionsgremium kann eine Vorlage als "grundrechtssensibel" einstufen. In diesem Fall gelten erhöhte
Anforderungen:

| Kategorie                      | Anforderung                                                  |
|--------------------------------|--------------------------------------------------------------|
| Reguläre Priorisierung         | Einfache Gewichtsmehrheit                                    |
| Grundrechtssensible Vorlage    | Mindestens 60% Gewichtsanteil UND mindestens 30% Beteiligung |
| Grundrechtsverletzende Vorlage | Nicht zugelassen (siehe 3.1)                                 |

**Kriterien für "grundrechtssensibel":**

- Vorlage betrifft erkennbar eine spezifische Bevölkerungsgruppe (religiös, ethnisch, sprachlich, sozial)
- Vorlage schränkt bestehende Nutzungsrechte öffentlicher Räume ein
- Vorlage verändert Zugangsbedingungen zu öffentlichen Leistungen

### 3.3 Minderheitenindikator in der Aggregation (empfohlen)

**Prinzip:** Das Aggregationsergebnis macht sichtbar, ob eine Minderheit strukturell überstimmt wird.

**Mechanismus:**

Neben dem Legitimitätsindex (Gesamtgewicht pro Projekt) wird ein Kohärenzindex berechnet:

```
Kohärenzindex = 1 - (Varianz der Gewichtsverteilung / Maximalvarianz)
```

**Interpretation:**

- Kohärenzindex nahe 1: Breiter Konsens, die meisten Profile verteilen ihr Gewicht ähnlich.
- Kohärenzindex nahe 0: Starke Polarisierung, zwei oder mehr Gruppen mit gegensätzlichen Präferenzen.

Ein niedriger Kohärenzindex ist ein Warnsignal: Das Ergebnis spiegelt keine breite Priorisierung wider, sondern einen
Mehrheits-Minderheits-Konflikt. In diesem Fall sollte die Kommune vor der Umsetzung eine Deliberation (Bürgerrat,
öffentliche Anhörung) einschalten.

**Wichtig:** Der Kohärenzindex verhindert keine Entscheidung. Er macht Konflikte sichtbar und gibt der Kommune die
Möglichkeit, informiert zu handeln.

---

## 4. Strukturelle Minderheiten im System

### 4.1 Nicht-Teilnehmende als "Minderheit"

Im lebenden Stimmrecht sind Nicht-Teilnehmende (DORMANT, NEUTRAL) keine Minderheit im politischen Sinne, sie haben sich
bewusst oder unbewusst aus der Priorisierung zurückgezogen. Ihre Interessen werden nicht durch das System vertreten.

Das ist eine bewusste Designentscheidung: Das System bildet den Willen der Aktiven ab, nicht den hypothetischen Willen
aller. Die Legitimationsschwellen (siehe [[Legitimationsschwelle]]) machen transparent, wie viele Bürger tatsächlich
beteiligt sind.

### 4.2 Digital Ausgeschlossene

Bürger ohne Internetzugang oder technische Kompetenz sind eine strukturelle Minderheit, die das System systematisch
unterrepräsentiert. Die Barrierefreiheitsmassnahmen (Bürgeramt-Terminal, gedrucktes Abstimmungsbüchlein,
siehe [[Identitätsverifizierung]]) reduzieren dieses Problem, lösen es aber nicht vollständig.

**Empfehlung:** Im Pilot sollte aktiv erhoben werden, welche Bevölkerungsgruppen nicht teilnehmen, und ob es
systematische Muster gibt (Alter, Einkommen, Bildung, Migrationshintergrund). Diese Daten sind anonymisiert zu erheben
und öffentlich zu berichten.

### 4.3 Themenspezifische Minderheiten

In einem System mit themenspezifischer Delegation können Minderheiten in einem Bereich Mehrheiten in einem anderen sein.
Eine kleine Gruppe, die Radwege hoch priorisiert, kann gleichzeitig Teil einer grossen Gruppe sein, die Schulneubauten
priorisiert. Die proportionale Priorisierung bildet diese Mehrdimensionalität ab, binäre Abstimmungen nicht.

---

## 5. Abgrenzung: Was Minderheitenschutz im lebenden Stimmrecht NICHT ist

- **Kein Vetorecht:** Keine Minderheit kann eine Priorisierung blockieren (ausser über den Grundrechtsvorbehalt, der für
  alle gilt).
- **Kein Minderheitenquorum:** Es gibt keine reservierten Stimmanteile für bestimmte Gruppen.
- **Keine positive Diskriminierung:** Das System bevorzugt keine Gruppe, es schützt vor Grundrechtsverletzungen.
- **Kein Ersatz für Antidiskriminierungsrecht:** Das AGG und EU-Richtlinien gelten unabhängig vom System.

---

## 6. Verhältnis zu den Büchern

Minderheitenschutz wird in keinem der vier Grundlagentexte explizit thematisiert. Das ist die auffälligste
konzeptionelle Lücke. Band 2 (Die souveräne Zivilisation) argumentiert implizit, dass die Persistenz des politischen
Profils und die Möglichkeit der Profilrücknahme (DORMANT) als Schutz dienen. Das reicht nicht. Ein Bürger, der seine
Moschee nicht bauen darf, weil 60% der Profile dagegen priorisiert haben, hat nichts von seinem DORMANT-Zustand.

Diese Wiki-Seite schliesst die Lücke mit drei konkreten Mechanismen. Die Bücher bleiben abgeschlossene Werke.

---

## 7. Empfehlung für Phase 1

Für den kommunalen Pilot wird empfohlen:

1. Grundrechtsvorbehalt als nicht verhandelbare Systemregel implementieren.
2. Redaktionsgremium um mindestens eine Person mit juristischer Grundrechtskompetenz erweitern (kann externe Beratung
   sein).
3. Qualifizierte Mehrheit (60% + 30% Beteiligung) für grundrechtssensible Vorlagen aktivieren.
4. Kohärenzindex in das Aggregationsergebnis aufnehmen und öffentlich anzeigen.
5. Bei Kohärenzindex unter 0.3 empfehlen, vor Umsetzung eine öffentliche Anhörung durchzuführen.
6. Demografische Beteiligungsanalyse (anonymisiert) nach 6 Monaten Pilot erstellen.

**Minimalanforderung:** Ohne Grundrechtsvorbehalt DARF keine Priorisierung stattfinden. Ein System, das Grundrechte zur
Abstimmung stellt, ist kein Demokratieinstrument, sondern ein Risiko.

---

## 8. Offene Fragen

- Wer entscheidet im Zweifelsfall, ob eine Vorlage "grundrechtssensibel" oder "grundrechtsverletzend" ist? Das
  Redaktionsgremium hat keine Rechtsprechungskompetenz.
- Soll es ein formales Beschwerdeverfahren geben, wenn eine Minderheit sich durch ein Priorisierungsergebnis
  diskriminiert fühlt?
- Wie wird mit dem Spannungsfeld zwischen Meinungsfreiheit und Diskriminierungsschutz umgegangen (z.B. Vorlage "Kein
  Geld für Gender-Projekte")?
- Reicht der Kohärenzindex als Warnsystem, oder braucht es ein expliziteres Minderheiten-Monitoring?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Aggregationsmodell]], [[Informationsarchitektur]], [[Delegationslimits]], [[Legitimationsschwelle]]*
