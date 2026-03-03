# Verwandte Ansätze

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Abgrenzung zu bestehenden Modellen demokratischer Innovation

---

## 1. Problemstellung

Die vier Grundlagentexte verorten das lebende Stimmrecht als eigenständiges Konzept, ohne es systematisch zu bestehenden
Ansätzen in Beziehung zu setzen. Das erzeugt zwei Risiken:

- **Akademisch:** Das Konzept wirkt, als existiere es im Vakuum, ohne Kenntnis der Vorläufer und Parallelen.
- **Praktisch:** Erfahrungen aus gescheiterten oder erfolgreichen Projekten werden nicht genutzt.

Diese Seite stellt die relevantesten Ansätze dar und arbeitet die Gemeinsamkeiten und Unterschiede zum lebenden
Stimmrecht heraus.

---

## 2. Liquid Democracy / LiquidFeedback

### Was es ist

Liquid Democracy ist ein hybrides Modell zwischen direkter und repräsentativer Demokratie. Bürger können zu jedem Thema
selbst abstimmen oder ihre Stimme an eine Vertrauensperson delegieren. Die bekannteste Implementation ist
LiquidFeedback, entwickelt ab 2009 und eingesetzt in der Piratenpartei Deutschland (2010-2013), dem Berliner
Landesverband sowie in Teilen der italienischen Fünf-Sterne-Bewegung.

### Gemeinsamkeiten

- Themenspezifische Delegation (Kernprinzip beider Systeme)
- Widerrufbarkeit der Delegation
- Ziel: Überwindung der Starrheit repräsentativer Mandate

### Unterschiede

| Merkmal            | Liquid Democracy              | Lebendes Stimmrecht                                   |
|--------------------|-------------------------------|-------------------------------------------------------|
| Grundeinheit       | Einzelne Abstimmung           | Persistentes politisches Profil                       |
| Zeitmodell         | Punktuelle Entscheidungen     | Fortlaufende Konfiguration                            |
| Ergebnis           | Ja/Nein-Entscheidung          | Priorisierung (gewichtete Verteilung)                 |
| Identität          | Pseudonym (Plattform-Account) | Kryptographisch verifiziert (1:1 Bürger:Profil)       |
| Delegation         | Unbegrenzt kaskadierbar       | Begrenzt (max. 3 Stufen, siehe [[Delegationslimits]]) |
| Machtkonzentration | Kein formales Limit           | HHI-Monitoring, hartes 10%-Limit                      |
| Skalierung         | Parteiintern erprobt          | Kommunaler Pilot als Einstieg                         |

### Warum es gescheitert ist (Piratenpartei)

LiquidFeedback in der Piratenpartei scheiterte an mehreren Faktoren: fehlende Verbindlichkeit der Ergebnisse (die
Parteiführung ignorierte Abstimmungen), Identitätsprobleme (Pseudonyme ermöglichten Manipulation), Überflutung mit
Anträgen ohne Qualitätssicherung, und Machtkonzentration bei "Super-Delegierten" ohne Transparenz. Das lebende
Stimmrecht adressiert drei dieser vier Probleme explizit: Identitätsverifizierung, Informationsarchitektur mit
Qualitätssicherung, und Delegationslimits. Das vierte Problem (Verbindlichkeit) hängt von der institutionellen
Einbettung ab, nicht vom System selbst.

---

## 3. Decidim (Barcelona)

### Was es ist

Decidim ist eine Open-Source-Plattform für partizipative Demokratie, seit 2016 in Barcelona eingesetzt und inzwischen in
über 400 Organisationen weltweit. Sie ermöglicht Bürgerhaushalte, Gesetzgebungsinitiativen und partizipative
Stadtplanung.

### Gemeinsamkeiten

- Digitale Bürgerbeteiligung als Ergänzung (nicht Ersatz) bestehender Strukturen
- Kommunale Ebene als Einstieg
- Open-Source-Prinzip
- Barrierefreiheit als Anforderung

### Unterschiede

| Merkmal         | Decidim                                                        | Lebendes Stimmrecht                    |
|-----------------|----------------------------------------------------------------|----------------------------------------|
| Modell          | Partizipationsplattform (Vorschläge + Abstimmung)              | Fortlaufendes politisches Profil       |
| Delegation      | Nicht vorgesehen                                               | Kernfunktion                           |
| Profil          | Transaktional (pro Beteiligungsprozess)                        | Persistent (lebenslang)                |
| Aggregation     | Einfache Mehrheit oder Rangfolge                               | Gewichtete proportionale Priorisierung |
| Identität       | E-Mail-Verifizierung, optional Zensus-Abgleich                 | Kryptographische Verifizierung (1:1)   |
| Verbindlichkeit | Politisch bindend in Barcelona (Stadtregierung committet sich) | Noch nicht institutionell verankert    |

### Was das lebende Stimmrecht von Decidim lernen kann

Decidim beweist, dass digitale Bürgerbeteiligung auf kommunaler Ebene funktioniert, wenn die Ergebnisse politisch
bindend sind. Barcelona hat über Decidim reale Budgetentscheidungen getroffen. Die wichtigste Lektion: Technologie
allein reicht nicht, die politische Zusage, die Ergebnisse umzusetzen, ist entscheidend.

---

## 4. vTaiwan und Pol.is

### Was es ist

vTaiwan ist ein Beteiligungsprozess der taiwanesischen Regierung (seit 2015), der Pol.is als Werkzeug nutzt. Pol.is ist
eine Open-Source-Plattform, die durch Clustering von Meinungen Konsens-Bereiche sichtbar macht, statt Konflikte zu
verstärken. Zentrale Figur: Audrey Tang, damals Digitalministerin Taiwans.

### Gemeinsamkeiten

- Ziel: Informierte, nicht-polarisierende Beteiligung
- Transparenz der Ergebnisse
- Technologiegestützte Demokratie

### Unterschiede

| Merkmal         | vTaiwan / Pol.is                     | Lebendes Stimmrecht                        |
|-----------------|--------------------------------------|--------------------------------------------|
| Methode         | Opinion-Clustering (Konsens-Findung) | Profil-Aggregation (Priorisierung)         |
| Ziel            | Konsens sichtbar machen              | Bürgerwille quantifizieren                 |
| Delegation      | Nicht vorgesehen                     | Kernfunktion                               |
| Ergebnis        | Meinungslandkarte                    | Legitimitätsindex pro Projekt              |
| Verbindlichkeit | Empfehlung an Regierung              | Empfehlung (Pilot), perspektivisch bindend |
| Profil          | Einmalig pro Konsultation            | Persistent                                 |

### Was das lebende Stimmrecht von vTaiwan lernen kann

Pol.is zeigt, dass algorithmische Transparenz Polarisierung reduzieren kann. Die Methode des "Bridging" (Aussagen
finden, die gruppenübergreifend Zustimmung erhalten) könnte als Erweiterung der Aggregation dienen (
siehe [[Aggregationsmodell]], Abschnitt 5.3: Deliberative Aggregation).

---

## 5. Quadratic Voting (QV)

### Was es ist

Quadratic Voting, theoretisch begründet von Glen Weyl und Eric Posner (2018, "Radical Markets"), ist ein
Abstimmungsmechanismus, bei dem Bürger "Stimmkredit" erhalten und diesen auf verschiedene Themen verteilen können. Der
Preis einer Stimme steigt quadratisch: 1 Stimme kostet 1 Kredit, 2 Stimmen kosten 4 Kredite, 3 Stimmen kosten 9 Kredite.
Das verhindert, dass einzelne Themen mit extremer Intensität dominiert werden.

### Gemeinsamkeiten

- Gewichtete Priorisierung statt Ja/Nein
- Anti-Machtkonzentration als Designprinzip
- Mathematisch transparent

### Unterschiede

| Merkmal    | Quadratic Voting                                     | Lebendes Stimmrecht                              |
|------------|------------------------------------------------------|--------------------------------------------------|
| Einheit    | Stimmkredit (endlich, periodisch)                    | Stimmgewicht (persistent, 1.0 pro Person)        |
| Verteilung | Quadratisch gedämpft                                 | Proportional (linear), QV als Erweiterungsoption |
| Delegation | Nicht vorgesehen                                     | Kernfunktion                                     |
| Profil     | Nicht vorgesehen (punktuell)                         | Persistent                                       |
| Praxis     | Pilotprojekte (Colorado 2019), akademisch diskutiert | Noch nicht pilotiert                             |

### Integration

QV ist kein Konkurrenzmodell, sondern eine mögliche Erweiterung der Aggregation im lebenden Stimmrecht. Die quadratische
Dämpfung eignet sich besonders als Mechanismus gegen Delegationskonzentration (siehe [[Delegationslimits]], Abschnitt
3.2).

---

## 6. Mehr Demokratie e.V. und direktdemokratische Instrumente

### Was es ist

Mehr Demokratie e.V. ist die grösste Bürgerbewegung für direkte Demokratie in Deutschland (gegründet 1988). Sie setzt
sich für Volksentscheide auf Bundesebene, Bürgerentscheide auf kommunaler Ebene und Wahlrechtsreformen ein. Erreicht hat
sie unter anderem die Einführung von Bürgerentscheiden in allen 16 Bundesländern.

### Gemeinsamkeiten

- Stärkung der Bürgerbeteiligung
- Kommunale Ebene als Einstieg
- Ergänzung (nicht Ersatz) repräsentativer Demokratie

### Unterschiede

| Merkmal            | Direkte Demokratie (klassisch)                | Lebendes Stimmrecht                          |
|--------------------|-----------------------------------------------|----------------------------------------------|
| Mechanismus        | Volksentscheid (Ja/Nein)                      | Fortlaufende Priorisierung                   |
| Frequenz           | Punktuell (pro Initiative)                    | Kontinuierlich                               |
| Delegation         | Nicht vorgesehen                              | Kernfunktion                                 |
| Profil             | Nicht vorgesehen                              | Persistent                                   |
| Informationsmodell | Abstimmungsbüchlein (Schweizer Vorbild)       | Integrierte Informationsarchitektur          |
| Quorum             | Festes Quorum (z.B. 25% der Wahlberechtigten) | Variables Beteiligungsniveau mit Transparenz |

### Abgrenzung

Das lebende Stimmrecht ist kein Instrument der direkten Demokratie im klassischen Sinne. Es geht nicht um punktuelle
Ja/Nein-Entscheidungen, sondern um eine fortlaufende, gewichtete Priorisierung. Der Mechanismus ähnelt eher einem
permanenten Bürgerhaushalt als einem Volksentscheid.

---

## 7. Bürgerräte (Citizens' Assemblies)

### Was es ist

Bürgerräte sind per Losverfahren zusammengestellte Gruppen von Bürgern, die über komplexe politische Fragen
deliberieren. Bekannte Beispiele: Irischer Bürgerrat (führte zur Legalisierung der gleichgeschlechtlichen Ehe 2015 und
zur Liberalisierung des Abtreibungsrechts 2018), Französischer Bürgerkonvent für das Klima (2019-2020), Deutscher
Bürgerrat "Deutschlands Rolle in der Welt" (2021).

### Gemeinsamkeiten

- Bürger als politische Akteure jenseits von Wahlen
- Informationsbereitstellung als Voraussetzung
- Ergebnisse als Empfehlung (nicht automatisch bindend)

### Unterschiede

| Merkmal           | Bürgerrat                                       | Lebendes Stimmrecht               |
|-------------------|-------------------------------------------------|-----------------------------------|
| Teilnehmer        | Geloste Auswahl (50-150 Personen)               | Alle Bürger (opt-in)              |
| Methode           | Deliberation (Diskussion, Abwägung)             | Aggregation (Profilkonfiguration) |
| Zeitrahmen        | Begrenzt (Wochen bis Monate)                    | Permanent                         |
| Skalierung        | Schwer skalierbar (erfordert physische Treffen) | Digital skalierbar                |
| Repräsentativität | Statistisch (durch Losverfahren)                | Selbstselektierend (opt-in)       |

### Was das lebende Stimmrecht von Bürgerräten lernen kann

Bürgerräte zeigen, dass "normale" Bürger, wenn sie gut informiert werden, zu differenzierten und tragfähigen
Entscheidungen fähig sind. Die Qualität der Informationsbereitstellung ist entscheidend (
siehe [[Informationsarchitektur]]). Bürgerräte könnten als Ergänzung zum lebenden Stimmrecht dienen: Sie deliberieren,
das Profil priorisiert.

---

## 8. Zusammenfassende Abgrenzung

| Ansatz             | Stärke                   | Schwäche                      | Verhältnis zum LS               |
|--------------------|--------------------------|-------------------------------|---------------------------------|
| Liquid Democracy   | Flexibilität             | Gescheitert an Praxis         | Vorläufer, LS löst Kernprobleme |
| Decidim            | Real eingesetzt, bindend | Kein persistentes Profil      | Ergänzend nutzbar               |
| vTaiwan/Pol.is     | Konsens-Findung          | Kein Entscheidungsmechanismus | Deliberative Erweiterung        |
| Quadratic Voting   | Mathematisch elegant     | Keine Delegation              | Integrierbares Modul            |
| Direkte Demokratie | Institutionell verankert | Punktuell, binär              | Anderer Mechanismus             |
| Bürgerräte         | Deliberationsqualität    | Nicht skalierbar              | Komplementär                    |

Das lebende Stimmrecht ist kein Nachfolger dieser Ansätze, sondern ein eigenständiges Modell, das Elemente aus mehreren
Traditionen integriert: persistentes Profil (neu), Delegation (aus Liquid Democracy), Priorisierung (aus QV),
Informationsarchitektur (aus direkter Demokratie), algorithmische Transparenz (aus Pol.is).

---

## 9. Verhältnis zu den Büchern

Die Bücher erwähnen keinen dieser Ansätze namentlich. Das ist eine bewusste Entscheidung (keine Abhängigkeit von fremden
Systemen), erzeugt aber den Eindruck konzeptioneller Isolation. Diese Wiki-Seite stellt die Verbindung her, ohne die
Eigenständigkeit des Konzepts aufzugeben.

Die Bücher bleiben abgeschlossene Werke. Neue Erkenntnisse fliessen in das Wiki, nicht zurück in die Bücher.

---

## 10. Offene Fragen

- Soll das Pilot-Szenario technisch auf Decidim aufbauen (als Infrastruktur) oder eine eigene Plattform entwickeln?
- Ist eine Kooperation mit Mehr Demokratie e.V. sinnvoll oder kontraproduktiv (unterschiedliche
  Demokratieverständnisse)?
- Kann Pol.is als Deliberationsmodul in die Informationsarchitektur integriert werden?
- Wie positioniert sich das lebende Stimmrecht zu Blockchain-basierten Governance-Systemen (DAOs, Snapshot)?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Aggregationsmodell]], [[Delegationslimits]], [[Informationsarchitektur]], [[Akademische Einordnung]]*
