# API- und Library-Design-Literatur: Schnittstelle für die gekapselte Domäne vs. für aktuelle Konsumenten

Zu prüfende These: (1) Strukturelle Entkopplung innerhalb eines Versionskontexts (Information Hiding, Substituierbarkeit). (2) Entkopplung der Entwicklungsarbeit über Versionen hinweg: Konsumenten entwickeln sich unabhängig weiter, ohne dass jede neue Nutzung eine Erweiterung der Komponente erfordert. Das setzt eine Schnittstelle voraus, die um die gekapselte fachliche Domäne entworfen ist statt um die Teilfunktionalität aktueller Konsumenten. Information Hiding ist für (2) notwendig, aber nicht hinreichend. Spannung: Domänenvollständigkeit kostet Domänenverständnis und kollidiert mit YAGNI.

Gesamtbefund vorab: Keine der geprüften API-Design-Quellen trifft die Zwei-Ebenen-Unterscheidung explizit. Die Literatur trennt zwar sauber "Kompatibilität/Evolution einer veröffentlichten Schnittstelle" von "Information Hiding" (Fowler, Hyrum's Law, Hickey), aber die Evolutionsfrage wird dort fast ausschließlich als Frage der *kompatiblen Änderung des Providers* behandelt (additiv statt brechend), nicht als Frage, ob *Konsumenten neue Nutzungen ohne Providererweiterung* realisieren können. Die Vollständigkeits-vs.-Minimalitäts-Spannung wird dagegen mehrfach explizit diskutiert (Henning, Bloch), allerdings unter dem Gesichtspunkt Usability/Fehlerkosten, nicht Team-Koordination. Der Mainstream (Cwalina/Abrams, Tulach/NetBeans, Bloch) empfiehlt sogar ausdrücklich szenario-/use-case-getriebenen Entwurf, also eher das Gegenteil der These.

## Frage 1: Unterscheiden API-Design-Bücher/Essays Kompatibilität/Substituierbarkeit einer Version von unabhängiger Evolution von Provider und Konsumenten, und binden sie Letztere an domänenorientierten Entwurf?

### Takeaway
Die Unterscheidung "Schnittstelle trennt Implementierung" vs. "Schnittstelle ist veröffentlicht und damit Koordinationsgrenze über Zeit" ist bei Fowler (public vs. published) und Hyrum's Law klar vorhanden – das stützt die These, dass Information Hiding allein für die organisatorische Ebene nicht reicht. Die Verknüpfung der Evolution mit "domänenorientiert statt konsumentenzugeschnitten" findet sich aber nirgends explizit; Henning (policy-free/general-purpose) und Bloch ("something more general") kommen am nächsten.

### Cited Findings

**Martin Fowler, "Public versus Published Interfaces", IEEE Software, März/April 2002** (Volltext gelesen)
- Fowler beginnt mit Information Hiding als Mittel gegen Koordination: Das Prinzip trenne Module in öffentliche und private Teile, "so that you can change the private part without coordinating with other modules" — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Er führt eine *zusätzliche* Unterscheidung ein: "However, there is a further distinction--the one between public and published interfaces." — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Kriterium ist organisatorisch, nicht technisch: "The key difference is being able to find and change the code that uses an interface." — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Er bewertet diese Unterscheidung als wichtiger als public/private: "there's something to be said for the public–published distinction being more important than the more common public–private distinction." — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Organisatorischer Bezug explizit: Strikte Code Ownership in einem Dreierteam führte dazu, dass jeder seine Schnittstellen "as published to the other two" behandelte; Fowler empfiehlt schwächere Ownership, damit andere "alter calls to changed methods" können — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Empfehlung: "Publish as little as you can as late as you can" ... "Keep these interfaces as thin as you can." Strategie: mit "one or two users" eng zusammenarbeiten, bevor man "to the masses" veröffentlicht — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Evolution wird als additive Änderung behandelt ("Try to make your changes additions"), inkl. Hinweis, dass Additionen für fremde Implementierer (SPI) dennoch brechen; COM-immutable interfaces als Alternative — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Über "Domäne vs. aktuelle Konsumenten" sagt der Text nichts.

**Hyrum's Law (Hyrum Wright)**
- "With a sufficient number of users of an API, it does not matter what you promise in the contract: all observable behaviors of your system will be depended on by somebody." — [hyrumslaw.com](https://www.hyrumslaw.com/)
- Die Schnittstelle "should theoretically provide a clear separation between consumers of a system and its implementers", doch: "Given enough use, there is no such thing as a private implementation." — [hyrumslaw.com](https://www.hyrumslaw.com/)

**Rich Hickey, "Spec-ulation" (Clojure/Conj 2016), Transkript** (Zitate über Abrufwerkzeug aus dem Transkript extrahiert, nicht selbst im Volltext gelesen – vor Zitierung prüfen)
- Unterscheidung Wachstum vs. Bruch: "There is growth and there is breakage." — [Transkript](https://github.com/matthiasn/talk-transcripts/blob/master/Hickey_Rich/Spec_ulation.md)
- Regel "require less, provide more": "So I require less." / "So we are going to provide more."; Bruch: "If you require more, then somebody who is giving you less now is not going to get what they want." — [Transkript](https://github.com/matthiasn/talk-transcripts/blob/master/Hickey_Rich/Spec_ulation.md)
- Kritik an SemVer ("a recipe for how to break software"); Lösung Akkretion, "old and new can co-exist" — [Transkript](https://github.com/matthiasn/talk-transcripts/blob/master/Hickey_Rich/Spec_ulation.md)
- Koordinationsaspekt nur indirekt: Gegenüberstellung Standup (Betroffene bekannt) vs. Open Source/Slack (Betroffene unbekannt): "Slack is not standup." — [Transkript](https://github.com/matthiasn/talk-transcripts/blob/master/Hickey_Rich/Spec_ulation.md)

**Michi Henning, "API Design Matters", ACM Queue 5(4), 2007** (Volltext-PDF gelesen)
- "General-purpose APIs should be 'policy-free;' special-purpose APIs should be 'policy-rich.'" — [Henning 2007 (PDF)](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)
- "an API performs optimally only if the caller's use of the API is in agreement with the designer's anticipated use cases." — [Henning 2007](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)
- "If little is known about the context in which an API is going to be used, the designer has little choice but to keep all options open and allow the API to be as widely applicable as possible." Diese Allgemeinheit erlaubt dem Aufrufer, "to layer its own policy on top of the API" — [Henning 2007](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)
- Kosten der Allgemeinheit: "This generality, however, comes at a price for those callers who do not need the flexibility" ... "This design tension is present in almost every API" — [Henning 2007](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)
- Gegenrichtung: "The more that is known about the context of an API, the more 'fascist' the API can become--that is, the more policy it can set." — [Henning 2007](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)
- Henning warnt zugleich vor "pass the buck" (alles konfigurierbar machen, weil man sich nicht festlegen will) — [Henning 2007](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)

**Jaroslav Tulach / NetBeans API Design (Wiki-Fassung der Ideen aus "Practical API Design", 2008)**
- APIs ermöglichen getrennte Entwicklung von Teilen, die "developed in completely different groups with their own schedules, goals and needs" werden; dafür "there is a need for a stable contract" — [NetBeans API Design](https://netbeans.apache.org/wiki/API_Design)
- Evolution: "the way to preserve participants' investments is to always evolve these contracts in compatible ways." — [NetBeans API Design](https://netbeans.apache.org/wiki/API_Design)
- Aber Entwurfsmethode use-case-getrieben: "The use cases serve as a fixed point to which one validates the design of API." und "Once a usecase becomes supported, it should stay supported until the end of the world." — [NetBeans API Design](https://netbeans.apache.org/wiki/API_Design)
- "Cluelessness": "If something allows people to achieve more while knowing less, then that something is [good]." — [apidesign.org: Cluelessness](http://wiki.apidesign.org/wiki/Cluelessness)
- Buchinhalt (Kap. 11, 15 "Evolving the API Universe") nur über Inhaltsverzeichnis/Previews gesehen — [O'Reilly Preview](https://www.oreilly.com/library/view/practical-api-design/9781430209737/)

### Inferences
- Fowler liefert die beste Belegstelle für "Information Hiding ist notwendig, aber nicht hinreichend": Er sagt selbst, Information Hiding diene dazu, ohne Koordination ändern zu können, und führt dann eine *weitere*, organisatorische Unterscheidung (published) ein, die er für wichtiger hält. Er zieht daraus aber die Gegen-Konsequenz zur These: veröffentlichte Schnittstellen *dünn* halten und spät veröffentlichen – also Minimierung der Verpflichtung, nicht Domänenvollständigkeit. Interessant für die Spannung: Fowlers "eng mit ein oder zwei Nutzern arbeiten" ist genau konsumentengetriebene Verfeinerung vor Veröffentlichung.
- Hyrum's Law und Hickey beschreiben die Zeitachse (Ebene 2) aus Providersicht: Was muss der Provider tun, um Konsumenten nicht zu brechen? Die These betrifft dagegen die Konsumentensicht: Können Konsumenten Neues tun, ohne den Provider zu ändern? Hickeys "provide more" ist konzeptionell nah (ein Provider, der mehr anbietet, als heutige Konsumenten verlangen, erlaubt Wachstum), wird aber nicht mit Domänenvollständigkeit begründet.
- Henning ist die inhaltlich nächste Quelle zur Domänen-vs.-Konsumenten-Frage: Policy-free/general-purpose ≈ um die Domäne (Mechanismus) entworfen, Aufrufer legt eigene Policy darauf; policy-rich ≈ auf bekannte Nutzungskontexte zugeschnitten. Die Begründung ist aber Usability und Unkenntnis des Kontexts, nicht Entkopplung von Arbeitspaketen.

### Gaps
- Tulachs Buchtext selbst (Kap. 1 "Cluelessness", Kap. 11, 15) nicht im Volltext zugänglich; ob er unabhängige Evolution explizit an domänenorientierten Entwurf knüpft, ist unbestätigt. Nach dem Gelesenen (use-case-getrieben) eher nicht.
- Ken Arnold "Programmers are People Too" (ACM Queue 2005), Google AIPs, Microsoft/Stripe-Guidelines und SemVer-Spezifikation nicht geprüft (Toolbudget). Aus Vorwissen: Diese behandeln Kompatibilitätsregeln (Ebene 1 über Zeit), nicht Domänenvollständigkeit – unverifiziert.
- Zimmermann et al. "Patterns for API Design" (2022): Nur das Pattern "Wish List" online gelesen; keine explizite Diskussion "provider- vs. client-driven Contract" gefunden.

## Frage 2: Was sagen sie zum Trade-off Vollständigkeit/Allgemeinheit vs. YAGNI / nur für aktuelle Use Cases, insbesondere bezüglich Team-Koordination?

### Takeaway
Die Spannung wird explizit benannt (Henning: "design tension", Bloch: "as small as possible but no smaller" plus "something more general"), aber die herrschende Empfehlung ist Minimalität und szenariogetriebener Entwurf; das Argument "Asymmetrie: hinzufügen geht, entfernen nicht" (Bloch, Fowler) spricht gegen spekulative Vollständigkeit. Ein Koordinationsargument *für* Domänenvollständigkeit findet sich in keiner Quelle.

### Cited Findings

**Joshua Bloch, "How to Design a Good API and Why it Matters" (Folien, OOPSLA 2006 / Google)** (Folientext gelesen)
- "Public APIs are forever - one chance to get it right"; "Once module has users, can't change API at will" — [Bloch (PDF)](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/32713.pdf)
- Anforderungen: "Often you'll get proposed solutions instead" ... "Your job is to extract true requirements" ... "Should take the form of use-cases" ... "Can be easier and more rewarding to build something more general" — [Bloch](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/32713.pdf)
- "API Should Be As Small As Possible But No Smaller" / "API should satisfy its requirements" / "When in doubt leave it out" / "You can always add, but you can never remove" — [Bloch](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/32713.pdf)
- Merkmale guter API u.a. "Sufficiently powerful to satisfy requirements", "Easy to extend" — [Bloch](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/32713.pdf)
- SPI: "Write multiple plug-ins before release" — "If you write one, it probably won't support another" (Rule of Threes nach Tracz) — [Bloch](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/32713.pdf)
- "Expect to make mistakes" ... "Expect to evolve API" — [Bloch](https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/32713.pdf)

**Henning 2007** (s.o.)
- Vollständigkeit: "An API must provide sufficient functionality for the caller to achieve its task." ... "It pays to go through a checklist of functionality during the design and ask, 'Have I missed anything?'" — [Henning 2007](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)
- Minimalität: "An API should be minimal, without imposing undue inconvenience on the caller." Gegen "kitchen sink of convenience functions"; der Entwerfer müsse "an understanding of the environment in which the API will be used" haben — [Henning 2007](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)
- Auflösung: "well-chosen fundamental operations that can easily be composed into more complex ones" — [Henning 2007](https://people.engr.tamu.edu/pcr/courses/csce431/fall19/reading/APIDesign.pdf)

**Cwalina & Abrams, "Framework Design Guidelines" – Prinzip Scenario-Driven Design** (Vorabfassung im Blog gelesen)
- "Frameworks must be designed starting from a set of usage scenarios and code samples implementing these scenarios." — [Cwalina 2005](https://learn.microsoft.com/en-us/archive/blogs/kcwalina/design-guidelines-book-the-principle-of-scenario-driven-design)
- Gegen Objektmodell-zuerst: OOD-Methoden "are optimized for the maintainability of the resulting implementation, not for the usability of the resulting APIs"; "Do not start API design with object model diagrams." — [Cwalina 2005](https://learn.microsoft.com/en-us/archive/blogs/kcwalina/design-guidelines-book-the-principle-of-scenario-driven-design)
- Aber: Framework enthält bewusst einen großen API-Umfang für "advanced scenarios", Szenarien steuern die Investition in die häufig genutzte Teilmenge — [Cwalina 2005](https://learn.microsoft.com/en-us/archive/blogs/kcwalina/design-guidelines-book-the-principle-of-scenario-driven-design)
- "The cost of fixing an unusable API without breaking changes is enormous." — [Cwalina 2005](https://learn.microsoft.com/en-us/archive/blogs/kcwalina/design-guidelines-book-the-principle-of-scenario-driven-design)

**Zimmermann et al., Pattern "Wish List" (api-patterns.org)**
- Problem: "How can an API client inform the API provider at runtime about the data it is interested in?"; Kraft: "Multiple clients with different information needs might use an API." — [api-patterns.org: Wish List](https://api-patterns.org/patterns/quality/dataTransferParsimony/WishList)

### Inferences
- Wichtige Gegenposition für die Arbeit: Cwalina/Abrams und Tulach machen Konsumentenszenarien zum Ausgangspunkt. Das ist aber nicht unbedingt ein Widerspruch zur These: Sie zielen auf *Usability* der Oberfläche (Ebene "wie fühlt sich die API an"), nicht auf den *funktionalen Umfang* relativ zur Domäne. Cwalina trennt ausdrücklich Szenario-getriebene häufige Pfade von einem breiten Framework-Umfang für fortgeschrittene Szenarien. Man kann das so lesen: Usability szenariogetrieben, Abdeckung domänengetrieben – das müsste man aber als eigene Interpretation kennzeichnen.
- Blochs "extract true requirements ... proposed solutions instead ... something more general" ist die prägnanteste Praktikerstelle gegen konsumentenzugeschnittene Schnittstellen: Konsumentenwünsche sind oft Lösungsvorschläge; der Entwerfer soll die eigentliche (allgemeinere) Anforderung herausarbeiten. Zusammen mit "When in doubt leave it out" bildet Bloch die Spannung in sich ab, ohne Koordinationsargument.
- Pattern-Sprachen wie Wish List/Response Shaping verlagern Konsumentenspezifik in die Laufzeitparametrisierung einer allgemeinen Provider-Schnittstelle – technisch eine Variante von "allgemein entwerfen, damit nicht jeder Konsument eine eigene Operation braucht", aber dort nur mit Datenparsimonie begründet.
- Das Koordinationsargument der These (konsumentenzugeschnittene Schnittstellen koppeln Arbeitspakete, weil jede neue Nutzung eine Providererweiterung erfordert) ist in dieser Literatur nicht ausformuliert. Die These ist damit eher ein eigener Beitrag, für den man Henning, Bloch und Fowler als Bausteine heranziehen kann.

### Gaps
- Keine Quelle gefunden, die YAGNI explizit gegen API-Vollständigkeit abwägt und dabei Team-Koordination nennt.
- Ken Arnold und Google AIP-Leitlinien (z.B. ressourcenorientierter Entwurf, AIP-121) könnten domänenorientiertes Modellieren als Gegenmittel zu RPC-für-jeden-Client stützen – nicht geprüft.

## Frage 3: Fowler "Public versus Published Interfaces" – was genau sagt der Text und trägt er?

### Takeaway
Der Text (2 Seiten, IEEE Software 19(2), 2002, S. 18–19) trennt Information Hiding (public/private) von der organisatorischen Veröffentlichungsgrenze (published) und hält Letztere für wichtiger. Er stützt Ebene 2 als eigene Ebene, empfiehlt aber dünne, spät veröffentlichte, additiv evolvierte Schnittstellen und sagt nichts zu Domäne vs. Konsumenten.

### Cited Findings
- Kerndefinition und Kriterium "being able to find and change the code that uses an interface" — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Ratschläge: "Don't treat interfaces as published unless they are"; "Don't publish interfaces inside a team"; "Publish as little as you can as late as you can"; "Try to make your changes additions" — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Grenze der Teamgröße: "There is a limit to how big a team you can run without some form of internal publishing, but I would err on the side of too little publishing." — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)
- Plattformen sollen Evolution unterstützen: "software is supposed to be soft and thus needs facilities that allow change." — [Fowler 2002](https://martinfowler.com/ieeeSoftware/published.pdf)

### Inferences
- Trägt für: die Trennung einer technischen (public/private) und einer organisatorischen Ebene (published, Koordination über Team-/Organisationsgrenzen) – nahe an (1) vs. (2), und als explizite Aussage, dass Information Hiding die Koordinationsfrage nicht erschöpft.
- Trägt nicht für: den Schluss, dass (2) domänenorientierten Entwurf erfordert. Fowler löst (2) über Minimierung der veröffentlichten Fläche und Ownership-Modelle (weak/collective ownership), also über *Vermeidung* der Veröffentlichungsgrenze, nicht über deren domänenvollständige Gestaltung. Sein "Keep these interfaces as thin as you can" steht in direkter Spannung zur These und kann als Beleg für die YAGNI-Seite zitiert werden.

### Gaps
- Keine.

## Bewertung je Quelle

| Quelle | Urteil | Begründung |
|---|---|---|
| Fowler, Public vs. Published Interfaces (2002) | teilweise | Explizite Zwei-Ebenen-Trennung public/private vs. published, organisatorisch begründet und als wichtiger eingestuft; aber keine Verbindung zu Domänenorientierung, empfiehlt dünne Schnittstellen (eher YAGNI-Seite). |
| Henning, API Design Matters (2007) | teilweise (nächste Fundstelle zur Spannung) | Benennt explizit die "design tension" zwischen allgemeinem, policy-freiem und kontextspezifischem, policy-reichem Entwurf; Begründung Usability/Kontextwissen, nicht Evolution/Koordination. |
| Bloch, How to Design a Good API (2006) | teilweise | "extract true requirements ... something more general" vs. "When in doubt leave it out"; Spannung implizit, "Public APIs are forever"; keine Ebenentrennung, keine Team-Koordination. |
| Hyrum's Law | teilweise (nur Ebene-2-Existenz) | Zeigt, dass der Vertrag allein über Zeit nicht entkoppelt; sagt nichts über Domäne vs. Konsumenten. |
| Hickey, Spec-ulation (2016) | teilweise | Akkretion/"require less, provide more" als Bedingung unabhängiger Evolution; Providersicht, keine Domänenbegründung; Zitate nur über Werkzeug-Extraktion verifiziert. |
| Tulach, Practical API Design / NetBeans-Wiki | teilweise bis nicht passend | Betont getrennte Teams mit eigenen Zeitplänen und kompatible Evolution (Ebene 2), aber use-case-getriebener Entwurf; Buchtext nicht eingesehen. |
| Cwalina & Abrams, Framework Design Guidelines | nicht passend (Gegenposition) | Explizit szenariogetrieben, gegen Objektmodell-zuerst; nützlich als zu adressierende Gegenposition (Usability vs. Abdeckung). |
| Zimmermann et al., Patterns for API Design (Wish List) | nicht passend | Konsumentenspezifik per Laufzeitparameter; Begründung Datenparsimonie, keine Evolutions-/Domänendiskussion gefunden. |
| SemVer, Google AIPs, Stripe/Microsoft-Guidelines, Ken Arnold | nicht geprüft | Toolbudget; vermutlich nur Kompatibilitätsregeln (Ebene 1 über Zeit). |

Fazit: Keine Quelle ist "gut passend". Die Zwei-Ebenen-These mit der Bedingung "domänenorientiert statt konsumentenzugeschnitten" scheint in der API-Design-Praktikerliteratur nicht explizit formuliert zu sein. Am besten zitierbar als Bausteine: Fowler (Ebene 2 existiert getrennt von Information Hiding), Henning (Spannung allgemein/policy-free vs. kontextspezifisch), Bloch (wahre Anforderung statt Lösungsvorschlag der Konsumenten vs. "leave it out"). Gegenpositionen: Cwalina/Abrams (Szenarien zuerst), Fowler ("thin", "late").
