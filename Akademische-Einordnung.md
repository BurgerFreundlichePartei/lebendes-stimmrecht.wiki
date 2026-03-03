# Akademische Einordnung

**Status:** Spezifikation (Entwurf)
**Kontext:** Wiki - Das lebende Stimmrecht
**Rolle:** Technische Referenz

## Theoretische Verortung im demokratietheoretischen Diskurs

---

## 1. Problemstellung

Die vier Grundlagentexte beziehen sich auf klassische politische Philosophie (Platon, Rousseau, Montesquieu), lassen
aber zeitgenössische Demokratietheorie weitgehend aussen vor. Das schwächt die akademische Anschlussfähigkeit des
Konzepts erheblich.

Ein System, das Demokratie neu denken will, muss zeigen, dass es den aktuellen Stand der Forschung kennt und sich
bewusst dazu positioniert, zustimmend, kritisch oder ergänzend. Diese Seite liefert die theoretische Verortung.

---

## 2. Demokratietheoretische Tradition

Das lebende Stimmrecht lässt sich in drei demokratietheoretische Strömungen einordnen.

### 2.1 Deliberative Demokratie

**Kernvertreter:** Jürgen Habermas ("Faktizität und Geltung", 1992), James Fishkin ("Democracy and Deliberation", 1991),
Joshua Cohen

**Kernthese:** Demokratische Legitimität entsteht nicht durch Aggregation von Präferenzen (Abstimmung), sondern durch
den vorherigen Austausch von Argumenten (Deliberation). Nur Entscheidungen, die aus einem fairen, öffentlichen Diskurs
hervorgehen, sind legitimerweise demokratisch.

**Bezug zum lebenden Stimmrecht:**

- Die Informationsarchitektur (siehe [[Informationsarchitektur]]) nimmt deliberative Elemente auf: Entscheidungsvorlagen
  mit Pro/Contra, Diskussionsbereiche, Redaktionsgremium.
- Die Aggregation selbst ist jedoch nicht deliberativ, sondern präferenzbasiert. Das lebende Stimmrecht versteht sich
  als Komplementärmodell: Deliberation informiert die Profilkonfiguration, die Aggregation quantifiziert das Ergebnis.

**Kritischer Punkt:** Habermas würde argumentieren, dass reine Aggregation ohne verpflichtende Deliberation zu
uninformierten Ergebnissen führt. Das lebende Stimmrecht antwortet darauf mit der Minimalanforderung: Ohne
Informationsbereitstellung keine Priorisierung. Ob das ausreicht, ist offen.

### 2.2 Epistemic Democracy

**Kernvertreter:** Hélène Landemore ("Democratic Reason", 2013), David Estlund ("Democratic Authority", 2008)

**Kernthese:** Demokratie ist nicht nur normativ gerechtfertigt (alle sollten mitentscheiden), sondern auch epistemisch
überlegen: Kollektive Entscheidungsprozesse mit vielen Teilnehmern produzieren bessere Ergebnisse als
Expertenentscheidungen, unter bestimmten Bedingungen (Diversität, Unabhängigkeit, dezentrale Information). Landemore
stützt sich auf das Condorcet-Theorem und argumentiert, dass kognitive Diversität der Schlüssel zu guten Entscheidungen
ist.

**Bezug zum lebenden Stimmrecht:**

- Das System maximiert Diversität durch opt-in-Beteiligung aller Bürger (nicht nur einer gelosten Auswahl).
- Die proportionale Priorisierung (Aggregationsmodell) bildet die Bandbreite der Präferenzen ab, nicht nur die
  Mehrheitsposition.
- Die Delegationsfunktion ermöglicht, dass Bürger mit weniger Expertise an Personen mit mehr Expertise delegieren, was
  die epistemische Qualität erhöhen kann, aber auch das Risiko der Machtkonzentration birgt (
  siehe [[Delegationslimits]]).

**Kritischer Punkt:** Landemore betont, dass epistemische Demokratie nur unter Bedingungen kognitiver Diversität
funktioniert. Wenn Delegation dazu führt, dass wenige "Super-Delegierte" die Aggregation dominieren, sinkt die kognitive
Diversität. Die Delegationslimits adressieren dieses Risiko.

### 2.3 Partizipatorische Demokratie

**Kernvertreter:** Carole Pateman ("Participation and Democratic Theory", 1970), Benjamin Barber ("Strong Democracy",
1984), Archon Fung ("Empowered Participation", 2004)

**Kernthese:** Demokratie ist nicht nur ein Entscheidungsmechanismus, sondern ein Bildungsprozess. Je mehr Bürger aktiv
partizipieren, desto kompetenter werden sie als politische Akteure. Barber unterscheidet "thin democracy" (periodische
Wahlen) von "strong democracy" (kontinuierliche Beteiligung).

**Bezug zum lebenden Stimmrecht:**

- Das persistente politische Profil ist ein Instrument der "strong democracy": nicht alle vier Jahre eine Stimme,
  sondern fortlaufende Konfiguration.
- Die Zustandslogik (NEUTRAL, DIRECT, DELEGATED, DORMANT) bildet verschiedene Partizipationsniveaus ab.
- Das System erzwingt keine Beteiligung (kein Quorum als Gültigkeitsbedingung), sondern macht Nicht-Beteiligung
  transparent ("geringe Beteiligung" bei <10%).

**Kritischer Punkt:** Pateman argumentiert, dass Partizipation Bildung voraussetzt und erzeugt. Das lebende Stimmrecht
bietet die Infrastruktur für Partizipation, aber keine Bildungskomponente. Ob die Informationsarchitektur allein
ausreicht, um den "Bildungseffekt" der Partizipation zu erzielen, ist eine offene Frage.

---

## 3. Technologische Demokratietheorie

### 3.1 Digital Democracy

**Kernvertreter:** Stefaan Verhulst (GovLab, NYU), Beth Simone Noveck ("Wiki Government", 2009), Audrey Tang (vTaiwan)

**Relevanz:** Diese Strömung untersucht, wie digitale Technologie demokratische Prozesse verbessern kann, ohne in
technologischen Determinismus zu verfallen. Noveck argumentiert für "open government" mit technologiegestützter
Transparenz und Kollaboration.

**Bezug zum lebenden Stimmrecht:**

- Open-Source-Code und öffentliche Aggregationsergebnisse entsprechen dem Open-Government-Prinzip.
- Die Barrierefreiheit (Bürgeramt-Terminal, gedrucktes Abstimmungsbüchlein) zeigt, dass das System nicht auf "digital
  only" setzt, im Gegensatz zu vielen Digital-Democracy-Ansätzen.

### 3.2 Computational Social Choice

**Kernvertreter:** Felix Brandt, Vincent Conitzer, Ariel Procaccia ("Handbook of Computational Social Choice", 2016)

**Relevanz:** Dieses Feld formalisiert Abstimmungsmechanismen mathematisch und analysiert ihre Eigenschaften (
Manipulierbarkeit, Effizienz, Fairness). Das Arrow-Theorem (1951) zeigt, dass kein Ranglisten-basiertes Wahlsystem
gleichzeitig alle wünschenswerten Eigenschaften erfüllen kann.

**Bezug zum lebenden Stimmrecht:**

- Die proportionale Priorisierung umgeht einige Probleme des Arrow-Theorems, weil sie keine Rangfolge erzeugt, sondern
  eine gewichtete Verteilung.
- Das Aggregationsmodell (siehe [[Aggregationsmodell]]) verwendet keine der klassischen Wahlregeln (Condorcet, Borda,
  Plurality), sondern eine proportionale Verteilung von Stimmgewicht auf Projekte, was formal näher an
  Budgetierungs-Algorithmen liegt als an Wahlsystemen.
- Gibbard-Satterthwaite-Theorem: Jeder nicht-diktatorische Abstimmungsmechanismus ist manipulierbar. Die Frage ist, wie
  aufwändig Manipulation im lebenden Stimmrecht wäre (Delegation als Angriffsvektor, adressiert
  durch [[Delegationslimits]]).

---

## 4. Relevante Forschungsfelder

### 4.1 Liquid Democracy (akademisch)

- **Blum & Zuber** (2016): "Liquid Democracy: Potentials, Problems, and Perspectives", Journal of Political Philosophy.
  Systematische Analyse der Stärken und Schwächen.
- **Behrens et al.** (2014): "The Principles of LiquidFeedback". Technische Dokumentation des Systems.
- **Kling et al.** (2015): Analyse der Delegationsnetzwerke in der Piratenpartei. Zeigt empirisch, dass Super-Delegierte
  entstehen.
- **Kahng, Mackenzie & Procaccia** (2021): "Liquid Democracy: An Algorithmic Perspective", Journal of Artificial
  Intelligence Research. Formale Analyse der Wohlfahrtseigenschaften.

### 4.2 Participatory Budgeting

- **Sintomer, Herzberg & Röcke** (2008): "Participatory Budgeting in Europe: Potentials and Challenges", International
  Journal of Urban and Regional Research.
- **Cabannes** (2004): "Participatory Budgeting: a Significant Contribution to Participatory Democracy", Environment and
  Urbanization.
- **Relevanz:** Das Pilot-Szenario des lebenden Stimmrechts ist strukturell ein partizipativer Bürgerhaushalt. Die
  umfangreiche Literatur dazu liefert Erfolgsbedingungen und Fallstricke.

### 4.3 Sybil-Resistenz und digitale Identität

- **Douceur** (2002): "The Sybil Attack", IPTPS. Grundlegender Aufsatz zum Problem.
- **Ford** (2020): "Identity and Personhood in Digital Democracy: Evaluating Inclusion, Equality, Security, and Privacy
  in Pseudonym Parties and Other Proofs of Personhood", arXiv.
- **Relevanz:** Die Identitätsverifizierung (siehe [[Identitätsverifizierung]]) steht in einer langen
  Forschungstradition. Das Trilemma (Sybil-Resistenz + Anonymität + Inklusivität) ist in der Literatur gut dokumentiert.

### 4.4 Ostrom und Selbstorganisation

- **Elinor Ostrom** (1990): "Governing the Commons". Nobelpreisträgerin 2009.
- **Relevanz:** Ostroms Design-Prinzipien für nachhaltige Selbstorganisation (klare Grenzen, kollektive
  Entscheidungsregeln, Monitoring, abgestufte Sanktionen, Konfliktlösung, Anerkennung durch übergeordnete Instanzen)
  bilden einen nützlichen Prüfrahmen für das operative Modell des lebenden Stimmrechts.

| Ostrom-Prinzip                            | Entsprechung im lebenden Stimmrecht             |
|-------------------------------------------|-------------------------------------------------|
| Klare Grenzen                             | Identitätsverifizierung (1 Bürger = 1 Profil)   |
| Kollektive Entscheidungsregeln            | Aggregationsmodell                              |
| Monitoring                                | HHI-Konzentrationsindex, öffentliches Dashboard |
| Abgestufte Sanktionen                     | Delegationslimits (Warnung, Limit, Sperre)      |
| Konfliktlösung                            | Redaktionsgremium, offene Fragen                |
| Anerkennung durch übergeordnete Instanzen | Kommunale Einbettung im Pilot                   |

---

## 5. Kritische Theorie und Einwände

### 5.1 Technosolutionismus

**Kritiker:** Evgeny Morozov ("To Save Everything, Click Here", 2013)

**Einwand:** Demokratische Defizite sind keine technischen Probleme, die durch bessere Software gelöst werden können.
Machtstrukturen sind institutionell und ökonomisch verankert, nicht technologisch.

**Antwort des lebenden Stimmrechts:** Der Pilot-Ansatz (kommunale Ebene, ergänzend, nicht ersetzend) ist bewusst
anti-technosolutionistisch. Das System beansprucht nicht, Demokratie zu "lösen", sondern ein zusätzliches Werkzeug
bereitzustellen. Ob diese Bescheidenheit in der Praxis aufrechterhalten wird, muss sich zeigen.

### 5.2 Digitale Spaltung

**Einwand:** Ein digitales System schliesst diejenigen aus, die keinen Internetzugang haben, technisch nicht kompetent
sind oder aus anderen Gründen nicht teilnehmen können.

**Antwort des lebenden Stimmrechts:** Bürgeramt-Terminal, gedrucktes Abstimmungsbüchlein, Leichte Sprache, kein
Smartphone erforderlich (siehe [[Identitätsverifizierung]], Barrierefreiheit). Ob diese Massnahmen ausreichen, ist
empirisch zu prüfen.

### 5.3 Aggregation vs. Deliberation

**Einwand (Habermas, Dryzek):** Reine Präferenz-Aggregation ohne vorherige Deliberation erzeugt keine demokratische
Legitimität, sondern "Tyrannei der Mehrheit".

**Antwort des lebenden Stimmrechts:** Die Informationsarchitektur schafft Voraussetzungen für informierte
Entscheidungen. Die Priorisierung ist keine Ja/Nein-Entscheidung, sondern eine gewichtete Verteilung, was
Minderheitspositionen sichtbar hält. Echte Deliberation ist als Erweiterungsmodul vorgesehen, aber nicht im Pilot
implementiert.

---

## 6. Fehlende Referenzen in den Büchern

Die folgende Tabelle listet Autoren und Werke, die in den Grundlagentexten nicht erwähnt werden, aber für die
akademische Einordnung relevant sind:

| Autor                | Werk                                               | Relevanz                                       |
|----------------------|----------------------------------------------------|------------------------------------------------|
| Landemore (2013)     | Democratic Reason                                  | Epistemische Begründung für breite Beteiligung |
| Fishkin (1991)       | Democracy and Deliberation                         | Deliberative Ergänzung                         |
| Pateman (1970)       | Participation and Democratic Theory                | Partizipation als Bildungsprozess              |
| Ostrom (1990)        | Governing the Commons                              | Design-Prinzipien für Selbstorganisation       |
| Weyl & Posner (2018) | Radical Markets                                    | Quadratic Voting                               |
| Noveck (2009)        | Wiki Government                                    | Open Government und digitale Beteiligung       |
| Morozov (2013)       | To Save Everything, Click Here                     | Kritik des Technosolutionismus                 |
| Arrow (1951)         | Social Choice and Individual Values                | Unmöglichkeitstheorem                          |
| Douceur (2002)       | The Sybil Attack                                   | Grundlage Identitätsproblem                    |
| Blum & Zuber (2016)  | Liquid Democracy (Journal of Political Philosophy) | Systematische Analyse                          |

---

## 7. Verhältnis zu den Büchern

Die Bücher arbeiten primär mit klassischen Referenzen (Platon, Rousseau, Montesquieu) und zeitgenössischer politischer
Kritik. Das ist für ein populärwissenschaftliches Werk angemessen. Für die akademische Anschlussfähigkeit reicht es
nicht. Diese Wiki-Seite ergänzt die fehlende Verortung, ohne den Charakter der Bücher zu verändern.

Die Bücher bleiben abgeschlossene Werke. Neue Erkenntnisse fliessen in das Wiki, nicht zurück in die Bücher.

---

## 8. Empfehlung

1. Die hier genannten Referenzen sollten in zukünftigen Präsentationen und Whitepapers verwendet werden.
2. Eine Kooperation mit einer Hochschule (Politikwissenschaft oder Informatik) könnte den Pilot wissenschaftlich
   begleiten.
3. Ein akademisches Working Paper, das das lebende Stimmrecht formal beschreibt und in die bestehende Literatur
   einordnet, würde die Glaubwürdigkeit erheblich steigern.

---

## 9. Offene Fragen

- Ist eine Einreichung bei einer Fachzeitschrift (z.B. Journal of Deliberative Democracy, Democratic Theory)
  realistisch?
- Gibt es deutsche Hochschulen mit Forschungsschwerpunkt "digitale Demokratie", die als Partner in Frage kommen?
- Soll das lebende Stimmrecht als Open-Source-Forschungsprojekt auf einer Plattform wie OSF (Open Science Framework)
  dokumentiert werden?

---

*Erstellt: 2026-03-03 | Letzte Änderung: 2026-03-03*
*Querverweise: [[Verwandte Ansätze]], [[Aggregationsmodell]], [[Delegationslimits]], [[Informationsarchitektur]]*
