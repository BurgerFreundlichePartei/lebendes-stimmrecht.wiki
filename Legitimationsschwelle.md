# Legitimationsschwelle

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Wann ein Priorisierungsergebnis als demokratisch legitimiert gelten darf

---

## 1. Problemstellung

Das Aggregationsmodell (siehe [[Aggregationsmodell]], Abschnitt 5.3) definiert drei Beteiligungsstufen: unter 10% ("
geringe Beteiligung"), 10-20% ("Indikation"), über 20% ("repräsentativ"). Das ist ein Anfang, aber keine vollständige
Antwort auf die Frage: Wann darf ein Priorisierungsergebnis als Grundlage für reale Entscheidungen dienen?

Das Problem hat zwei Dimensionen:

- **Politisch:** Ein Ergebnis mit 3% Beteiligung ist formal ein Aggregat, aber politisch angreifbar. Jeder Kritiker kann
  sagen: "Das ist nicht der Bürgerwille, das sind ein paar Aktivisten."
- **Rechtlich:** Die juristische Herleitung (siehe Wiki: Juristische Herleitung) argumentiert, das lebende Stimmrecht
  erzeuge "Legitimationsdruck, nicht Rechtsbruch". Aber Legitimationsdruck entsteht nur, wenn die Beteiligung hoch genug
  ist, um als repräsentativ wahrgenommen zu werden.

Die Bücher adressieren das Thema widersprüchlich:

- **Whitepaper:** "Politische Passivität führt nicht zu Machtverlust" (bedeutet: kein Quorum, weil jede Stimme zählt
  unabhängig von der Beteiligung).
- **Spezifikation:** "20% Aktivierung als Erfolgskriterium" (bedeutet: es gibt doch ein implizites Quorum).
- **Band 3 (Globale Souveränität):** "Der Bürgerauftrag entsteht aus der Aggregation" (ohne Schwellenwert).

Diese Seite klärt das Spannungsfeld und definiert ein differenziertes Schwellenmodell.

---

## 2. Warum ein festes Quorum problematisch ist

### 2.1 Das klassische Quorumsproblem

In der direkten Demokratie (Bürgerentscheide, Volksentscheide) ist ein Quorum üblich: Mindestens X% der Wahlberechtigten
müssen teilnehmen, damit das Ergebnis gültig ist. In den deutschen Bundesländern liegt das Quorum für Bürgerentscheide
zwischen 10% und 30%.

Das Problem: Gegner einer Initiative können durch Boykott das Quorum verhindern, statt sich inhaltlich
auseinanderzusetzen. Das Quorum bestraft Engagement und belohnt Passivität. In Hamburg wurden mehrere Volksentscheide
allein durch Quorums-Boykott ausgehebelt, obwohl die Mehrheit der Abstimmenden dafür war.

### 2.2 Warum das lebende Stimmrecht anders ist

Das lebende Stimmrecht ist kein Volksentscheid. Es erzeugt keine bindenden Ja/Nein-Entscheidungen, sondern eine
gewichtete Priorisierung. Das Ergebnis ist eine Empfehlung an den Gemeinderat, keine rechtskräftige Entscheidung.

Deshalb wäre ein hartes Quorum (unter X% = ungültig) kontraproduktiv: Es würde ein konsultatives Instrument mit den
Regeln eines bindenden Entscheids belasten.

---

## 3. Differenziertes Schwellenmodell

Statt eines harten Quorums verwendet das lebende Stimmrecht ein Transparenzmodell: Jedes Ergebnis wird veröffentlicht,
aber mit einer Legitimationskennzeichnung versehen, die der Kommune hilft, das Ergebnis einzuordnen.

### 3.1 Fünf Legitimationsstufen

| Beteiligung (% der wahlberechtigten Bürger) | Kennzeichnung | Empfohlene Handlung                                                                                         |
|---------------------------------------------|---------------|-------------------------------------------------------------------------------------------------------------|
| < 5%                                        | Marginal      | Ergebnis wird veröffentlicht, aber nicht als Bürgerwille kommuniziert. Ursachenanalyse empfohlen.           |
| 5% - 10%                                    | Gering        | Ergebnis dient als Stimmungsbild. Keine Umsetzungsempfehlung.                                               |
| 10% - 20%                                   | Indikativ     | Ergebnis wird dem Gemeinderat als Indikation vorgelegt. Eigenständige Ratsentscheidung bleibt erforderlich. |
| 20% - 40%                                   | Repräsentativ | Ergebnis gilt als belastbare Bürgerpriorität. Gemeinderat sollte Abweichung öffentlich begründen.           |
| > 40%                                       | Hochlegitim   | Ergebnis hat hohe demokratische Legitimität. Nichtbeachtung durch den Rat ist politisch schwer vertretbar.  |

### 3.2 Berechnung der Beteiligungsquote

```
Beteiligungsquote = Anzahl aktiver Profile / Anzahl wahlberechtigter Bürger der Kommune

Aktive Profile = Profile im Zustand DIRECT oder DELEGATED
Nicht aktiv   = Profile im Zustand NEUTRAL oder DORMANT + nicht registrierte Bürger
```

**Wichtig:** Die Bezugsgrösse ist die Gesamtzahl der Wahlberechtigten, nicht die Zahl der registrierten Profile. Ein
System mit 5.000 registrierten Profilen bei 50.000 Wahlberechtigten hat bei 4.000 aktiven Profilen eine
Beteiligungsquote von 8% (nicht 80%).

### 3.3 Themenspezifische Beteiligung

Da das lebende Stimmrecht themenspezifische Konfiguration erlaubt, kann die Beteiligung pro Thema variieren. Ein Bürger
kann für Schulneubauten aktiv sein (DIRECT) und für Radwege nicht konfiguriert (NEUTRAL).

**Konsequenz:** Die Legitimationsstufe wird pro Abstimmungsgegenstand berechnet, nicht global. Ein Thema kann "
repräsentativ" sein, während ein anderes "gering" ist.

---

## 4. Sonderfälle

### 4.1 Steigende Beteiligung über Zeit

Das lebende Stimmrecht ist kein punktuelles Ereignis. Profile können jederzeit konfiguriert werden. Das bedeutet: Die
Beteiligungsquote kann während einer laufenden Priorisierungsrunde steigen.

**Empfehlung:** Die Legitimationsstufe wird zum Stichtag (Ende der Priorisierungsrunde) berechnet, nicht laufend. Das
verhindert, dass ein Ergebnis seine Legitimationsstufe während der Veröffentlichung ändert.

### 4.2 Rückläufige Beteiligung

Wenn die Beteiligungsquote von Runde zu Runde sinkt, ist das ein Warnsignal: Die Bürger verlieren das Interesse oder das
Vertrauen. Das System sollte einen Beteiligungstrend anzeigen:

```
Trend = Beteiligungsquote(aktuelle Runde) - Beteiligungsquote(vorherige Runde)
```

Ein negativer Trend über drei aufeinanderfolgende Runden sollte eine Evaluation auslösen: Warum sinkt die Beteiligung?
Sind die Themen relevant? Ist die Informationsbereitstellung ausreichend?

### 4.3 Sehr hohe Beteiligung bei kontroversen Themen

Wenn ein Thema plötzlich 50% Beteiligung erreicht (während andere bei 15% liegen), ist das ein Indikator für
Mobilisierung, möglicherweise durch externe Kampagnen. Hohe Beteiligung ist grundsätzlich positiv, aber sprunghafte
Anstiege sollten im Kontext des Kohärenzindex (siehe [[Minderheitenschutz]], Abschnitt 3.3) bewertet werden.

---

## 5. Verhältnis zum Gemeinderat

Das lebende Stimmrecht erzeugt im Pilot keine rechtlich bindenden Entscheidungen. Der Gemeinderat bleibt das
Entscheidungsorgan. Die Legitimationsstufen definieren den politischen Erwartungsdruck:

| Legitimationsstufe | Pflicht des Gemeinderats                              |
|--------------------|-------------------------------------------------------|
| Marginal / Gering  | Kenntnisnahme                                         |
| Indikativ          | Kenntnisnahme und Stellungnahme                       |
| Repräsentativ      | Öffentliche Begründung bei Abweichung                 |
| Hochlegitim        | Öffentliche Begründung und Ratsdebatte bei Abweichung |

**Wichtig:** Auch bei "hochlegitim" hat der Rat das Recht, anders zu entscheiden. Das lebende Stimmrecht ersetzt den Rat
nicht, es ergänzt seine Informationsbasis und erhöht den Legitimationsdruck.

---

## 6. Langfristperspektive: Von Empfehlung zu Bindung

Der Pilot arbeitet rein konsultativ. Langfristig ist eine Stufung denkbar:

- **Phase 1 (Pilot):** Rein konsultativ, alle Stufen sind Empfehlungen.
- **Phase 2 (Etabliert):** Ab "repräsentativ" muss der Rat eine Abweichung begründen (soft binding).
- **Phase 3 (Reif):** Ab "hochlegitim" wird das Ergebnis bindend, ausser der Rat überstimmt mit qualifizierter
  Mehrheit (hard binding mit Veto).

Diese Stufung erfordert Änderungen der Gemeindeordnung und ist nicht Gegenstand des Pilots. Sie wird hier als
Perspektive dokumentiert, nicht als Spezifikation.

---

## 7. Verhältnis zu den Büchern

Das Whitepaper postuliert: "Politische Passivität führt nicht zu Machtverlust." Das ist konzeptionell richtig, jedes
Profil behält sein Gewicht unabhängig von der Gesamtbeteiligung. Es widerspricht aber nicht dem Schwellenmodell, das die
Legitimität des Aggregats (nicht des Einzelprofils) bewertet.

Die Spezifikation nennt 20% als Erfolgskriterium, was dieser Seite als Schwelle zwischen "indikativ" und "repräsentativ"
entspricht. Die Differenzierung in fünf Stufen geht über die Bücher hinaus.

Die Bücher bleiben abgeschlossene Werke. Neue Erkenntnisse fliessen in das Wiki, nicht zurück in die Bücher.

---

## 8. Empfehlung für Phase 1

Für den kommunalen Pilot wird empfohlen:

1. Fünf Legitimationsstufen implementieren und im Dashboard anzeigen.
2. Bezugsgrösse: Gesamtzahl der Wahlberechtigten (nicht registrierte Profile).
3. Berechnung pro Abstimmungsgegenstand (nicht global).
4. Stichtagsberechnung am Ende jeder Priorisierungsrunde.
5. Beteiligungstrend über Runden hinweg anzeigen.
6. Ratsbeschluss vor Pilotstart: Ab welcher Stufe ist eine Stellungnahme erforderlich?

**Minimalanforderung:** Die Legitimationsstufe MUSS Teil jeder Ergebniskommunikation sein. Ein Aggregationsergebnis ohne
Beteiligungsquote und Legitimationskennzeichnung ist nicht veröffentlichungsfähig.

---

## 9. Offene Fragen

- Sollen die Schwellenwerte bundesweit einheitlich sein oder pro Kommune festgelegt werden?
- Wie wird mit dem Paradox umgegangen, dass niedrige Beteiligung das System delegitimiert, aber ein Quorum die falsche
  Antwort ist?
- Ab welcher Beteiligungsquote ist ein Übergang zu bindenden Entscheidungen politisch realistisch?
- Soll die Beteiligungsquote gewichtet werden (z.B. höheres Gewicht für erstmalige Teilnehmer, um Mobilisierung neuer
  Bürger sichtbar zu machen)?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Aggregationsmodell]], [[Minderheitenschutz]], [[Informationsarchitektur]], [[Operatives Modell]]*
