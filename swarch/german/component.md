# Der Begriff der Komponente

## Zusammenfassung

Der Begriff der Komponente ist in der Softwareentwicklung hoffnungslos überladen. Er bezeichnet Module, Bausteine, Subsysteme oder ganze Systeme und wechselt dabei unbemerkt zwischen Typ und Instanz. Dieser Artikel zeigt, dass die gängigen Bezeichnungen keine grundsätzlich verschiedenen Konzepte sind, sondern lediglich die Granularität beschreiben, in der eine Komponente betrachtet wird. Gemeinsam ist allen Ebenen die Definition als möglichst eng umrissene Funktionalität.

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

Je nachdem, wie weit man herauszoomt, wird aus einem komplexen Subsystem plötzlich wieder eine einfache Komponente – und aus einer vermeintlichen "Komponente" wird beim Hineinzoomen ein ganzes Subsystem mit eigener innerer Struktur.

Hinzu kommt, dass letztlich alle Ebenen die Grundbedeutung einer Komponente widerspiegeln. Den Begriff nur für eine Ebene zu verwenden, ist daher eher praktisch als durch intrinsische Eigenschaften begründet.

Was also macht eine Komponente aus? Und wie ist sie aufgebaut?

## Eigenschaften von Komponenten

### Allgemein

Um uns dem Begriff der Komponente zu nähern, beginnen wir mit seiner ursprünglichen Wortbedeutung: Teil eines Ganzen.
Als solcher beschreibt der Begriff eine spezifische Bedeutung im Kontext des Gesamtzusammenhangs. In einer technischen Umgebung bedeutet das eine bestimmte Funktionalität. Als Teil eines Ganzen ist in der physischen Welt allerdings meist ein konkretes Objekt gemeint. Damit gerät der Begriff in das unvermeidliche Dilemma zwischen Typ (oder Klasse) und Instanz. Er kann also die rein abstrakte Funktionalität beschreiben, ohne eine bestimmte Implementierung zu meinen, oder eine bestimmte Implementierung, die in einem Gesamtsystem verwendet wird. Das wird z. B. im Go-Modulsystem deutlich: Hier sind Module versionsbehaftete Struktureinheiten. Bei der Verwendung wird aber immer eine konkrete Version des Moduls referenziert. Die Interpretationsebene hängt also implizit am Bedeutungszusammenhang; dieser kann eindeutig sein, muss es aber nicht. Typisch ist auch eine hybride Verwendung, bei der der Begriff verwendet wird, um über den Typ eine bestimmte Instanz zu benennen.

Erschwert wird eine eindeutige Benennung der Interpretationsebene noch durch die Verwendung des Typs zur Charakterisierung oder Klassifikation der Komponente. Im UML-Komponentendiagramm wird z. B. zwischen «subsystem», «service», «executable» oder «library» unterschieden. Diese Information kann dann von einem Generator verwendet werden, um verschiedene Umsetzungen zu erzeugen. Das macht die genaue sprachliche Benennung der jeweils gemeinten Bedeutung extrem schwierig.

Da sich diese weitere Interpretation des Begriffs Komponententyp im Wesentlichen auf konkrete Komponentenmodelle bezieht und ein Attribut darstellt, können wir sie bei der Betrachtung einer allgemeinen Komponente aussen vor lassen.

Halten wir fest: Es muss also zwischen Typ- und Instanzebene unterschieden werden. Um den Begriff möglichst unabhängig davon zu definieren, wählen wir die Definition so, dass sie möglichst auf beiden Ebenen gültig ist.

> Eine **Komponente** repräsentiert eine möglichst eng umrissene Funktionalität.

Sie beschreibt, enthält oder implementiert also eine solche Funktionalität. Auf Typ-Ebene ist damit immer die allgemeine Rolle oder abstrakte Funktionalität gemeint, die die Komponente in einem Gesamtsystem einnimmt oder einnehmen kann. Die Interpretation als Instanz beschreibt immer eine Version der Komponente.


> Eine **Komponentenversion** beschreibt eine bestimmte Implementierung der durch die Komponente repräsentierten Funktionalität und ihre Schnittstellen nach aussen, sowohl die bereitgestellte (Provided Interface) als auch die geforderte Schnittstelle (Required Interface).

Die abstrakte Funktionalität, beschrieben durch die Komponente (Typ), erlaubt höchstens qualitative Aussagen über die Schnittstelle. Eine konkrete Schnittstellenbeschreibung ist nur im Rahmen einer Version möglich, da sich sowohl die Aussenansicht als auch die Anforderungen von Version zu Version unterscheiden können. Das ist der Grundgedanke der *semantischen Versionierung* (Semantic Versioning). Damit gehören auch die konkreten (oder technischen) Abhängigkeiten allein zur Version.

Eine Komponentenversion beschreibt also eine konkrete Instanz einer Komponente. Damit können wir die verschiedenen Bedeutungen des Begriffs eindeutig benennen:
- *Komponententyp*: Die Klassifikation einer Komponente in einem gegebenen Klassifikationsschema. Gemeint ist ein Typ-Attribut, nicht die Interpretation auf der Typ-Ebene; der Begriff eignet sich deshalb nicht, um diese zu bezeichnen.
- *Komponente* (Typ-Ebene): Eine Identität, die eine bestimmte abstrakte Funktionalität repräsentiert.
- *Komponentenversion* (Instanzebene): Eine bestimmte Umsetzungsversion der durch die Komponente repräsentierten Funktionalität als Träger von Schnittstellen- und Abhängigkeitsdefinitionen.

Die Instanzebene ist dabei immer relativ zur betrachteten Umgebung zu verstehen: Im Komponentenmodell ist die Komponentenversion die Instanz einer Komponente. Für eine Ausführungsumgebung ist sie dagegen selbst wieder ein Typ, der erst beim Deployment instanziiert wird.

Diese Definitionen sind unabhängig von der betrachteten Architekturebene. Die herkömmlichen Begriffe System, Komponente oder Modul sind also spezialisierte Begriffe, die stellvertretend die Granularität umschreiben, in der die Komponente in Bezug auf ein Gesamtsystem betrachtet wird. Dabei sollte auf jeder Ebene immer die Definition im Auge behalten werden, nämlich die eng umrissene Funktionalität. Dies bezieht sich aber immer ausschliesslich auf die jeweils betrachtete Ebene. Komponenten derselben Ebene sollten sich voneinander durch einen klaren Fokus abgrenzen, der einen höheren inneren Zusammenhang der enthaltenen Funktionalität im Vergleich zu dem Bezug zu den anderen Komponenten widerspiegelt. Je feiner die Granularität, desto enger wird dabei der Fokus: Die Schnittstelle einer Komponente wird spezieller, ihre Wiederverwendbarkeit dagegen allgemeiner. Nach oben verhält es sich umgekehrt: Grössere Komponenten bieten eine umfassendere Funktionalität, sind dafür aber stärker an einen bestimmten Einsatzkontext gebunden. Ähnlich wie bei der Typkompatibilität in Programmiersprachen verhält sich die Schnittstelle also kovariant – sie verfeinert sich mit der Granularität –, die Wiederverwendbarkeit dagegen kontravariant: Sie wird in entgegengesetzter Richtung allgemeiner.

Dies sind dann auch direkt die allgemeinen Regeln zur Komponentisierung (wie unterteile ich etwas in mehrere Teile?); sie gelten auf allen Ebenen.

### Die Komponente als Behälter

Schauen wir uns jetzt den Bereich der Softwareentwicklung etwas genauer an.
Hier gibt es neben dem abstrakten Komponentenbegriff auch noch rein technische Komponentenmodelle auf Code-Ebene. Hier ist z. B. OSGi zu nennen. Es beschreibt *Bundles* als nachladbare Komponenten (Module) in einer Java-VM-Umgebung. Ein Bundle bündelt eine Menge von Klassen und beschreibt Abhängigkeiten (mit Versionsbereichen), entspricht also im Prinzip einem Modul. Als solches hat es einen Namen, also den Namen der Komponente (als Typ), und eine Version (es enthält Implementierungen und ist somit eine Komponente, interpretiert als Instanz). Das Abhängigkeitsmodell agiert auf Paketebene mit API-Versionen, die unabhängig von den Bundle-Versionen sind. Aus dieser Sicht ist das Bundle eher eine Komponentenversion, und die Pakete übernehmen die Rolle der Module. Je nach Blickwinkel lässt sich ein Bundle also als Modul oder als Komponentenversion einordnen – ein weiteres Beispiel für die Mehrdeutigkeit des Begriffs.

Entscheidend ist hier aber nicht die eindeutige Begriffseinordnung (auf Basis der ursprünglichen Definitionen), sondern eine weitere Eigenschaft einer Komponente. In OSGi hat das Bundle einen Lebenszyklus, der von der umgebenden Infrastruktur verwaltet wird: Es kann installiert, aufgelöst, gestartet, gestoppt und wieder deinstalliert werden. Das heisst, der Begriff der Komponente bildet einen Rahmen mit einer eigenen Schnittstelle. Diese Schnittstelle ist für alle Komponenten gleich; sie wird durch ihre Einbettung in eine Infrastruktur definiert und ist komplett von der funktionalen Rolle der Komponente entkoppelt.

Dies ist eine wesentliche Eigenschaft technischer Komponenten. Man kann mit Komponenten (oder genauer Komponentenversionen) auf eine Art und Weise umgehen, die nichts mit der durch sie repräsentierten oder implementierten Funktionalität zu tun hat. Dieser Umgang wird durch eine Schnittstelle beschrieben, die nicht die einzelne Komponente festlegt, sondern das Komponentenmodell; jede Komponente (als Typ/Klasse) trägt sie für alle ihre Versionen. Damit haben wir auch einen Namen für diese gemeinsame Rolle: Komponente. Jede Instanz (also Komponentenversion) bietet diese Schnittstelle ihrer Verwaltungsumgebung an. Diese Umgebung repräsentiert die durch ein spezielles Komponentenmodell vorgegebene Infrastruktur.

Für OSGi (als Laufzeitmodell) ist dies die OSGi-Runtime, die in der Lage ist, den Lebenszyklus eines Bundles zu verwalten und zu steuern. Ein Komponentenmodell muss sich aber nicht zwingend auf ein Laufzeitmodell beschränken. Es kann sich z. B. auch um ein reines Beschreibungsmodell für Softwareartefakte handeln, wie OCM (Open Component Model). Auch hier beschreibt das Modell Komponenten und Komponentenversionen (im Prinzip auf jeder Granularitätsebene, da Komponentenversionen andere Komponentenversionen enthalten können – technisch als Aggregation über Referenzen, nicht als Abhängigkeiten), allerdings nicht mit der Absicht, sie auszuführen. Ziel ist vielmehr, Gruppen von technischen Artefakten (z. B., um im Beispiel zu bleiben, OSGi-Bundles oder Container-Images, Executables, Installer, Dokumentation), die im Sinne der Komponentendefinition in engem inhaltlichem Zusammenhang stehen, zu beschreiben und technisch zwischen verschiedenen Umgebungen austauschen (transportieren) zu können.

> Ein **Komponentenmodell** ist ein Rahmenwerk, dessen Elemente Komponenten und Komponentenversionen sind. Es regelt den Umgang mit Komponentenversionen auf einer Ebene ausserhalb der durch die Komponenten repräsentierten Funktionalitäten.

Das Komponentenmodell legt also fest, wie der Inhalt einer Komponentenversion, unabhängig von der durch die Komponente beschriebenen Funktionalität, zu interpretieren ist und wie mit Versionen umgegangen werden kann.

> Eine Komponente in einem Komponentenmodell dient als Klasse für alle Komponentenversionen und beschreibt die Möglichkeiten zum Umgang mit ihnen. Eine Komponentenversion dient als **Behälter** für eine Umsetzung der durch die Komponente beschriebenen Funktionalität, der über eine eigene, einzig durch das Komponentenmodell definierte Schnittstelle verfügt.

Eine Komponente (im Rahmen eines Komponentenmodells) repräsentiert also nicht nur eine bestimmte Funktionalität, die nach einem Deployment ausgeführt werden kann, sondern auch eine Schnittstelle, die beschreibt, wie ein Verwender Komponentenversionen verwalten kann. Dabei muss die Ausführung der Komponentenfunktionalität nicht im Mittelpunkt stehen oder überhaupt notwendig sein.

Diese Definitionen erlauben nun eine klare Trennung der Funktionalität vom Umgang mit ihr. Eigenschaften, die gerne bestimmten Komponentenbegriffen zugeschrieben werden, etwa
- dass sie separat geliefert werden können oder
- dass sie separat zur Laufzeit ersetzt werden können,

sind eher Eigenschaften des Komponentenmodells, aber nicht der Komponente als beschreibendes Element einer Funktionalität. Allerdings muss eine Komponentenversion u. U. gewisse Voraussetzungen erfüllen, um derartige Eigenschaften zu ermöglichen. Diese sind aber typischerweise bereits durch die Definition des Versionsbegriffs abgedeckt. Sie schliesst z. B. eine Spezifikation der Schnittstelle ein. Durch Verwendung einer semantischen Versionierung an dieser Stelle kann die Kompatibilität bei einem Austausch zumindest formal zugesichert werden. Die prinzipielle Austauschbarkeit ergibt sich damit bereits aus der Definition von Komponente und Komponentenversion; ob und wie ein Austausch tatsächlich erfolgen kann, etwa zur Laufzeit, regelt das Komponentenmodell.

Auch die Art und Weise, wie die Verwendung (der Funktionalität) einer Komponente technisch aussieht, hängt am umgebenden Komponentenmodell und nicht am Begriff der Komponente selbst.
Ein Beispiel sind die Beschreibungen von Compile-Time-Abhängigkeiten über Modullokationen und Versionen in Go, die durch die Compiler-Umgebung auf Netzwerk- oder Dateisystemadressen und Zugriffsprotokolle (z. B. HTTP(S)) abgebildet werden.

Andere Eigenschaften, wie z. B. die Wiederverwendbarkeit, liegen bereits in der Definition begründet. Sie sind jedoch nicht zwingend, da eine Komponente so speziell sein kann, dass sie nur in einem bestimmten Systemkontext einsetzbar ist. Das nimmt ihr aber nicht die Eigenschaft, eine Komponente zu sein.

Es zeigt sich, dass dies durchaus nicht nur für Softwarekomponenten gilt, sondern auch für Hardwarekomponenten, also auch für den technischen Bereich der Informatik. Module oder Subsysteme, wie ganze Computer, müssen nicht nur über ihre Schnittstellen verdrahtet, sondern auch über Logistikprozesse beschafft und in technische Umgebungen, wie Racks oder bestimmte Topologien, eingepasst werden. Solche Umgebungen sind in gewisser Weise mit dem beschriebenen Komponentenmodell vergleichbar.

## Fazit

Der Begriff der Komponente ist nicht deshalb so schwer zu fassen, weil er unscharf wäre, sondern weil er so allgemein ist. „Teil eines Ganzen“ trifft auf jeder Ebene zu: auf das Paket ebenso wie auf das Modul, die Komponente im engeren Sinne, das Subsystem und letztlich auch auf das System als Teil einer grösseren Umgebung. Die herkömmlichen Bezeichnungen sind daher keine grundsätzlich verschiedenen Konzepte, sondern Namen für die Granularität, in der eine Komponente gerade betrachtet wird. Je nach Zoomstufe wird aus dem einen das andere.

Was alle Ebenen verbindet, ist die Definition als möglichst eng umrissene Funktionalität. Aus ihr ergeben sich zugleich die Regeln der Komponentisierung: Jede Komponente grenzt sich durch einen klaren Fokus von ihren Nachbarn auf derselben Ebene ab.

Die eigentliche Schwierigkeit liegt in der Interpretationsebene. Ohne Kontext bleibt offen, ob mit „Komponente“ eine Klassifikation, eine abstrakte Funktionalität oder eine konkrete Umsetzung gemeint ist. Die Unterscheidung von Komponente und Komponentenversion macht diese Ebenen benennbar; der Komponententyp bezeichnet dagegen lediglich ein Klassifikationsattribut und keine eigene Interpretationsebene. Dabei ist die Instanzebene immer relativ zur betrachteten Umgebung: Was im Komponentenmodell eine Instanz ist, die Komponentenversion, ist für die Ausführungsumgebung wieder ein Typ, der erst beim Deployment instanziiert wird.

Schliesslich trennt das Komponentenmodell die Funktionalität einer Komponente vom Umgang mit ihr. Die Komponentenversion wird zum Behälter mit einer eigenen, vom Modell definierten Schnittstelle. Eigenschaften wie separate Auslieferung, Austauschbarkeit zur Laufzeit oder der Transport zwischen Umgebungen gehören damit zum Komponentenmodell und nicht zur Komponente selbst. Das gilt für Software-Bundles und Artefaktbeschreibungen wie OCM ebenso wie für Hardware, die beschafft, verbaut und in eine Topologie eingepasst wird. Beide Sichten sollten deshalb nicht vermischt werden: Die Komponente als Kapselung einer fokussierten Funktionalität bestimmt, *was* zusammengehört; das Komponentenmodell mit seinen Versionen als Behälter regelt, *wie* damit umgegangen wird. Wer etwa den Zuschnitt einer Komponente lediglich danach ausrichtet, was sich gemeinsam ausliefern oder austauschen lässt, verwischt diese Trennung.

Wer über Komponenten spricht, sollte also immer mitsagen, auf welcher Ebene, in welcher Interpretation und im Rahmen welches Komponentenmodells. Erst dann wird aus einem überladenen Begriff ein präzises Werkzeug.

## Referenzen

### Komponentenmodelle und Spezifikationen

- OSGi Alliance / Eclipse Foundation: [OSGi Specifications](https://docs.osgi.org/specification/) (Bundles, Lebenszyklus, Package-Abhängigkeiten)
- [Open Component Model (OCM)](https://ocm.software/) und [OCM-Spezifikation](https://github.com/open-component-model/ocm-spec)
- [Go Modules Reference](https://go.dev/ref/mod)
- OMG: [Unified Modeling Language (UML)](https://www.omg.org/spec/UML/) (Komponentendiagramme, Stereotypen)
- T. Preston-Werner: [Semantic Versioning](https://semver.org/)

### Architektur und Typsysteme

- A. Cockburn: [Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- B. Liskov, J. Wing: *A Behavioral Notion of Subtyping*, ACM Transactions on Programming Languages and Systems 16(6), 1994, [DOI 10.1145/197320.197383](https://doi.org/10.1145/197320.197383) (Ko- und Kontravarianz bei der Typkompatibilität)

### Erwähnte Technologien

- [React](https://react.dev/) und [Angular](https://angular.dev/) (UI-Komponenten)
- [CoreDNS Plugins](https://coredns.io/plugins/)






