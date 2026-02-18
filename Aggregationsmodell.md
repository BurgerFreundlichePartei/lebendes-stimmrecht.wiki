# Aggregationsmodell

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Wie aus individuellen Profilen kollektive Prioritäten entstehen

---

## 1. Problemstellung

Das lebende Stimmrecht definiert Macht als "fortlaufend berechnete Funktion konfigurierter politischer Profile" (
Spezifikation, Abschnitt 12). Alle vier Grundlagentexte benennen Aggregation als Kernelement:

- **Whitepaper:** "gewichtete, dynamische Zustimmung" statt "Mehrheit gewinnt"
- **Spezifikation:** "Aggregation MUSS transparent, reproduzierbar, zeitaktuell sein"
- **Band 2 (Die souveräne Zivilisation), Glossar:** Aggregation ist "mathematisch transparent"
- **Band 3 (Globale Souveränität), Kapitel 6:** "Der Bürgerauftrag entsteht aus der Aggregation politischer Profile
  vieler Menschen"

Keiner dieser Texte definiert jedoch den konkreten Mechanismus. Diese Seite schliesst diese Lücke.

---

## 2. Grundsätze der Aggregation

Jedes Aggregationsmodell im Kontext des lebenden Stimmrechts MUSS folgende Eigenschaften erfüllen:

- **Transparenz:** Der Berechnungsweg ist öffentlich dokumentiert und nachvollziehbar.
- **Reproduzierbarkeit:** Gleiche Eingaben führen immer zum gleichen Ergebnis.
- **Auditierbarkeit:** Unabhängige Dritte können das Ergebnis prüfen.
- **Reversibilität:** Änderungen an Profilen wirken sofort auf das Aggregat.
- **Datenschutz:** Aus dem Aggregat dürfen keine Rückschlüsse auf Einzelprofile möglich sein.

Diese Grundsätze gelten unabhängig von der konkreten Methode.

---

## 3. Drei Aggregationsebenen

Das Modell unterscheidet drei Ebenen, die sich in Komplexität und Anwendungsbereich unterscheiden.

### 3.1 Kommunale Ebene: Proportionale Priorisierung

**Anwendung:** Pilot-Szenario, Bürgerhaushalt, Investitionspriorisierung

**Mechanismus:**
Jeder Bürger verteilt sein Stimmgewicht (1.0) auf die zur Abstimmung stehenden Projekte. Die Verteilung ist frei
konfigurierbar.

**Beispiel:**

Ein Bürger verteilt:

- Schulneubau: 0.5
- Radwege: 0.3
- Parkanlage: 0.2

Die Summe aller Verteilungen über alle aktiven Profile ergibt den Legitimitätsindex.

**Formale Darstellung:**

```
Für Projekt P gilt:
  Score(P) = Summe über alle aktiven Profile i: gewicht_i(P) * stimmgewicht_i
```

Dabei ist `stimmgewicht_i` normalerweise 1.0, ausser bei Delegation (dann trägt der Delegierte das addierte Gewicht).

**Ergebnis:** Eine prozentuale Rangfolge aller Projekte, die der Stadtrat als Entscheidungsgrundlage erhält.

**Warum dieses Modell:**
Es ist das einfachste Modell, das trotzdem mehr als binäre Ja/Nein-Abstimmungen ermöglicht. Bürger können Prioritäten
ausdrücken, nicht nur Präferenzen. Es ist für kommunale Anwendungen ausreichend und leicht erklärbar.

### 3.2 Nationale Ebene: Gewichtete Profil-Aggregation

**Anwendung:** Themenbasierte Legitimationsmessung, Mandatsrückkopplung

**Mechanismus:**
Profile definieren Wertepräferenzen (Band 3, Kapitel 6): Prioritäten, tolerierbare Risiken, Mandatsgrenzen. Aggregation
auf nationaler Ebene erzeugt keine Einzelentscheidungen, sondern einen "Makrokompass" (Band 3).

**Drei Formen des Bürgerauftrags** (nach Band 3):

- Wertebasierte Leitlinien: z.B. "Bildung vor Infrastruktur"
- Mandatsdefinitionen: z.B. "Verteidigungsausgaben max. 2% BIP"
- Grenzdefinitionen: z.B. "Keine Privatisierung öffentlicher Grundversorgung"

**Aggregation:** Proportionale Gewichtung über alle aktiven Profile. Das Ergebnis ist keine Entscheidung, sondern ein
sichtbarer Mandatsrahmen, gegen den politische Entscheidungen abgeglichen werden können.

### 3.3 Globale Ebene: Mandatsgrenzen-Definition

**Anwendung:** Globale Souveränität (Band 3)

**Mechanismus:**
Auf globaler Ebene aggregiert das System keine Stimmen zu Entscheidungen, sondern definiert Mandatsgrenzen für
Governance-Module (Band 3, Kapitel 23). Die Aggregation erzeugt Kernmandate, optionale Mandate und Ausschlusszonen.

Dieser Bereich ist architektonisch, nicht operativ. Konkrete Spezifikation erfolgt, wenn die kommunale und nationale
Ebene erprobt sind.

---

## 4. Umgang mit Delegation in der Aggregation

Delegation verändert das Stimmgewicht, nicht den Mechanismus.

**Regeln:**

- Ein Profil im Zustand DELEGATED trägt sein Gewicht (1.0) auf das Zielprofil über.
- Kaskadierte Delegationen addieren sich: Wenn A an B delegiert und C an B delegiert, hat B ein Stimmgewicht von 3.0.
- Die eigene Stimme überschreibt immer die Delegation (Architektur, Abschnitt 9).
- Das Stimmgewicht jedes Profils ist öffentlich sichtbar (nicht die Identität, aber das Gewicht).

**Beispiel:**

Profil B hat Stimmgewicht 3.0 (eigene + 2 Delegationen) und verteilt:

- Schulneubau: 0.6
- Radwege: 0.4

Das ergibt: Schulneubau +1.8, Radwege +1.2 im Gesamtaggregat.

---

## 5. Sonderfälle

### 5.1 Ruhende Profile (DORMANT)

Ruhende Profile fliessen nicht in die Aggregation ein. Ihr Stimmgewicht wird nicht verteilt, nicht gelöscht, nicht
umverteilt. Es ruht.

Das bedeutet: Das Aggregat spiegelt nur die Präferenzen aktiver Teilnehmer wider. Die Legitimationskraft des Ergebnisses
steigt mit der Beteiligungsquote.

### 5.2 Neutrale Profile (NEUTRAL)

Neutrale Profile existieren, wirken aber nicht. Wie DORMANT fliessen sie nicht in die Aggregation ein.

### 5.3 Niedrige Beteiligung

Wenn weniger als ein definierter Schwellenwert der berechtigten Bürger aktiv teilnehmen, wird das Ergebnis als "
indikativ, nicht repräsentativ" gekennzeichnet.

**Empfohlene Schwellenwerte für den Piloten:**

- Unter 10% Beteiligung: Ergebnis wird veröffentlicht, aber als "geringe Beteiligung" markiert
- 10-20%: Ergebnis wird als "Indikation" gekennzeichnet
- Über 20%: Ergebnis gilt als "repräsentative Bürgerpriorität"

Diese Schwellenwerte sind konfigurierbar und müssen im Ratsbeschluss für den Piloten festgelegt werden.

---

## 6. Erweiterungsoptionen

Die folgenden Modelle sind mit der Grundarchitektur kompatibel und können in späteren Phasen erprobt werden.

### 6.1 Quadratic Voting

Statt linearer Gewichtung: Bürger erhalten ein Stimm-Budget, die Kosten steigen quadratisch pro zusätzlicher Stimme auf
ein Projekt. Das reduziert Extrempositionen und bevorzugt moderate Präferenzen.

**Vorteil:** Mathematisch eleganter Minderheitenschutz.
**Nachteil:** Schwieriger zu erklären.

**Referenz:** Glen Weyl, Eric Posner: "Radical Markets" (2018).

### 6.2 Ranked Choice (Präferenzwahl)

Bürger ordnen Projekte nach Präferenz statt Gewichtung. Die Aggregation erfolgt über Instant-Runoff oder
Condorcet-Verfahren.

**Vorteil:** Intuitiver für binäre oder sequenzielle Entscheidungen.
**Nachteil:** Weniger geeignet für Budgetverteilung.

### 6.3 Deliberative Aggregation

Kombination aus profilbasierter Priorisierung und Bürgerräten. Profile definieren Präferenzen, ein zufällig gelostes
Gremium diskutiert die Top-Themen und gibt eine qualifizierte Empfehlung ab.

**Vorteil:** Verbindet quantitative Aggregation mit qualitativer Deliberation.
**Nachteil:** Höhere Komplexität, längere Zyklen.

---

## 7. Technische Anforderungen an die Implementierung

Unabhängig vom gewählten Modell MUSS die Implementierung sicherstellen:

- Aggregation erfolgt in Echtzeit oder in definierten Intervallen (z.B. täglich)
- Das Berechnungsverfahren ist Open Source
- Eingabedaten (anonymisierte Profilzustände) und Ergebnisse sind öffentlich einsehbar
- Änderungen am Aggregationsverfahren erfordern einen dokumentierten Änderungsprozess
- Testdatensätze ermöglichen unabhängige Verifizierung

---

## 8. Empfehlung für den kommunalen Piloten

Für Phase 1 (Pilot) wird die **proportionale Priorisierung** (Abschnitt 3.1) empfohlen.

**Begründung:**

- Einfachste Erklärbarkeit für Bürger und Stadträte
- Niedrigste technische Komplexität
- Ausreichend für Investitionspriorisierung und Bürgerhaushalt
- Erweiterbar auf komplexere Modelle in späteren Phasen

**Konkret:**
Der Stadtrat definiert 3-7 Projekte pro Abstimmungsrunde. Bürger verteilen ihr Stimmgewicht über eine einfache
Oberfläche (Web, Rathaus-Terminal, oder Papierformular). Die Aggregation wird täglich aktualisiert und öffentlich
angezeigt.

---

## 9. Abgrenzung

Dieses Aggregationsmodell ist:

- **kein Wahlsystem** (es ersetzt keine Wahlen)
- **kein Abstimmungstool** (es erzeugt Prioritäten, nicht Gesetze)
- **kein Algorithmus, der Werte in Stimmen umrechnet** (die Umrechnung erfolgt durch den Bürger selbst)

Es ist ein **Legitimitäts-Barometer**, das politischen Entscheidungsträgern zeigt, wo der Bürgerwille liegt, und
Begründungspflicht erzeugt, wenn Entscheidungen davon abweichen.

---

## 10. Verwandte Dokumente

- Spezifikation: Politisches Profil, Abschnitt 10 (Aggregation abstrakt)
- Pilot-Szenario: Abschnitt 5 (Wirkmechanismus)
- Band 1, Kapitel 12: Abstimmungslogik und Priorisierung
- Band 2, Glossar: Definition Aggregation
- Band 3, Kapitel 6: Bürgerauftrag als Aggregation politischer Profile

---
