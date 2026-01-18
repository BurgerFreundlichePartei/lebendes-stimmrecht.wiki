# Das politische Profil – Konzept-Referenz

**Status:** Referenz  
**Kontext:** Wiki – Das lebende Stimmrecht  
**Rolle:** Kernarchitektur

## KERNPRINZIPIEN

### 1. Standardmäßige Teilnahme (nicht Opt-in!)

- Der Bürger nimmt **standardmäßig an jeder Entscheidung teil**
- Seine Stimme fließt automatisch in alle demokratischen Prozesse ein
- Er muss sich NICHT jedes Mal aktiv einloggen oder aktivieren
- Das Profil ist **immer präsent**, immer aktiv

### 2. Konfigurierbare Einschränkung (Opt-out)

- Wer NICHT an allem teilnehmen will, kann sein Profil **konfigurieren**
- Mögliche Einschränkungen:
    - Nur bestimmte Themen
    - Nur bestimmte Ebenen (lokal, regional, national, EU, weltweit)
    - Nur zu bestimmten Zeiten
    - Nur ab bestimmter Wichtigkeit/Schwelle
- Einschränkungen sind **jederzeit reversibel**

### 2a. Ebenen der Teilnahme

| Ebene             | Beispiele                                |
|-------------------|------------------------------------------|
| **Lokal**         | Gemeinde, Stadt, Kreis                   |
| **Regional**      | Bundesland, Kanton                       |
| **National**      | Bundesrepublik Deutschland               |
| **Supranational** | Europäische Union                        |
| **Weltweit**      | Globale Entscheidungen (wenn verbreitet) |


## 3. Entscheidungsarchitektur des politischen Profils



```
👤 Bürgerin / Bürger
        │
        ▼
┌──────────────────────────────────┐
│        Persönliches politisches   │
│              Profil              │
│   (Werte · Haltungen · Ziele)     │
│   (Regeln · Präferenzen · Status) │
└──────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────┐
│      Entscheidungsmodus           │
│  (jederzeit frei wählbar)         │
└──────────────────────────────────┘
        │
        ├───────────────────────────────┐
        │                               │
        ▼                               ▼
┌──────────────────────┐     ┌──────────────────────────┐
│ 🗳️ Aktive Teilnahme  │     │ 🏛️ Delegation             │
│  Direkte Stimmabgabe │     │  an Partei oder Person   │
│  durch die Person    │     │  (jederzeit widerrufbar) │
└──────────────────────┘     └──────────────────────────┘
        │
        ▼
┌──────────────────────────────────┐
│ 🤖 Profilbasierte                 │
│    Entscheidungsvorbereitung     │
│  (Regeln · Präferenzen ·          │
│   Delegationen · Kontexte)        │
│                                  │
│  *keine Fremdentscheidung*        │
└──────────────────────────────────┘
        │
        ▼
┌──────────────────────────────────┐
│   Kontinuierliche politische     │
│   Willensbildung & Rückkopplung  │
│   (transparent · freiwillig)     │
└──────────────────────────────────┘
        │
        ▼
🌱 Lebendige Demokratie
```
**Hinweis:**  
Alle Entscheidungsmodi bleiben der Bürgerin / dem Bürger vollständig zurechenbar.  
Automatisierung bedeutet Regelanwendung innerhalb des politischen Profils –  
keine eigenständige Entscheidung durch KI oder System.

### 3. Delegation – Maximale Flexibilität

- Man kann anderen Personen oder Organisationen **folgen**
- **Keine Einschränkungen** – alle Kombinationen sind möglich
- Der Bürger konfiguriert gezielt nach seinen Bedürfnissen

**Delegationsarten:**

| Art                   | Beschreibung             | Beispiel                                                          |
|-----------------------|--------------------------|-------------------------------------------------------------------|
| **Themenspezifisch**  | Nur für bestimmte Themen | "Bei Umwelt folge ich Maria"                                      |
| **Ebenenspezifisch**  | Nur für bestimmte Ebenen | "Lokal folge ich meinem Nachbarn, national entscheide ich selbst" |
| **Pauschal**          | Für alles                | "Ich folge meiner Mutter bei allem"                               |
| **Zeitlich begrenzt** | Nur für einen Zeitraum   | "Für 6 Monate folge ich X"                                        |
| **Bedingt**           | Mit Ausnahmen            | "Ich folge X, außer bei Thema Y"                                  |
| **Hybrid**            | Jede Kombination         | "Thema + Ebene + Zeit + Ausnahmen"                                |

**An wen kann delegiert werden:**

- Einzelpersonen (Freunde, Familie, Experten)
- Organisationen (Vereine, NGOs)
- Parteien
- Öffentliche Persönlichkeiten
- Andere Profile (anonym oder bekannt)

**Kaskadierung:**

- Ja, erlaubt: Man kann an jemanden delegieren, der selbst delegiert
- Der Bürger kann sehen, wohin seine Stimme letztlich fließt
- Jederzeit widerrufbar auf jeder Stufe

**Grundprinzip:**
Die Delegation ist:

- **Freiwillig** (nie erzwungen)
- **Transparent** (man sieht, wie der Delegierte abstimmt)
- **Jederzeit widerrufbar** (sofort, nicht erst bei der nächsten Wahl)
- **Beliebig kombinierbar** (keine Einschränkungen)

### 4. Konfigurationsübernahme

- Man kann die **Konfiguration anderer übernehmen**
- Beispiele:
    - Konfiguration der Eltern übernehmen
    - Konfiguration eines Gleichgesinnten übernehmen
    - Konfiguration einer Partei/Organisation übernehmen
- Die Übernahme ist:
    - **Freiwillig**
    - **Anpassbar** (man kann Teile ändern)
    - **Jederzeit beendbar**

### 5. Vorgefertigte Profile

- **Jeder kann Profile anbieten** (meistens Organisationen, aber auch Einzelpersonen)
- Beispiele von Anbietern:
    - Parteien (Grüne, SPD, CDU, etc.)
    - Umweltorganisationen (Greenpeace, BUND, etc.)
    - Wirtschaftsverbände
    - Gewerkschaften
    - Bürgerinitiativen
    - Influencer, Experten, öffentliche Persönlichkeiten
    - Jeder engagierte Bürger
- Der Bürger kann:
    - Ein vorgefertigtes Profil **komplett übernehmen**
    - Es als **Startpunkt** nutzen und anpassen
    - **Mehrere kombinieren** (z.B. Grüne für Umwelt, Gewerkschaft für Arbeit)
    - Mehrere **zusammenführen** und als eigenes Profil **zum Teilen bereitstellen**
- So entsteht ein Ökosystem von Profilen:
    - Organisationen bieten Basis-Profile an
    - Bürger kombinieren und verbessern sie
    - Die besten Kombinationen verbreiten sich organisch
- **Wichtig – Anonymität bleibt gewahrt:**
    - Die Organisation/Person sieht **nicht**, wer ihr Profil nutzt
    - Profilnutzung ist nicht nachverfolgbar

---

## UNTERSCHIED ZU KLASSISCHER REPRÄSENTATION

| Aspekt         | Klassische Wahl                   | Politisches Profil            |
|----------------|-----------------------------------|-------------------------------|
| Häufigkeit     | Alle 4 Jahre                      | Permanent                     |
| Umfang         | Pauschal (eine Partei für alles)  | Themenspezifisch              |
| Reversibilität | Keine (bis zur nächsten Wahl)     | Jederzeit                     |
| Transparenz    | Keine (was macht mein Vertreter?) | Vollständig                   |
| Delegation     | Erzwungen                         | Freiwillig und konfigurierbar |

---

## IDENTITÄT & ZUGANG

### Wer bekommt ein Profil?

- **Volljährige Bürger:** Vollständiges Profil mit allen Rechten
- **Minderjährige:** Eingeschränktes Profil für Themen, die Kinder und Jugendliche betreffen
    - Begründung: Sie sind am nächsten an den Problemen und können entsprechend besser entscheiden
    - Beispiele: Bildung, Jugendeinrichtungen, Spielplätze, digitale Rechte für Jugendliche

### Was passiert beim Tod?

- **Konfigurierbar** – der Bürger entscheidet zu Lebzeiten:
    - Profil archivieren
    - Profil löschen
    - Profil veröffentlichen (als historisches Dokument)
    - An Angehörige übertragen
    - Andere individuelle Regelungen

---

## STIMMGEWICHTUNG

### Grundprinzip: Jede Stimme zählt gleich

- Eine Person = Eine Stimme
- **Ausnahme durch Delegation:** Wer viele Follower hat, dessen Stimme zählt entsprechend mehr
    - Beispiel: Maria hat 500 Follower bei Umweltthemen → Ihre Stimme wiegt 501-fach
    - Das ist keine Privilegierung, sondern das Ergebnis freiwilliger Delegation
    - Jeder Follower kann jederzeit widerrufen

---

## KONFLIKTE & ÜBERSCHREIBUNG

### Eigene Meinung vs. Delegation

- **Die eigene Stimme überschreibt immer die Delegation**
- Wenn man delegiert hat, aber bei einer konkreten Entscheidung anderer Meinung ist:
    - Man kann die Entscheidung ändern
    - Man kann sich dagegen entscheiden
    - Man kann sich enthalten
- **Das ist ein zentrales Prinzip:** Delegation ist Vertrauen auf Widerruf, keine Entmündigung

---

## MANIPULATION & SICHERHEIT

### Stimmenkauf

- **Strikt untersagt** und strafbar
- Technische Maßnahmen zur Erschwerung (anonyme Abstimmung, keine Nachweisbarkeit für Dritte)

### Sicherheit der Profile

- **Höchste Sicherheitsstandards** – Hacken darf nicht möglich sein
- Dezentrale Architektur (kein Single Point of Failure)
- Kryptographische Absicherung
- Regelmäßige Audits
- Das System muss so sicher sein, dass Hacking praktisch ausgeschlossen ist

---

## ZUGANG & BARRIEREFREIHEIT

### Menschen ohne Internet/Smartphone

- **Alternative Zugangspunkte:**
    - Rathaus
    - Bibliotheken
    - Bürgerzentren
    - Mobile Einheiten
    - Telefonische Unterstützung
- Niemand darf ausgeschlossen werden

### Barrierefreiheit

- **Unbedingt erforderlich**
- Screenreader-kompatibel
- Einfache Sprache verfügbar
- Mehrsprachig
- Für alle Behinderungsarten zugänglich

---

## ÜBERGANGSPHASE

### Koexistenz mit aktuellem System

- Prototyp existiert bereits (GitHub-Projekt)
- Implementierung nur wenn von Bürgern gewollt
- Mehrere Übergangsmöglichkeiten denkbar
- KI kann helfen, die beste Variante zu identifizieren
- Schrittweise Einführung möglich (erst lokal, dann breiter)

---

## TECHNISCHE GRUNDLAGEN (für Teil II)

- **Verschlüsselung:** Profil ist standardmäßig verschlüsselt
- **Anonymität:** Abstimmungsverhalten ist anonym, aber verifizierbar
- **Zero-Knowledge-Proofs:** Nachweis der Berechtigung ohne Offenlegung
- **Dezentral:** Kein zentraler Server, kein Single Point of Failure
- **Blockchain:** Unveränderliche Dokumentation der Entscheidungen

---

## WICHTIGE BEGRIFFE

- **Folgen:** Themenspezifische Delegation an eine Vertrauensperson
- **Konfiguration:** Persönliche Einstellungen des Profils
- **Aktivierung:** NICHT nötig für Teilnahme (Teilnahme ist Default)
- **Reversibilität:** Jede Entscheidung kann rückgängig gemacht werden
- **Präsenz:** Dauerhafte Teilnahme, nicht episodisch

---

## WAS DAS POLITISCHE PROFIL NICHT IST

- Keine Social-Media-Plattform
- Kein Überwachungsinstrument
- Keine Bürgernummer
- Keine App (sondern eine Architektur)
- Kein Ersatz für Institutionen (sondern deren Ergänzung)

---

## NARRATIVE METAPHERN

- "Der Schalter" → Besser: "Der Dirigent" (orchestriert die eigene Teilnahme)
- "Lebende Stimme" → Die Stimme ruht nie, sie fließt immer
- "Politischer Fingerabdruck" → Einzigartig, aber geschützt
- "Demokratie-Betriebssystem" → Das Profil ist das User-Interface

---
