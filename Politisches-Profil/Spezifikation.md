# **Spezifikation: Politisches Profil (PP)**

**Status:** Referenz  
**Kontext:** Wiki – Das lebende Stimmrecht  
**Rolle:** Systemspezifikation

## Formale Beschreibung des Speichersystems des lebenden Stimmrechts

**Version 0.1 – Normativ**

---

## 1. Zweck und Geltungsbereich

Diese Spezifikation definiert das **Politische Profil (PP)** als formale, persistente und konfigurierbare Einheit zur
Speicherung, Steuerung und Aggregation der politischen Stimme eines Bürgers im System des lebenden Stimmrechts.

Die Spezifikation ist:

* technologie-neutral
* implementierungsunabhängig
* rechtlich adaptierbar

Sie beschreibt **was** existieren muss, nicht **wie** es technisch umgesetzt wird.

---

## 2. Grundbegriffe (normativ)

* **Bürger**: natürliche Person mit Stimmberechtigung
* **Politisches Profil (PP)**: eindeutiger Datensatz eines Bürgers
* **Stimme**: abstrakte politische Gewichtseinheit
* **Delegation**: temporäre Übertragung der Wirksamkeit
* **Aggregation**: Berechnung kollektiver Macht aus Profilzuständen

---

## 3. Identität und Eindeutigkeit

### 3.1 Profilzuordnung

* Jeder stimmberechtigte Bürger besitzt **genau ein** politisches Profil.
* Ein politisches Profil ist **eindeutig**, **nicht übertragbar** und **nicht duplizierbar**.

**Invariant:**

> `1 Bürger ↔ 1 Politisches Profil`

---

### 3.2 Trennung von Identität und Sichtbarkeit

* Die Identität eines Profils ist **systemintern eindeutig**.
* Öffentlich sichtbare Aggregationen dürfen **keine Rückschlüsse auf Einzelpersonen** erlauben.

---

## 4. Datenstruktur des Politischen Profils

Ein politisches Profil MUSS mindestens folgende Felder enthalten:

### 4.1 Pflichtfelder

| Feld            | Typ       | Beschreibung                        |
|-----------------|-----------|-------------------------------------|
| `profile_id`    | UUID      | eindeutige Profilkennung            |
| `status`        | ENUM      | aktueller Stimmzustand              |
| `delegation`    | OPTIONAL  | Ziel der Delegation                 |
| `configuration` | MAP       | konfigurierbare Parameter           |
| `last_update`   | TIMESTAMP | letzte Änderung                     |
| `history`       | LOG       | nachvollziehbare Zustandsänderungen |

---

## 5. Stimmzustände (State Machine)

### 5.1 Zulässige Zustände

Ein politisches Profil MUSS sich in genau einem der folgenden Zustände befinden:

```
NEUTRAL
DIRECT
DELEGATED
DORMANT
```

### 5.2 Zustandsdefinitionen

* **NEUTRAL**
  Stimme existiert, wirkt nicht direkt und ist nicht delegiert.

* **DIRECT**
  Stimme wirkt unmittelbar auf Aggregationen.

* **DELEGATED**
  Stimme ist an ein anderes Profil oder eine Instanz gebunden.

* **DORMANT**
  Stimme ist bewusst ruhend, bleibt aber existent.

---

## 6. Zustandsübergänge (Transitions)

### 6.1 Allgemeine Regeln

* Jeder Zustandswechsel MUSS:

    * explizit vom Profilinhaber ausgelöst werden
    * sofort wirksam sein
    * reversibel sein

### 6.2 Erlaubte Übergänge

```
NEUTRAL ↔ DIRECT
NEUTRAL ↔ DELEGATED
DIRECT ↔ DELEGATED
DIRECT ↔ DORMANT
DELEGATED ↔ DORMANT
```

**Nicht erlaubt:**

* automatischer Übergang ohne Bürgeraktion
* zeitbasierter Verfall

---

## 7. Delegation

### 7.1 Delegationsobjekt

Eine Delegation MUSS enthalten:

* Zielprofil oder Zielinstanz
* Gültigkeitsstatus (aktiv / widerrufen)
* Zeitpunkt der Setzung

### 7.2 Delegationsregeln

* Delegation ist **jederzeit widerrufbar**
* Delegation erzeugt **keinen Besitz**
* Ketten-Delegationen sind OPTIONAL, aber explizit zu definieren

---

## 8. Konfiguration

### 8.1 Konfigurationsparameter

Ein politisches Profil KANN konfigurierbare Parameter enthalten, z. B.:

* thematische Gewichtungen
* Delegationspräferenzen
* Aktivierungsregeln

**Wichtig:**
Konfiguration beeinflusst **Wirkung**, nicht **Existenz** der Stimme.

---

## 9. Persistenz und Historie

### 9.1 Persistenz

* Der Profilzustand MUSS persistent gespeichert werden.
* Kein Zustand darf ohne Protokollierung überschrieben werden.

### 9.2 Historie

* Jede relevante Änderung MUSS historisiert werden.
* Historie dient:

    * Nachvollziehbarkeit
    * Auditierbarkeit
    * Systemvertrauen

---

## 10. Aggregation (abstrakt)

### 10.1 Aggregationsgrundsatz

Politische Macht entsteht durch:

> **Aggregation aller aktuellen Profilzustände**

Nicht durch:

* Wahlen
* Perioden
* Mandatsdauer

---

### 10.2 Aggregationsanforderungen

* Aggregation MUSS:

    * transparent
    * reproduzierbar
    * zeitaktuell
      sein.

---

## 11. Sicherheits- und Missbrauchsprinzipien

* Kein Akteur darf Profile ohne Zustimmung verändern
* Kein Profil darf ohne rechtliche Grundlage deaktiviert werden
* System MUSS auch bei Desinteresse funktionsfähig bleiben

---

## 12. Normativer Leitsatz

> **Macht ist kein Zustand, sondern eine fortlaufend berechnete Funktion konfigurierter politischer Profile.**

---

## 13. Status dieser Spezifikation

Dieses Dokument definiert den **minimalen normativen Kern** des politischen Profils.

Alle Erweiterungen:

* technische
* juristische
* organisatorische

MÜSSEN mit dieser Spezifikation kompatibel bleiben.

---

**Zusammenhang im Wiki:**

- [[Whitepaper – Das politische Profil]]
- [[Architektur – Das politische Profil]]
- [[Spezifikation – Das politische Profil]]
