# Delegationslimits

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Wie verhindert wird, dass Delegation Machtkonzentration reproduziert

---

## 1. Problemstellung

Die Architektur des lebenden Stimmrechts erlaubt Delegation: Eine Person überträgt ihr Stimmgewicht an eine andere
Person, die in ihrem Namen priorisiert. Delegationen sind kaskadierbar, A delegiert an B, B delegiert an C. Das ist
gewollt, weil es Arbeitsteilung ermöglicht und nicht jeder Bürger zu jedem Thema eine Meinung haben muss.

Das Problem: Kaskadierung erzeugt Machtkonzentration. Wenn tausend Personen an eine einzige Person delegieren,
akkumuliert diese ein Stimmgewicht, das strukturell dem eines Parteiführers entspricht, nur ohne dessen
Rechenschaftspflicht, Satzung oder Abwahlmechanismus.

Die Bücher benennen das Risiko:

- **Whitepaper:** "Delegation ist widerruflich und themenspezifisch" (impliziert: Schutz durch Granularität).
- **Spezifikation:** "Delegationsgewicht ist öffentlich, Identität nicht" (impliziert: Transparenz als
  Kontrollmechanismus).
- **Band 2 (Die souveräne Zivilisation), Kapitel 5:** Warnt vor "neuen Formen alter Hierarchien".
- **Band 3 (Globale Souveränität), Kapitel 10:** Beschreibt "Delegations-Netzwerke", definiert aber keine Obergrenzen.

Keiner dieser Texte spezifiziert konkrete Limits. Diese Seite schliesst die Lücke.

---

## 2. Bedrohungsszenarien

### 2.1 Der Delegations-Influencer

Eine charismatische Person sammelt über soziale Medien Delegationen. Mit 5.000 akkumulierten Stimmen in einer Kommune
mit 20.000 aktiven Profilen kontrolliert diese Person 25% des Priorisierungsergebnisses. Ohne Transparenz bemerkt
niemand die Konzentration. Mit Transparenz entsteht ein Machtfaktor ohne institutionelle Einbindung.

### 2.2 Kaskadiertes Vertrauen ohne Kontrolle

Person A delegiert an B (kennt B persönlich). B delegiert an C (kennt C aus einer Partei). C delegiert an D (kennt D aus
dem Internet). A hat faktisch an D delegiert, ohne D zu kennen, zu wollen oder zu bemerken. Die Delegationskette erzeugt
eine Vertrauensbeziehung, die real nicht existiert.

### 2.3 Stille Akkumulation

In einem themenspezifischen Bereich (z.B. Verkehrspolitik) delegieren 80% der Bürger, weil das Thema sie nicht
interessiert. Die verbleibenden 20% aktiven Profile bestimmen das Ergebnis, darunter möglicherweise organisierte
Interessengruppen (Autolobby, Radfahrverein). Das ist kein Angriff, sondern eine strukturelle Verzerrung.

### 2.4 Koordinierte Delegation als Machtinstrument

Eine Organisation instruiert ihre Mitglieder, geschlossen an eine Zielperson zu delegieren. Das Ergebnis ist eine
faktische Parteistruktur innerhalb des Systems, die aber keine der Transparenzpflichten einer Partei nach PartG erfüllt.

---

## 3. Drei Schutzmechanismen

Das Modell sieht drei unabhängige, kombinierbare Mechanismen vor.

### 3.1 Transparenzschwellen (Pflicht)

Das Stimmgewicht jeder Person ist öffentlich sichtbar, die Identität nicht (siehe [[Identitätsverifizierung]],
Grundsatz: Gewicht ist öffentlich, Identität nicht).

**Schwellenwerte und Konsequenzen:**

| Stimmgewicht (als % der aktiven Profile) | Bezeichnung   | Konsequenz                                        |
|------------------------------------------|---------------|---------------------------------------------------|
| < 1%                                     | Normal        | Keine besondere Kennzeichnung                     |
| 1% - 5%                                  | Einflussreich | Öffentliche Kennzeichnung im Aggregationsergebnis |
| 5% - 10%                                 | Konzentriert  | Automatische Warnung an alle Delegierenden        |
| > 10%                                    | Kritisch      | Siehe Abschnitt 3.2 (Hartes Limit)                |

Die Schwellenwerte beziehen sich auf die jeweilige Aggregationsebene. In einer Kommune mit 20.000 aktiven Profilen liegt
die 1%-Schwelle bei 200 Delegationen.

**Transparenz-Umsetzung:**

- Jeder Bürger kann in seinem Profil sehen, wie viel Gewicht seine Delegation indirekt erzeugt (Ketten-Transparenz).
- Die Aggregationsausgabe enthält einen "Konzentrationsindex" (Herfindahl-Hirschman-Index, adaptiert).
- Bei Überschreitung der 5%-Schwelle erhalten alle Delegierenden eine Benachrichtigung: "Die Person, an die Sie
  delegiert haben, trägt aktuell X% des Gesamtgewichts in [Themenbereich]. Sie können Ihre Delegation jederzeit
  anpassen."

### 3.2 Hartes Delegationslimit (empfohlen)

**Empfehlung:** Kein einzelnes Profil darf mehr als 10% des Gesamtgewichts einer Aggregationsebene tragen.

**Mechanismus bei Überschreitung:**

- Neue Delegationen an dieses Profil werden abgelehnt.
- Bestehende Delegationen bleiben gültig, aber das Profil wird für weitere Delegationen gesperrt.
- Der Betroffene erhält die Meldung: "Ihr Profil hat das Delegationslimit erreicht. Weitere Delegationen an Sie sind
  nicht möglich."
- Die Sperre wird automatisch aufgehoben, sobald das Gewicht unter 10% fällt (z.B. durch Rücknahme von Delegationen).

**Warum 10%?**

- In einer Kommune mit 20.000 aktiven Profilen bedeutet 10% = 2.000 Stimmen. Das ist erhebliche Macht, aber noch keine
  Sperrminorität.
- Der Wert ist politisch verhandelbar und kann pro Kommune angepasst werden, muss aber vor Beginn einer
  Priorisierungsrunde festgelegt sein.
- Zum Vergleich: In der Schweiz braucht ein Volksentscheid eine einfache Mehrheit der Abstimmenden. 10% eines
  Gesamtgewichts sind weit davon entfernt.

**Alternativvorschlag (restriktiver):**

- Quadratische Dämpfung: Das effektive Gewicht einer Person wächst nur mit der Quadratwurzel der eingehenden
  Delegationen. 100 Delegationen ergeben effektives Gewicht 10, 10.000 Delegationen ergeben effektives Gewicht 100. (
  Siehe [[Aggregationsmodell]], Erweiterungsoptionen: Quadratic Voting.)

### 3.3 Kaskadengrenze (empfohlen)

**Empfehlung:** Delegationsketten dürfen maximal 3 Stufen lang sein.

```
Erlaubt:    A -> B (Stufe 1)
Erlaubt:    A -> B -> C (Stufe 2)
Erlaubt:    A -> B -> C -> D (Stufe 3)
Verboten:   A -> B -> C -> D -> E (Stufe 4)
```

**Mechanismus:**

- Bei einer Delegation an Person D, die bereits am Ende einer 3-stufigen Kette steht, wird die Delegation abgelehnt.
- Person A erhält die Meldung: "Ihre Delegation kann nicht an [Profil-ID] weitergeleitet werden, weil die maximale
  Kettenlänge erreicht ist. Sie können direkt an [Profil-ID] delegieren oder eine andere Person wählen."

**Warum 3 Stufen?**

- Stufe 1 ist persönliches Vertrauen (ich kenne die Person).
- Stufe 2 ist erweitertes Vertrauen (die Person, der ich vertraue, vertraut jemandem).
- Stufe 3 ist die Grenze, ab der die Vertrauensbeziehung abstrakt wird.
- Ab Stufe 4 ist die Kette faktisch anonym, der Delegierende am Anfang weiss nicht, wer am Ende entscheidet.

---

## 4. Themenspezifische Delegation und Limits

Die Architektur erlaubt themenspezifische Delegation: Ein Bürger kann für Verkehrspolitik an Person X und für
Bildungspolitik an Person Y delegieren.

**Konsequenz für Limits:**

- Schwellenwerte gelten pro Themenbereich, nicht global.
- Eine Person kann in Verkehrspolitik 8% und in Bildungspolitik 3% des Gewichts tragen, ohne ein Limit zu überschreiten.
- Das harte Limit (10%) gilt pro Themenbereich, nicht als Summe.
- Die Gesamttransparenz zeigt sowohl das themenspezifische als auch das aggregierte Gewicht.

---

## 5. Widerruf und Dynamik

### 5.1 Widerruf durch den Delegierenden

- Delegation ist jederzeit widerrufbar, ohne Angabe von Gründen.
- Nach Widerruf fällt das Stimmgewicht sofort an den Delegierenden zurück.
- Das Profil kehrt in den Zustand DIRECT oder NEUTRAL zurück (je nach Konfiguration).

### 5.2 Widerruf durch das System

In folgenden Fällen wird eine Delegation automatisch widerrufen:

- **Inaktivität des Empfängers:** Wenn das Profil des Delegationsempfängers in den Zustand DORMANT wechselt (siehe
  Spezifikation), werden alle an dieses Profil delegierten Stimmen an die Delegierenden zurückgegeben.
- **Verlust des Profils:** Bei Profilverlust (siehe [[Identitätsverifizierung]], Recovery-Prozess) verfallen eingehende
  Delegationen nach einer Frist von 30 Tagen.
- **Limitüberschreitung:** Nicht automatisch widerrufen, aber neue Delegationen blockiert (siehe 3.2).

### 5.3 Benachrichtigungen

Jeder Delegierende erhält:

- Vierteljährliche Erinnerung: "Sie delegieren in [Thema] an [Profil-ID]. Möchten Sie das beibehalten?"
- Sofortige Benachrichtigung bei Schwellenüberschreitung (siehe 3.1).
- Benachrichtigung bei Statusänderung des Empfängers (DORMANT, Profilverlust).

---

## 6. Monitoring und Konzentrationsindex

### 6.1 Herfindahl-Hirschman-Index (HHI), adaptiert

Zur Messung der Machtkonzentration innerhalb einer Aggregationsebene wird der HHI adaptiert:

```
HHI = Summe(s_i^2) für alle Profile i

mit s_i = Stimmgewicht von Profil i / Gesamtgewicht aller aktiven Profile
```

**Interpretation:**

- HHI nahe 0: Gleichverteilung, keine Konzentration
- HHI nahe 1: Ein Profil dominiert
- Schwellenwert für Warnung: HHI > 0.05 (entspricht "ein Profil hat mehr als ~22% des Gewichts" bei Gleichverteilung der
  restlichen Profile)

### 6.2 Öffentliches Dashboard

Das Aggregationsergebnis enthält:

- Konzentrationsindex (HHI) pro Themenbereich
- Anzahl Profile mit Gewicht > 1%, > 5%, > 10%
- Durchschnittliche Kettenlänge der aktiven Delegationen
- Anteil direkt konfigurierter Profile vs. delegierter Profile

Diese Daten sind öffentlich, die Zuordnung zu konkreten Profilen nicht (ausser über die anonyme Profil-ID).

---

## 7. Verhältnis zu den Büchern

Band 2 warnt explizit vor "neuen Formen alter Hierarchien" und fordert, dass Delegation nicht zur Machtkonzentration
führen darf. Band 3 beschreibt Delegations-Netzwerke als Feature, nicht als Risiko. Diese Wiki-Seite formalisiert die in
Band 2 geäusserte Warnung in konkrete Limits und Transparenzmechanismen.

Die Bücher bleiben abgeschlossene Werke. Neue Erkenntnisse fliessen in das Wiki, nicht zurück in die Bücher.

---

## 8. Empfehlung für Phase 1

Für den kommunalen Pilot wird empfohlen:

1. Transparenzschwellen implementieren (Pflicht): 1% / 5% / 10%.
2. Hartes Limit bei 10% pro Themenbereich aktivieren.
3. Kaskadengrenze bei 3 Stufen setzen.
4. Vierteljährliche Delegations-Erinnerung aktivieren.
5. HHI-Konzentrationsindex öffentlich anzeigen.
6. Evaluierung nach 6 Monaten: Sind die Schwellenwerte angemessen oder müssen sie angepasst werden?

**Minimalanforderung:** Ohne Transparenzschwellen DARF keine Delegation aktiviert werden. Ein System, das Delegation
erlaubt aber Konzentration nicht sichtbar macht, reproduziert exakt die Intransparenz, die es ersetzen will.

---

## 9. Offene Fragen

- Soll das harte Limit bei 10% liegen oder tiefer (z.B. 5%)?
- Ist quadratische Dämpfung eine Alternative oder eine Ergänzung zum harten Limit?
- Wie wird mit Delegationen an Personen umgegangen, die öffentlich für eine Partei stehen (faktische Parteidelegation)?
- Braucht es ein Mindest-Quorum an Direkt-Stimmen, damit eine Priorisierung gültig ist (z.B. "mindestens 30% der Stimmen
  müssen direkt konfiguriert sein")?
- Wie wird sichergestellt, dass Delegations-Influencer keine bezahlte Werbung für ihre Profile schalten?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Aggregationsmodell]], [[Identitätsverifizierung]], [[Informationsarchitektur]], [[Operatives Modell]]*
