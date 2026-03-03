# Minderheitenschutz

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Wie verhindert wird, dass Mehrheiten systematisch Minderheiten überstimmen

---

## 1. Problemstellung

Jedes System, das Macht durch Aggregation von Stimmen erzeugt, steht vor derselben Frage: Was passiert, wenn 60% der
Bürger etwas wollen, das die Grundrechte der anderen 40% verletzt?

Die Gap-Analyse identifizierte Minderheitenschutz als eine der kritischsten Lücken. Keiner der vier Grundlagentexte
adressiert das Thema explizit:

- **Whitepaper:** Beschreibt "gewichtete, dynamische Zustimmung", aber keine Schutzmechanismen gegen Mehrheitstyrannei.
- **Spezifikation:** Definiert Aggregation als "transparent, reproduzierbar, zeitaktuell", aber ohne
  Grundrechtsvorbehalt.
- **Band 2 (Die souveräne Zivilisation):** Kritisiert Machtkonzentration, bezieht das aber auf Parteien und
  Institutionen, nicht auf Mehrheiten.
- **Band 3 (Globale Souveränität):** Beschreibt Souveränität als individuelles Recht, leitet daraus aber keinen
  expliziten Minderheitenschutz ab.

Das Standardbeispiel: Die Schweizer Minarettabstimmung 2009. 57.5% der Abstimmenden stimmten für ein Verbot, das die
Religionsfreiheit einer Minderheit einschränkt. Ein reines Aggregationssystem ohne Schutzmechanismus hätte dieses
Ergebnis als "Bürgerwille" umgesetzt.

---

## 2. Grundsätze des Minderheitenschutzes

Jeder Schutzmechanismus im Kontext des lebenden Stimmrechts MUSS folgende Eigenschaften erfüllen:

- **Vorhersehbarkeit:** Die Regeln stehen fest, bevor eine Priorisierung beginnt. Kein nachträgliches Eingreifen.
- **Universalität:** Schutz gilt für alle Minderheiten, nicht nur für politisch populäre.
- **Verhältnismässigkeit:** Schutz darf nicht jede Mehrheitsentscheidung blockieren, sondern nur solche, die Grundrechte
  berühren.
- **Transparenz:** Wenn ein Schutzmechanismus greift, ist das öffentlich sichtbar und begründet.

---

## 3. Drei Schutzebenen

Das Modell sieht drei unabhängige, komplementäre Ebenen vor.

### 3.1 Themensperre: Grundrechtsvorbehalt

**Prinzip:** Bestimmte Themen sind von der Priorisierung ausgeschlossen, weil sie Grundrechte betreffen, die nicht zur
Disposition stehen.

**Gesperrte Themenkategorien:**

- Einschränkung der Religionsfreiheit (Art. 4 GG)
- Einschränkung der Meinungsfreiheit (Art. 5 GG)
- Diskriminierung nach Herkunft, Geschlecht, Religion, Behinderung (Art. 3 GG)
- Einschränkung der körperlichen Unversehrtheit (Art. 2 GG)
- Einschränkung des Asylrechts (Art. 16a GG)

**Mechanismus:**

- Das Redaktionsgremium (siehe [[Informationsarchitektur]]) prüft jede Entscheidungsvorlage auf Grundrechtsrelevanz.
- Vorlagen, die gesperrte Themenkategorien berühren, werden nicht zur Priorisierung zugelassen.
- Die Ablehnung wird öffentlich begründet.
- Einspruch ist möglich (an den Gemeinderat im Pilot).

**Grenzen:**

- Die Grenze zwischen "Grundrecht berührt" und "politische Abwägung" ist nicht immer klar. Ist ein Fahrverbot in der
  Innenstadt eine Einschränkung der allgemeinen Handlungsfreiheit? Nein, das ist eine normale politische Entscheidung.
  Ist ein Verbot religiöser Symbole im öffentlichen Raum eine Einschränkung der Religionsfreiheit? Ja.
- Im Zweifelsfall entscheidet das Redaktionsgremium restriktiv (Vorlage wird nicht zugelassen).

### 3.2 Qualifizierte Mehrheit für sensible Themen

**Prinzip:** Themen, die zwar nicht grundrechtsgesperrt sind, aber Minderheiten überproportional betreffen, erfordern
eine höhere Schwelle als einfache Priorisierung.

**Beispiele:**

- Standortentscheidungen, die einzelne Stadtteile belasten (z.B. Müllverbrennungsanlage)
- Sparmassnahmen, die spezifische Bevölkerungsgruppen treffen (z.B. Kürzung der Jugendhilfe)
- Infrastrukturentscheidungen mit Verdrängungseffekt (z.B. Luxussanierung eines Quartiers)

**Mechanismus:**

- Das Redaktionsgremium kann eine Vorlage als "minderheitenrelevant" kennzeichnen.
- Für diese Vorlagen gilt: Das Priorisierungsergebnis wird erst wirksam, wenn mindestens 30% der aktiven Profile in der
  betroffenen Gruppe das Ergebnis mittragen.
- "Betroffene Gruppe" wird in der Vorlage definiert (z.B. Bewohner des betroffenen Stadtteils).

**Grenzen:**

- Die Definition der "betroffenen Gruppe" ist politisch sensibel und kann selbst zum Streitpunkt werden.
- Der Mechanismus funktioniert auf kommunaler Ebene, wo Betroffenheit räumlich definierbar ist. Auf nationaler Ebene
  wird die Zuordnung schwieriger.

### 3.3 Sichtbarkeit von Minderheitspositionen

**Prinzip:** Auch wenn eine Mehrheit entscheidet, bleiben Minderheitspositionen im Aggregationsergebnis sichtbar.

**Mechanismus:**

- Das Aggregationsergebnis zeigt nicht nur die gewinnende Priorisierung, sondern die vollständige Verteilung.
- Positionen, die weniger als 20% des Gewichts erhalten, werden nicht gelöscht, sondern als "Minderheitsposition"
  gekennzeichnet.
- Jede Priorisierungsrunde enthält einen "Dissens-Index": Wie stark weicht die Minderheitsposition von der Mehrheit ab?

**Warum das wichtig ist:**

- In repräsentativer Demokratie verschwinden Minderheitspositionen im Wahlergebnis ("Partei X hat verloren, Ende"). Im
  lebenden Stimmrecht bleiben sie sichtbar.
- Ein Bürgermeister sieht nicht nur "65% für Schulneubau", sondern auch "28% für Radwege, 7% für Parkanlage". Das
  erzeugt politischen Druck, auch Minderheitspositionen zu berücksichtigen.
- Der Dissens-Index zeigt, ob eine Entscheidung breit getragen wird (niedriger Dissens) oder eine starke Opposition
  existiert (hoher Dissens). Hoher Dissens ist ein Signal für die Politik, die Entscheidung deliberativ zu begleiten.

---

## 4. Verhältnis zur Delegationsstruktur

Delegation kann Minderheitenschutz sowohl stärken als auch schwächen:

**Stärkung:** Minderheiten können gezielt an Vertreter delegieren, die ihre Interessen artikulieren. Eine religiöse
Minderheit, die 3% der Bevölkerung ausmacht, kann durch konzentrierte Delegation in relevanten Themenbereichen ein
überproportionales Gewicht erreichen.

**Schwächung:** Wenn Delegations-Influencer (siehe [[Delegationslimits]]) Mehrheitspositionen verstärken, sinkt das
relative Gewicht von Minderheiten. Die Delegationslimits (10%-Obergrenze, Kaskadengrenze) begrenzen dieses Risiko.

---

## 5. Internationale Vorbilder

| Modell                     | Mechanismus                                                                                      | Anwendbar?                              |
|----------------------------|--------------------------------------------------------------------------------------------------|-----------------------------------------|
| Deutsches Grundgesetz      | Ewigkeitsklausel (Art. 79 Abs. 3): Menschenwürde, Demokratie, Bundesstaatsprinzip nicht änderbar | Ja: Grundrechtsvorbehalt (3.1)          |
| Schweizer Bundesverfassung | Doppeltes Mehr (Volk + Kantone) bei Verfassungsänderungen                                        | Teilweise: Qualifizierte Mehrheit (3.2) |
| EU-Grundrechtecharta       | Grundrechte als Schranke der Gesetzgebung                                                        | Ja: Themensperre                        |
| Südafrikanische Verfassung | Bill of Rights mit starkem Verfassungsgericht                                                    | Ja: Externe Prüfinstanz                 |
| vTaiwan / Pol.is           | Bridging-Statements (Aussagen, die gruppenübergreifend Zustimmung finden)                        | Ja: Ergänzung zum Dissens-Index         |

---

## 6. Automatische vs. institutionelle Prüfung

**Frage:** Soll der Minderheitenschutz automatisch (algorithmisch) oder institutionell (durch Menschen) umgesetzt
werden?

**Empfehlung: Institutionell, mit algorithmischer Unterstützung.**

- Die Grundrechtsprüfung erfordert Urteilsvermögen, das ein Algorithmus nicht leisten kann ("Ist diese Vorlage
  grundrechtsrelevant?" ist eine juristische Frage, keine mathematische).
- Der Dissens-Index und die Sichtbarkeit von Minderheitspositionen können algorithmisch umgesetzt werden.
- Die Entscheidung, ob eine qualifizierte Mehrheit nötig ist, trifft das Redaktionsgremium (Menschen).
- Im Pilot: Das Redaktionsgremium prüft. Bei Skalierung: Ein unabhängiges Verfassungsgremium (vergleichbar mit einer
  kommunalen Verfassungsbeschwerde).

---

## 7. Verhältnis zu den Büchern

Die Bücher adressieren Minderheitenschutz nicht explizit. Band 1 und 2 fokussieren auf die Emanzipation des Einzelnen
gegenüber dem System, nicht auf den Schutz von Gruppen gegenüber der Mehrheit. Band 3 beschreibt Souveränität als
individuelles Recht, was implizit Minderheitenschutz enthält, aber nicht operationalisiert. Diese Wiki-Seite schliesst
die grösste konzeptionelle Lücke der Grundlagentexte.

Die Bücher bleiben abgeschlossene Werke. Neue Erkenntnisse fliessen in das Wiki, nicht zurück in die Bücher.

---

## 8. Empfehlung für Phase 1

Für den kommunalen Pilot wird empfohlen:

1. Grundrechtsvorbehalt aktivieren: Das Redaktionsgremium prüft jede Vorlage auf Grundrechtsrelevanz.
2. Qualifizierte Mehrheit bei minderheitenrelevanten Themen (30%-Schwelle der betroffenen Gruppe).
3. Vollständige Verteilung im Aggregationsergebnis anzeigen (keine Reduktion auf "Gewinner").
4. Dissens-Index berechnen und veröffentlichen.
5. Bei hohem Dissens (>0.5): Empfehlung an die Kommune, eine öffentliche Anhörung durchzuführen.

**Minimalanforderung:** Ohne Grundrechtsvorbehalt DARF keine Priorisierung stattfinden. Ein System, das jede beliebige
Frage zur Abstimmung stellt, einschliesslich solcher, die Grundrechte berühren, ist kein Demokratieinstrument, sondern
ein Populismuskatalysator.

---

## 9. Offene Fragen

- Wer definiert die "betroffene Gruppe" bei der qualifizierten Mehrheit, und wie wird Missbrauch verhindert (
  strategische Gruppendefinition)?
- Soll der Dissens-Index eine Empfehlung oder eine Pflicht zur Anhörung auslösen?
- Wie wird mit intersektionalen Minderheiten umgegangen (Personen, die mehreren Minderheiten angehören)?
- Ist ein kommunales Verfassungsgremium realistisch, oder reicht die Prüfung durch das Redaktionsgremium?
- Wie positioniert sich das System zu Minderheiten, die selbst anti-demokratische Ziele verfolgen (Paradoxon der
  Toleranz)?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Aggregationsmodell]], [[Informationsarchitektur]], [[Delegationslimits]], [[Akademische Einordnung]]*
