# Informationsarchitektur

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Wie Bürger informiert werden und wer Entscheidungsvorlagen erstellt

---

## 1. Problemstellung

Das lebende Stimmrecht verspricht: Bürger priorisieren Projekte, konfigurieren politische Profile, delegieren gezielt.
Aber keiner der vier Grundlagentexte beantwortet die Frage: Woher weiss der Bürger, worüber er entscheidet?

Die Lücke im Detail:

- **Whitepaper:** Beschreibt Aggregation als Kernfunktion, aber nicht, wie Abstimmungsgegenstände entstehen.
- **Spezifikation:** Definiert Profilzustände (NEUTRAL, DIRECT, DELEGATED, DORMANT), aber keine Informationsflüsse vor
  der Entscheidung.
- **Band 2 (Die souveräne Zivilisation):** Kritisiert "informationslose Wahlentscheidungen", bietet aber kein
  alternatives Informationsmodell.
- **Band 3 (Globale Souveränität), Kapitel 6:** Beschreibt den "Bürgerauftrag" als Aggregationsergebnis, nicht aber den
  Weg dorthin.

Ohne Informationsarchitektur wird das politische Profil zum Bauchgefühl-Aggregator. Eine informierte Profilkonfiguration
setzt voraus, dass der Bürger versteht, was zur Entscheidung steht, welche Optionen existieren und welche Konsequenzen
sie haben.

---

## 2. Grundsätze der Informationsbereitstellung

Jede Informationsarchitektur im Kontext des lebenden Stimmrechts MUSS folgende Eigenschaften erfüllen:

- **Neutralität:** Entscheidungsvorlagen dürfen keine Richtung bevorzugen.
- **Verständlichkeit:** Informationen müssen ohne Fachkenntnisse zugänglich sein.
- **Vollständigkeit:** Zu jeder Option müssen Pro- und Contra-Argumente verfügbar sein.
- **Nachvollziehbarkeit:** Die Herkunft jeder Information ist dokumentiert und prüfbar.
- **Barrierefreiheit:** Informationen sind in mehreren Formaten verfügbar (Text, Audio, Leichte Sprache).
- **Trennung von Fakten und Meinungen:** Sachliche Darstellungen sind klar von Positionierungen getrennt.

---

## 3. Lebenszyklus eines Abstimmungsgegenstands

Ein Thema durchläuft vier Phasen, bevor es in die Aggregation eingeht.

### 3.1 Initiierung: Wie ein Thema entsteht

**Kommunale Ebene (Pilot):**

Abstimmungsgegenstände können aus drei Quellen kommen:

1. **Verwaltungsvorlagen:** Die Kommune definiert Projekte (z.B. Bürgerhaushalt, Investitionsprogramm). Die Verwaltung
   liefert Sachstandsberichte, Kostenschätzungen und Alternativbewertungen.
2. **Bürgerinitiative:** Bürger reichen Vorschläge ein. Ein Vorschlag wird Abstimmungsgegenstand, wenn er eine
   Unterstützungsschwelle erreicht (Empfehlung: 2% der aktiven Profile im Pilot).
3. **Ratsbeschluss:** Der Gemeinderat kann Themen zur Priorisierung freigeben, auch ohne Bürgerinitiative.

**Wichtig:** In Phase 1 (kommunaler Pilot) erstellt die Verwaltung die Vorlagen. Das System ergänzt den bestehenden
Prozess, es ersetzt ihn nicht.

### 3.2 Aufbereitung: Wie ein Thema entscheidbar wird

Jeder Abstimmungsgegenstand wird in ein standardisiertes Format überführt:

**Struktur einer Entscheidungsvorlage:**

```
Titel:           [Kurzbeschreibung, max. 120 Zeichen]
Zusammenfassung: [Sachverhalt in max. 300 Wörtern]
Optionen:        [2-7 priorisierbare Alternativen]
Pro-Argumente:   [je Option, max. 200 Wörter]
Contra-Argumente:[je Option, max. 200 Wörter]
Kostenschätzung: [falls anwendbar]
Zeitrahmen:      [Umsetzungshorizont]
Quelle:          [Verwaltungsvorlage / Bürgerinitiative / Ratsbeschluss]
Erstellt von:    [Name oder Institution]
Geprüft von:     [Redaktionsgremium, siehe 3.3]
```

### 3.3 Qualitätssicherung: Wer prüft die Vorlagen

Die Neutralität der Vorlagen wird durch ein Redaktionsgremium sichergestellt.

**Zusammensetzung (Pilot):**

- 1 Verwaltungsmitglied (Sachkompetenz)
- 1 Bürgervertreter (gewählt oder gelost aus aktiven Profilen)
- 1 externe Person (z.B. lokale Hochschule, Volkshochschule, Mediator)

**Aufgaben:**

- Prüfung auf Neutralität, Vollständigkeit, Verständlichkeit
- Zurückweisung einseitiger Darstellungen
- Keine inhaltliche Bewertung (das Gremium entscheidet nicht über die Sache selbst)

**Transparenz:**

- Alle Vorlagen sind öffentlich einsehbar, bevor die Priorisierung beginnt.
- Änderungen an Vorlagen sind versioniert und nachvollziehbar.
- Abgelehnte Vorschläge werden mit Begründung dokumentiert.

### 3.4 Aktivierung: Wann ein Thema zur Priorisierung steht

Eine Vorlage wird zur Priorisierung freigegeben, wenn:

- Das Redaktionsgremium die Qualitätsprüfung abgeschlossen hat.
- Eine Einspruchsfrist von mindestens 7 Tagen abgelaufen ist (Bürger können formale Mängel melden).
- Mindestens 2 Optionen zur Priorisierung stehen.

---

## 4. Informationskanäle

### 4.1 Digitale Kanäle

- **Plattform-integriert:** Jeder Abstimmungsgegenstand ist direkt im Profil-Interface sichtbar, inklusive aller
  Begleitinformationen.
- **Push-Benachrichtigungen:** Opt-in, bei neuen Vorlagen oder Änderungen an bestehenden.
- **Diskussionsbereich:** Strukturierter Austausch zu jeder Vorlage, moderiert (kein freies Forum, sondern
  Pro/Contra-Stränge).

### 4.2 Analoge Kanäle

- **Abstimmungsbüchlein:** Gedruckte Zusammenstellung aller aktiven Vorlagen, verteilt an Haushalte (Vorbild: Schweizer
  Bundesbüchlein). Im Pilot realistisch, weil die Zahl der Vorlagen überschaubar ist (3-7 Projekte).
- **Informationsveranstaltungen:** Öffentliche Vorstellung der Vorlagen durch die Verwaltung, mit Fragerunde.
- **Bürgeramt-Terminal:** Vorlagen einsehbar am gleichen Terminal, an dem auch die Profilkonfiguration möglich ist (
  siehe [[Identitätsverifizierung]], Phase 1).

### 4.3 Leichte Sprache und Barrierefreiheit

- Jede Vorlage existiert in Standardsprache und Leichter Sprache.
- Audio-Versionen für sehbehinderte Bürger.
- Mehrsprachigkeit mindestens in den im Kommunalwahlrecht anerkannten Sprachen.

---

## 5. Abgrenzung: Was die Informationsarchitektur NICHT ist

- **Kein Deliberationsmodell:** Die Informationsarchitektur stellt Informationen bereit, sie organisiert keine
  öffentliche Debatte. Deliberation ist ein mögliches Erweiterungsmodul (siehe [[Aggregationsmodell]], Abschnitt 5.3).
- **Kein Medienersatz:** Die Vorlagen ersetzen nicht die journalistische Berichterstattung über kommunale Themen.
- **Kein Bewertungssystem:** Vorlagen werden nicht nach "Beliebtheit" sortiert. Die Reihenfolge ist zufällig oder
  alphabetisch.

---

## 6. Skalierung über den Pilot hinaus

### 6.1 Nationale Ebene

Auf nationaler Ebene ändert sich die Informationsarchitektur grundlegend:

- Vorlagen können nicht mehr von einer einzelnen Verwaltung erstellt werden.
- Themen sind komplexer, betreffen mehr Lebensrealitäten.
- Manipulationsrisiko steigt (gezielte Desinformation vor Priorisierungen).

**Mögliche Ansätze (noch nicht spezifiziert):**

- Unabhängige Redaktionsinstitution (vergleichbar mit einer "Stiftung Abstimmungsinformation")
- KI-gestützte Faktenprüfung als Vorfilter (nicht als Entscheidungsinstanz)
- Föderale Struktur: Länder erstellen Vorlagen für Länderthemen, Bund für Bundesstandards

### 6.2 Internationale Ebene

Für die in Band 3 beschriebene globale Ebene ist die Informationsarchitektur das grösste ungelöste Problem. Kulturelle,
sprachliche und institutionelle Unterschiede machen eine einheitliche Informationsbereitstellung extrem komplex. Dies
wird bewusst als offene Frage markiert.

---

## 7. Verhältnis zu den Büchern

Die Bücher identifizieren das Problem (uninformierte Wahlentscheidungen als systemischer Defekt repräsentativer
Demokratie), bieten aber keine Lösung für die Informationsbereitstellung. Diese Wiki-Seite schliesst die Lücke mit einem
konkreten Modell für den kommunalen Pilot. Sie ergänzt die Bücher, widerspricht ihnen nicht.

Relevante Buchpassagen:

- **Band 1, Kapitel 3:** Kritik an "Bauchgefühl-Demokratie"
- **Band 2, Kapitel 8:** Informationsasymmetrie als Machtinstrument
- **Band 3, Kapitel 6:** Bürgerauftrag setzt informierte Bürger voraus

---

## 8. Empfehlung für Phase 1

Für den kommunalen Pilot wird empfohlen:

1. Verwaltung erstellt Vorlagen im Standardformat (siehe 3.2).
2. Redaktionsgremium (3 Personen) prüft Neutralität.
3. Vorlagen werden digital und als gedrucktes Abstimmungsbüchlein bereitgestellt.
4. Pro/Contra-Argumente werden von der Verwaltung und interessierten Bürgern beigesteuert.
5. Informationsveranstaltung vor jeder Priorisierungsrunde (Pflicht der Kommune).
6. Diskussionsbereich auf der Plattform, moderiert und strukturiert.

**Minimalanforderung:** Ohne Informationsbereitstellung DARF keine Priorisierung stattfinden. Ein leeres
Profil-Interface mit nur Projekttiteln und Schiebereglern ist nicht zulässig.

---

## 9. Offene Fragen

- Wie wird mit widersprüchlichen Expertenmeinungen in Vorlagen umgegangen?
- Soll es ein Recht auf Gegendarstellung innerhalb der Vorlage geben?
- Ab welcher Skalierung braucht das Redaktionsgremium eine institutionelle Verankerung?
- Wie wird verhindert, dass Vorlagen durch SEO-ähnliche Techniken in der Diskussion manipuliert werden?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Aggregationsmodell]], [[Identitätsverifizierung]], [[Delegationslimits]], [[Operatives Modell]]*
