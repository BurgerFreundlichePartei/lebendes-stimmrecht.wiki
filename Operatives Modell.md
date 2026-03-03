# Operatives Modell

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Wer betreibt die Infrastruktur, wer bezahlt, wer kontrolliert

---

## 1. Problemstellung

Das lebende Stimmrecht definiert ein technisches System: politische Profile, Aggregation, Delegation,
Identitätsverifizierung. Die vier Grundlagentexte spezifizieren, was das System tun soll. Keiner von ihnen beantwortet
die Frage: Wer betreibt es?

Die Lücke im Detail:

- **Whitepaper:** Beschreibt eine "dezentrale, kryptographisch gesicherte Architektur", aber nicht, wer Server
  administriert.
- **Spezifikation:** Definiert technische Anforderungen (API, Datenmodell, State Machine), aber kein Betriebskonzept.
- **Band 2 (Die souveräne Zivilisation):** Fordert "Unabhängigkeit von Partei- und Wirtschaftsinteressen", ohne zu
  klären, wie das organisatorisch umgesetzt wird.
- **Band 3 (Globale Souveränität), Kapitel 14:** Beschreibt eine "Infrastruktur der Souveränität", die "keinem Staat und
  keiner Firma gehören darf", bleibt aber auf der Ebene der Vision.

Ein System ohne Betreiber existiert nicht. Server müssen physisch irgendwo stehen, Domains müssen registriert sein,
Updates müssen eingespielt werden, Sicherheitslücken müssen geschlossen werden, und jemand muss die Stromrechnung
bezahlen.

---

## 2. Grundsätze des Betriebsmodells

Jedes Betriebsmodell für das lebende Stimmrecht MUSS folgende Eigenschaften erfüllen:

- **Unabhängigkeit:** Der Betreiber darf keine eigenen politischen Interessen durch das System verfolgen.
- **Transparenz:** Betriebskosten, Finanzierung und Entscheidungen über Systemänderungen sind öffentlich.
- **Auditierbarkeit:** Der gesamte Code ist Open Source. Unabhängige Dritte können den Betrieb prüfen.
- **Redundanz:** Kein Single Point of Failure, weder technisch noch organisatorisch.
- **Rechenschaft:** Der Betreiber unterliegt demokratischer Kontrolle (nicht notwendig Wahl, aber Abberufbarkeit).

---

## 3. Drei Betriebsmodelle

### 3.1 Kommunaler Betrieb (empfohlen für Pilot)

**Modell:** Die Kommune betreibt das System als Teil ihrer IT-Infrastruktur, vergleichbar mit dem Bürgerportal oder der
kommunalen Website.

**Vorteile:**

- Direkte demokratische Kontrolle (Gemeinderat beaufsichtigt)
- Finanzierung über kommunalen Haushalt (transparent, prüfbar durch Rechnungsprüfungsamt)
- Integration in bestehende IT-Strukturen (Ratsinformationssystem, Bürgerportal)
- Rechtlich klar: Kommune ist Verantwortlicher im Sinne der DSGVO

**Nachteile:**

- Abhängig von kommunaler IT-Kompetenz (variiert stark)
- Politische Einflussnahme durch Bürgermeister oder Ratsmehrheit möglich
- Keine Skalierung über die Kommune hinaus

**Organisationsstruktur (Pilot):**

```
Gemeinderat
    |
    +-- Ausschuss "Digitale Bürgerbeteiligung" (politische Aufsicht)
    |
    +-- IT-Abteilung (technischer Betrieb)
    |       |
    |       +-- Systemadministration
    |       +-- Sicherheitsupdates
    |       +-- Backup und Recovery
    |
    +-- Redaktionsgremium (inhaltliche Qualität, siehe [[Informationsarchitektur]])
    |
    +-- Externer Auditor (jährliche Sicherheitsprüfung)
```

**Kostenschätzung (kommunaler Pilot, 20.000 Einwohner):**

| Posten                                            | Jährliche Kosten (geschätzt) |
|---------------------------------------------------|------------------------------|
| Hosting (Cloud oder kommunales RZ)                | 5.000 - 15.000 EUR           |
| Systemadministration (anteilig, 0.25 VZÄ)         | 15.000 - 20.000 EUR          |
| Sicherheitsaudit (extern, jährlich)               | 10.000 - 25.000 EUR          |
| Abstimmungsbüchlein (Druck, 4x/Jahr)              | 8.000 - 12.000 EUR           |
| Informationsveranstaltungen                       | 3.000 - 5.000 EUR            |
| Barrierefreiheit (Übersetzungen, Leichte Sprache) | 5.000 - 10.000 EUR           |
| **Gesamt**                                        | **46.000 - 87.000 EUR**      |

Zum Vergleich: Ein kommunaler Bürgerhaushalt-Prozess (analog, mit Veranstaltungen und Druckkosten) kostet typischerweise
30.000 - 60.000 EUR pro Durchgang.

### 3.2 Stiftungsbetrieb (empfohlen ab Skalierung)

**Modell:** Eine gemeinnützige Stiftung deutschen Rechts betreibt die Infrastruktur, vergleichbar mit der Wikimedia
Foundation oder der Mozilla Foundation.

**Vorteile:**

- Unabhängig von einzelnen Kommunen oder politischen Parteien
- Gemeinnützigkeit verhindert Gewinninteresse
- Skalierbar über kommunale Grenzen hinaus
- Stiftungsaufsicht als zusätzliche Kontrollinstanz

**Nachteile:**

- Gründung erfordert Stiftungskapital (mindestens 50.000 EUR, empfohlen 250.000 EUR)
- Langsamere Entscheidungsprozesse
- Abhängig von Spendenaufkommen oder öffentlicher Förderung
- Stiftungsrecht ist unflexibel (Satzungsänderungen aufwändig)

**Finanzierungsquellen:**

- Kommunale Nutzungsbeiträge (pro angeschlossene Kommune)
- Öffentliche Förderung (Demokratieförderung, Digital-Pakt)
- Spenden (transparent, mit Offenlegungspflicht ab 1.000 EUR)
- Keine Unternehmensfinanzierung über 10% des Jahresbudgets (Unabhängigkeitsklausel)

### 3.3 Genossenschaftsbetrieb (Alternativmodell)

**Modell:** Eine eingetragene Genossenschaft (eG), in der die nutzenden Kommunen und Bürger Mitglieder sind.

**Vorteile:**

- Demokratische Selbstverwaltung (ein Mitglied, eine Stimme)
- Mitglieder tragen Kosten und kontrollieren gleichzeitig
- Flexibler als Stiftung, gemeinnützig möglich

**Nachteile:**

- Genossenschaftsrecht erfordert Pflichtprüfung durch Prüfungsverband (Kosten)
- Gründung erfordert mindestens 3 Mitglieder
- Weniger bekannt im öffentlichen Sektor

---

## 4. Technischer Betrieb

### 4.1 Hosting-Anforderungen

- **Standort:** Server in der EU, bevorzugt Deutschland (DSGVO-Konformität, Datensouveränität).
- **Verfügbarkeit:** 99.5% Uptime (kein 24/7-Betrieb nötig, da keine Echtzeit-Entscheidungen).
- **Backup:** Tägliche Backups, 30 Tage Aufbewahrung, geografisch redundant.
- **Verschlüsselung:** TLS 1.3 für Transport, AES-256 für ruhende Daten.
- **Open Source:** Der gesamte Code ist unter einer offenen Lizenz verfügbar (Empfehlung: AGPL-3.0 oder EUPL-1.2).

### 4.2 Technologie-Stack (Empfehlung für Pilot)

```
Frontend:    Web-Anwendung (responsiv, barrierefrei, WCAG 2.1 AA)
Backend:     Java (Spring Boot) oder Python (Django/FastAPI)
Datenbank:   PostgreSQL
Container:   Docker, orchestriert mit Docker Compose (Pilot) oder Kubernetes (Skalierung)
CI/CD:       Jenkins oder GitHub Actions
Monitoring:  Prometheus + Grafana
Code:        Git (öffentliches Repository)
```

Die Wahl von Java oder Python richtet sich nach der verfügbaren Kompetenz. Für den Pilot ist die Einfachheit
entscheidend, nicht die Skalierbarkeit.

### 4.3 Update- und Änderungsprozess

- **Sicherheitsupdates:** Innerhalb von 48 Stunden nach Bekanntwerden einer kritischen Schwachstelle.
- **Funktionsupdates:** Nur nach öffentlicher Ankündigung (mindestens 14 Tage vorher) und mit Changelog.
- **Aggregationsänderungen:** Änderungen am Aggregationsalgorithmus erfordern eine separate Ankündigung mit 30 Tagen
  Vorlauf und öffentlicher Begründung (siehe [[Aggregationsmodell]], Abschnitt 7).
- **Notfall-Rollback:** Jedes Update muss innerhalb von 1 Stunde rückgängig gemacht werden können.

---

## 5. Audit und Kontrolle

### 5.1 Technisches Audit

- **Häufigkeit:** Jährlich, durch einen unabhängigen IT-Sicherheitsdienstleister.
- **Umfang:** Penetrationstest, Code-Review, Infrastruktur-Assessment.
- **Ergebnis:** Öffentlicher Bericht (Executive Summary), detaillierter Bericht an Betreiber.
- **Behebung:** Kritische Schwachstellen müssen innerhalb von 30 Tagen geschlossen werden.

### 5.2 Demokratisches Audit

- **Häufigkeit:** Halbjährlich im Pilot, jährlich im Regelbetrieb.
- **Umfang:** Prüfung, ob das System die definierten Grundsätze einhält (Transparenz, Neutralität, Barrierefreiheit).
- **Durchführung:** Durch das Redaktionsgremium (siehe [[Informationsarchitektur]]) oder eine unabhängige Stelle.
- **Ergebnis:** Öffentlicher Bericht mit Empfehlungen.

### 5.3 Finanz-Audit

- **Häufigkeit:** Jährlich.
- **Umfang:** Verwendung der Mittel, Einhaltung der Finanzierungsgrundsätze.
- **Durchführung:** Bei kommunalem Betrieb durch das Rechnungsprüfungsamt, bei Stiftung durch die Stiftungsaufsicht, bei
  Genossenschaft durch den Prüfungsverband.

---

## 6. Rollen und Verantwortlichkeiten

| Rolle                   | Verantwortung                                   | Besetzt durch                         |
|-------------------------|-------------------------------------------------|---------------------------------------|
| Systemadministrator     | Technischer Betrieb, Updates, Backup            | IT-Abteilung / externer Dienstleister |
| Datenschutzbeauftragter | DSGVO-Konformität, Löschkonzept, Auskunftsrecht | Kommunaler DSB / externer DSB         |
| Sicherheitsbeauftragter | Incident Response, Sicherheitsupdates           | IT-Abteilung / CISO                   |
| Redaktionsgremium       | Inhaltliche Qualität der Vorlagen               | Siehe [[Informationsarchitektur]]     |
| Politische Aufsicht     | Haushaltskontrolle, Grundsatzentscheidungen     | Gemeinderat / Ausschuss               |
| Auditor                 | Unabhängige Prüfung                             | Externe Stelle (rotierend)            |

---

## 7. Abgrenzung: Was der Betreiber NICHT tun darf

- **Keine Inhaltsänderung:** Der Betreiber darf Entscheidungsvorlagen nicht inhaltlich ändern (nur technisch
  publizieren).
- **Keine Ergebnisbeeinflussung:** Der Betreiber hat keinen Zugriff auf den Aggregationsalgorithmus ausser für Updates
  nach dem definierten Prozess (Abschnitt 4.3).
- **Keine Datenweitergabe:** Profilierte Daten dürfen nicht an Dritte weitergegeben werden, auch nicht an die Kommune
  selbst (Aggregationsergebnisse sind öffentlich, Einzelprofile nicht).
- **Keine Werbung:** Die Plattform enthält keine Werbung, keine gesponserten Inhalte, keine Tracking-Mechanismen für
  Dritte.

---

## 8. Verhältnis zu den Büchern

Band 2 fordert "Unabhängigkeit von Partei- und Wirtschaftsinteressen" für die Infrastruktur. Band 3 beschreibt eine
Vision der "souveränen Infrastruktur", die niemandem gehört. Diese Wiki-Seite übersetzt diese Visionen in praktikable
Organisationsmodelle, angefangen beim kommunalen Betrieb im Pilot, mit klarem Pfad zur Verselbständigung über Stiftung
oder Genossenschaft.

Die Bücher bleiben abgeschlossene Werke. Neue Erkenntnisse fliessen in das Wiki, nicht zurück in die Bücher.

---

## 9. Empfehlung für Phase 1

Für den kommunalen Pilot wird empfohlen:

1. Kommunaler Betrieb als Einstieg (geringste organisatorische Hürde).
2. Open-Source-Lizenz für den gesamten Code (AGPL-3.0 oder EUPL-1.2).
3. Hosting bei einem deutschen Cloud-Anbieter oder im kommunalen Rechenzentrum.
4. Jährliches Sicherheitsaudit durch externen Dienstleister.
5. Budget von 50.000 - 90.000 EUR/Jahr im kommunalen Haushalt einplanen.
6. Ab dem zweiten Pilotjahr: Evaluation, ob eine Stiftungsgründung sinnvoll ist.

**Minimalanforderung:** Ohne definierten Betreiber, Budget und Audit-Prozess DARF kein Pilot gestartet werden. Ein
System, das "irgendwer betreibt" oder "die Cloud macht das schon", ist kein belastbares Demokratieinstrument.

---

## 10. Offene Fragen

- Welche deutsche Kommune wäre bereit, als Pilotkommune zu fungieren?
- Gibt es Förderprogramme (Bund, Land, EU), die die Pilotkosten tragen könnten?
- Ist eine Partnerschaft mit einer Hochschule für das wissenschaftliche Audit sinnvoll?
- Wie wird mit dem Risiko umgegangen, dass eine Kommune den Pilot nach einem Regierungswechsel beendet?
- Soll BFREI als Partei eine Rolle im Betrieb haben, oder muss die Trennung vollständig sein?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Aggregationsmodell]], [[Identitätsverifizierung]], [[Informationsarchitektur]], [[Delegationslimits]]*
