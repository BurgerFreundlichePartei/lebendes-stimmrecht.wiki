# Status & Versionierung

Diese Seite beschreibt den **Geltungsstatus**, die **Versionierungslogik**
und den **Umgang mit Änderungen** im Wiki
**"Das lebende Stimmrecht"**.

Sie dient der Transparenz für Leser, Mitwirkende und Kritiker.

---

## Referenzstatus der Inhalte

Alle Inhalte im Wiki fallen in einen der folgenden Status:

### **Referenz**

- Inhalt gilt als **stabiler Bezugsrahmen**
- Änderungen erfolgen nur:
    - präzisierend
    - ergänzend
    - klar gekennzeichnet
- Bereits veröffentlichte Aussagen werden **nicht rückwirkend uminterpretiert**

Seiten in diesem Status: Whitepaper, Architektur, Spezifikation, Grundlagen, Juristische Herleitung, Lebende
Gesundheit (Grundlagen, Praxis)

---

### **Spezifikation (Entwurf)**

- Inhalt beschreibt **technisch-konzeptionelle Mechanismen**, die für die Implementierung erforderlich sind
- Änderungen sind ausdrücklich erwünscht, solange sie:
    - die Kernprinzipien des Systems nicht verletzen
    - dokumentiert und begründet erfolgen
    - mit der bestehenden Referenz (Whitepaper, Architektur, Spezifikation) kompatibel bleiben
- Entwurfsstatus bedeutet: Der Inhalt ist belastbar formuliert, aber noch nicht durch praktische Erprobung validiert
- Nach erfolgreicher Pilotierung kann der Status auf **Referenz** angehoben werden

Seiten in diesem Status: Aggregationsmodell, Identitätsverifizierung, Informationsarchitektur, Delegationslimits,
Minderheitenschutz, Legitimationsschwelle und Quorum, Operatives Modell, Minderheitenschutz, Legitimationsschwelle,
Verwandte Ansätze, Akademische Einordnung

---

### **Ergänzende Anwendung**

- Inhalte sind **nicht konstitutiv** für das System
- Sie zeigen:
    - Übertragbarkeit
    - methodische Konsistenz
    - praktische Nutzung
- Änderungen sind zulässig, solange der **Kernansatz erhalten bleibt**

Beispiel: *Lebende Gesundheit*

---

### **Szenario / Proof-of-Concept**

- Inhalte dienen der **Veranschaulichung**
- Kein Implementierungszwang
- Keine normative Verbindlichkeit

Beispiel: *Pilot-Szenario auf kommunaler Ebene*

---

## Versionierungsprinzip

Dieses Wiki folgt **keinem Release-Zyklus**, sondern einem **Referenzmodell**.

Das bedeutet:

- Änderungen erfolgen **inkrementell**
- Jede Änderung ist:
    - nachvollziehbar
    - versioniert über Git
    - öffentlich einsehbar
- Alte Versionen bleiben über die Git-Historie abrufbar

Es gibt **keine stillen Umschreibungen**.

---

## Umgang mit Änderungen

### Zulässige Änderungen

- Klarstellungen
- Präzisierungen
- Strukturverbesserungen
- Ergänzende Beispiele
- Neue Seiten, sofern sie den bestehenden Referenzrahmen erweitern, nicht ersetzen

### Nicht zulässig

- Inhaltliche Kehrtwenden ohne explizite Kennzeichnung
- Nachträgliche Umdeutung früherer Aussagen
- Vermischung von Referenz- und Kampagneninhalten

---

## Verhältnis zu externen Veröffentlichungen

Das Wiki ist:

- **Referenzraum**
- **keine Marketingplattform**
- **kein Parteiprogramm**

Artikel, Bücher oder Vorträge können Inhalte **aufgreifen**,
stehen aber **nicht über** dem hier dokumentierten Referenzstand.

### Verhältnis zu den Büchern

Die vier Grundlagentexte (Das lebende Stimmrecht, Die souveräne Zivilisation, Globale Souveränität, Das politische
Profil) gelten als **geschlossene Werke**. Neue Erkenntnisse fliessen nicht in die Bücher zurück, sondern werden im Wiki
dokumentiert. Das Wiki ist damit der **lebende Teil** des Systems, die Bücher sind der **historische Bezugsrahmen**.

Technische Referenzseiten (Status: Spezifikation/Entwurf) können in späteren Buchauflagen als Anhänge referenziert
werden, ohne den bestehenden Text zu verändern.

---

## Einordnung

Dieses Wiki versteht sich als:

- langfristiger Bezugsrahmen
- offene Systemdokumentation
- Grundlage für Diskussion, Kritik und Weiterentwicklung

Nicht als:

- endgültige Wahrheit
- geschlossene Ideologie
- taktisches Instrument

---

## Änderungshistorie

| Datum                | Änderung                                                                                                                           | Status                  |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------|-------------------------|
| Erstveröffentlichung | Wiki-Grundstruktur: Whitepaper, Architektur, Spezifikation, Grundlagen, Juristische Herleitung, Pilot-Szenario, Lebende Gesundheit | Referenz                |
| 2026-02-18           | Neue Seite: Aggregationsmodell                                                                                                     | Spezifikation (Entwurf) |
| 2026-02-18           | Neue Seite: Identitätsverifizierung                                                                                                | Spezifikation (Entwurf) |
| 2026-02-18           | Neuer Status "Spezifikation (Entwurf)" eingeführt                                                                                  | -                       |
| 2026-02-18           | Abschnitt "Verhältnis zu den Büchern" ergänzt                                                                                      | -                       |
| 2026-02-18           | Änderungshistorie eingeführt                                                                                                       | -                       |
| 2026-03-03           | Neue Seite: Informationsarchitektur                                                                                                | Spezifikation (Entwurf) |
| 2026-03-03           | Neue Seite: Delegationslimits                                                                                                      | Spezifikation (Entwurf) |
| 2026-03-03           | Neue Seite: Operatives Modell                                                                                                      | Spezifikation (Entwurf) |
| 2026-03-03           | Neue Seite: Verwandte Ansätze                                                                                                      | Spezifikation (Entwurf) |
| 2026-03-03           | Neue Seite: Akademische Einordnung                                                                                                 | Spezifikation (Entwurf) |
| 2026-03-03           | Neue Seite: Minderheitenschutz                                                                                                     | Spezifikation (Entwurf) |
| 2026-03-03           | Neue Seite: Legitimationsschwelle                                                                                                  | Spezifikation (Entwurf) |
| 2026-03-03           | Neue Seite: Minderheitenschutz                                                                                                     | Spezifikation (Entwurf) |
| 2026-03-03           | Neue Seite: Legitimationsschwelle und Quorum                                                                                       | Spezifikation (Entwurf) |

---

## Gültigkeit

Der hier beschriebene Status gilt ab dem Zeitpunkt der Veröffentlichung
dieser Seite und für alle bestehenden Wiki-Inhalte,
sofern auf den jeweiligen Seiten nichts anderes vermerkt ist.
