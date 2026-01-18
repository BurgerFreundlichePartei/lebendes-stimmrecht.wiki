# Das politische Profil – Konzept-Referenz

**Status:** Referenz  
**Kontext:** Wiki – Das lebende Stimmrecht  
**Rolle:** Kernarchitektur

---

## 1. Kernprinzipien

### 1.1 Existenz und Teilnahme

- Die Stimme **existiert dauerhaft** durch die Existenz der stimmberechtigten Person
- Sie entsteht nicht durch Wahlteilnahme, Aktivität oder Registrierung
- Die Stimme ist ein **Grundzustand**, kein Ereignis
- Politische Passivität führt **nicht** zu Machtverlust

### 1.2 Nutzung und Konfiguration

- Es besteht **keine Nutzungspflicht**
- Jede Bürgerin und jeder Bürger entscheidet selbst, **ob und wie** das Profil aktiv genutzt wird
- Aktive Teilnahme, Delegation, Enthaltung oder Inaktivität sind **gleichwertige Zustände**
- Alle Einstellungen sind **jederzeit änderbar und reversibel**

### 1.3 Konfigurierbare Einschränkung

- Die Nutzung des Profils ist **frei konfigurierbar**
- Mögliche Einschränkungen:
  - Nur bestimmte Themen
  - Nur bestimmte Ebenen (lokal, regional, national, supranational)
  - Zeitlich begrenzt
  - Ab bestimmten Relevanz- oder Entscheidungsschwellen

### 1.4 Ebenen der Teilnahme

| Ebene             | Beispiele                                |
|-------------------|------------------------------------------|
| **Lokal**         | Gemeinde, Stadt, Kreis                   |
| **Regional**      | Bundesland, Kanton, Region               |
| **National**      | Bundesrepublik Deutschland               |
| **Supranational** | Europäische Union                        |
| **Global**        | Internationale / globale Entscheidungen  |

---

## 2. Entscheidungsarchitektur des politischen Profils

```
        👤 Bürgerin / Bürger
                │
                ▼
┌──────────────────────────────────┐
│     Persönliches politisches     │
│             Profil               │
│   (Werte · Haltungen · Ziele)    │
│  (Regeln · Präferenzen · Status) │
└──────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────┐
│       Entscheidungsmodus         │
│    (jederzeit frei wählbar)      │
└──────────────────────────────────┘
                │
        ┌───────┴───────┐
        │               │
        ▼               ▼
┌───────────────┐ ┌────────────────────┐
│ 🗳️ Aktive     │ │ 🏛️ Delegation       │
│   Teilnahme   │ │   an Partei oder   │
│   Direkte     │ │   Person           │
│   Stimmabgabe │ │   (jederzeit       │
│               │ │    widerrufbar)    │
└───────────────┘ └────────────────────┘
                │
                ▼
┌──────────────────────────────────┐
│ 🤖 Profilbasierte                │
│    Entscheidungsvorbereitung     │
│  (Regeln · Präferenzen ·         │
│   Delegationen · Kontexte)       │
│                                  │
│  *keine Fremdentscheidung*       │
└──────────────────────────────────┘
                │
                ▼
┌──────────────────────────────────┐
│   Kontinuierliche politische     │
│   Willensbildung & Rückkopplung  │
│     (transparent · freiwillig)   │
└──────────────────────────────────┘
                │
                ▼
        🌱 Lebendige Demokratie
```

**Hinweis:**  
Alle Entscheidungsmodi bleiben der Bürgerin / dem Bürger vollständig zurechenbar.  
Automatisierung bedeutet Regelanwendung innerhalb des politischen Profils –  
keine eigenständige Entscheidung durch KI oder System.

---

## 3. Delegation

Delegation ermöglicht politische Teilhabe ohne permanente Eigenaktivität.

- Delegation ist **freiwillig** (nie erzwungen)
- Delegation ist **jederzeit widerrufbar** (sofort, nicht erst bei der nächsten Wahl)
- Delegation ist **vollständig transparent** (man sieht, wie der Delegierte abstimmt)
- Die eigene Entscheidung **überschreibt Delegationen immer**

### 3.1 Delegationsarten

| Art                   | Beschreibung             | Beispiel                                                          |
|-----------------------|--------------------------|-------------------------------------------------------------------|
| **Themenspezifisch**  | Nur für bestimmte Themen | „Bei Umwelt folge ich Maria"                                      |
| **Ebenenspezifisch**  | Nur für bestimmte Ebenen | „Lokal folge ich X, national entscheide ich selbst"               |
| **Pauschal**          | Für alle Themen          | „Ich folge Person Y bei allem"                                    |
| **Zeitlich begrenzt** | Für einen Zeitraum       | „Für sechs Monate folge ich Z"                                    |
| **Bedingt**           | Mit Ausnahmen            | „Ich folge X, außer bei Thema Y"                                  |
| **Hybrid**            | Kombinationen            | Thema + Ebene + Zeit + Ausnahme                                   |

### 3.2 Delegationsziele

- Einzelpersonen (Freunde, Familie, Experten)
- Organisationen (Vereine, NGOs)
- Parteien
- Öffentliche Persönlichkeiten
- Andere Profile (anonym oder bekannt)

### 3.3 Kaskadierung

- Delegationen dürfen weiterdelegieren
- Der vollständige Entscheidungsweg ist **einsehbar**
- Jede Stufe ist **individuell widerrufbar**

---

## 4. Konfigurationsübernahme

- Bürger können die **Konfiguration anderer Profile übernehmen**
- Typische Quellen:
  - Eltern oder Vertrauenspersonen
  - Parteien
  - Organisationen
- Übernommene Konfigurationen sind:
  - freiwillig
  - anpassbar
  - jederzeit kündbar

---

## 5. Vorgefertigte Profile

- Profile können öffentlich angeboten werden
- Anbieter können sein:
  - Parteien
  - NGOs und Umweltorganisationen
  - Wirtschaftsverbände und Gewerkschaften
  - Bürgerinitiativen
  - Einzelpersonen
- Bürger können:
  - Profile vollständig übernehmen
  - Profile als Startpunkt nutzen und anpassen
  - mehrere Profile kombinieren
  - eigene Kombinationen zum Teilen bereitstellen

**Anonymität:**  
Anbieter sehen **nicht**, wer ihr Profil nutzt. Profilnutzung ist nicht nachverfolgbar.

---

## 6. Unterschied zu klassischer Repräsentation

| Aspekt         | Klassische Wahl                   | Politisches Profil            |
|----------------|-----------------------------------|-------------------------------|
| Häufigkeit     | Periodisch (alle 4 Jahre)         | Kontinuierlich                |
| Umfang         | Pauschal (eine Partei für alles)  | Themenspezifisch              |
| Reversibilität | Keine (bis zur nächsten Wahl)     | Jederzeit                     |
| Transparenz    | Gering                            | Vollständig                   |
| Delegation     | Erzwungen                         | Freiwillig und konfigurierbar |

---

## 7. Identität und Zugang

### 7.1 Wer erhält ein Profil?

- **Volljährige Bürger:** Vollständiges Profil mit allen Rechten
- **Minderjährige:** Eingeschränkte Profile für Themen, die sie direkt betreffen (Bildung, Jugendeinrichtungen, digitale Rechte)

### 7.2 Umgang nach dem Tod

Konfigurierbar – der Bürger entscheidet zu Lebzeiten:
- Profil archivieren
- Profil löschen
- Profil anonymisiert veröffentlichen
- Profil an Angehörige übertragen

---

## 8. Stimmgewichtung

- Grundsatz: **Eine Person = eine Stimme**
- Abweichungen entstehen ausschließlich durch **freiwillige Delegation**
- Wer viele Delegationen erhält, dessen Stimme wiegt entsprechend mehr
- Das ist keine Privilegierung, sondern **übertragenes Vertrauen**
- Jede Delegation ist jederzeit widerrufbar

---

## 9. Konflikte und Überschreibung

- **Die eigene Stimme überschreibt immer die Delegation**
- Wenn man delegiert hat, aber bei einer konkreten Entscheidung anderer Meinung ist:
  - Man kann die Entscheidung selbst treffen
  - Man kann sich enthalten
- Delegation ist Vertrauen auf Widerruf, keine Entmündigung

---

## 10. Manipulation und Sicherheit

### 10.1 Stimmenkauf

- Strikt untersagt und strafbar
- Technische Maßnahmen zur Erschwerung (anonyme Abstimmung, keine Nachweisbarkeit für Dritte)

### 10.2 Sicherheit der Profile

- Höchste Sicherheitsstandards
- Dezentrale Architektur (kein Single Point of Failure)
- Kryptographische Absicherung
- Regelmäßige Audits

---

## 11. Zugang und Barrierefreiheit

### 11.1 Alternative Zugangspunkte

- Rathaus
- Bibliotheken
- Bürgerzentren
- Mobile Einheiten
- Telefonische Unterstützung

Niemand darf ausgeschlossen werden.

### 11.2 Barrierefreiheit

- Screenreader-kompatibel
- Einfache Sprache verfügbar
- Mehrsprachig
- Für alle Behinderungsarten zugänglich

---

## 12. Übergangsphase

- Koexistenz mit bestehenden Systemen
- Implementierung nur bei gesellschaftlicher Akzeptanz
- Stufenweise Einführung möglich (erst lokal, dann breiter)

---

## 13. Technische Grundlagen (Ausblick)

- **Verschlüsselung:** Profil ist standardmäßig verschlüsselt
- **Anonymität:** Abstimmungsverhalten ist anonym, aber verifizierbar
- **Zero-Knowledge-Proofs:** Nachweis der Berechtigung ohne Offenlegung
- **Dezentralität:** Kein zentraler Server, kein Single Point of Failure

---

## 14. Wichtige Begriffe

- **Profil:** Strukturierter politischer Identitätsraum
- **Delegation:** Übertragung politischer Entscheidungskompetenz
- **Konfiguration:** Persönliche Einstellungen des Profils
- **Inaktivität:** Bewusster Nicht-Gebrauch ohne Nachteile
- **Reversibilität:** Jeder Zustand ist rückgängig machbar

---

## 15. Was das politische Profil nicht ist

- Keine Social-Media-Plattform
- Kein Überwachungsinstrument
- Keine Bürgernummer
- Keine App (sondern eine Architektur)
- Kein Ersatz für Institutionen (sondern deren Ergänzung)

---

## 16. Narrative Metaphern

- „Der Dirigent" – orchestriert die eigene Teilnahme
- „Die ruhende Stimme" – ruht nie, fließt immer
- „Politischer Fingerabdruck" – einzigartig, aber geschützt
- „Demokratie-Betriebssystem" – das Profil ist das Interface

---
