# Legitimationsschwelle und Quorum

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Ab wann ein Priorisierungsergebnis als Bürgerwille gelten darf

---

## 1. Problemstellung

Das Pilot-Szenario definiert 20% Aktivierung als Erfolgskriterium. Aber was passiert bei 5% Beteiligung? Ist eine
Priorisierung mit 5% der Bürger legitimerweise "Bürgerwille"?

Die juristische Herleitung des lebenden Stimmrechts sagt: "Politische Passivität führt nicht zu Machtverlust." Das ist
konzeptionell richtig, ein Bürger verliert sein Profil nicht, weil er es nicht konfiguriert. Aber praktisch ist es
problematisch: Eine niedrige Beteiligung macht das System politisch angreifbar und liefert Kritikern das Argument,
dass "eine Handvoll Aktivisten die kommunale Agenda bestimmt".

Die Grundlagentexte im Detail:

- **Whitepaper:** Keine Quorum-Definition.
- **Spezifikation:** Definiert DORMANT als Zustand inaktiver Profile, ohne Konsequenzen für die Aggregation.
- **Pilot-Szenario:** 20% Aktivierung als "Erfolgskriterium", aber nicht als Gültigkeitsbedingung.
- **Aggregationsmodell (Wiki):** Beteiligungsschwellen (<10%, 10-20%, >20%) als Transparenz-Kennzeichnung, nicht als
  Sperrklausel.

Das Problem: Das Aggregationsmodell zeigt Beteiligung an, aber es zieht keine Konsequenz daraus. Diese Seite definiert,
wann ein Ergebnis als legitim gilt und was bei niedriger Beteiligung passiert.

---

## 2. Warum kein klassisches Quorum

Klassische Quoren (z.B. "25% der Wahlberechtigten müssen abstimmen") haben eine gut dokumentierte Schwäche: Sie belohnen
Boykott. Wenn ein Quorum bei 25% liegt, ist die effektivste Strategie für Gegner einer Initiative, nicht teilzunehmen
und andere zur Nicht-Teilnahme aufzufordern, anstatt mit "Nein" zu stimmen. Das wurde in Deutschland bei kommunalen
Bürgerentscheiden vielfach beobachtet (Beispiel: Bürgerentscheid zur Schulreform in Hamburg 2010, wo die Quorum-Debatte
den inhaltlichen Diskurs überlagerte).

Das lebende Stimmrecht verwendet daher kein binäres Quorum ("gültig/ungültig"), sondern ein abgestuftes
Legitimationsmodell.

---

## 3. Abgestuftes Legitimationsmodell

### 3.1 Vier Legitimationsstufen

| Beteiligung (% aktiver Profile) | Stufe | Bezeichnung         | Konsequenz                                                                                                                      |
|---------------------------------|-------|---------------------|---------------------------------------------------------------------------------------------------------------------------------|
| < 5%                            | 0     | Nicht repräsentativ | Ergebnis wird nicht veröffentlicht. Keine Empfehlung an die Politik.                                                            |
| 5% - 10%                        | 1     | Geringe Beteiligung | Ergebnis wird veröffentlicht mit Warnhinweis: "Dieses Ergebnis basiert auf X% der aktiven Profile und ist nicht repräsentativ." |
| 10% - 20%                       | 2     | Indikation          | Ergebnis wird als "Bürgertendenz" veröffentlicht. Die Kommune SOLL das Ergebnis berücksichtigen, ist aber nicht gebunden.       |
| > 20%                           | 3     | Repräsentativ       | Ergebnis wird als "Bürgerpriorität" veröffentlicht. Die Kommune SOLLTE das Ergebnis in ihre Entscheidungsfindung einbeziehen.   |

### 3.2 Definition "aktive Profile"

"Beteiligung" bezieht sich auf die aktiven Profile, nicht auf die Gesamtbevölkerung:

- **Aktives Profil:** Ein Profil im Zustand DIRECT oder DELEGATED, das innerhalb der letzten 90 Tage mindestens eine
  Konfigurationsänderung vorgenommen hat.
- **Inaktives Profil:** DORMANT oder NEUTRAL ohne Aktivität seit >90 Tagen.
- **Bezugsgrösse:** Die Beteiligung wird gemessen als Anzahl aktiver Profile, die an der konkreten Priorisierung
  teilgenommen haben, geteilt durch die Gesamtzahl der registrierten Profile.

**Warum 90 Tage?** Ein kürzeres Fenster (30 Tage) würde saisonale Schwankungen (Urlaub, Feiertage) überbestrafen. Ein
längeres Fenster (180 Tage) würde "Karteileichen" als aktiv zählen, die faktisch nicht mehr teilnehmen.

### 3.3 Warum diese Schwellenwerte?

- **5% (Untergrenze):** In einer Kommune mit 20.000 Einwohnern und 15.000 registrierten Profilen entspricht 5% = 750
  Personen. Das ist die Grössenordnung einer gut besuchten Bürgerversammlung, aber zu wenig für eine belastbare
  Priorisierung.
- **10% (Indikation):** 1.500 Personen. Das übersteigt typische Beteiligungswerte analoger Verfahren (Bürgerhaushalt
  Porto Alegre: 1-2% der Bevölkerung in den ersten Jahren).
- **20% (Repräsentativ):** 3.000 Personen. Das ist ambitioniert, aber erreichbar, wenn das System über mehrere Monate
  etabliert ist. Zum Vergleich: Kommunale Bürgerentscheide in Deutschland erreichen typischerweise 30-50% Beteiligung,
  allerdings bei einer einzigen Ja/Nein-Frage, nicht bei einer fortlaufenden Priorisierung.

---

## 4. Kein "ungültig", sondern "nicht bindend"

Der zentrale Unterschied zu klassischen Quoren: Kein Priorisierungsergebnis wird für "ungültig" erklärt. Das wäre ein
Widerspruch zum Grundprinzip des lebenden Stimmrechts, dass jede Stimme jederzeit zählt.

Stattdessen ändert sich die Verbindlichkeit:

- **Stufe 0 (< 5%):** Wird nicht veröffentlicht. Technisch existiert das Ergebnis, aber es hat keine politische
  Sichtbarkeit. Das schützt das System vor dem Vorwurf, dass "drei Leute die Agenda bestimmen".
- **Stufe 1 (5-10%):** Wird veröffentlicht, aber explizit als nicht repräsentativ markiert. Die Kommune kann es zur
  Kenntnis nehmen, hat aber keine Handlungspflicht.
- **Stufe 2 (10-20%):** "Bürgertendenz". Die Kommune SOLL das Ergebnis in der nächsten Ratssitzung diskutieren. Nicht
  bindend, aber ignorieren erfordert eine Begründung.
- **Stufe 3 (> 20%):** "Bürgerpriorität". Die Kommune SOLLTE das Ergebnis aktiv in ihre Planung einbeziehen. Nicht im
  juristischen Sinne bindend (das wäre ein Bürgerentscheid), aber politisch schwer ignorierbar.

---

## 5. Dynamische Schwellenwerte

### 5.1 Anpassung über Zeit

Die Schwellenwerte sollen im Pilot evaluiert und angepasst werden:

- **Nach 3 Monaten:** Erste Evaluation. Wenn die Beteiligung konstant unter 5% bleibt, muss die Ursache analysiert
  werden (technische Hürden? Mangelnde Bekanntheit? Fehlende Relevanz der Themen?).
- **Nach 6 Monaten:** Anpassung der Schwellenwerte, wenn die Datenlage es erfordert. Mögliche Absenkung der
  Stufe-3-Schwelle auf 15%, wenn 20% strukturell nicht erreichbar ist.
- **Nach 12 Monaten:** Festlegung der Schwellenwerte für den Regelbetrieb.

### 5.2 Themenspezifische Beteiligung

Nicht alle Themen erzeugen gleiche Beteiligung. Der Schulneubau mobilisiert Eltern, der Radwegausbau mobilisiert
Radfahrer, die Parkanlage mobilisiert Anwohner. Themenspezifische Beteiligungsunterschiede sind normal und kein Zeichen
für ein Systemproblem.

**Empfehlung:** Die Schwellenwerte gelten pro Priorisierungsrunde (Gesamtbeteiligung), nicht pro Thema. Ein Bürger, der
an einer Priorisierungsrunde teilnimmt und nur ein Thema priorisiert (z.B. 100% auf Schulneubau), zählt als Teilnehmer
der gesamten Runde.

---

## 6. Beteiligungsförderung

Niedrige Beteiligung ist kein Systemfehler, sondern ein Kommunikationsproblem. Folgende Massnahmen können die
Beteiligung steigern:

### 6.1 Institutionelle Massnahmen

- **Informationsveranstaltungen:** Pflicht der Kommune vor jeder Priorisierungsrunde (
  siehe [[Informationsarchitektur]]).
- **Abstimmungsbüchlein:** Verteilt an alle Haushalte, senkt die Einstiegshürde.
- **Bürgeramt-Integration:** Profilkonfiguration bei jedem Bürgeramt-Besuch anbieten (nicht aufdrängen).

### 6.2 Systemische Massnahmen

- **Benachrichtigungen:** Opt-in-Push bei neuen Priorisierungsrunden.
- **Einfachheit:** Der erste Konfigurationsschritt darf nicht mehr als 2 Minuten dauern. Komplexe Gewichtungen sind
  optional, nicht Voraussetzung.
- **Feedback:** Bürger sehen, was aus ihrer Priorisierung geworden ist ("Ihr Beitrag hat dazu geführt, dass Projekt X in
  der Prioritätenliste auf Platz 2 steht").

### 6.3 Was NICHT erlaubt ist

- **Kein Anreizsystem:** Keine Belohnungen, Gamification oder Rabatte für Teilnahme. Das politische Profil darf nicht
  monetarisiert werden.
- **Kein Zwang:** Keine Pflicht zur Teilnahme, auch nicht indirekt (z.B. Verknüpfung mit Behördenleistungen).
- **Keine Spam-Benachrichtigungen:** Maximal eine Benachrichtigung pro Priorisierungsrunde.

---

## 7. Verhältnis zum Aggregationsmodell

Das Aggregationsmodell (siehe [[Aggregationsmodell]], Abschnitt 4) definiert bereits Beteiligungsschwellen als
Transparenz-Kennzeichnung. Diese Seite erweitert die Kennzeichnung um Konsequenzen:

| Aggregationsmodell (bestehend) | Legitimationsschwelle (neu)                          |
|--------------------------------|------------------------------------------------------|
| < 10%: "geringe Beteiligung"   | Stufe 0/1: Nicht veröffentlicht oder Warnhinweis     |
| 10-20%: "Indikation"           | Stufe 2: Bürgertendenz, Kommune SOLL diskutieren     |
| > 20%: "repräsentativ"         | Stufe 3: Bürgerpriorität, Kommune SOLLTE einbeziehen |

Die Schwellenwerte sind kompatibel. Die Legitimationsschwelle fügt den Transparenz-Labels politische Konsequenzen hinzu.

---

## 8. Verhältnis zu den Büchern

Die Bücher definieren kein Quorum. Die juristische Herleitung betont, dass das lebende Stimmrecht die bestehende
Demokratie ergänzt, nicht ersetzt, was bedeutet, dass es auch bei niedriger Beteiligung keine formal bindenden
Entscheidungen trifft (das bleibt dem Gemeinderat vorbehalten). Diese Wiki-Seite operationalisiert die Frage, ab wann
ein Priorisierungsergebnis politisch relevant wird, ohne den rechtlichen Rahmen zu überschreiten.

Die Bücher bleiben abgeschlossene Werke. Neue Erkenntnisse fliessen in das Wiki, nicht zurück in die Bücher.

---

## 9. Empfehlung für Phase 1

Für den kommunalen Pilot wird empfohlen:

1. Vierstufiges Legitimationsmodell aktivieren (5% / 10% / 20%).
2. Ergebnisse unter 5% nicht veröffentlichen.
3. 90-Tage-Fenster für die Definition aktiver Profile.
4. Evaluation der Schwellenwerte nach 3, 6 und 12 Monaten.
5. Beteiligungsförderung über Informationsveranstaltungen und Abstimmungsbüchlein.
6. Kein Anreizsystem, kein Zwang.

**Minimalanforderung:** Ohne transparente Beteiligungsangabe DARF kein Ergebnis veröffentlicht werden. Eine
Priorisierung ohne Angabe "X% der registrierten Profile haben teilgenommen" ist Täuschung.

---

## 10. Offene Fragen

- Soll die Stufe 3 (>20%) irgendwann formal bindend werden (vergleichbar mit einem Bürgerentscheid), oder bleibt es
  bei "politischem Druck"?
- Wie wird mit dem Problem umgegangen, dass Beteiligung in wohlhabenden, gebildeten Quartieren typischerweise höher ist
  als in benachteiligten? (Selektionsbias)
- Soll die 90-Tage-Aktivitätsdefinition auch Delegation einschliessen (wer delegiert hat, gilt als aktiv) oder nur
  direkte Konfiguration?
- Wie verhält sich das abgestufte Modell zur DSGVO-Auskunftspflicht (Bürger fragen: "Wie wurde meine Stimme verwendet?",
  Antwort: "Ihr Beitrag wurde nicht veröffentlicht, weil die 5%-Schwelle nicht erreicht wurde")?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Aggregationsmodell]], [[Informationsarchitektur]], [[Minderheitenschutz]], [[Operatives Modell]]*
