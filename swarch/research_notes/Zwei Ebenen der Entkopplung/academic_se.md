# Zwei Ebenen der Entkopplung – akademische SE-Literatur (Modularitätstheorie, Socio-Technical Congruence, API-Evolution)

Vorbemerkung zur Methode: Volltexte tatsächlich gelesen (pdftotext) wurden nur bei Sullivan et al. 2001, Cataldo et al. 2006, de Souza & Redmiles 2008, Brito et al. 2018 und Herbsleb 2016. Alle übrigen Einträge stützen sich auf Abstracts/Suchtreffer und sind entsprechend gekennzeichnet. Verbatim-Zitate stammen nur aus den gelesenen Volltexten.

Gesamtbefund vorab: **Keine** der gefundenen Arbeiten formuliert die Zwei-Ebenen-Unterscheidung (strukturelle Entkopplung im Versionskontext vs. Entkopplung der Entwicklungsarbeit über Versionen hinweg, letztere abhängig von domänenorientiertem statt konsumentenzugeschnittenem Interface) explizit und vollständig samt Spannung zu YAGNI. Am nächsten kommt **Sullivan/Griswold/Cai/Hallen 2001**, die genau zwei Modularitätsbegriffe trennen (Baldwin/Clark-"Modularisierung" vs. Parnas-"Information-Hiding-Design") und den zweiten an die Invarianz der Design Rules gegenüber Umweltänderungen binden – inklusive eines Kostenarguments ("declining to modularize until the value landscape is ... understood"). Das ist enger am Claim als bisher angenommen, aber der Treiber der Änderung ist dort "Umwelt" allgemein, nicht explizit "neue Konsumenten".

## Frage 1: Gibt es Arbeiten, die strukturelle/Interface-Entkopplung explizit von der Entkopplung der Entwicklungsarbeit über die Zeit trennen und letztere an die Allgemeinheit/Domänenorientierung des Interfaces binden?

### Takeaway
Sullivan et al. (ESEC/FSE 2001) trennen explizit zwei Ebenen: eine Struktur, in der Designer verborgene Parameter unabhängig ändern können (Modularisierung im Sinne Baldwin/Clark), und ein echtes Information-Hiding-Design, dessen Design Rules ("load bearing walls") gegenüber Umweltänderungen invariant sind. Das deckt Ebene 1 vs. Ebene 2 weitgehend ab; die Verbindung "Invarianz ⇔ Interface entlang der Domäne statt entlang aktueller Konsumenten" wird dort aber nicht ausgesprochen, sondern muss inferiert werden. Herbsleb/Cataldo liefern die organisatorische Seite (Modularität als Koordinationsmechanismus mit Grenzen bei Volatilität), ohne die Interface-Gestaltung als Ursache zu benennen.

### Cited Findings

**Sullivan, K. J.; Griswold, W. G.; Cai, Y.; Hallen, B.: "The Structure and Value of Modularity in Software Design". ESEC/FSE 2001 (Proc. 8th ESEC / 9th ACM SIGSOFT FSE), Wien, S. 99–108, DOI 10.1145/503209.503224** — Volltext gelesen ([PDF, Drexel](https://www.cs.drexel.edu/~yc349/papers/2005-2001/fse2001.pdf); [DOI-Eintrag](https://www.springerprofessional.de/doi/10.1145/503209.503224))
- Zwei Modularitätsbegriffe werden explizit getrennt: "The strawman is an information-hiding modularization in the sense of Baldwin and Clark: designers can change non-DR DP's (algorithms) independently. However, it is not an information-hiding design in the sense of Parnas. Basic DSM's alone are thus insufficient to represent Parnas's idea." — [Sullivan et al. 2001](https://www.cs.drexel.edu/~yc349/papers/2005-2001/fse2001.pdf)
- Kriterium für die zweite Ebene: "the load-bearing walls of an information hiding design (DR's) should be invariant with respect to changes in the environment." — [ebd.](https://www.cs.drexel.edu/~yc349/papers/2005-2001/fse2001.pdf)
- Umdeutung von Information Hiding: "not in terms of decisions that are likely to change, but rather in terms of the invariance of certain decisions under changes in the environment." — [ebd.](https://www.cs.drexel.edu/~yc349/papers/2005-2001/fse2001.pdf)
- Design Rule als Entkopplungs-Entscheidung mit Stabilitätsversprechen; Änderung erzwingt Folgearbeit: "If that value is changed, A and B might have to change, as well. A design parameter ... that decouples otherwise dependent proto-modules, is a design rule when it has a value and an assertion is made that that value is intended not to change." — [ebd.](https://www.cs.drexel.edu/~yc349/papers/2005-2001/fse2001.pdf)
- Unabhängige Ersetzbarkeit = Ebene 1 (Substituierbarkeit): "designers responsible for modules can make substitution decisions without coordination." — [ebd.](https://www.cs.drexel.edu/~yc349/papers/2005-2001/fse2001.pdf)
- "Even design rules can be changed, albeit possibly at great cost." — [ebd.](https://www.cs.drexel.edu/~yc349/papers/2005-2001/fse2001.pdf)
- Spannung/Kosten des Domänenverständnisses: "there can be value in declining to modularize until the value landscape is sufficiently well understood", mit Baldwin/Clark-Zitat "designers must know about parameter interdependencies to formulate sensible design rules. If the requisite knowledge isn't there ... the resulting systems will miss the `high peaks of value'". — [ebd.](https://www.cs.drexel.edu/~yc349/papers/2005-2001/fse2001.pdf)
- **Urteil: teilweise (stark) – engster Treffer.** Die Zwei-Ebenen-Struktur ist explizit (Modularisierung ≠ Information-Hiding-Design, Kriterium = Invarianz der Interfaces gegenüber Änderungen). Es fehlen: (a) "neue Nutzer/Konsumenten" als konkreter Änderungstreiber – Umweltparameter sind bei KWIC z. B. Korpusgröße, Betriebssystem; (b) die Formulierung "Interface entlang der funktionalen Domäne vs. zugeschnitten auf aktuelle Konsumenten"; (c) YAGNI. Die Kosten-Spannung ist angedeutet (Wissen nötig, vorzeitige Modularisierung schädlich), aber in umgekehrter Richtung: Warnung vor vorzeitig fixierten Design Rules, nicht vor zu schmalen.

**Herbsleb, J.: "Building a Socio-Technical Theory of Coordination: Why and How (Outstanding Research Award)". FSE 2016, Seattle** — Volltext gelesen ([PDF via AMiner](https://static.aminer.org/pdf/20170130/pdfs/sigsoft/cnqe7gxtjlvpxs9ezrbwudvfapoai2h0.pdf))
- Erfahrungsbericht Lucent: Aufteilung in Kern und kundennahe Customization-Zentren; Problem: "customization teams felt ignored by the core developers, who tended to make changes with little regard to how they would impact each custom project." — [Herbsleb 2016](https://static.aminer.org/pdf/20170130/pdfs/sigsoft/cnqe7gxtjlvpxs9ezrbwudvfapoai2h0.pdf)
- Koordination als verteiltes Constraint-Satisfaction-Problem; Modularität ist nur eine von mehreren Antworten auf dasselbe "irreducible core problem": "the coordination implications of traditional design strategies such as modular product structure and architectural styles". — [ebd.](https://static.aminer.org/pdf/20170130/pdfs/sigsoft/cnqe7gxtjlvpxs9ezrbwudvfapoai2h0.pdf)
- **Urteil: teilweise (schwach).** Liefert den theoretischen Rahmen (Entwicklungsarbeit ist über Entscheidungs-Constraints gekoppelt), trennt aber nicht die zwei Ebenen und sagt nichts zur Interface-Breite.

**Herbsleb, J.: ICSE 2014 Keynote "Socio-Technical Coordination"** — nur Abstract/Suchtreffer ([ICSE 2014](https://2014.icse-conferences.org/node/220/index.html))
- Laut Suchzusammenfassung: Modularitätsstrategie verliert mit zunehmender technischer und organisatorischer Volatilität an Wirksamkeit; ohne Theorie, wann sie funktioniert, ist sie "brittle". — [ICSE 2014 Keynote](https://2014.icse-conferences.org/node/220/index.html) (Wortlaut nicht selbst verifiziert)
- **Urteil: teilweise.** Benennt die Grenze von Modularität über die Zeit (Ebene 2), aber Keynote, nicht peer-reviewed, kein Bezug zu Interface-Generalität.

**Herbsleb, J.: "Global Software Engineering: The Future of Socio-technical Coordination". FOSE @ ICSE 2007, S. 188–198, DOI 10.1109/FOSE.2007.11** — Volltext nicht abrufbar ([Bibsonomy](https://bibsonomy.org/bibtex/221e1be5e8ddf736ae92edd433892ab3c/iyas_hilal))
- Konnte die Passagen zu Modularität/Interfaces nicht wörtlich verifizieren → siehe Gaps.

### Inferences
- Sullivan et al. lassen sich direkt auf den Claim abbilden: Ebene 1 = "information-hiding modularization in the sense of Baldwin and Clark" (Substitution ohne Koordination); Ebene 2 = Parnas-Design mit gegenüber Umweltänderungen invarianten Design Rules. Wenn man "neue Konsumenten mit neuen Bedarfen" als Umweltparameter (EP) modelliert, folgt: Ein auf aktuelle Konsumenten zugeschnittenes Interface hat EP→DR-Abhängigkeiten (die Design Rule ändert sich, wenn ein neuer Konsument kommt), ein domänenorientiertes nicht. Diese Übertragung ist eine eigene Inferenz, nicht Aussage der Autoren.
- Damit ist auch die These "Information Hiding allein ist notwendig, aber nicht hinreichend" bei Sullivan et al. sinngemäß vorhanden ("Basic DSM's alone are thus insufficient to represent Parnas's idea") – allerdings bezogen auf die Repräsentation, nicht auf Teamarbeit.

### Gaps
- Keine Arbeit gefunden, die "Domänenvollständigkeit" bzw. "Generalität" des Interfaces explizit als Bedingung für zeitliche Arbeitsentkopplung formuliert.
- Herbsleb FOSE 2007 und de Souza & Redmiles CSCW-Journal 2009 ("On the Roles of APIs in the Coordination of Collaborative Software Development", Computer Supported Cooperative Work 18(5–6), 2009 – Metadaten nicht verifiziert) konnten nicht im Volltext gelesen werden (Downloads lieferten HTML statt PDF). Beide sind Kandidaten für Nachprüfung.
- Cai & Sullivan (Folgearbeiten, z. B. "Modularity Analysis of Logical Design Models", ASE 2006) nicht gelesen.

## Frage 2: Argumentiert eine Arbeit, dass Information Hiding nicht für unabhängige Entwicklung reicht, weil auf aktuelle Clients zugeschnittene Interfaces für neue Clients erweitert werden müssen?

### Takeaway
Explizit in dieser Form: nicht gefunden. Die engsten Belege sind (a) Sullivan et al. 2001 (Information-Hiding-Modularisierung ≠ invariante Design Rules, s. o.), (b) de Souza & Redmiles 2008, die ethnografisch zeigen, dass Teams trotz API-Grenzen die "Exposition" neuer Services in einer API aushandeln müssen, und (c) die Pattern-/Framework-Literatur ("Three Examples"/Rule of Three), die die Gegenposition zur Domänenvollständigkeit liefert: Generalität entsteht erst aus mehreren konkreten Nutzungen.

### Cited Findings

**de Souza, C. R. B.; Redmiles, D. F.: "An Empirical Study of Software Developers' Management of Dependencies and Changes". ICSE 2008, Leipzig, S. 241–250** — Volltext gelesen ([PDF, UCI](https://ics.uci.edu/~dfredmil/publications/C078-deSR08.pdf))
- "software developers were the ones who actually talked to their colleagues and negotiated the exposition and/or implementation of new services in an API." — [de Souza & Redmiles 2008](https://ics.uci.edu/~dfredmil/publications/C078-deSR08.pdf)
- "In other cases, server developers negotiated with client developers changes in one of the APIs that existed between the teams before actually performing the changes." — [ebd.](https://ics.uci.edu/~dfredmil/publications/C078-deSR08.pdf)
- "When this API was available to a small number of teams, changes had to be negotiated to minimize their impact on these teams." — [ebd.](https://ics.uci.edu/~dfredmil/publications/C078-deSR08.pdf)
- Interviewzitat: "the only people who are using the API are our own client teams and test teams and we can negotiate changes much easier than if they were external customers" — [ebd.](https://ics.uci.edu/~dfredmil/publications/C078-deSR08.pdf)
- **Urteil: teilweise.** Empirischer Beleg, dass API-Grenzen (Ebene 1) die Arbeitskopplung nicht aufheben, weil neue Services in der API ausgehandelt werden müssen (Ebene 2). Keine Unterscheidung domänenorientiert vs. konsumentenzugeschnitten, keine YAGNI-Spannung. Geht über das bereits bekannte de-Souza-FSE-2004-Paper hinaus, weil hier explizit "new services in an API" als Verhandlungsgegenstand auftaucht.

**Roberts, D.; Johnson, R.: "Evolving Frameworks: A Pattern Language for Developing Object-Oriented Frameworks". In: Pattern Languages of Program Design 3 (1997)** — Original nicht gelesen; zitiert nach Hosking, Grundy, Mugridge: "Applying the Evolving Frameworks Pattern Language to Multi-View Software Design Tools" ([PDF](https://nzjohng.github.io/publications/papers/EFPL.pdf), Venue nicht verifiziert)
- Laut Hosking et al.: "a typical software framework is initially formed from three example applications, whose commonalities are generalised into an initial white-box, reusable framework." und EFPL-Zitat "build an application, build a second application that is slightly different from the first, and finally build a third application that is even more different than the first two". — [Hosking et al.](https://nzjohng.github.io/publications/papers/EFPL.pdf)
- Hosking et al.: "This implies a need to understand the ways in which the user will want to use and extend a system; Domain Analysis may assist with this" — [ebd.](https://nzjohng.github.io/publications/papers/EFPL.pdf)
- **Urteil: teilweise (für die Spannung).** Liefert die "Gegenposition" zur domänenvollständigen Vorabgestaltung (Generalität empirisch aus ≥3 Nutzungen; Rule of Three nach Tracz 1988) und nennt Domänenanalyse als Alternative – also genau die Spannung "Domänenverständnis kostet vs. nachträgliche Generalisierung". Die Zwei-Ebenen-Unterscheidung fehlt. Originaltext sollte vor Zitation geprüft werden.

**Wong, S.; Cai, Y.; Kim, M.; Dalton, M.: "Detecting Software Modularity Violations". ICSE 2011, S. 411–420** — nur Abstract/Programmseite ([ICSE 2011](https://2011.icse-conferences.org/content/detecting-software-modularity-violations.html))
- Laut Abstract: Verletzung liegt vor, wenn zwei Komponenten gewöhnlich gemeinsam geändert werden, aber zu verschiedenen Modulen gehören, die sich unabhängig entwickeln sollen; evaluiert an Hadoop Common und Eclipse JDT. — [ICSE 2011](https://2011.icse-conferences.org/content/detecting-software-modularity-violations.html)
- **Urteil: teilweise (methodisch).** Operationalisiert Ebene 2 (unabhängige Evolution) getrennt von Ebene 1 (strukturelle DSM-Modularität) – genau die Lücke zwischen "strukturell modular" und "evolviert tatsächlich unabhängig". Ursache (konsumentenzugeschnittene Interfaces) wird nicht untersucht.

### Inferences
- Die Literatur behandelt die Lücke zwischen Ebene 1 und 2 eher als Phänomen (Co-Change über Modulgrenzen, ausgehandelte API-Erweiterungen) denn als Folge einer Interface-Gestaltungsentscheidung. Die These "konsumentenzugeschnittene Interfaces koppeln Arbeitspakete" scheint als explizite Kausalbehauptung in der SE-Literatur nicht ausformuliert – das wäre ein eigener Beitrag.
- Die YAGNI-Spannung erscheint in der akademischen Literatur am ehesten als "Design for Reuse / Domain Engineering vs. Generalisierung aus Beispielen" (Rule of Three, EFPL) und bei Sullivan et al. als "Wert des Abwartens mit Modularisierung".

### Gaps
- Keine peer-reviewed Arbeit gefunden, die YAGNI explizit gegen Interface-Generalität zur Arbeitsentkopplung abwägt.
- Product-Line-/Domain-Engineering-Literatur (Neighbors, Prieto-Díaz, Krueger 1992 "Software Reuse", ACM Computing Surveys) wurde nicht geprüft; dort dürfte das Kostenargument "Domänenanalyse ist teuer" belegbar sein.

## Frage 3: Empirische Studien zu API-/Interface-Änderungen, die durch neue Client-Bedarfe ausgelöst werden und teamübergreifende Koordination verursachen

### Takeaway
Es gibt solide Belege, dass (a) neue Features der häufigste Grund für Breaking Changes in Bibliotheken sind (Brito et al. 2018), (b) API-Änderungen zwischen Provider- und Consumer-Teams verhandelt werden (de Souza & Redmiles 2008; Bogart et al. 2016) und (c) Koordinationsbedarfe volatil sind und Teamgrenzen überschreiten (Cataldo et al. 2006). Keine Studie misst jedoch spezifisch, ob konsumentenzugeschnittene vs. domänenorientierte Interfaces sich in diesem Koordinationsbedarf unterscheiden.

### Cited Findings

**Brito, A.; Xavier, L.; Hora, A.; Valente, M. T.: "Why and How Java Developers Break APIs". SANER 2018** — Volltext gelesen ([arXiv 1801.05198](https://arxiv.org/pdf/1801.05198))
- "breaking changes are mostly motivated by the need to implement new features, by the desire to make the APIs simpler and with fewer elements, and to improve maintainability." — [Brito et al. 2018](https://arxiv.org/pdf/1801.05198)
- "With 19 instances (32%), the implementation of a new feature is the most common motivation to break APIs." — [ebd.](https://arxiv.org/pdf/1801.05198)
- **Urteil: teilweise.** Empirischer Beleg, dass Interfaces nicht stabil bleiben, wenn Funktionalität hinzukommt – also dass das ursprüngliche Interface die Domäne nicht abdeckte. Aber Perspektive Library-Entwickler, keine Teamkoordination, keine Unterscheidung der Ebenen. Hinweis: kurze Arbeit (arXiv-Version 3 Seiten im Download); Seitenzahlen im Tagungsband nicht verifiziert.

**Bogart, C.; Kästner, C.; Herbsleb, J.; Thung, F.: "How to Break an API: Cost Negotiation and Community Values in Three Software Ecosystems". FSE 2016, DOI 10.1145/2950290.2950325** — nur Abstract/Pressemitteilung ([SMU INK](https://ink.library.smu.edu.sg/sis_research/3621); [CMU News](https://s3d.cmu.edu/news/2016/20160803-breaking-change.html))
- Laut Abstract: Eclipse, CRAN, npm unterscheiden sich in Haltung zu Breaking Changes, erklärbar durch Community-Werte; Änderungskosten zwischen Upstream und Downstream werden verhandelt. — [SMU INK](https://ink.library.smu.edu.sg/sis_research/3621)
- **Urteil: teilweise.** Zentral für "Kosten von Interface-Änderungen verteilen sich auf Provider/Consumer" (Ebene 2), aber ohne Zwei-Ebenen-Begriff und ohne Bezug zur Domänenorientierung. Volltext sollte für Zitate noch gelesen werden.

**Cataldo, M.; Wagstrom, P. A.; Herbsleb, J. D.; Carley, K. M.: "Identification of Coordination Requirements: Implications for the Design of Collaboration and Awareness Tools". CSCW 2006** — Volltext gelesen ([PDF, Drexel-Kursmaterial](https://www.cs.drexel.edu/~yc349/CS680/Readings/Week8/Identification%20of%20Coordination%20Requirements.pdf))
- "coordination requirements were highly volatile, and frequently extended beyond team boundaries." — [Cataldo et al. 2006](https://www.cs.drexel.edu/~yc349/CS680/Readings/Week8/Identification%20of%20Coordination%20Requirements.pdf)
- "We observe that periods of stability are followed by several weeks of substantial change in the coordination requirements." — [ebd.](https://www.cs.drexel.edu/~yc349/CS680/Readings/Week8/Identification%20of%20Coordination%20Requirements.pdf)
- "In later releases, structural congruence decreases significantly" (erste Release dominiert von struktureller Kongruenz). — [ebd.](https://www.cs.drexel.edu/~yc349/CS680/Readings/Week8/Identification%20of%20Coordination%20Requirements.pdf)
- **Urteil: teilweise.** Zeigt empirisch, dass die anfängliche strukturelle Aufteilung (Ebene 1) über Releases die tatsächlichen Arbeitsabhängigkeiten (Ebene 2) immer schlechter abbildet. Keine Ursachenanalyse in Richtung Interface-Zuschnitt.

**Sosa, M. E.; Eppinger, S. D.; Rowles, C. M.: "The Misalignment of Product Architecture and Organizational Structure in Complex Product Development". Management Science 50(12), 2004, S. 1674–1689** — nur Suchtreffer ([PDF](https://users.ece.utexas.edu/~perry/education/382v-s08/papers/sosa.pdf))
- Laut Suchzusammenfassung: 52 % der teamübergreifenden Design-Interfaces im Sample waren nicht durch Teaminteraktionen gedeckt. — [Sosa et al. 2004](https://users.ece.utexas.edu/~perry/education/382v-s08/papers/sosa.pdf) (Zahl nicht selbst im Volltext verifiziert)
- **Urteil: nicht passend** (für die Zwei-Ebenen-These); relevant nur als Mirroring-Hintergrund, und Domäne ist Flugzeugtriebwerke, nicht Software.

**Albert, D. (u. a.?): "Interface as a design choice: How the implementation of interfaces influences coordination and performance in modular systems". Strategic Management Journal, 2026** — nur Suchtreffer ([Wiley](https://sms.onlinelibrary.wiley.com/doi/full/10.1002/smj.70121)); Autorenliste nicht verifiziert
- Laut Suchzusammenfassung: Interfaces seien keine statischen Standards, sondern sich entwickelnde Designentscheidungen, die periodisch angepasst werden müssen. — [SMJ 2026](https://sms.onlinelibrary.wiley.com/doi/full/10.1002/smj.70121)
- **Urteil: teilweise / ungeprüft.** Management-Literatur, potenziell nah an "Interface-Gestaltung bestimmt Koordinationsbedarf über die Zeit"; muss gelesen werden.

### Inferences
- Zusammengenommen stützen Brito et al. (neue Features → Interface-Bruch), de Souza & Redmiles (neue Services in API → Verhandlung zwischen Teams) und Cataldo et al. (Kongruenz zur anfänglichen Struktur nimmt ab) die Kausalkette des Claims empirisch in Teilen. Den Zwischenschritt "das Interface war auf die damaligen Konsumenten zugeschnitten statt auf die Domäne" belegt keine dieser Studien.

### Gaps
- Keine Studie gefunden, die Interface-Zuschnitt (konsumentenspezifisch vs. domänenorientiert) als unabhängige Variable für späteren Koordinationsaufwand misst.
- Arbeiten zu "promoted internal interfaces" (Hora et al., FSE 2016 "When should internal interfaces be promoted to public?") und zu Microservice-API-Evolution wurden aus Zeitgründen nicht geprüft; dort könnten Belege für konsumentengetriebene Interface-Erweiterung liegen.
- MacCormack/Rusnak/Baldwin, Garlan, Shaw, Kazman, Dig & Johnson, Robbes, Gall et al. wurden in dieser Runde nicht vertieft; nach bisherigem Wissen formulieren sie die Zwei-Ebenen-Unterscheidung nicht explizit.
