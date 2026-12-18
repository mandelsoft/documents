# Der Begriff der Komponente

## Zusammenfassung

Der Begriff der Komponente ist in der Softwareentwicklung hoffnungslos überladen. Er bezeichnet Module, Bausteine, Subsysteme oder ganze Systeme und wechselt dabei unbemerkt zwischen Typ und Instanz. Dieser Artikel zeigt, dass die gängigen Bezeichnungen keine grundsätzlich verschiedenen Konzepte sind, sondern lediglich die Granularität beschreiben, in der eine Komponente betrachtet wird, wie sie in ein System eingebettet wird oder auf welche ihrer Eigenschaften sie den Fokus legen. Gemeinsam ist allen Ebenen die Definition als möglichst eng umrissene Funktionalität. Aus dieser Definition folgt ein Grundsatz für den Schnitt von Komponenten – klare Abgrenzung und geringere Kopplung als innere Kohäsion –, der sich von gängigen, eher zielorientierten Kriterien wie unabhängiger Deploybarkeit oder Team-Zuordnung unterscheidet. Auch die klassischen Definitionen von Modul und Komponente, etwa von Parnas oder Szyperski, lassen sich in dieses Begriffsverständnis ohne Widerspruch einordnen.

Um die Interpretationsebene eindeutig benennen zu können, unterscheidet der Artikel zwischen Komponente (Typ-Ebene) und Komponentenversion (Instanzebene), wobei die Instanzebene immer relativ zur betrachteten Umgebung ist. Schliesslich trennt das Komponentenmodell die Funktionalität einer Komponente vom Umgang mit ihr: Die Komponentenversion wird zum Behälter mit einer eigenen Schnittstelle, und Eigenschaften wie separate Auslieferung oder der technische Vorgang des Austauschs gehören zum Modell, nicht zur Komponente selbst.

## Allgemeine Verwendung

Der Begriff Komponente wird in vielen Zusammenhängen und Bereichen verwendet:

- Informatik / Softwareentwicklung: wiederverwendbare Softwarebausteine mit klaren Schnittstellen (komponentenbasierte Entwicklung, UI-Komponenten in React/Angular, Hardwarekomponenten wie CPU oder RAM)
- Technik / Maschinenbau / Elektronik: Bauteile und Baugruppen (z. B. Widerstände, Kondensatoren, Fahrzeugkomponenten)
- Mathematik / Physik: Komponenten eines Vektors (z. B. x-, y-, z-Anteil), Zusammenhangskomponenten in der Graphentheorie, Kraftkomponenten
- Chemie: Bestandteile eines Gemischs oder Stoffsystems (z. B. Zweikomponentenkleber, Mehrkomponentensysteme)
- Statistik: z. B. Hauptkomponentenanalyse (PCA), Komponenten einer Zeitreihe (Trend, Saison, Rest)
- Medizin / Pharmazie: Blutkomponenten (Erythrozyten, Plasma), Wirkstoffkomponenten von Impfstoffen
- Wirtschaft / Logistik: Teile in Stücklisten und Lieferketten, Komponentenzulieferer
- Linguistik: Bedeutungskomponenten (Seme) in der Semantik
- Musik / Kunst: Elemente einer Komposition (Melodie, Harmonie, Rhythmus)
- Psychologie / Soziologie: Komponenten von Einstellungen (kognitiv, affektiv, verhaltensbezogen)


Eine Komponente (lat. componere = zusammensetzen) bezeichnet dabei allgemein einen Bestandteil eines grösseren Ganzen.
Wir wollen hier einen Blick auf die Komponente im technischen Kontext werfen, insbesondere im Bereich der Softwareentwicklung.

Es ist bestimmt nicht übertrieben festzustellen, dass der Begriff Komponente selbst in diesem einen Bereich hoffnungslos überladen ist. Er wird in der System- oder Softwarearchitektur verwendet, auf ganz unterschiedlichen Ebenen, mit unterschiedlichen Perspektiven oder auch als Teil von spezifischen technischen Modellen (z. B. OSGi). Dies liegt in der allgemeinen Natur des Begriffs selbst begründet.

Gängig ist seine Verwendung im Bereich der System- und Softwarearchitektur zur Beschreibung einer bestimmten Strukturierungsebene. Hier werden drei grundlegende Ebenen unterschieden:
1. Das **Modul** (die Sicht der Softwarearchitektur)

   Ein Modul dient der Organisation, Kapselung und Wiederverwendbarkeit von Quellcode.

   - *Fokus*: Statische Struktur, Code-Organisation, Namensräume und Abhängigkeitsverwaltung.
   - *Ebene*: Softwarearchitektur.
   - *Zeitpunkt*: Compile-Time / Build-Zeit.
   - *Autonomie*: Keine; als reine Code-Struktur nur als Teil einer Komponente innerhalb eines Systems einsetzbar.
   - *Sichtbarkeit*: Bestimmt, welche Symbole (Funktionen, Typen, Klassen) exportiert oder intern gehalten werden.
   - *Beispiel*: Ein Go-Modul (go.mod) oder ein spezifisches Verzeichnis mit zusammengehörigen Funktionen, das als eine Einheit versioniert und importiert wird.


2. Die **Komponente** (die architektonische Sicht)

   Eine Komponente ist ein geschlossenes Systemelement mit einer klaren, vertraglich zugesicherten Schnittstelle (Interface/Contract), das bestimmte Verantwortlichkeiten kapselt.

   - *Fokus*: Kapselung von Verhalten und Zustand, Austauschbarkeit und Zusammensetzbarkeit (Composable Architecture).
   - *Ebene*: Systemarchitektur.
   - *Zeitpunkt*: Deployment / Laufzeit.
   - *Autonomie*: Gering bis mittel; sie funktioniert meist nur im Kontext einer übergeordneten Umgebung und besitzt keine vollständige Systeminfrastruktur für sich allein.
   - *Schnittstellen*: Kommuniziert ausschliesslich über klar definierte Interfaces (APIs, RPCs, Ports & Adapters), wodurch das Innenleben (die Implementierung) völlig verborgen bleibt.
   - *Beispiel*: Ein eigenständiger Microservice, ein CoreDNS-Plugin, ein UI-Widget oder eine logische Komponente in einem UML-Komponentendiagramm. Eine Komponente kann intern aus vielen einzelnen Modulen bestehen.


3. Das **System** (das Ganze)

   Ein System ist die höchste Ebene der Betrachtung: eine Gesamtheit von miteinander verknüpften Komponenten und Subsystemen, die zusammenwirken, um einen übergeordneten Zweck (einen Business-Value oder eine technische Gesamtaufgabe) zu erfüllen.

   - *Fokus*: Das Gesamtergebnis, die Systemgrenzen zur Umwelt (Umgebung) und das Zusammenspiel aller Teile.
   - *Ebene*: Systemarchitektur.
   - *Zeitpunkt*: Deployment / Laufzeit.
   - *Autonomie*: Vollständig autonome Einheit.
   - *Schnittstelle*: Das System definiert sich über seine eigene geschlossene Schnittstelle zur Aussenwelt.
   - *Beispiel*: Eine komplette Cloud-Plattform, ein ERP-System oder ein autonomes Fahrzeug.

Da diese Unterteilung häufig nicht ausreicht, werden drei weitere, in sich beliebig strukturierbare Ebenen eingezogen:

- Das **Paket** unterhalb eines Moduls (referenzierbare Einheit in einem Modul)

   Ein Paket ist die kleinste Gruppierungseinheit oberhalb einzelner Klassen oder Typen.

   - *Fokus*: Strukturierung eines Moduls auf Code-Ebene zur Kapselung von Programmelementen.
   - *Ebene*: Softwarearchitektur.
   - *Zeitpunkt*: Compile-Time / Build-Zeit.
   - *Autonomie*: Keine; direkt an das Modul gekoppelt.


- Die **Subkomponente** unterhalb einer Komponente (eine strukturierte Komponente)

   Analog zur Komponente, aber als feingranularer Baustein innerhalb einer Komponente.

   - *Fokus*: Funktionale Dekomposition einer Komponente (White-Box-Sicht).
   - *Ebene*: Innere Struktur einer Komponente.
   - *Zeitpunkt*: Wie die umgebende Komponente.
   - *Autonomie*: An die umgebende Komponente gekoppelt.


- Das **Subsystem** zwischen Komponente und Gesamtsystem (das Teilsystem)

   Ein Subsystem ist ein abgegrenzter Teilbereich eines grösseren Systems, der selbst wie ein eigenständiges System aufgebaut ist (aus mehreren Komponenten und Modulen besteht), aber eine spezifische, untergeordnete Gesamtfunktion für das Hauptsystem erfüllt.

   - *Fokus*: Funktionale Dekomposition und Verantwortungsbereich (Domain Bounding).
   - *Ebene*: Grobstruktur innerhalb eines Systems.
   - *Zeitpunkt*: Deployment / Laufzeit.
   - *Autonomie*: Höher als bei einer einzelnen Komponente; ein Subsystem kapselt oft eine eigene Domäne oder Schicht und hat eine eigene interne Architektur.
   - *Beispiel*: Das gesamte Zahlungsverkehrssubsystem innerhalb einer E-Commerce-Plattform (bestehend aus Komponenten für Kreditkartenprüfung, PayPal-Integration und Rechnungslegung).


Die Trennung zwischen den verschiedenen Architekturebenen ist relativ unscharf und oft lediglich durch technische Beschränkungen gegeben.
So ist z. B. in Go ein Modul die einzige versionierbare und als solche referenzierbare Einheit. Es ist in Pakete unterteilt, die im Rahmen der referenzierten Modulversion andere Pakete referenzieren. Auf Systemebene ist es eine Frage der Perspektive, ob ein Element als Subsystem oder doch eher als Komponente eines Systems betrachtet wird.

Die Einordnung einer bestimmten Funktionalität hängt also entweder an ihrer technischen Repräsentation oder ist eine Frage der Perspektive. Es gibt keine starren physischen Wände zwischen Modul, Subkomponente, Komponente, Subsystem und System. Es handelt sich um ein skalierbares Abstraktionsmodell, das sich grob an bestimmten Rollen orientiert:

- Modul: Die technische Code-Einheit (Dateien, Verzeichnisse, Namespaces).
- Komponente: Die funktionale Bausteineinheit (Schnittstelle + beliebige innere Realisierung).
- Subsystem: Eine grosse Komponente, die einen ganzen Fach- oder Schichtenbereich als eigenständiges Teilsystem kapselt.
- System: Das übergeordnete Gefüge aus all dem.

Je gröber die Betrachtung, desto eher wird aus einem komplexen Subsystem wieder eine einfache Komponente – und je feiner, desto eher wird aus einer vermeintlichen "Komponente" ein ganzes Subsystem mit eigener innerer Struktur.

Hinzu kommt, dass letztlich alle Ebenen die Grundbedeutung einer Komponente widerspiegeln. Den Begriff nur für eine Ebene zu verwenden, ist daher eher praktisch als durch intrinsische Eigenschaften begründet.

Was also macht eine Komponente aus? Und wie ist sie aufgebaut?

## Eigenschaften von Komponenten

### Kernaspekte

Um uns dem Begriff der Komponente zu nähern, beginnen wir mit seiner ursprünglichen Wortbedeutung: Teil eines Ganzen.
Als solcher erhält der Begriff eine spezifische Bedeutung im Kontext des Gesamtzusammenhangs. In einer technischen Umgebung bedeutet das eine bestimmte Funktionalität. Als Teil eines Ganzen ist in der physischen Welt allerdings meist ein konkretes Objekt gemeint. Damit gerät der Begriff in das unvermeidliche Dilemma zwischen Typ (oder Klasse) und Instanz. Er kann also die rein abstrakte Funktionalität beschreiben, ohne eine bestimmte Implementierung zu meinen, oder eine bestimmte Implementierung, die in einem Gesamtsystem verwendet wird. Das wird z. B. im Go-Modulsystem deutlich: Hier sind Module versionsbehaftete Struktureinheiten. Bei der Verwendung wird aber immer eine konkrete Version des Moduls referenziert. Die Interpretationsebene hängt also implizit am Bedeutungszusammenhang; dieser kann eindeutig sein, muss es aber nicht. Typisch ist auch eine hybride Verwendung, bei der der Begriff verwendet wird, um über den Typ eine bestimmte Instanz zu benennen.

Erschwert wird eine eindeutige Benennung der Interpretationsebene noch durch die Verwendung des Typs zur Charakterisierung oder Klassifikation der Komponente. Im UML-Komponentendiagramm wird z. B. zwischen «subsystem», «service», «executable» oder «library» unterschieden. Diese Information kann dann von einem Generator verwendet werden, um verschiedene Umsetzungen zu erzeugen. Das macht die genaue sprachliche Benennung der jeweils gemeinten Bedeutung extrem schwierig.

Da sich diese weitere Interpretation des Begriffs Komponententyp im Wesentlichen auf konkrete Komponentenmodelle bezieht und ein Attribut darstellt, können wir sie bei der Betrachtung einer allgemeinen Komponente aussen vor lassen.

Halten wir fest: Es muss also zwischen Typ- und Instanzebene unterschieden werden. Um den Begriff möglichst unabhängig davon zu definieren, wählen wir die Definition so, dass sie möglichst auf beiden Ebenen gültig ist.

> Eine **Komponente** repräsentiert eine möglichst eng umrissene Funktionalität.

Sie beschreibt, enthält oder implementiert also eine solche Funktionalität. Auf Typ-Ebene ist damit immer die allgemeine Rolle oder abstrakte Funktionalität gemeint, die die Komponente in einem Gesamtsystem einnimmt oder einnehmen kann. Die Interpretation als Instanz beschreibt immer eine Version der Komponente.


> Eine **Komponentenversion** beschreibt eine bestimmte Implementierung der durch die Komponente repräsentierten Funktionalität und ihre Schnittstellen, sowohl die bereitgestellte (Provided Interface) als auch die geforderte Schnittstelle (Required Interface).

Die abstrakte Funktionalität, beschrieben durch die Komponente (Typ), erlaubt höchstens qualitative Aussagen über die Schnittstelle. Eine konkrete Schnittstellenbeschreibung ist nur im Rahmen einer Version möglich, da sich sowohl die Aussenansicht als auch die Anforderungen von Version zu Version unterscheiden können. Das ist der Grundgedanke der *semantischen Versionierung* (Semantic Versioning). Damit gehören auch die konkreten (oder technischen) Abhängigkeiten allein zur Version.

Eine Komponentenversion beschreibt also eine konkrete Instanz einer Komponente. Damit können wir die verschiedenen Bedeutungen des Begriffs eindeutig benennen:
- *Komponententyp*: Die Klassifikation einer Komponente in einem gegebenen Klassifikationsschema. Gemeint ist ein Typ-Attribut, nicht die Interpretation auf der Typ-Ebene; der Begriff eignet sich deshalb nicht, um diese zu bezeichnen.
- *Komponente* (Typ-Ebene): Eine Identität, die eine bestimmte abstrakte Funktionalität repräsentiert.
- *Komponentenversion* (Instanzebene): Eine bestimmte Umsetzungsversion der durch die Komponente repräsentierten Funktionalität als Träger von Schnittstellen- und Abhängigkeitsdefinitionen.

Die Instanzebene ist dabei immer relativ zur betrachteten Umgebung zu verstehen: Im Komponentenmodell ist die Komponentenversion die Instanz einer Komponente. Für eine Ausführungsumgebung ist sie dagegen selbst wieder ein Typ, der erst beim Deployment instanziiert wird.

Diese Definitionen sind unabhängig von der betrachteten Architekturebene. Die herkömmlichen Begriffe System, Komponente oder Modul sind also spezialisierte Begriffe, die stellvertretend die Granularität umschreiben, in der die Komponente in Bezug auf ein Gesamtsystem betrachtet wird. Dabei sollte auf jeder Ebene immer die Definition im Auge behalten werden, nämlich die eng umrissene Funktionalität. Dies bezieht sich aber immer ausschliesslich auf die jeweils betrachtete Ebene. Daraus ergibt sich folgender Grundsatz:

> Komponenten auf einer Ebene müssen sich klar voneinander abgrenzen und, im Vergleich zu ihrer inneren Kohäsion, eine geringere Kopplung untereinander haben.

Je feiner die Granularität, desto enger wird dabei der Fokus: Die Schnittstelle einer Komponente wird spezieller, ihre Wiederverwendbarkeit dagegen allgemeiner. Nach oben verhält es sich umgekehrt: Grössere Komponenten bieten eine umfassendere Funktionalität, sind dafür aber stärker an einen bestimmten Einsatzkontext gebunden. Ähnlich wie bei der Typkompatibilität in Programmiersprachen verhält sich die Schnittstelle also kovariant – sie verfeinert sich mit der Granularität –, die Wiederverwendbarkeit dagegen kontravariant: Sie wird in entgegengesetzter Richtung allgemeiner.

Dieser Grundsatz ist damit zugleich die allgemeine Regel zur Komponentisierung (wie unterteile ich etwas in mehrere Teile?); er gilt auf allen Ebenen. Es geht also immer darum, eine lose Kopplung (Loose Coupling) und eine hohe Kohäsion (High Cohesion) zu erreichen, damit die Architektur wartbar und testbar bleibt und Ziele wie Skalierbarkeit überhaupt erst umsetzbar werden. Der dedizierte Fokus einer durch die Komponente repräsentierten Funktionalität erlaubt eine hohe innere Kohäsion. Die Forderung, dass der Bezug zu anderen Komponenten derselben Ebene geringer ist als der innere Zusammenhang, bedeutet eine möglichst lose Kopplung, um lokale Freiheitsgrade für Änderungen zu ermöglichen, ohne dass das ganze Geflecht betroffen ist. Damit sind bereits zwei Prinzipien einer guten (Software- bzw. System-)Architektur aufgegriffen:
*Decoupling* und *Separation of Concerns*. Wird nun die identifizierte Funktionalität einer Komponente aus ihrem ursprünglichen Verwendungszusammenhang herausgehoben und verallgemeinert, kann sie einem grösseren Kreis an Anwendungsszenarien zugänglich gemacht werden. Damit wird auch dem dritten zentralen Prinzip der Softwareentwicklung Rechnung getragen, der *Abstraktion*. Diese drei Prinzipien ergeben sich also unmittelbar aus der Definition einer Komponente; die Abstraktion und damit die Wiederverwendbarkeit wird dabei ermöglicht, ist aber nicht zwingend.

### Ziele vs. Kriterien

In der Praxis werden gerne die folgenden Indikatoren als Kriterien zur Identifikation von Komponenten genannt:
1. Fachliche Kriterien (Domain-Driven Design / Fachlichkeit)
   - *Fachlicher Schnitt (Bounded Context / Domänengrenzen)*:
     Eine Komponente sollte idealerweise ein geschlossenes fachliches Konzept oder eine Subdomäne abbilden (z. B. eine Bestellverwaltung oder eine Lagerhaltung). Fachliche Änderungen an einem Thema betreffen dann im Idealfall nur genau diese eine Komponente.

   - *Verantwortlichkeit (Single Responsibility)*:
     Jede Komponente sollte genau einen klar definierten Zweck oder eine Hauptverantwortlichkeit haben („Ein Baustein sollte nur einen Grund haben, sich zu verändern“).

2. Technische und strukturelle Kriterien
   - *Hohe Kohäsion (Zusammengehörigkeit im Inneren)*:
     Alles, was logisch zusammengehört (Daten, Logik, Validierung für einen bestimmten Aspekt), sollte innerhalb derselben Komponente eingeschlossen sein.

   - *Geringe Kopplung (Loose Coupling nach aussen)*:
     Komponenten sollten so unabhängig wie möglich voneinander sein. Die Kommunikation darf nur über explizit definierte Schnittstellen (bereitgestellte und geforderte Interfaces) erfolgen. Interne Details müssen strikt verborgen bleiben (Black-Box-Prinzip).

   - *Austauschbarkeit und Unabhängigkeit*:
     Es muss möglich sein, die interne Implementierung einer Komponente komplett neu zu schreiben oder eine Komponente durch eine andere (mit gleichem Interface) zu ersetzen, ohne dass das restliche System dadurch beeinträchtigt wird.

3. Lebenszyklus- und Betriebskriterien (Deployment und Skalierung)
   - *Unabhängige Deploybarkeit*:
     Kann (und sollte) die Komponente unabhängig von anderen Teilen des Systems gebaut, getestet und ausgerollt werden? (Ein zentrales Kriterium beim Übergang zu Microservices oder modularen Monolithen.)

   - *Skalierbarkeit und Zustand*:
     Lässt sich die Komponente bei hoher Last separat horizontal skalieren? (Zustandslose Komponenten sind hierfür deutlich einfacher zu handhaben als zustandsbehaftete.)

   - *Fehlertoleranz (Isolation of Failures)*:
     Fällt eine Komponente aus, sollte sie im Idealfall nicht das Gesamtsystem mitreissen (Fehlerkapselung, z. B. durch Circuit Breaker).

4. Organisatorische Kriterien (Conway’s Law)
   - *Team-Verantwortung (Single-Team Ownership)*:
     Eine Komponente sollte klar einem Team zugeordnet werden können. Conway’s Law besagt, dass die Architektur eines Systems oft der Kommunikationsstruktur der Organisation entspricht: Wenn ein Team allein für eine Komponente verantwortlich ist, minimiert das Schnittstellenprobleme und Kommunikationsaufwand.

Kohäsion, Kopplung und eine klare Verantwortlichkeit fallen dabei mit den oben genannten Prinzipien zusammen; unabhängige Deploybarkeit, Skalierbarkeit, Fehlertoleranz oder Team-Zuordnung beschreiben dagegen Ziele. In dieser Aufzählung kommen also viele Kriterien, oder besser Indikatoren, vor, die mehr den Zielen entsprechen, die mit der Trennung von Komponenten erreicht werden sollen. Solche Kriterien sind allerdings nur bedingt zur Definition einer Komponente geeignet, denn sie führen nicht unbedingt zu einem guten Schnitt von Komponenten, während die vorher genannten Prinzipien immer zu einer sinnvollen Komponentenbildung führen, die dann die anderen Kriterien umsetzbar macht. Umsetzbar soll hier bedeuten, dass die Strukturierung sie ermöglicht und ihnen nicht widerspricht, sie in einem konkreten Kontext aber nicht vorhanden sein müssen. So sind Komponenten z. B. eine sinnvolle Sollbruchstelle zur Team-Zuordnung, können aber auch durch ein einzelnes Team entwickelt werden. Ähnliches gilt für die Austauschbarkeit: Ob sie ein angestrebtes Ziel oder in einem Kontext Wirklichkeit ist und ob ein Austausch im laufenden System unterstützt wird, hängt von den Gegebenheiten und der konkreten Implementierung ab; für den Schnitt der Komponenten spielt sie nur eine untergeordnete Rolle.

Bei der Einbeziehung von Zielen (z. B. dynamische Austauschbarkeit) in den Komponentenbegriff wird seine Bedeutung um Aspekte der Einbettung einer Komponente in eine (vor allem technische) Umgebung erweitert, ohne dass ihre Rolle als Strukturierungselement davon betroffen wäre. Das führt direkt zum Komponentenbegriff in expliziten Komponentenmodellen und damit zum Umgang mit Komponenten.

### Die Komponente als Behälter

Schauen wir uns jetzt den Bereich der Softwareentwicklung etwas genauer an.
Hier gibt es neben dem abstrakten Komponentenbegriff auch noch rein technische Komponentenmodelle auf Code-Ebene. Ein Beispiel ist OSGi. Es beschreibt *Bundles* als nachladbare Komponenten (Module) in einer Java-VM-Umgebung. Ein Bundle bündelt eine Menge von Klassen und beschreibt Abhängigkeiten (mit Versionsbereichen), entspricht also im Prinzip einem Modul. Als solches hat es einen Namen, also den Namen der Komponente (als Typ), und eine Version (es enthält Implementierungen und ist somit eine Komponente, interpretiert als Instanz). Das Abhängigkeitsmodell agiert auf Paketebene mit API-Versionen, die unabhängig von den Bundle-Versionen sind. Aus dieser Sicht ist das Bundle eher eine Komponentenversion, und die Pakete übernehmen die Rolle der Module. Je nach Blickwinkel lässt sich ein Bundle also als Modul oder als Komponentenversion einordnen – ein weiteres Beispiel für die Mehrdeutigkeit des Begriffs.

Entscheidend ist hier aber nicht die eindeutige Begriffseinordnung (auf Basis der ursprünglichen Definitionen), sondern eine weitere Eigenschaft einer Komponente. In OSGi hat das Bundle einen Lebenszyklus, der von der umgebenden Infrastruktur verwaltet wird: Es kann installiert, aufgelöst, gestartet, gestoppt und wieder deinstalliert werden. Das heisst, der Begriff der Komponente bildet einen Rahmen mit einer eigenen Schnittstelle. Diese Schnittstelle ist für alle Komponenten gleich; sie wird durch ihre Einbettung in eine Infrastruktur definiert und ist komplett von der funktionalen Rolle der Komponente entkoppelt.

Dies ist eine wesentliche Eigenschaft technischer Komponenten. Man kann mit Komponenten (oder genauer Komponentenversionen) auf eine Art und Weise umgehen, die nichts mit der durch sie repräsentierten oder implementierten Funktionalität zu tun hat. Dieser Umgang wird durch eine Schnittstelle beschrieben, die nicht die einzelne Komponente festlegt, sondern das Komponentenmodell; jede Komponente (als Typ/Klasse) trägt sie für alle ihre Versionen. Damit haben wir auch einen Namen für diese gemeinsame Rolle: Komponente. Jede Instanz (also Komponentenversion) bietet diese Schnittstelle ihrer Verwaltungsumgebung an. Diese Umgebung repräsentiert die durch ein spezielles Komponentenmodell vorgegebene Infrastruktur.

Für OSGi (als Laufzeitmodell) ist dies die OSGi-Runtime, die in der Lage ist, den Lebenszyklus eines Bundles zu verwalten und zu steuern. Ein Komponentenmodell muss sich aber nicht zwingend auf ein Laufzeitmodell beschränken. Es kann sich z. B. auch um ein reines Beschreibungsmodell für Softwareartefakte handeln, wie OCM (Open Component Model). Auch hier beschreibt das Modell Komponenten und Komponentenversionen (im Prinzip auf jeder Granularitätsebene, da Komponentenversionen andere Komponentenversionen enthalten können – technisch als Aggregation über Referenzen, nicht als Abhängigkeiten), allerdings nicht mit der Absicht, sie auszuführen. Ziel ist vielmehr, Gruppen von technischen Artefakten (z. B., um im Beispiel zu bleiben, OSGi-Bundles oder Container-Images, Executables, Installer, Dokumentation), die im Sinne der Komponentendefinition in engem inhaltlichem Zusammenhang stehen, zu beschreiben und technisch zwischen verschiedenen Umgebungen transportieren zu können.

> Ein **Komponentenmodell** ist ein Rahmenwerk, dessen Elemente Komponenten und Komponentenversionen sind. Es regelt den Umgang mit Komponentenversionen auf einer Ebene ausserhalb der durch die Komponenten repräsentierten Funktionalitäten.

Das Komponentenmodell legt also fest, wie der Inhalt einer Komponentenversion, unabhängig von der durch die Komponente beschriebenen Funktionalität, zu interpretieren ist und wie mit Versionen umgegangen werden kann.

> Eine Komponente in einem Komponentenmodell dient als Klasse für alle Komponentenversionen und beschreibt die Möglichkeiten zum Umgang mit ihnen. Eine Komponentenversion dient als **Behälter** für eine Umsetzung der durch die Komponente beschriebenen Funktionalität, der über eine eigene, einzig durch das Komponentenmodell definierte Schnittstelle verfügt.

Eine Komponente (im Rahmen eines Komponentenmodells) repräsentiert also nicht nur eine bestimmte Funktionalität, die nach einem Deployment ausgeführt werden kann, sondern auch eine Schnittstelle, die beschreibt, wie ein Verwender Komponentenversionen verwalten kann. Dabei muss die Ausführung der Komponentenfunktionalität nicht im Mittelpunkt stehen oder überhaupt notwendig sein. Komponentenmodelle können sich auch auf Phasen im Lebenszyklus einer Komponente ausserhalb einer Ausführungsumgebung beziehen, wie z. B. OCM auf Beschreibung (einschliesslich Stückliste) und Transport.

Diese Definitionen erlauben nun eine klare Trennung der Funktionalität vom Umgang mit ihr. Eigenschaften, die gerne bestimmten Komponentenbegriffen zugeschrieben werden, etwa
- dass sie separat geliefert werden können oder
- dass sie separat zur Laufzeit ersetzt werden können,

sind eher Eigenschaften des Komponentenmodells, nicht aber der Komponente selbst, die eine Funktionalität beschreibt. Allerdings muss eine Komponentenversion u. U. gewisse Voraussetzungen erfüllen, um derartige Eigenschaften zu ermöglichen. Diese sind aber typischerweise bereits durch die Definition des Versionsbegriffs abgedeckt. Sie schliesst z. B. eine Spezifikation der Schnittstelle ein. Durch Verwendung einer semantischen Versionierung an dieser Stelle kann die Kompatibilität bei einem Austausch zumindest formal zugesichert werden. Die prinzipielle Austauschbarkeit ergibt sich damit bereits aus der Definition von Komponente und Komponentenversion; ob und wie ein Austausch tatsächlich erfolgen kann, etwa zur Laufzeit, regelt das Komponentenmodell.

Auch die Art und Weise, wie die Verwendung (der Funktionalität) einer Komponente technisch aussieht, hängt am umgebenden Komponentenmodell und nicht am Begriff der Komponente selbst.
Ein Beispiel sind die Beschreibungen von Compile-Time-Abhängigkeiten über Modullokationen und Versionen in Go, die durch die Compiler-Umgebung auf Netzwerk- oder Dateisystemadressen und Zugriffsprotokolle (z. B. HTTP(S)) abgebildet werden.

Bei den drei genannten Komponentenmodellen sehen Verwendung und Umgang mit Komponenten ganz unterschiedlich aus:

| Aspekt               | Go-Modulsystem                       | OCM                                                                      | OSGi                                                      |
|----------------------|--------------------------------------|--------------------------------------------------------------------------|-----------------------------------------------------------|
| Format               | Quelldateien in Repositories         | Komponentendeskriptor und Artefakte (Blobs) in Repositories              | JAR-Dateien (Bundles)                                     |
| Abhängigkeiten       | Beschrieben im Deskriptor (`go.mod`) | Artefaktspezifisch, als separate Artefakte oder als Teil der Artefakte   | Beschrieben im Deskriptor (`MANIFEST.MF`), auf Paketebene |
| Verwendungszeitpunkt | Compile-Time                         | Auslieferung (Transport) und Installation                                | Runtime                                                   |
| Verwendungskontext   | Komposition von Programmen           | Bereitstellung von Artefakten zur Installation in Zielumgebungen         | Einbinden zur Ausführung in einer Java-VM                 |

Der hier definierte Komponentenbegriff bleibt davon jedoch unberührt: In allen drei Modellen repräsentiert eine Komponente eine eng umrissene Funktionalität, und eine Komponentenversion dient als Behälter für deren Umsetzung.

Andere Eigenschaften, wie z. B. die Wiederverwendbarkeit, liegen bereits in der Definition begründet. Sie sind jedoch nicht zwingend, da eine Komponente so speziell sein kann, dass sie nur in einem bestimmten Systemkontext einsetzbar ist. Das nimmt ihr aber nicht die Eigenschaft, eine Komponente zu sein.

Es zeigt sich, dass dies durchaus nicht nur für Softwarekomponenten gilt, sondern auch für Hardwarekomponenten, also auch für den technischen Bereich der Informatik. Module oder Subsysteme, wie ganze Computer, müssen nicht nur über ihre Schnittstellen verdrahtet, sondern auch über Logistikprozesse beschafft und in technische Umgebungen, wie Racks oder bestimmte Topologien, eingepasst werden. Solche Umgebungen sind in gewisser Weise mit dem beschriebenen Komponentenmodell vergleichbar.

## Einordnung der traditionellen Begriffe

Die eingangs beschriebene Verwendung von Modul und Komponente geht auf einige klassische Definitionen zurück. Im Folgenden soll gezeigt werden, dass sie dem hier beschriebenen Komponentenbegriff nicht widersprechen, sondern jeweils einen bestimmten Aspekt betonen oder Eigenschaften eines bestimmten Komponentenmodells in die Definition aufnehmen.

### Zusammenfassung des Komponentenbegriffs

Als Massstab dafür fassen wir den hier entwickelten Komponentenbegriff in vier Kernaspekten zusammen:

1. **Eng umrissene Funktionalität**: Eine Komponente ist ein Teil eines Ganzen, der eine möglichst eng umrissene Funktionalität repräsentiert, und zwar auf jeder Ebene. Je enger der Fokus, desto allgemeiner ist sie wiederverwendbar.
2. **Komponente und Komponentenversion**: Die Komponente steht auf der Typ-Ebene für die abstrakte Funktionalität. Die Komponentenversion ist eine konkrete Umsetzung mit bereitgestellten und geforderten Schnittstellen und damit Träger der Abhängigkeiten.
3. **Grundsatz der Komponentisierung**: Komponenten einer Ebene grenzen sich klar ab und sind untereinander schwächer gekoppelt als in sich. Daraus folgen Kapselung und Trennung der Zuständigkeiten. Die Abstraktion, also das Herauslösen der Funktionalität aus ihrem ursprünglichen Verwendungszusammenhang, verallgemeinert die Wiederverwendbarkeit weiter, ist aber nicht zwingend.
4. **Komponentenmodell**: Der Umgang mit Komponentenversionen gehört zum Komponentenmodell, also Format, Auslieferung, Transport, Bindung und Austausch. Die Komponentenversion ist dort ein Behälter.

Vor diesem Hintergrund betrachten wir nun die klassischen Begriffe der Reihe nach: zwei Modulbegriffe, den von Parnas als Einheit des Entwurfs und den technischen der Programmiersprachen und Build-Systeme, sowie drei Komponentenbegriffe, nämlich die von McIlroy und Szyperski und den der UML. Für jeden werden zunächst die Kernpunkte seiner Definition aufgezählt und anschliessend den Kernaspekten zugeordnet. Eine Übersicht am Ende des Abschnitts fasst zusammen, aus welchem Kernaspekt die einzelnen Eigenschaften folgen.

### Modul nach Parnas (1972)

- Ein Modul ist eine Zuständigkeit („a responsibility assignment rather than a subprogram“) und damit an kein bestimmtes Sprachkonstrukt gebunden.
- Jedes Modul verbirgt eine schwierige oder sich voraussichtlich ändernde Entwurfsentscheidung (Geheimnisprinzip, Information Hiding).
- Seine Schnittstelle verrät möglichst wenig über das Innere.
- Zerlegt wird nach Entwurfsentscheidungen, nicht nach Verarbeitungsschritten.
- Abhängigkeiten beschreibt er als eigene Relation („uses“ bzw. „depends upon“), oft nur auf einen Teil eines anderen Moduls bezogen; eine Hierarchie ist erwünscht, aber unabhängig von einer sauberen Zerlegung.
- Nutzen: getrennte Entwicklung, Änderbarkeit und Verständlichkeit.

Das Geheimnisprinzip ist der oben formulierte Grundsatz, betrachtet unter dem Gesichtspunkt der Änderbarkeit: Was sich gemeinsam ändert, gehört zusammen (hohe innere Kohäsion), und was nach aussen sichtbar ist, legt möglichst wenig fest (geringe Kopplung). Die verborgene Entwurfsentscheidung entspricht der eng umrissenen Funktionalität, die das Modul repräsentiert. Dass Parnas das Modul zugleich als Arbeitspaket versteht, passt zur Unterscheidung von Kriterien und Zielen: Die Zuordnung zu einem Team folgt aus dem Schnitt, begründet ihn aber nicht.

### Modul als Sprach- oder Build-Einheit (z. B. Modula-2, Go, Java)

- Ein Modul ist eine technische Code-Einheit mit eigenem Namen.
- Es trennt exportierte von internen Symbolen (Sichtbarkeit).
- Es deklariert Abhängigkeiten zu anderen Modulen, in Go zusätzlich mit Versionen.
- Gebunden wird zur Compile- oder Build-Zeit.

Hier kommt zum Modul ein Komponentenmodell hinzu, das festlegt, wie Module referenziert, aufgelöst und gebunden werden. Ein solches Modul ist damit eine Komponente auf Code-Ebene im Rahmen dieses Modells; die referenzierte Modulversion ist die Komponentenversion.

### Komponente nach McIlroy (1968)

- Softwarebausteine nach dem Vorbild industriell gefertigter Bauteile („Mass Produced Software Components“)
- angeboten in Katalogen als Familien von Routinen
- abgestuft bzw. parametrisierbar nach Genauigkeit, Robustheit, Allgemeinheit und Zeit-/Platzverhalten
- Ziel: Wiederverwendung statt Neuentwicklung

Im Vordergrund steht die Wiederverwendung. Im hier beschriebenen Sinne ist die Wiederverwendbarkeit eine mögliche Folge des engen funktionalen Fokus und der Abstraktion, aber nicht zwingend: Eine Komponente kann auch eine spezielle Kapselung für einen bestimmten Kontext sein, ohne dass sich daraus ein Widerspruch zum Komponentenbegriff ergibt.

### Komponente nach Szyperski (1998)

- Eine Komponente ist eine Kompositionseinheit.
- Ihre Schnittstellen sind vertraglich spezifiziert, sowohl in Richtung des Inneren (bereitgestellt) als auch nach aussen (gefordert).
- Sie hat ausschliesslich explizite Kontextabhängigkeiten.
- Sie ist unabhängig auslieferbar (deploybar).
- Sie kann von Dritten komponiert werden.

Im Wortlaut: „A software component is a unit of composition with contractually specified interfaces and explicit context dependencies only. A software component can be deployed independently and is subject to composition by third parties.“ Der erste Punkt, die Kompositionseinheit, ist die Komponente als Teil eines Ganzen, betrachtet aus der Richtung der Zusammensetzung; dass sie sich als Einheit zusammensetzen lässt, folgt aus ihrer klaren Abgrenzung. Der zweite und dritte Punkt beschreiben die Komponentenversion als Träger der bereitgestellten und geforderten Schnittstellen. Dass die Kontextabhängigkeiten explizit sind, unterscheidet die Komponente dabei nicht grundsätzlich vom Modul, denn Abhängigkeiten beschreibt schon Parnas als eigene Relation, und auch Modulsysteme deklarieren sie. Ob dabei eine bestimmte andere Einheit festgelegt wird oder nur eine Schnittstelle, die verschiedene Einheiten bereitstellen können, ist eine Frage der Bindung und damit des Komponentenmodells: In OSGi wird z. B. nur das benötigte Paket benannt, nicht das Bundle, das es bereitstellt. Die letzten beiden Punkte betreffen vor allem den Umgang mit der Komponente: Die unabhängige Auslieferung gehört ganz zum Komponentenmodell, die Komposition durch Dritte setzt dagegen zunächst nur voraus, dass die Komponente allein über ihre Schnittstellen nutzbar ist; erst die späte Bindung gehört wieder zum Modell. Zusammen kennzeichnen sie eine Klasse von Komponentenmodellen, in denen die Komponentenversion als Behälter separat ausgeliefert und spät gebunden wird.

Die Deploybarkeit bezieht Szyperski dabei auf die Ausführungsumgebung, also auf den Schritt zu einem laufenden System. Der Begriff lässt sich aber auch auf allgemeinere Zielumgebungen beziehen. In OCM etwa bedeutet das Deployment einer Komponentenversion ihre Übernahme in ein Ziel-Repository, aus dem heraus sie erst später installiert wird. Die Zielumgebung ist hier eine Verwaltungsumgebung, und das Deployment findet auf einer übergeordneten Ebene statt, vor jeder Ausführung. Das ist kein Widerspruch zu Szyperski, sondern eine Verallgemeinerung: Welche Zielumgebung gemeint ist, legt das Komponentenmodell fest; die Ausführungsumgebung ist nur eine davon. Deployment heisst dabei allgemein die Übernahme in eine Zielumgebung; erst in einer Ausführungsumgebung ist damit eine Instanziierung verbunden.

An anderer Stelle bezeichnet Szyperski Komponenten zudem als binäre Einheiten. Streng genommen wären danach etwa Go-Module, die als Quellcode verwendet werden, keine Komponenten. Auch das ist aber eine Annahme über die Einbettung, und „binär“ darf dabei nicht zu eng verstanden werden: Gemeint ist die Form, die die jeweilige Zielumgebung ohne weiteren Herstellungsschritt verarbeiten kann. Für eine Ausführungsumgebung ist das ein Binärformat, für den Build mit der Go-Toolchain dagegen der Quellcode, und bei interpretierten Sprachen ist der Quellcode sogar die Auslieferungsform für die Ausführung. Welches Format gilt, legt das Komponentenmodell fest (vgl. die Zeile „Format“ in der Tabelle der Komponentenmodelle im Abschnitt „Die Komponente als Behälter“). Auch die Kapselung hängt nicht am Binärformat: Das Geheimnisprinzip verlangt, dass nur die Schnittstelle verwendet wird, nicht, dass das Innere unzugänglich ist. Ein Binärformat erzwingt die Kapselung technisch, begründet sie aber nicht.

### Komponente in UML (UML 2)

- Eine Komponente ist ein modularer Teil eines Systems.
- Sie kapselt ihren Inhalt.
- Sie bietet Schnittstellen an und benötigt welche (Provided und Required Interfaces).
- Ihre Manifestation, ein Artefakt, ist in ihrer Umgebung ersetzbar.

Im Wortlaut: „A Component represents a modular part of a system that encapsulates its contents and whose manifestation is replaceable within its environment.“ Auch UML trennt damit zwischen der Komponente als Typ und ihrer konkreten Umsetzung, die der Komponentenversion als Behälter entspricht, und ordnet die Ersetzbarkeit dieser Umsetzung in ihrer Umgebung zu, nicht der Komponente selbst.

### Übersicht

Die beschriebenen Eigenschaften der traditionellen Begriffe lassen sich damit jeweils aus den Kernaspekten 1 bis 3 ableiten oder dem Komponentenmodell (4) zuordnen:

| Eigenschaft | Begriff | folgt aus |
|---|---|---|
| Zerlegung nach Entwurfsentscheidungen | Modul (Parnas) | 1, 3: Funktionalität mit hoher innerer Kohäsion |
| Geheimnisprinzip, Schnittstelle verrät wenig | Modul (Parnas) | 3: geringe Kopplung, Kapselung |
| Abhängigkeiten als eigene Relation | Modul (Parnas), Modul (Sprache, Build-System) | 2: geforderte Schnittstellen der Komponentenversion |
| Arbeitspaket, getrennte Entwicklung | Modul (Parnas) | Ziel, ermöglicht durch 3 |
| Sichtbarkeit exportierter Symbole | Modul (Sprache, Build-System) | 2, 3: bereitgestellte Schnittstelle, Kapselung |
| Versionen | Modul (Sprache, Build-System), z. B. Go | 2: Komponentenversion |
| Bindung zur Compile- oder Build-Zeit | Modul (Sprache, Build-System) | 4 |
| Wiederverwendung | McIlroy | 1: enger funktionaler Fokus; 3: Abstraktion; möglich, aber nicht zwingend |
| Familien abgestufter Varianten | McIlroy | 2: verschiedene Umsetzungen derselben abstrakten Funktionalität |
| Kataloge | McIlroy | 2: Auswahl allein nach der Spezifikation der Komponentenversion; 4: Bereitstellung und Beschaffung |
| Kompositionseinheit | Szyperski | 1, 3: Teil eines Ganzen, klar abgegrenzt |
| vertraglich spezifizierte Schnittstellen | Szyperski | 2 |
| explizite Kontextabhängigkeiten | Szyperski | 2; die Art der Bindung: 4 |
| unabhängige Deploybarkeit, binäre Form | Szyperski | 4 |
| Komposition durch Dritte | Szyperski | 2, 3: Nutzung allein über die Schnittstelle; die späte Bindung: 4 |
| modularer Teil eines Systems | UML | 1 |
| Kapselung | UML | 3 |
| Provided und Required Interfaces | UML | 2 |
| ersetzbare Manifestation | UML | 2: prinzipielle Austauschbarkeit; tatsächlicher Austausch: 4 |

Ein Widerspruch entsteht dabei nicht. Die traditionellen Begriffe unterscheiden sich vom hier beschriebenen nicht in den Prinzipien der Zerlegung, sondern nur in drei Punkten: in der Granularität, auf die sie sich beziehen, im Fokus auf bestimmte Eigenschaften und in den Annahmen über die Einbettung, die sie in die Definition aufnehmen. Die Granularität entspricht der Ebene, auf der eine Komponente betrachtet wird, die Annahmen über die Einbettung dem Komponentenmodell. Der Fokus hebt jeweils Eigenschaften hervor, die sich aus der allgemeinen Definition ergeben oder durch sie ermöglicht werden: die Änderbarkeit bei Parnas, die Sichtbarkeit beim Modul als Sprach- oder Build-Einheit, die Wiederverwendung bei McIlroy, die Komposition bei Szyperski sowie Kapselung und Ersetzbarkeit bei UML. In den klassischen Definitionen stehen Modul und Komponente dabei, neben der Granularität, eher für eine Blickrichtung als für verschiedene Dinge: Das Modul betont die Zerlegung und das Verbergen, die Komponente die Zusammensetzung. Beide beschreiben dieselbe Einheit, eine möglichst eng umrissene Funktionalität.

## Fazit

Der Begriff der Komponente ist nicht deshalb so schwer zu fassen, weil er unscharf wäre, sondern weil er so allgemein ist und gleichzeitig gerne mit speziellen technischen Mechanismen oder Kontexten verbunden wird. „Teil eines Ganzen“ trifft auf jeder Ebene zu: auf das Paket ebenso wie auf das Modul, die Komponente im engeren Sinne, das Subsystem und letztlich auch auf das System als Teil einer grösseren Umgebung. Die herkömmlichen Bezeichnungen sind daher keine grundsätzlich verschiedenen Konzepte, sondern Namen für die Granularität, in der eine Komponente gerade betrachtet wird, oder für die Rolle, die sie in einem System einnimmt. Je nach gewählter Granularität wird aus dem einen das andere.

Was alle Ebenen verbindet, ist die Definition als möglichst eng umrissene Funktionalität. Aus ihr ergeben sich zugleich die Regeln der Komponentisierung: Jede Komponente grenzt sich durch einen klaren Fokus von ihren Nachbarn auf derselben Ebene ab und ist mit ihnen schwächer gekoppelt als in sich. Viele gängige Kriterien wie unabhängige Deploybarkeit, Skalierbarkeit oder Team-Zuordnung beschreiben dagegen Ziele, die ein guter Schnitt ermöglicht, aber nicht begründet.

Die eigentliche Schwierigkeit liegt in der Interpretationsebene. Ohne Kontext bleibt offen, ob mit „Komponente“ eine Klassifikation, eine abstrakte Funktionalität oder eine konkrete Umsetzung gemeint ist. Die Unterscheidung von Komponente und Komponentenversion macht diese Ebenen benennbar; der Komponententyp bezeichnet dagegen lediglich ein Klassifikationsattribut und keine eigene Interpretationsebene. Dabei ist die Instanzebene immer relativ zur betrachteten Umgebung: Was im Komponentenmodell eine Instanz ist, die Komponentenversion, ist für die Ausführungsumgebung wieder ein Typ, der erst beim Deployment instanziiert wird.

Schliesslich trennt das Komponentenmodell die Funktionalität einer Komponente vom Umgang mit ihr. Die Komponentenversion wird zum Behälter mit einer eigenen, vom Modell definierten Schnittstelle. Eigenschaften wie separate Auslieferung, Austauschbarkeit zur Laufzeit oder der Transport zwischen Umgebungen gehören damit zum Komponentenmodell und nicht zur Komponente selbst. Das gilt für Software-Bundles und Artefaktbeschreibungen wie OCM ebenso wie für Hardware, die beschafft, verbaut und in eine Topologie eingepasst wird. Beide Sichten sollten deshalb nicht vermischt werden: Die Komponente als Kapselung einer fokussierten Funktionalität bestimmt, *was* zusammengehört; das Komponentenmodell mit seinen Versionen als Behälter regelt, *wie* damit umgegangen wird. Wer etwa den Zuschnitt einer Komponente lediglich danach ausrichtet, was sich gemeinsam ausliefern oder austauschen lässt, verwischt diese Trennung.

Ziel dieser Betrachtung ist es, den Komponentenbegriff auf allgemein gültige Eigenschaften zu reduzieren und sauber von den speziellen Eigenschaften zu trennen, die erst durch eine (typischerweise technische) Einbettung, also ein Komponentenmodell, hinzukommen. Die Trennung macht den Begriff Komponente wieder allgemein verwendbar, ohne eine konkrete Einbettung vorwegzunehmen, und erlaubt Aussagen, die ebenfalls davon unabhängig sind. Viele Aussagen über Komponenten oder Module erweisen sich bei genauerer Betrachtung oder leichter Verallgemeinerung auch in anderen Kontexten als gültig. Die Trennung kann so Gemeinsamkeiten aufdecken, die sonst verborgen blieben.

Damit fügen sich auch die klassischen Definitionen von Parnas, McIlroy, Szyperski oder UML ohne Widerspruch ein; sie unterscheiden sich nicht in den Prinzipien der Zerlegung. Das Begriffsgebäude trennt die Aspekte, die in ihnen verbunden sind, und beschreibt, wie sie mit dem allgemeinen Begriff in Beziehung stehen: als Folgen der Definition, als Ziele, die ein guter Schnitt ermöglicht, oder als Eigenschaften eines Komponentenmodells.

Das spricht nicht gegen spezielle Namen für bestimmte Kombinationen von Eigenschaften, wie sie sich bei bestimmten Einbettungen finden, etwa Bundle oder Microservice, denn auch Einbettungen lassen sich klassifizieren und für solche Klassen Eigenschaften festlegen. Gerade die Existenz solcher Klassen von Eigenschaftskombinationen rechtfertigt eigene Begriffe; vermeiden sollte man lediglich, sie mit dem nackten Begriff der Komponente zu bezeichnen. Dabei sollte man eher über solche Klassen sprechen, als konkrete Einbettungen selbst zum Prototyp eines Begriffs zu machen. Konkrete Einbettungen wie OSGi oder OCM dienen dann der Motivation und als Beispiele, an denen sich eine solche Klasse veranschaulichen lässt.

Wer über Komponenten spricht, sollte also immer mitsagen, auf welcher Ebene, in welcher Interpretation und im Rahmen welches Komponentenmodells. Erst dann wird aus einem überladenen Begriff ein präzises Werkzeug.

## Referenzen

Die aktuelle Version dieses Dokuments findet sich unter [https://github.com/mandelsoft/documents/blob/main/swarch/german/component.md](https://github.com/mandelsoft/documents/blob/main/swarch/german/component.md).

### Traditionelle Begriffe von Modul und Komponente

- D. L. Parnas: *On the Criteria To Be Used in Decomposing Systems into Modules*, Communications of the ACM 15(12), 1972, [DOI 10.1145/361598.361623](https://doi.org/10.1145/361598.361623) (Geheimnisprinzip)
- M. D. McIlroy: [Mass Produced Software Components](https://www.cs.dartmouth.edu/~doug/components.txt), in P. Naur, B. Randell (Hrsg.): [Software Engineering, Report on a Conference Sponsored by the NATO Science Committee](http://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF), Garmisch, 1968
- C. Szyperski: *Component Software: Beyond Object-Oriented Programming*, Addison-Wesley, 1998 (2. Auflage mit D. Gruntz und S. Murer, 2002)
- N. Wirth: *Programming in Modula-2*, Springer, 1982
- [Java Platform Module System (JSR 376)](https://openjdk.org/projects/jigsaw/spec/)
- OMG: [Unified Modeling Language, Version 2.5.1](https://www.omg.org/spec/UML/2.5.1/), formal/17-12-05, 2017, Abschnitt 11.6 (Components)

### Komponentenmodelle und Spezifikationen

- OSGi Alliance / Eclipse Foundation: [OSGi Specifications](https://docs.osgi.org/specification/) (Bundles, Lebenszyklus, Package-Abhängigkeiten)
- [Open Component Model (OCM)](https://ocm.software/) und [OCM-Spezifikation](https://github.com/open-component-model/ocm-spec)
- [Go Modules Reference](https://go.dev/ref/mod)
- OMG: [Unified Modeling Language (UML)](https://www.omg.org/spec/UML/) (Komponentendiagramme, Stereotypen)
- T. Preston-Werner: [Semantic Versioning](https://semver.org/)

### Architektur und Typsysteme

- A. Cockburn: [Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- B. Liskov, J. Wing: *A Behavioral Notion of Subtyping*, ACM Transactions on Programming Languages and Systems 16(6), 1994, [DOI 10.1145/197320.197383](https://doi.org/10.1145/197320.197383) (Ko- und Kontravarianz bei der Typkompatibilität)

### Kriterien für den Komponentenschnitt

- W. P. Stevens, G. J. Myers, L. L. Constantine: *Structured Design*, IBM Systems Journal 13(2), 1974, [DOI 10.1147/sj.132.0115](https://doi.org/10.1147/sj.132.0115) (Kohäsion und Kopplung)
- R. C. Martin: [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html), 2014
- E. Evans: *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003 (Bounded Context)
- M. E. Conway: [How Do Committees Invent?](https://www.melconway.com/Home/Committees_Paper.html), Datamation 14(4), 1968 (Conway's Law)
- M. T. Nygard: [*Release It!*](https://pragprog.com/titles/mnee2/release-it-second-edition/), 2nd edition, Pragmatic Bookshelf, 2018; siehe auch M. Fowler: [Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)

### Erwähnte Technologien

- [React](https://react.dev/) und [Angular](https://angular.dev/) (UI-Komponenten)
- [CoreDNS Plugins](https://coredns.io/plugins/)
