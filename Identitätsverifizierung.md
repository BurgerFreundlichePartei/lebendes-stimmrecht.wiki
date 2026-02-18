# Identitätsverifizierung

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Wie sichergestellt wird, dass eine Person genau ein Profil besitzt

---

## 1. Problemstellung

Die Spezifikation definiert als Invariante:

> `1 Bürger <-> 1 Politisches Profil`

Das Whitepaper beschreibt die Stimme als "persistente politische Grösse", die "einmalig durch die Existenz einer
stimmberechtigten Person" entsteht. Die Architektur fordert gleichzeitig: "Trennung von Identität und öffentlicher
Sichtbarkeit."

Daraus ergibt sich ein Trilemma:

1. Jede Person darf nur ein Profil besitzen (Sybil-Resistenz)
2. Kein Akteur darf wissen, welche Person welches Profil hat (Anonymität)
3. Jeder berechtigte Bürger muss Zugang erhalten (Inklusivität)

Dieses Trilemma ist nicht trivial. Ohne Lösung ist das gesamte System wertlos, weil Mehrfachprofile jede Aggregation
verfälschen.

---

## 2. Bedrohungsmodell

### 2.1 Sybil-Angriff

Eine Person erstellt mehrere Profile, um ihr Stimmgewicht künstlich zu erhöhen. Das ist der primäre Angriffsvektor gegen
jedes identitätsbasierte System.

### 2.2 Identitätsdiebstahl

Eine Person erstellt ein Profil unter fremder Identität. Das Opfer verliert den Zugang zu seinem eigenen Profil oder
weiss nicht, dass in seinem Namen abgestimmt wird.

### 2.3 Ausschluss

Technische oder bürokratische Hürden verhindern, dass berechtigte Bürger ein Profil erhalten. Das verletzt den Grundsatz
der Allgemeinheit (Art. 38 GG, Juristische Herleitung Abschnitt 4.1).

### 2.4 Rückverfolgbarkeit

Der Verifizierungsprozess erzeugt eine Verbindung zwischen realer Identität und Profil-ID, die von Dritten ausgelesen
werden kann. Das verletzt den Grundsatz der Geheimheit (Art. 38 GG, Juristische Herleitung Abschnitt 4.5).

---

## 3. Lösungsansätze nach Einführungsphase

### 3.1 Phase 1: Kommunaler Pilot (Bürgeramt-Verifizierung)

**Kontext:** 10.000-80.000 Einwohner, begrenzter Teilnehmerkreis, maximale Einfachheit.

**Mechanismus:**

Der Bürger erscheint persönlich im Bürgeramt (oder an einem definierten Registrierungspunkt) und weist sich mit einem
gültigen Ausweisdokument aus. Die Registrierungsstelle:

1. Prüft die Identität anhand des Ausweisdokuments
2. Prüft, ob für diese Person bereits ein Profil existiert (Abgleich gegen eine lokale Sperrliste, nicht gegen
   Profildaten)
3. Erzeugt eine einmalige, kryptographisch signierte Registrierungsbestätigung
4. Der Bürger aktiviert sein Profil mit dieser Bestätigung

**Trennung von Identität und Profil:**

Die Registrierungsstelle speichert: "Person X hat am Datum Y eine Registrierung erhalten." Sie speichert nicht die
Profil-ID. Die Profil-ID wird lokal auf dem Gerät des Bürgers erzeugt und ist der Registrierungsstelle nicht bekannt.

**Technisch:** Die Registrierung erzeugt ein kryptographisches Token (z.B. signierter Hash aus Ausweisnummer +
Zeitstempel + Zufallswert). Dieses Token ist einmalig einlösbar und nicht rückführbar auf die Ausweisdaten.

**Vorteile:**

- Keine digitale Infrastruktur auf Bürgerseite nötig
- Hohe Vertrauenswürdigkeit (persönliche Identifikation)
- DSGVO-konform implementierbar (minimale Datenspeicherung)
- Niedrige technische Komplexität

**Nachteile:**

- Skaliert nicht für Millionen Teilnehmer
- Erfordert physische Präsenz
- Registrierungsstelle ist potentieller Single Point of Trust

**Empfehlung:** Für Phase 1 ist dies der einzige realistische Ansatz. Er erfordert keine neue Infrastruktur, sondern
nutzt bestehende kommunale Strukturen (Bürgeramt, Bibliotheken, Bürgerzentren).

### 3.2 Phase 2: eID / BundID-Integration

**Kontext:** Länderübergreifende Ausweitung, höhere Teilnehmerzahlen.

**Mechanismus:**

Der deutsche Personalausweis (nPA) verfügt seit 2010 über eine elektronische Identitätsfunktion (eID). Die BundID ist
die zentrale digitale Identität für Verwaltungsdienstleistungen. Integration in das politische Profil:

1. Der Bürger authentifiziert sich über die eID-Funktion seines Personalausweises (NFC-Lesung über Smartphone oder
   Kartenleser)
2. Der eID-Server bestätigt: "Diese Person ist stimmberechtigt und hat noch kein Profil aktiviert"
3. Es wird ein einmaliges, nicht rückführbares Verifizierungstoken erzeugt
4. Der Bürger aktiviert sein Profil mit diesem Token

**Trennung von Identität und Profil:**

Der eID-Server kennt die Person, aber nicht die Profil-ID. Das Profil kennt das Verifizierungstoken, aber nicht die
Personendaten. Die Verbindung existiert nur im Moment der Verifizierung und wird danach vernichtet.

**Technisch:** Die eID-Infrastruktur unterstützt pseudonyme Identifikation. Das bedeutet: Der Server kann bestätigen "
diese Person ist berechtigt", ohne die Identität an das Zielsystem weiterzugeben. Das ist genau die Eigenschaft, die das
lebende Stimmrecht benötigt.

**Vorteile:**

- Skalierbar für die gesamte Bevölkerung
- Bestehende Infrastruktur (nPA, AusweisApp)
- Hohe Sybil-Resistenz (Ausweisdokument als Anker)
- Kein physischer Besuch nötig

**Nachteile:**

- Erfordert funktionierende eID-Infrastruktur (aktuell geringe Nutzungsrate in Deutschland)
- Abhängigkeit von staatlicher Infrastruktur
- Nicht alle Bürger haben einen Personalausweis mit aktiver eID-Funktion
- Ausländische Bürger mit kommunalem Wahlrecht (EU-Bürger) brauchen alternativen Zugang

**Referenz:** Technische Richtlinie TR-03110 des BSI definiert die eID-Schnittstelle.

### 3.3 Phase 3: Zero-Knowledge-Proof-basierte Verifizierung

**Kontext:** Langfristige Architektur, maximale Anonymität.

**Mechanismus:**

Zero-Knowledge-Proofs (ZKP) ermöglichen den Nachweis einer Eigenschaft ("Ich bin stimmberechtigt und habe genau ein
Profil"), ohne die zugrundeliegende Information offenzulegen ("Wer ich bin").

1. Der Bürger erhält bei der Erstregistrierung (Phase 1 oder 2) ein kryptographisches Credential
2. Dieses Credential bestätigt: Stimmberechtigung, Eindeutigkeit, Gültigkeit
3. Bei jeder Profilaktivierung wird ein ZKP erzeugt, der diese Eigenschaften nachweist, ohne die Identität preiszugeben
4. Das System akzeptiert den Nachweis ohne Kenntnis der Person

**Technisch:** Kandidaten-Technologien sind zk-SNARKs, zk-STARKs, oder Bulletproofs. Die Wahl hängt von
Performance-Anforderungen und Auditierbarkeit ab.

**Vorteile:**

- Maximale Anonymität
- Kein Single Point of Trust nach Erstregistrierung
- Mathematisch beweisbare Sicherheit

**Nachteile:**

- Hohe technische Komplexität
- Noch nicht in Produktion für bürgernahe Anwendungen erprobt
- Erfordert kryptographisches Grundverständnis bei Auditoren
- Recovery bei Verlust des Credentials ist komplex

**Empfehlung:** Für Phase 3 als Zielarchitektur, nicht als Einstiegsmodell.

---

## 4. DSGVO-Konformität

### 4.1 Rechtsgrundlage

Die Verarbeitung personenbezogener Daten im Rahmen der Identitätsverifizierung stützt sich auf:

- **Art. 6 Abs. 1 lit. e DSGVO:** Wahrnehmung einer Aufgabe im öffentlichen Interesse (kommunale Bürgerbeteiligung)
- **Art. 9 Abs. 2 lit. g DSGVO:** Verarbeitung besonderer Kategorien (politische Meinungen) ist zulässig bei erheblichem
  öffentlichem Interesse mit angemessenen Schutzmassnahmen

### 4.2 Datenschutz-Folgenabschätzung (DSFA)

Eine DSFA nach Art. 35 DSGVO ist zwingend erforderlich, weil:

- Politische Meinungen verarbeitet werden (Art. 9 DSGVO)
- Neue Technologien eingesetzt werden
- Systematische Bewertung persönlicher Aspekte erfolgt

### 4.3 Datenminimierung

**Registrierungsstelle speichert:**

- Pseudonymisierte Registrierungsbestätigung (Hash)
- Zeitstempel der Registrierung
- Keine Profil-ID, keine Stimmabgaben, keine Delegationen

**Profil speichert:**

- Verifizierungstoken (einmalig, nicht rückführbar)
- Profilzustand (Status, Delegation, Konfiguration)
- Keine Klarnamen, keine Ausweisdaten

### 4.4 Löschkonzept

- Registrierungsdaten: Löschung nach Abschluss des Pilotprojekts oder auf Antrag
- Profildaten: Löschung jederzeit auf Wunsch des Bürgers (Recht auf Löschung, Art. 17 DSGVO)
- Aggregierte Daten: Keine personenbezogenen Daten, daher unbefristet speicherbar

### 4.5 Mapping auf GDX-Rechte (Band 3)

Band 3 definiert in Kapitel 18 "Garantierte Digitale Rechte" (GDX). Die Identitätsverifizierung ordnet sich wie folgt
ein:

| GDX-Recht                   | DSGVO-Äquivalent                  | Umsetzung                              |
|-----------------------------|-----------------------------------|----------------------------------------|
| Recht auf digitale Existenz | Art. 6 DSGVO                      | Jeder Bürger kann ein Profil erstellen |
| Recht auf Datenhoheit       | Art. 15-20 DSGVO                  | Profildaten gehören dem Bürger         |
| Recht auf Vergessen         | Art. 17 DSGVO                     | Profil jederzeit löschbar              |
| Recht auf Anonymität        | Art. 25 DSGVO (Privacy by Design) | Trennung Identität/Profil              |

---

## 5. Barrierefreiheit und Inklusion

Die Architektur definiert (Abschnitt 11): "Niemand darf ausgeschlossen werden."

**Für die Identitätsverifizierung bedeutet das:**

- Bürger ohne Smartphone müssen sich im Bürgeramt registrieren können
- Bürger mit Behinderung erhalten Assistenz bei der Registrierung
- Bürger ohne festen Wohnsitz können sich über Sozialeinrichtungen registrieren
- EU-Bürger mit kommunalem Wahlrecht erhalten Zugang über äquivalente Ausweisdokumente
- Mehrsprachige Registrierungshilfen müssen verfügbar sein

---

## 6. Recovery und Profilwiederherstellung

**Problem:** Was passiert, wenn ein Bürger sein Gerät verliert oder sein Profil-Zugang nicht mehr funktioniert?

**Lösung für Phase 1:**
Der Bürger erscheint erneut im Bürgeramt. Das alte Profil wird als "verloren" markiert (Stimmgewicht wird
neutralisiert). Ein neues Registrierungstoken wird ausgestellt. Der Bürger erstellt ein neues Profil. Delegationen an
das alte Profil verfallen, Delegierende werden benachrichtigt.

**Lösung für Phase 2:**
Erneute eID-Verifizierung. Das System erkennt "diese Person hatte bereits ein Profil" und leitet einen
Wiederherstellungsprozess ein.

**Wichtig:** Recovery darf nie dazu führen, dass eine Person zwei aktive Profile besitzt. Das alte Profil muss
zuverlässig deaktiviert werden, bevor ein neues aktiviert wird.

---

## 7. Empfehlung für den kommunalen Piloten

**Phase 1 startet mit Bürgeramt-Verifizierung (Abschnitt 3.1).**

Konkrete Schritte:

1. Registrierungstage im Bürgeramt (z.B. zwei Samstage + laufende Registrierung während Öffnungszeiten)
2. Mitarbeiter schulen: Ausweisprüfung, Token-Ausgabe, Erklärung des Systems
3. Einfache Web-Oberfläche zur Profil-Aktivierung (Token eingeben, Profil erstellen)
4. Alternative: Papierbasierte Profilaktivierung für Bürger ohne Internetzugang (Registrierung + Stimmabgabe im
   Bürgeramt)
5. DSFA vor Start des Piloten durchführen und veröffentlichen

**Technischer Mindestumfang:**

- Token-Generator (kryptographisch sicher, einmalig einlösbar)
- Registrierungsdatenbank (pseudonymisiert, nur Hashes)
- Sperrliste (verhindert Doppelregistrierung)
- Profil-Aktivierungsschnittstelle

Umsetzbar mit Standard-Technologie (Java, PostgreSQL, Docker). Keine Blockchain, kein ZKP, keine KI nötig.

---

## 8. Verwandte Dokumente

- Spezifikation: Abschnitt 3 (Identität und Eindeutigkeit)
- Architektur: Abschnitt 7 (Identität und Zugang), Abschnitt 10 (Manipulation und Sicherheit)
- Juristische Herleitung: Abschnitt 4 (Wahlgrundsätze)
- Band 1, Kapitel 12: Privatsphäreschutz, Zero-Knowledge-Proofs
- Band 3, Kapitel 18: Garantierte Digitale Rechte (GDX)

---
