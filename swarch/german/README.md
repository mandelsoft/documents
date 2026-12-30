# Systemarchitektur und Softwarearchitektur – neu betrachtet

## Zusammenfassung

Dieser Artikel arbeitet heraus, warum die traditionelle Unterscheidung zwischen Systemarchitektur und Softwarearchitektur im Kontext heutiger verteilter Anwendungen nur bedingt geeignet ist. Sie trennt nicht zwischen den Möglichkeiten einer Software und deren Umsetzung auf bestimmten Typen von Ausführungsumgebungen bzw. in konkreten Installationen und vermischt damit Verantwortungsbereiche, die heute zunehmend bei unterschiedlichen Parteien liegen.

Als Alternative wird die Systemarchitektur in eine abstrakte Systemarchitektur, die die deploybaren Komponenten mit ihren Fähigkeiten und Beschränkungen beschreibt, und konkrete Systemarchitekturen für bestimmte Typen von Ausführungsumgebungen aufgeteilt. Ergänzt werden sie durch das Deployment-Modell als Instanziierung in einer konkreten Umgebung und das Runtime-Komponenten-Modell als beobachtbaren Laufzeitzustand. Die Übergänge zwischen diesen Ebenen bilden Sollbruchstellen, an denen die Verantwortung zwischen Hersteller, Plattform-Team und Betreiber wechseln kann und Anforderungen verhandelbar werden. Erst die begriffliche Trennung schafft dafür eine gemeinsame Sprache.

Schliesslich wird gezeigt, dass viele Architektur- und Entwurfsmuster Ausprägungen derselben grundlegenden Muster sind, die sich unabhängig vom jeweiligen Architekturbereich beschreiben lassen.

## Einführung

Zunächst betrachten wir die gängige Definition der beiden Begriffe Systemarchitektur und Softwarearchitektur, indem wir ihre Kernaspekte gegenüberstellen.

 
|Dimension|Systemarchitektur|Softwarearchitektur|
|---------|-----------------|-------------------|
|Scope (Umfang)|Makroebene: Das Gesamtsystem inklusive Hard-, Software, Netzwerken, physischer Infrastruktur und Betriebsprozessen.|Mikroebene: Der Code, die Module, Bibliotheken, Frameworks und Datenstrukturen innerhalb der Softwareapplikation(en).|
|Komponenten|Physische Server, Cloud-Infrastruktur (IaaS/PaaS), Load Balancer, Datenbank-Cluster, Netzwerktopologien, Clients und externe Schnittstellen.|Softwaremodule, Klassen, Funktionen, APIs, Microservices, Datenbank-Schemas, Design-Patterns und Kontrollflüsse.|
|Hauptfokus|Skalierbarkeit, Ausfallsicherheit (High Availability), physische Deployment-Topologien, Hardware-Ressourcen, Security-Perimeter und Betriebsstabilität.|Wartbarkeit, Testbarkeit, Kopplung und Kohäsion (Coupling/Cohesion), Erweiterbarkeit, Code-Qualität und Design-Prinzipien (SOLID etc.).|

1. Systemarchitektur (The Big Picture)

   Die Systemarchitektur definiert, wie die verschiedenen Bausteine einer Gesamtlösung miteinander harmonieren, unabhängig davon, ob es sich um Software oder Hardware handelt.

   Typische Fragestellungen:
   - Wie wird eine Kubernetes-Infrastruktur über mehrere Hyperscaler oder On-Premises-Rechenzentren gespannt?
   - Wie sind die Netzwerk-Sicherheitszonen (DMZ, interne Netze) definiert?
   - Wie ist die Replikation und das Failover von Systemkomponenten wie Storage-Clustern oder Datenbanken physisch abgesichert?

   Bezug: Sie legt die Leitplanken fest, innerhalb derer die Software überhaupt erst laufen kann. Hardware-Grenzen, Latenzen und physische Topologien diktieren hier oft die Machbarkeit.


2. Softwarearchitektur (The Code Realm)

   Die Softwarearchitektur ist konzeptionell eine Teilmenge der Systemarchitektur, fokussiert sich jedoch rein auf den logischen Raum des Quellcodes.

   Typische Fragestellungen:
   - Wie ist die modulare Struktur eines Controllers oder Operators aufgebaut (z. B. Trennung von Reconcile-Loop, API-Definitionen und Business-Logik)?
   - Welche Entwurfsmuster (z. B. Observer, Factory, Adapter) werden verwendet, um lose Kopplung zu erreichen?
   - Wie wird Server-Side Apply oder ein API-Schema in Go für Custom Resource Definitions (CRDs) implementiert?

   Bezug: Sie sorgt dafür, dass der Code auch bei wachsender Komplexität wartbar, erweiterbar, testbar und fehlerarm bleibt.

In verteilten Systemen (wie modernen Cloud-Plattformen) greifen beide Architekturen eng ineinander. Betrachten wir z. B. die Architektur eines Service-Providers auf Basis von kcp oder Kubernetes:

Die Systemarchitektur bestimmt, dass eine Control Plane über mehrere Regionen hinweg hochverfügbar betrieben wird, legt Load-Balancer-Topologien fest und definiert die Storage-Backends.

Die Softwarearchitektur bestimmt innerhalb dieses Systems, wie die einzelnen Controller-Manager ihre Reconcile-Zyklen asynchron abarbeiten, wie API-Exports definiert sind und wie Caching-Mechanismen im Speicher implementiert werden.

Die Softwarearchitektur beantwortet das Wie auf Code-Ebene, während die Systemarchitektur das Wie im Gesamtrahmen von Infrastruktur und Betrieb beantwortet.

Dies legt die Einbeziehung einer weiteren Dimension nahe: die Verantwortlichkeit. Eine gängige Zuordnung sieht wie folgt aus:

|Dimension|Systemarchitektur|Softwarearchitektur|
|---------|-----------------|-------------------|
|Verantwortlichkeit|Systemarchitekten, Infrastructure/Cloud-Engineers, DevOps-Spezialisten.|Softwarearchitekten, Lead Developer, Software-Engineers.|

Spätestens hier zeigt sich ein grundlegendes Spannungsfeld dieser Zweiteilung. Einerseits sind beide Bereiche wechselseitig voneinander abhängig: Die Softwarearchitektur kann nicht erstellt werden, ohne dass gewisse Deployment-Szenarien ermöglicht werden, und umgekehrt kann die Planung einer Installation eines Softwaresystems auf einer bestimmten Ausführungsumgebung nicht unabhängig von der gewählten Softwarearchitektur erfolgen. Andererseits wird der Betrieb eines Softwaresystems, bei dem die Deployment-Szenarien festgelegt werden, unter Umständen durch einen anderen Personenkreis verantwortet als die Entwicklung der beteiligten Softwarekomponenten. Welche Probleme sich daraus im Einzelnen ergeben, wird im Folgenden genauer betrachtet.

## Problembereiche

### Kontext der Systemarchitektur

Der Begriff Systemarchitektur ist viel älter als seine Anwendung im Bereich der Softwaretechnik. Er beschreibt den Aufbau von Systemen
aus einzelnen Elementen und deren Beziehungen zueinander.

Der Systembegriff findet sich in vielen Kontexten. Aber unabhängig davon, ob es sich um Technik, Biologie, Soziales oder Mathematik handelt, lässt er sich verallgemeinernd wie folgt beschreiben:

> Ein System bezeichnet allgemein eine Gesamtheit von Elementen, die miteinander in Beziehung stehen und als eine funktionale Einheit wirken, und durch deren Zusammenspiel neue Eigenschaften oder Verhaltensweisen entstehen, die kein Element für sich alleine besitzt (Emergenz).

Im Folgenden geht es um den technischen Bereich. Dort bezeichnet ein System eine eigenständige funktionale Einheit, die aus technischen Bauteilen zusammengesetzt ist.

Auch wenn eine gewisse Funktion durch unterschiedliche Kompositionen
erreicht werden kann, ist ein System eines bestimmten Typs immer aus den gleichen Komponenten aufgebaut, die auf die gleiche Art und Weise miteinander interagieren. Dies ist eine wesentliche Eigenschaft, die sich auch in der Bedeutung des Begriffs Systemarchitektur niederschlägt. Wir werden sehen, dass in modernen Softwareumgebungen diese Eigenschaft nicht mehr zwingend vorhanden ist.

Mit dem Aufkommen von Software und damit von Softwaresystemen wurde diese Bedeutung übernommen und hat sich auch in deren Architektur niedergeschlagen.  

Software wurde zunächst als ein weiterer Bestandteil eines technischen Systems gesehen. Sie lief typischerweise auf einem oder wenigen sorgfältig verwalteten Rechnern, in einem engen Rahmen, den die Entwicklung vorgab. Bei technischen Anwendungen war sie weiterhin tief mit den Gegebenheiten des zugrundeliegenden technischen Systems, wie Aktoren und Sensoren, verwoben.

Der Fokus lag also zunächst auf der Softwarearchitektur. Zentrale Systeme und später Desktop-Komponenten (z. B. MS Excel oder Adobe Acrobat) werden lokale bedient und vereinen die Benutzerschnittstelle mit der kompletten Logik und u. U. auch der Datenpersistenz. Systemarchitektur bedeutet hier, festzulegen, auf welcher Hardware das Softwareprodukt installierbar ist. Unter Umständen umfasst dies auch die Verteilung der Anwendung auf mehrere Prozesse. Auch hier ist die Architektur eines Systems eng mit der Software verbunden.

Der nächste Schritt waren zentrale Anwendungen, auf die Nutzer von ihren Endgeräten aus über ein Netzwerk zugreifen. Im einfachsten Fall waren diese Clients generische Terminals, die Inhalte zentraler Server darstellten.

Mit dem Aufkommen von Client-Server-Architekturen und später des Internets wurde diese Struktur generalisiert und erlaubte systemspezifische Frontend-Anwendungen. Als Beispiel kann hier das SAP R/3 gelten, aber auch der heute allgegenwärtige Webbrowser zur Anzeige von durch Web-Server bereitgestellten Inhalten fällt in diese Kategorie. Das Ergebnis sind 2- oder 3-stufige Systemarchitekturen, die ein Frontend, eine funktionale Server-Anwendung und eine Datenhaltung umfassen. Bei einem 2-stufigen Design wird die Anwendungslogik auf Frontend und Datenhaltung aufgeteilt.

In solchen Szenarien ist das Systemdesign meist direkt und vollständig durch die Softwarestruktur vorgegeben und in der Hand der Softwareentwicklung. 

Das Deployment eines Softwaresystems richtet sich strikt nach den Vorgaben der Entwicklung, lediglich Umgebungselemente, wie Server, Netzwerke oder Load-Balancer, werden bei einem Deployment dediziert verwaltet. Daraus entstand der Begriff der Systemarchitektur im Softwarebereich. Er beschreibt zweierlei: die Struktur eines solchen Deployments und die Gliederung der Anwendung in autonom ablaufende Einheiten mit ihren Interaktionen.

Die Verwendung des Begriffs 'verteiltes System' bezieht sich auf die Definition von van Steen und Tanenbaum ([Distributed Systems, 3. Auflage, 2017](https://www.distributed-systems.net/)):

> A distributed system is a collection of autonomous computing elements
that appears to its users as a single coherent system.

Trotz verteilter Anwendungen war die IT geprägt durch manuell verwaltete und mehr oder weniger statische IT-Landschaften. Sie bestanden aus sorgsam konfigurierten Servern mit ihren Softwareinstallationen. Auch heute sind solche Umgebungen noch weit verbreitet. Hosting-Anbieter und IT-Infrastrukturen wie die von VMware bauen ihr Geschäftsmodell darauf auf.

Auf den Erfahrungen und Softwarestrukturen dieser Zeit gründet sich die heutige Definition von System- und Softwarearchitektur, also auf einer Zeit vor der allgegenwärtigen Verwendung verteilter Software in agilen Deployment-Umgebungen. Mit dem Wandel dieser Umgebungen passt sie jedoch immer weniger zu den Szenarien, die sie beschreiben soll.

Ein erster Hinweis darauf zeigt sich in einem wesentlichen Unterschied von Softwaresystemen gegenüber traditionellen technischen Systemen: Software selbst ist ein rein passives Element. Es benötigt eine technische Umgebung zu seiner Ausführung: Speicher, Prozessoren oder, abstrakter, Computersysteme oder eine ganze IT-Infrastruktur bzw. den von den Hyperscalern unterstützten Abstraktionen.

Anfangs waren Ausführungsumgebung und Software eng verzahnt. Mit elastischen Cloud-Umgebungen, ob Public oder Private Cloud, hat sich das grundlegend geändert. In solchen elastischen Umgebungen können IT-Strukturen wie Server-Landschaften, Netzwerkarchitekturen und Softwareinstallationen dynamisch erzeugt und bei Bedarf automatisiert angepasst werden. Die Verteilung und das Deployment von Applikationen werden nicht mehr vollständig durch die Entwicklung bestimmt. Die Entwicklung setzt lediglich den Rahmen, indem sie Möglichkeiten und Beschränkungen des Deployments definiert. Die Ausführungsumgebung wird damit zunehmend unabhängig von der Software.

Interessanterweise bleibt die Interpretation von System- und Softwarearchitektur auch in modernen Cloud-basierten DevOps-Umgebungen oft erhalten: Dienste werden zentral bereitgestellt und konsumiert, eine eigene Installation ist nicht nötig. Die Entwicklung oder zumindest der Anbieter betreibt die Software selbst. Auch hier liegt die Systemarchitektur im herkömmlichen Sinne direkt in einer Hand. 

Also, alles kein Problem? Leider nicht, da dabei zwei wesentliche Aspekte ausser Acht gelassen werden:
- Anwendungen verwenden zunehmend Komponenten anderer Hersteller, die in der eigenen Ausführungsumgebung betrieben werden.
- Im Rahmen der digitalen Souveränität wird es immer wichtiger, Dienste nicht nur über zentral (und fremd-) betriebene DevOps-Umgebungen zu konsumieren, sondern auch beliebig viele unabhängige lokale Instanzen zu betreiben.

Die Verantwortung verteilt sich damit tatsächlich auf unabhängige Bereiche, wie es die Tabelle oben zeigt. Deshalb wird es wichtig, zwischen der Software und ihrer Installation auf einer Ausführungsumgebung zu unterscheiden.

Damit gerät der Architekturbegriff in das bekannte Dilemma zwischen Typ (oder Klasse) und Instanz. Ein Begriff kann auf zwei unterschiedlichen Interpretationsebenen verwendet werden: zur Bezeichnung eines Typs oder einer Klasse von beliebig instanziierbaren Elementen oder zur Bezeichnung der Instanzen selbst.

Aussagen mit solchen Begriffen gelten häufig auf beiden Ebenen, aber nicht immer. Oft werden solche Begriffe auch hybrid verwendet, nämlich für eine im Prinzip beliebige Instanz dieses Typs innerhalb eines Systems.

| Interpretation | Beispiel                                                                     |
|----------------|------------------------------------------------------------------------------|
| Beliebig       | Die Komponenten eines Softwaresystems sind in Form von Schichten angeordnet. | 
| Typ            | Die Komponente wird von Firma XYZ gewartet.                                  |
| Instanz        | In meiner Installation hat die Komponente XYZ ein Problem.                   |
| Hybrid         | Die Komponenten A und B laufen bei mir auf verschiedenen Rechnern.           |                 

Wie vielschichtig dieses Dilemma schon beim Begriff der Komponente selbst ist, beschreibt der Artikel [Der Begriff der Komponente](component.md).

Bei der Softwarearchitektur ist die Interpretationsebene in der Regel der Typ, soweit es um separat ausführbare Elemente geht, also um Software im eigentlichen Sinne. Instanzen entstehen erst, wenn die Software in einer bestimmten Ausführungsumgebung ausgeführt wird. Code-Bestandteile wie Funktionen, Methoden, Module, Pakete oder Bibliotheken sind dagegen eher als Instanzen anzusehen, die zu Programmen zusammengesetzt werden.
Die Softwarearchitektur beschreibt also, wie Instanzen ihrer Elemente zu Software oder Softwarekomponenten komponiert werden, die selbst wieder im Rahmen einer Ausführungsumgebung instanziiert werden können. 

Bei der Systemarchitektur gestalten sich die Dinge dagegen nicht so einfach. Ist die Rede von der Software als der Menge der deploybaren Elemente (Typ) oder von Entscheidungen und Gegebenheiten in einer konkreten Installation bzw. Ausführungsumgebung (Instanz/Hybrid)?

Die Systemarchitektur, interpretiert auf der Typ-Ebene, beschreibt mögliche Deployment-Szenarien bzw. Eigenschaften und Beschränkungen der Software, die vorgeben, welche Möglichkeiten bei der Ausgestaltung einer Installation auf einem bestimmten technischen Typ von Ausführungsumgebung bestehen. Auf der Ebene der Instanz, bezogen auf die Software, wird der Begriff ebenfalls verwendet, nämlich für die Struktur einer Installation auf einem bestimmten Typ von Ausführungsumgebung. Diese ist jedoch keine von der Software unabhängige Architektur, sondern ein mögliches Ergebnis der Abbildung der Architekturelemente auf die Elemente eines bestimmten Typs von Ausführungsumgebung.

Eine solche Architektur für einen bestimmten Typ von Ausführungsumgebung kann sehr viel spezieller sein, als von der Entwicklung vorhergesehen, sofern die Regeln und Beschränkungen eingehalten werden. Auch kann es viele verschiedene solcher Architekturen geben, insbesondere, aber nicht ausschliesslich, weil unterschiedliche Ausführungsumgebungen unterschiedliche Elemente zur Umsetzung anbieten können.

Als Beispiel kann ein einfacher Webshop dienen, der aus zwei Komponenten besteht (die Präsentationskomponente, der Web-Browser, kann ausser Acht gelassen werden, da er unabhängig von der Anwendung installiert wird):
 - einer zentralen Datenhaltung
 - der eigentlichen Anwendung, die die Web-Seiten erzeugt

Die Systemarchitektur aus der Entwicklung (Vorgabe des Rahmens) beschreibt genau diese Elemente.
Zudem enthält sie Details, die für mögliche Deployment-Szenarien relevant sind: 
- der Zustand einer Session wird in Form von Cookies bzw. URL-Parametern behandelt
- die Datenhaltung erfolgt im Rahmen einer SQL-Datenbank


Dies erlaubt jetzt ganz verschiedene konkrete Architekturen für Deployments auf unterschiedlichen Typen von Ausführungsumgebungen:
1. Auf einem Server laufen beide Komponenten, die über Unix-Domain-Sockets miteinander kommunizieren
2. Auf AWS verwenden wir:
   - je einen Server für jede der beiden Komponenten
   - eine Elastic IP für den Anwendungs-Server
   - ein lokales Netzwerk für die beiden Server zur internen Kommunikation
3. Auf AWS verwenden wir alternativ:
   - einen Server für die Datenhaltung
   - eine AWS EC2 Auto Scaling Group mit einem Template zum Deployen der Anwendungskomponente
   - einen Application Load Balancer
   - ein lokales Netzwerk für die beiden Server zur internen Kommunikation
4. Auf einem Kubernetes-Cluster verwenden wir:
    - Container-Images für die beiden Komponenten
    - ein *Deployment* für die Applikation und ein *StatefulSet* mit *PersistentVolumeClaim* für die Datenhaltung
    - einen *Service* (ohne Stickiness)
    - einen *Ingress* für diesen *Service* (ohne Stickiness)
    - einen *HorizontalPodAutoscaler* für das Applikations-*Deployment*

Alle diese (konkreten) Architekturen sind grundlegend verschieden, obwohl sie die gleichen Komponenten der Entwicklung verwenden. Damit ist genau die eingangs genannte Eigenschaft klassischer technischer Systeme aufgehoben: Ein Softwaresystem desselben Typs ist nicht mehr zwingend aus den gleichen technischen Komponenten aufgebaut, die auf die gleiche Art und Weise miteinander interagieren. Die Umsetzung der Softwarekomponenten eröffnet einen Möglichkeitsraum, legt aber nicht zwingend eine bestimmte Umsetzung auf einer bestimmten Ausführungsumgebung fest.
Viele weitere Architekturen sind denkbar; auch andere Typen von Ausführungsumgebungen können andere konkrete Architekturen erlauben oder gar erfordern.

Was beschreibt also die Systemarchitektur? Wird sie unabhängig von der Interpretationsebene (Typ/Instanz) verwendet, vermischt sie Zuständigkeiten und schränkt den Möglichkeitsraum unnötig ein.
Beschränkt man sie auf die Typ-Ebene der Software, fallen die Architekturen für bestimmte Typen von Ausführungsumgebungen heraus und damit ein ganzer, besonders relevanter Architekturbereich. In keinem der beiden Fälle bildet die Systemarchitektur die Abbildung eines Softwaresystems auf Ausführungsumgebungen angemessen ab.

Damit ergeben sich zwei grundsätzliche Probleme:

I. Der Systemarchitekturbegriff repräsentiert die Architektur für bestimmte Typen von Ausführungsumgebungen und deren Instanziierung in konkreten Systeminstallationen bestenfalls unzureichend.

II. Der Systemarchitekturbegriff vermischt Aspekte, die in die Verantwortung der Softwareentwicklung gehören, mit Aspekten der Installation. Oder der strukturelle Anteil der Systemarchitektur wird der Softwarearchitektur zugeschlagen.

In beiden Fällen ergibt sich keine saubere Trennung der beiden Architekturbegriffe.

### Architekturmuster vs. Entwurfsmuster

Ein weiteres Problem zeigt sich bei den Mustern der beiden Bereiche. Zur Unterscheidung spricht man üblicherweise von Architekturmustern und Entwurfsmustern.

Der Hauptunterschied zwischen Architekturmustern und Entwurfsmustern (Design Patterns) liegt im Skalierungsbereich (Scope) und der Ebene des Systemdesigns, auf der sie operieren. Kurz gefasst: Architekturmuster bestimmen die globale Struktur des gesamten Systems, während Entwurfsmuster die lokale Struktur einzelner Komponenten oder Klassen regeln.

Der Vergleich im Überblick:

| Dimension     | Architekturmuster (Architectural Patterns)                                     | Entwurfsmuster (Design Patterns)                                      |
|---------------|--------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Ebene (Scope) | Makro-Ebene (systemweit / subsystemübergreifend)                               | Mikro-Ebene (einzelne Klassen, Module, Funktionen)                    |
| Fokus         | Grundstruktur, Deployment, Kommunikation, Skalierbarkeit, Systemgrenzen        | Code-Organisation, Wiederverwendbarkeit, lose Kopplung auf Code-Ebene |
| Auswirkung    | Bestimmt fundamentale Systemeigenschaften (z. B. Fehlertoleranz, Latenz)      | Beeinflusst die Wartbarkeit und Erweiterbarkeit des Quellcodes        |
| Änderbarkeit  | Nachträglich extrem aufwendig zu ändern (zieht oft Redesign nach sich)        | Relativ einfach durch Refactoring anzupassen                          |
| Beispiele     | Microservices, Event-Driven Architecture, Layered (Schichtenarchitektur), CQRS | Singleton, Factory, Strategy, Observer, Adapter (Gang of Four)        |

1. *Architekturmuster (Makro-Ebene).*
  Ein Architekturmuster ist eine fundamentale Blaupause für die Organisation eines Softwaresystems. Es legt fest, wie grobgranulare Bausteine (Dienste, Schichten, Knoten) miteinander kommunizieren und wo Daten verarbeitet oder gespeichert werden.

   - Eigenschaften: Betrifft das gesamte System oder grosse Teilsysteme. Hat direkte Auswirkungen auf nicht-funktionale Anforderungen (NFRs) wie Durchsatz, Verfügbarkeit, Sicherheit und Skalierbarkeit.

   - Typische Beispiele: Schichtenarchitektur (Layered / N-Tier): Trennung in Präsentation, Business-Logik und Datenhaltung. Event-Driven Architecture (EDA): Lose gekoppelte Dienste, die über asynchrone Events (z. B. via Kafka oder NATS) kommunizieren. Microservices: Aufteilung einer Anwendung in eigenständig deploybare, spezialisierte Dienste. Client-Server / Peer-to-Peer: Grundlegende Verteilungsmodelle.


2. *Entwurfsmuster / Design Patterns (Mikro-Ebene).* 
  Ein Entwurfsmuster beschreibt eine bewährte, wiederverwendbare Lösung für ein konkretes, lokal begrenztes Programmierproblem innerhalb eines Moduls oder einer Komponente. Die klassische Sammlung stammt von der Gang of Four (GoF).

   - Eigenschaften: Löst Probleme auf Ebene von Klassen, Objekten, Schnittstellen oder Funktionen. Ist unabhängig von der gewählten Gesamtarchitektur (ein Singleton funktioniert in einer Monolithen- wie in einer Microservice-Architektur gleichermassen).
   
   - Klassifizierungen & Beispiele:
     - Erzeugungsmuster (Creational): Steuern die Objekterstellung (z. B. Factory Method, Singleton, Builder).
     - Strukturmuster (Structural): Kombinieren Klassen und Objekte zu grösseren Strukturen (z. B. Adapter, Decorator, Facade).
     - Verhaltensmuster (Behavioral): Regeln die Kommunikation und Verantwortungsverteilung zwischen Objekten (z. B. Strategy, Observer, Command).

Bezeichnenderweise tauchen Microservices in den gängigen Gegenüberstellungen auf beiden Seiten auf: als Bestandteil der Softwarearchitektur (siehe die Tabelle in der Einführung) und als Architekturmuster der Systemarchitektur. Schon das zeigt, dass die Grenze zwischen beiden Bereichen in der herkömmlichen Sicht nicht sauber gezogen ist.

Bei genauerer Betrachtung kann man feststellen, dass sich zwar die Ausprägungen in den Dimensionen unterscheiden, dies aber nicht zwingend eine Auswirkung auf die zugrundeliegenden Muster hat. Diese werden in beiden Bereichen lediglich anders umgesetzt. Man sollte also zwischen den eigentlichen Mustern und deren Implementierungen oder Implementierungsmustern in den beiden Bereichen unterscheiden.

Obwohl Architekturmuster (Makro-Ebene) und Entwurfsmuster (Mikro-Ebene) auf unterschiedlichen Skalierungsebenen operieren, basieren viele von ihnen auf denselben grundlegenden Prinzipien der Informatik: Entkopplung, Abstraktion, Verantwortungsverteilung und Flusssteuerung. Einige Entwurfsmuster sind im Grunde konzeptionelle Äquivalente oder Bausteine von Architekturmustern, die lediglich in einen systemweiten bzw. netzwerkweiten Kontext gehoben wurden.

Hier sind einige Paare von im Prinzip analogen Mustern:
1. n-Tier-Architektur: Die Softwarekomponenten interagieren entlang eines Schichtenmodells.
  - Entwurfsmuster: Über eine Präsentations-, Domänen- und Datenschichtung gliedert sich die Struktur einer Softwarekomponente anhand aufeinander aufbauender Funktionalitäten.
  - Architekturmuster: n-Tier-Architektur bezeichnet in verteilten Systemen die physische Verteilung der Schichten auf verschiedene Rechnerknoten im Netzwerk (z. B. ein 3-Tier-Modell mit Client-Maschine, Applikationsserver-Cluster und separatem Datenbankserver).
2. Objekttyp-basierte Architektur: Die einzelnen Teile sind anhand der Bedeutung ihrer Daten und darauf agierender Operationen gekapselt.
  - Entwurfsmuster: Objektorientierte Strukturierung des Codes in Klassen und deren Instanzen und u. U. unterstützt durch Vererbung.
  - Architekturmuster: Microservice-Architekturen organisiert nach abgeschlossenen Funktionsbereichen zusammen mit ihren Daten.
3. Vermittlung von Kommunikation: Mediator $\leftrightarrow$ Enterprise Service Bus (ESB) / Event Broker
  - Entwurfsmuster (Mediator): Reduziert die direkten Abhängigkeiten zwischen mehreren Klassen, indem ein zentrales Mediator-Objekt eingeführt wird. Alle Kommunikationspartner sprechen nur noch mit dem Mediator, statt direkt miteinander.
   Auch Formen der Inversion of Control, etwa Callback-Registrierungen, lassen sich als eine Art Event-Bus verstehen. Das kann über einen separaten Mediator über Selektoren erfolgen oder aber durch kontextspezifische Registrierungen (z. B. Java Swing).
  - Architekturmuster (ESB / Event Broker / Message Broker): Skaliert dieses Prinzip auf verteilte Microservices oder Subsysteme. Ein zentraler Message-Broker (wie Kafka, NATS oder RabbitMQ) oder ein ESB entkoppelt die Dienste, sodass Sender und Empfänger keine Punkt-zu-Punkt-Verbindungen kennen müssen.
4. Trennung von Zuständigkeit und Daten: Model-View-Controller (MVC) $\leftrightarrow$ Client-Server-Architektur
 - Entwurfsmuster (MVC): Teilt eine einzelne Anwendungskomponente strikt in Datenhaltung (Model), Darstellung (View) und Steuerung (Controller) auf.
 - Architekturmuster (Client-Server/Layered): Wendet diese strikte Rollentrennung auf das gesamte System oder Netzwerk an. Der Client übernimmt die Präsentations- und Eingabelogik (View/Controller), während der Server als eigenständiger Knoten für Datenhaltung und Geschäftslogik zuständig ist (Model) und weiter zwischen Diensten zur Umsetzung der Geschäftslogik und dem Geschäftsmodell unterscheiden kann. Diese Zuordnung beschreibt allerdings nur die übliche Ausprägung mit einem menschlichen Benutzer; was das Client-Server-Muster eigentlich ausmacht, untersucht der Artikel [Über die Schwierigkeit, Architekturmuster genau zu erfassen](clientserver.md).
5. Asynchrone Entkopplung: Observer $\leftrightarrow$ Publish-Subscribe (Pub/Sub) / Event-Driven Architecture
  - Entwurfsmuster (Observer): Ein Objekt (Subject) führt eine Liste von abhängigen Objekten (Observers) und benachrichtigt diese automatisch bei Zustandsänderungen (Publish-Subscribe im Kleinen).
  - Architekturmuster (Event-Driven / Pub-Sub): Hebt dieses Prinzip auf Systemebene. Dienste oder Microservices publizieren Events in einen Event-Stream oder Message-Bus, und andere Dienste abonnieren diese Events, ohne dass der Absender die Empfänger kennen muss.
6. Synchrone vs. asynchrone Beauftragung
 - Entwurfsmuster: Durch die Verwendung von Kanälen (Channels) werden Beauftragungen von der Resultaterzeugung durch Threads oder ähnliche parallele Ausführungseinheiten entkoppelt.
 - Architekturmuster: z. B. Verwendung von Prozessen zur Beauftragung über IPC oder Shared-Memory-Mechanismen auf einem Rechner.
7. Einheitsschnittstelle für komplexe Subsysteme: Facade $\leftrightarrow$ API Gateway / Backend for Frontend (BFF)
 - Entwurfsmuster (Facade): Bietet eine vereinfachte, einheitliche Schnittstelle zu einer komplexen Gruppe von Klassen oder einem Subsystem.
 - Architekturmuster (API Gateway / BFF): Dient als einheitlicher Einstiegspunkt für eine Microservice-Architektur. Das Gateway verbirgt die Vielzahl interner Dienste (Auth-Dienste, Fachdienste) hinter einer einzigen Schnittstelle und kümmert sich um Routing, Lastverteilung und Aggregation.
8. Austauschbare Algorithmen: Strategy $\leftrightarrow$ Microservice-Architektur / Plugin-Architektur
 - Entwurfsmuster (Strategy): Ermöglicht es, das Verhalten eines Objekts zur Laufzeit auszutauschen, indem austauschbare Algorithmen hinter einer einheitlichen Schnittstelle gekapselt werden.
 - Architekturmuster (Microservices / Plugin-Architektur): Verfolgt dasselbe Prinzip auf Systemebene. Eine Funktion wird hinter einer standardisierten Schnittstelle gekapselt, sodass ihre Implementierung ausgetauscht werden kann, ohne dass das Gesamtsystem davon berührt wird, solange die Schnittstelle eingehalten wird. Bei Microservices kann so ein einzelner Dienst durch eine alternative Implementierung ersetzt werden. Bei einer Plugin-Architektur stehen typischerweise sogar mehrere Implementierungen gleichzeitig zur Auswahl, z. B. die Netzwerk- und Storage-Plugins von Kubernetes (CNI, CSI).
9. Zugriffskontrolle und Vorverarbeitung: Proxy $\leftrightarrow$ API-Gateway / Reverse Proxy (z. B. Nginx)
 - Entwurfsmuster (Proxy): Schaltet ein Stellvertreterobjekt vor das eigentliche Objekt, um Zugriffe zu kontrollieren, Daten zu cachen oder Lazy Loading zu ermöglichen.
 - Architekturmuster (Reverse Proxy / API Gateway): Schaltet einen Server vor die eigentliche Anwendungsarchitektur, um netzwerkweit Sicherheitsprüfungen, SSL-Termination, Caching und Lastverteilung (Load Balancing) durchzuführen.

Damit ergibt sich ein drittes Problemfeld:

III. Vermischung von grundlegenden Architekturmustern mit deren Implementierung oder Anwendung in den verschiedenen Architekturbereichen.

Im Ergebnis werden Muster immer wieder neu erfunden bzw. unter neuen Namen beschrieben, statt die Umsetzungsmöglichkeiten grundlegender Muster in den verschiedenen Bereichen zielgerichtet auszuloten und Ähnlichkeiten auf den verschiedenen Ebenen auszunutzen. So wird dasselbe Prinzip der Benachrichtigung über Zustandsänderungen im Code als Observer bzw. Listener, auf Systemebene als Publish-Subscribe über einen Message-Broker und in Kubernetes als Watch-Mechanismus des API-Servers jeweils eigenständig beschrieben.

Besonders deutlich werden die Äquivalenzen bei der Programmierung paralleler Programme: Go-Routinen, die über Channels miteinander kommunizieren, entsprechen autonomen Diensten, die über Message-Queues kommunizieren, und ein Pool von Worker-Threads an einer gemeinsamen Queue entspricht horizontal skalierten, zustandslosen Instanzen hinter einem Load-Balancer.

## Klare Trennung der Bedeutung der Begriffe

Die Probleme I und II haben eine gemeinsame Ursache: Die Systemarchitektur trennt verschiedene Rollen nicht sauber und ordnet sie nicht klar den jeweiligen Verantwortungsbereichen zu.

Zunächst scheint es angebracht, zwischen den Möglichkeiten und Fähigkeiten einer Architektur und deren Umsetzung oder Abbildung auf einer konkreten Ausführungsumgebung zu unterscheiden, also zwischen der Ebene der reinen Software als instanziierbarer Ausführungseinheit und ihrer Umsetzung für einen bestimmten Typ von Ausführungsumgebung bzw. in einer konkreten Installation.

### Ausführungsumgebung

Eine Ausführungsumgebung ist dabei wie folgt definiert:
> Eine *Ausführungsumgebung* ist die Menge aller technischen und logischen Elemente und deren Provisionierungsschnittstelle, die beim Deployment eines Softwaresystems genutzt werden können, um die Software in konkrete Instanzen auf dieser Umgebung zu überführen.

Das können im einfachsten Fall dedizierte Computer mit ihren Netzwerken und IP-Adressen sein oder auch dynamische Umgebungen wie IaaS-Provider (z. B. AWS) oder komplexere Systeme zur transparenten Verteilung von Softwarebestandteilen auf unabhängige Ausführungselemente, wie z. B. Kubernetes.

> Mit *technischen Elementen* sind direkte technische Elemente zur Ausführung von Systemoperationen und Funktionen gemeint, also z. B. IP-Adressen, VMs, Load-Balancer oder Netzwerke. *Logische Elemente* sind künstliche Deployment-Konstrukte, die durch die Ausführungsumgebung selbstständig auf andere logische und letztlich technische Elemente abgebildet werden.

### Splitten des Begriffs der Systemarchitektur

<p align="center">
  <img src="../media/separation.png" style="width:50%" />
  </p>

Auch hier muss wieder zwischen den verschiedenen Interpretationsebenen unterschieden werden. 
Häufig wird die Ebene aus dem Kontext deutlich. Wenn es allerdings gerade um die Bedeutung der verschiedenen Ebenen in Relation zueinander geht, muss explizit auf die gemeinte Ebene Bezug genommen werden.
Im Folgenden wird die jeweilige Ebene deshalb möglichst ausdrücklich benannt, auch wo es nicht zwingend nötig wäre.

Um die Ausführungsumgebung auf der Typ-Ebene zu berücksichtigen, also die Menge der unterstützten Elementtypen, wird der Begriff der Systemarchitektur in zwei verschiedene Architekturbereiche unterteilt:

> Die *abstrakte Systemarchitektur* beschreibt in Ergänzung der Softwarearchitektur die Gliederung der Software in autonome, deploybare Softwarekomponenten mit ihren Fähigkeiten und den Regeln, die für ihre Instanziierung gelten.

Dazu zählen insbesondere Angaben, ob und wie eine solche autonome Komponente horizontal skalierbar ist und nach welchen Regeln potenzielle Zustände behandelt werden (müssen).

Die abstrakte Systemarchitektur ist damit klar von der Softwarearchitektur getrennt (vgl. Problem II), auch wenn beide typischerweise in der Verantwortung der Entwicklung liegen. Während die Softwarearchitektur die innere Struktur der Komponenten beschreibt, beschreibt die abstrakte Systemarchitektur die Komponenten nach aussen als deploybare Einheiten, mit genau den Fähigkeiten und Beschränkungen, die für ihre Abbildung auf Ausführungsumgebungen relevant sind. Sie ist ein eigenständiges Modell und bildet die explizite Schnittstelle zur konkreten Systemarchitektur.

> Die *konkrete Systemarchitektur* ist das Ergebnis der Abbildung der Elemente der abstrakten Systemarchitektur auf Elementkombinationen eines spezifischen Typs von Ausführungsumgebung. Elemente sind hierbei gedachte Instanzen von durch die Ausführungsumgebung unterstützten Elementtypen.

Angewendet auf das bereits weiter oben genannte Beispiel würde das grob Folgendes bedeuten:

Als Ausführungsumgebung (Typ) soll Kubernetes dienen. Die Applikationskomponente wird auf ein *Deployment* abgebildet, die Datenbankkomponente auf ein *StatefulSet* mit *PersistentVolumeClaim*. Das Applikations-*Deployment* wird über einen *Service* erreichbar gemacht, der seinerseits über einen *Ingress* (non-sticky) nach aussen veröffentlicht wird. Zur Skalierbarkeit wird ein *HorizontalPodAutoscaler* verwendet.

Mit der konkreten Systemarchitektur ist jetzt beschrieben, wie der Webshop auf einem bestimmten Typ von Ausführungsumgebung zum Laufen gebracht werden kann. Um ihn tatsächlich zu installieren, muss die konkrete Systemarchitektur auf einer bestimmten Instanz der Ausführungsumgebung instanziiert werden, also auf einem bestimmten Kubernetes-Cluster. Welche Elemente in welchem Cluster und Namensraum zu einer Instanz des Softwaresystems beitragen, beschreibt die konkrete Systemarchitektur dagegen nicht.

Die Trennung folgt damit demselben Vorgehen wie das Verhältnis von Komponente und Komponentenmodell im Artikel [Der Begriff der Komponente](component.md#trennung-von-komponente-und-komponentenmodell): Eine von der Ausführungsumgebung unabhängige Beschreibung wird erst durch die Bindung an einen Kontext kontrolliert konkretisiert. Der Typ der Ausführungsumgebung übernimmt dabei die Rolle des Komponentenmodells.

### Deployment-Modell

Um zu beschreiben, wie eine konkrete Systemarchitektur auf einer konkreten Instanz eines bestimmten Typs von Ausführungsumgebung instanziiert wird, ist ein weiteres Modell notwendig. Es ist kein Architekturmodell, da es lediglich eine Instanziierung der bereits beschriebenen konkreten Systemarchitektur für eine dedizierte Instanz der Ausführungsumgebung ist. Wir nennen es Deployment-Modell.

> Ein *Deployment-Modell* beschreibt die Instanziierung einer konkreten Systemarchitektur auf einer Instanz des Typs von Ausführungsumgebung, für den die Architektur entworfen wurde.

Die Elemente eines Deployment-Modells sind damit durch den Typ der Ausführungsumgebung und die für eine solche Umgebung entworfene konkrete Systemarchitektur vorgegeben.

Damit ergeben sich drei aufeinander aufbauende Ebenen:
- Die *abstrakte Systemarchitektur* beschreibt die deploybaren Softwarekomponenten mit ihren Fähigkeiten und Beschränkungen, unabhängig von einer Ausführungsumgebung.
- Eine *konkrete Systemarchitektur* beschreibt, wie das durch die abstrakte Systemarchitektur beschriebene System auf einem bestimmten Typ von Ausführungsumgebung deployt werden kann. Sie ist gewissermassen eine Instanz der abstrakten Systemarchitektur für diesen Typ.
- Ein *Deployment-Modell* beschreibt die Instanziierung einer konkreten Systemarchitektur auf einer dedizierten Instanz der Ausführungsumgebung. Es ist damit die Instanz der konkreten Systemarchitektur in dieser Umgebung.


<p align="center">
  <img src="../media/deploymentmodel.png" style="width:60%" />
  </p>

Im obigen Szenario wird also das *Deployment* der Applikationskomponente mit dem Namen *webshop* im Namensraum *myshop* des Clusters *k8s* instanziiert. Auch die Identität einer Ausführungsumgebung (hier k8s) kann eine Rolle spielen, falls Softwaresysteme mehrere Cluster überspannen.

Nun kommen die logischen Elemente einer Ausführungsumgebung ins Spiel. Nicht alle Elemente der konkreten Systemarchitektur des Webshops für Kubernetes beschreiben bereits technische Elemente auf der eigentlichen Ausführungsebene. Ein *Deployment* spezifiziert, welche *Images* (also die Softwarekomponenten des Webshops) in welcher Konfiguration und Skalierung laufen sollen. Die konkrete Skalierung selbst wird durch den Autoscaler bestimmt. Die Ausführungsumgebung selbst sorgt dafür, dass entsprechende technische Ausführungselemente (hier *Pods*) erzeugt werden. Das *Deployment* ist damit ein solches logisches Element.

Obwohl das Deployment-Modell konkrete Elemente beschreibt, erfasst es nicht alle technischen Elemente, die zu einem Zeitpunkt in der Umgebung existieren. Mehr noch: Deren Menge ändert sich über die Zeit. Das Modell ist also nicht ausreichend, um ein laufendes System vollständig zu beschreiben. Dennoch ist es relevant, da es beschreibt, wie die konkrete Systemarchitektur auf einer konkreten Ausführungsumgebung instanziiert wird.

### Runtime-Komponenten-Modell

Ein Deployment-Modell kann höherwertige, logische Elemente enthalten, aus denen die Ausführungsumgebung selbstständig weitere logische und/oder technische Elemente erzeugt. Die tatsächliche Umsetzung einer konkreten Systemarchitektur auf einer Instanz der Ausführungsumgebung beschreibt es daher nicht vollständig. Es muss durch ein weiteres Modell ergänzt werden, das auch diese variablen, von der Ausführungsumgebung erzeugten Elemente umfasst.

<p align="center">
  <img src="../media/runtimecomponentmodel.png" style="width:70%" />
  </p>

> Das *Runtime-Komponenten-Modell* beschreibt die vollständige Menge an Elementen einer Ausführungsumgebung (Instanz) eines Softwaresystems, ihre Beziehungen zueinander und ihre Beziehung zu den Elementen des Deployment-Modells zu einem bestimmten Zeitpunkt.

Dieses Modell ist kein manuell entworfenes Modell; seine Elemente entstehen aus der Kombination des Deployment-Modells und Aktionen der Ausführungsumgebung selbst. Es
kann also nur beobachtet werden. Dabei ist es notwendig, dass die Ausführungsumgebung die Zuordnung von technischen Elementen zu den Elementen des Deployment-Modells erlaubt.

Unter Umständen sind dabei mehrere Infrastrukturschichten eingeschlossen. So erzeugt ein *Service*, der von ausserhalb des Clusters erreichbar sein soll, je nach der für den Cluster verwendeten Infrastruktur beispielsweise einen Load-Balancer der Infrastruktur. Dieser ist auf der Cluster-Ebene nicht direkt sichtbar, sondern nur durch Attribute auf beiden Seiten identifizierbar. 

Das Runtime-Komponenten-Modell kann sich über viele Detaillierungsgrade erstrecken. Je nach Betrachtungsweise könnten auch die Hypervisoren der Kubernetes-Knoten und deren Umsetzung auf Seiten der verwendeten Infrastruktur mit eingeschlossen werden. Ausführungsumgebungen sind also typischerweise ineinander geschachtelt. Beispielsweise lebt ein Datenbank-Schema (als Umgebung für Tabellen) in einer Datenbank, die auf VMs eines IaaS-Providers läuft. Diese wiederum liegen jeweils auf einem oder mehreren Hypervisoren. In der Praxis wird diese Schichtung aber nur bis zu den für den Beobachtenden interessanten (oder auch beeinflussbaren oder sichtbaren) Schichten verfolgt.

### Zuordnung der Verantwortlichkeiten

Mit dieser Gliederung lassen sich die Verantwortungsbereiche, die in der herkömmlichen Zweiteilung vermischt werden, klar zuordnen:

| Modell | Interpretationsebene | Verantwortlich |
|---|---|---|
| Softwarearchitektur | Typ | Entwicklung der jeweiligen Softwarekomponente |
| Abstrakte Systemarchitektur | Typ (unabhängig von der Ausführungsumgebung) | Entwicklung bzw. Hersteller des Softwaresystems |
| Konkrete Systemarchitektur | Typ (für einen Typ von Ausführungsumgebung) | Hersteller (z. B. als mitgelieferte Referenz-Deployments) oder Betreiber bzw. Plattform-Teams |
| Deployment-Modell | Instanz | Betreiber der jeweiligen Installation |
| Runtime-Komponenten-Modell | Instanz (zu einem Zeitpunkt) | wird von der Ausführungsumgebung erzeugt und vom Betrieb beobachtet |

Die konkrete Systemarchitektur bildet dabei die Schnittstelle zwischen der Entwicklung der Software und ihrem Betrieb. Sie kann vom Hersteller für verbreitete Typen von Ausführungsumgebungen bereitgestellt werden, kann aber ebenso von einem Betreiber für eine eigene Umgebung entworfen werden. Voraussetzung dafür ist, dass die abstrakte Systemarchitektur die Fähigkeiten und Beschränkungen der Komponenten vollständig beschreibt. Gerade für Komponenten anderer Hersteller und für den souveränen Betrieb lokaler Instanzen ist diese Trennung entscheidend. In DevOps-Szenarien, in denen Entwicklung und Betrieb in einer Hand liegen, fallen die Verantwortungsbereiche dagegen wieder zusammen; die Unterscheidung der Modelle bleibt aber auch dort sinnvoll, da sie die Abhängigkeit von einem bestimmten Typ von Ausführungsumgebung sichtbar macht.

#### Variable Zuordnung und Sollbruchstellen

Die Übergänge zwischen den Modellen markieren Sollbruchstellen: An ihnen kann die Verantwortung von einer Partei auf eine andere übergehen. Welche Partei welche Modelle verantwortet, ist dabei nicht festgelegt, sondern ergibt sich aus dem jeweiligen Szenario:

- **Hersteller liefert nur die Software.** Der Hersteller verantwortet Softwarearchitektur und abstrakte Systemarchitektur. Konkrete Systemarchitekturen entstehen beim Betreiber oder werden von Dritten bereitgestellt, etwa von einer Community für eine bestimmte Plattform oder von einem Cloud-Anbieter als verwalteter Dienst. Die Sollbruchstelle liegt zwischen abstrakter und konkreter Systemarchitektur.
- **Hersteller liefert konkrete Systemarchitekturen mit.** Zusätzlich zur Software stellt der Hersteller fertige Umsetzungen für verbreitete Typen von Ausführungsumgebungen bereit, z. B. Helm-Charts oder Kubernetes-Operatoren, Infrastruktur-Templates für IaaS-Anbieter. Der Betreiber verantwortet nur noch das Deployment-Modell, also die Instanziierung in seiner Umgebung. Die Sollbruchstelle verschiebt sich zwischen konkrete Systemarchitektur und Deployment-Modell.
- **Plattform-Team im Unternehmen.** Ein internes Plattform-Team entwirft konkrete Systemarchitekturen für die eigene Plattform, und zwar für eigene wie für zugekaufte Software. Die Teams, die einzelne Installationen betreiben, erstellen nur noch Deployment-Modelle. Hier liegt die konkrete Systemarchitektur bei einer dritten Partei, weder bei der Entwicklung noch beim Betrieb der einzelnen Installation. Gerade wenn eigene und zugekaufte Software gemeinsam in einer eigenen Installation betrieben werden, sollte so eine möglichst einheitliche Architektur verfolgt werden, etwa für Netzwerk, Sicherheit, Monitoring oder Datenhaltung, unabhängig davon, welche konkreten Systemarchitekturen die einzelnen Hersteller vorsehen.
- **Integration fremder Komponenten.** Verwendet ein Softwaresystem Komponenten anderer Hersteller, wird deren abstrakte Systemarchitektur Teil der eigenen. Die konkrete Systemarchitektur des Gesamtsystems muss die Fähigkeiten und Beschränkungen aller beteiligten Komponenten berücksichtigen, ohne deren Entwicklung beeinflussen zu können.
- **DevOps bzw. SaaS.** Alle Modelle liegen in einer Hand, und die Sollbruchstellen sind zunächst nicht sichtbar. Soll das System jedoch später zusätzlich als lokale Instanz in fremden Umgebungen betrieben werden, z. B. aus Gründen der digitalen Souveränität, müssen abstrakte und konkrete Systemarchitektur nachträglich voneinander getrennt werden. Das ist meist aufwendig, wenn die Trennung von Anfang an nicht angelegt war.

Damit eine Sollbruchstelle tatsächlich trägt, muss die jeweils höhere Ebene vollständig und ausdrücklich beschrieben sein. Das Beispiel des Webshops zeigt, warum: Die Entscheidung, den Session-Zustand über Cookies bzw. URL-Parameter zu führen, ermöglicht erst konkrete Systemarchitekturen ohne Stickiness. Bleibt eine solche Eigenschaft implizit, oder setzt eine Komponente umgekehrt stillschweigend Stickiness oder lokalen persistenten Speicher voraus, kann eine andere Partei keine tragfähige konkrete Systemarchitektur entwerfen. Die Software funktioniert dann nur in der Umgebung, für die sie ursprünglich gedacht war.

Eine Sollbruchstelle ist damit zugleich eine Schnittstelle zwischen den beteiligten Parteien. An ihr können Anforderungen in beide Richtungen formuliert und verhandelt werden: Ein Betreiber oder Plattform-Team kann vom Hersteller bestimmte Fähigkeiten einfordern, etwa horizontale Skalierbarkeit ohne Stickiness, während der Hersteller seinerseits Voraussetzungen an die Ausführungsumgebung stellen kann. Wie jede Schnittstelle trägt sie aber nur, wenn sie explizit ausgeprägt ist. Eine nur implizit vorhandene Sollbruchstelle bietet keine Grundlage für eine solche Verhandlung; Konflikte zeigen sich dann erst bei der Umsetzung.

Daraus ergeben sich auch Anforderungen an die Hersteller. Je weniger Annahmen eine abstrakte Systemarchitektur über ihre spätere Umsetzung trifft und je klarer sie die verbleibenden Beschränkungen benennt, desto besser lässt sich die Software in eine vorgegebene, einheitliche konkrete Systemarchitektur einfügen, wie sie etwa ein Plattform-Team definiert. Die Qualität einer abstrakten Systemarchitektur bemisst sich damit nicht nur an der Software selbst, sondern auch daran, welchen Raum an konkreten Systemarchitekturen sie zulässt.

All das setzt voraus, dass die beteiligten Bereiche überhaupt benannt und mit einer definierten Bedeutung versehen werden können. Erst die begriffliche Trennung von abstrakter Systemarchitektur, konkreter Systemarchitektur und Deployment-Modell schafft eine gemeinsame Sprache, in der die Parteien über Zuständigkeiten, Sollbruchstellen und Anforderungen sprechen können. Mit dem herkömmlichen, ungeteilten Begriff der Systemarchitektur ist das nicht möglich: Was nicht unterschieden werden kann, kann weder zugeordnet noch verhandelt werden.

### Self-Adaptation

Self-Adaptation lässt sich entlang der eingeführten Modelle in drei grundsätzliche Klassen aufteilen:

1. *Anpassung der Anwendung:* Spezifische Anwendungskomponenten werden über speziell dafür vorgesehene Schnittstellen beeinflusst, etwa durch Konfiguration oder Verhaltenssteuerung. Diese Anpassungen sind applikationsspezifisch und müssen von der Software selbst vorgesehen sein.
2. *Änderung des Deployment-Modells:* Die Instanziierung der konkreten Systemarchitektur wird verändert, z. B. durch zusätzliche Instanzen von Komponenten oder die Ausdehnung auf weitere Umgebungen. Dies liegt in der Verantwortung des Betriebs bzw. einer von ihm eingesetzten Steuerung als Teil des System-Managements.
3. *Änderung des Runtime-Komponenten-Modells:* Die Ausführungsumgebung passt auf Basis ihrer eigenen Mechanismen und der logischen Elemente des Deployment-Modells die technischen Elemente selbstständig an.

Zur dritten Klasse zählt bereits ein Teil der logischen Elemente einer Ausführungsumgebung; sie bilden eine generische Form der Self-Adaptation. Das gilt nicht für Elemente, die lediglich eine formale Umsetzung auf eine statische Gruppe anderer (technischer) Elemente beschreiben, sondern nur für solche, die eine dynamische Anpassung auf Basis des aktuellen Systemzustands beschreiben, etwa ein *HorizontalPodAutoscaler*. Alle Anpassungen, die allein mit Standardmetriken auf der Ebene der Ausführungsumgebung möglich sind, übernimmt damit die Umgebung selbst.

In unserem Beispiel der Kubernetes-Ausführungsumgebung findet die dritte Klasse sogar auf mehreren Ebenen statt:
- *Bezogen auf die Anwendungsinstanz:* Abhängig von Metriken der *Pods* und von umgebungsspezifischen Fehlern (z. B. Crash wegen Speichermangel oder Problemen auf Cluster-Knoten) werden *Pods* hinzugefügt oder entfernt, um auf Fehler oder ein verändertes Nutzungsprofil zu reagieren. Die Anpassung betrifft zwar die Anwendung, wird aber vollständig durch Mechanismen der Ausführungsumgebung umgesetzt. Die Anwendungskomponenten müssen dazu höchstens Metriken bereitstellen. Das Änderungsmanagement entsprechend dem MAPE-K-Modell wird komplett durch die Umgebung gewährleistet und erfordert keine anwendungsspezifische Lösung.
- *Bezogen auf die Ausführungsumgebung selbst:* Der Kubernetes-Cluster ist hier selbst die Anwendung und passt sich an veränderte Last- oder Fehlersituationen an, indem z. B. über einen Cluster-Autoscaler weitere Knoten hinzugefügt werden, um einer sich verändernden Zahl an *Pods* Rechnung zu tragen.

Änderungen des Deployment-Modells (Klasse 2) sind beispielsweise erforderlich, falls keine entsprechenden logischen Elemente in der Ausführungsumgebung bereitgestellt werden oder strukturelle Änderungen des Deployments notwendig werden. Dies könnte z. B. die Ausbreitung des Deployments auf mehrere Kubernetes-Cluster sein oder zusätzliche Softwareinstanzen für bestimmte Nutzungsprofile oder neue Nutzergruppen.

Solche Anpassungen sind allerdings nur möglich, wenn sie in der Architektur vorgesehen sind. Für die Ausbreitung auf mehrere Cluster muss die abstrakte Systemarchitektur eine Verteilung der betroffenen Komponenten erlauben, und die konkrete Systemarchitektur muss eine entsprechende Umsetzung vorsehen, etwa eine clusterübergreifende Lastverteilung. Der Anpassungsplan der Self-Adaptation nimmt dann lediglich eine Erweiterung des Deployment-Modells vor. Ein Beispiel dafür ist Gardener, ein Kubernetes-as-a-Service-System (KaaS). Seine Architektur sieht vor, dass Teile seines Deployments auf weitere Cluster (sogenannte Seeds) in beliebigen Regionen und bei unterschiedlichen Hyperscalern ausgedehnt werden können. Die dazu notwendigen Änderungen führt Gardener vollständig selbstständig aus; angestossen wird eine solche Erweiterung heute allerdings meist noch durch eine einfache manuelle Anforderung. Für eine echte Self-Adaptation fehlt im Prinzip nur ein weiterer Controller, der die Erzeugung neuer Seeds bei verändertem Nutzungsprofil auslöst. Self-Adaptation bewegt sich damit immer innerhalb des Möglichkeitsraums, den die Architektur eröffnet.

## Grundlegende Architekturmuster

<p align="center">
  <img src="../media/patterns.png" style="width:50%" />
  </p>

Der dritte Problembereich bezieht sich auf die architektonischen Muster und ihre Bedeutung in den beiden Architekturbereichen der abstrakten Systemarchitektur und der Softwarearchitektur. Wie wir gesehen haben, lassen sich viele, wenn nicht sogar die meisten der in diesen Bereichen identifizierten Muster als technische Umsetzungen grundsätzlicherer Struktur- und Interaktionsmuster betrachten.

Es bietet sich daher an, diese Muster zunächst unabhängig von den beiden Architekturbereichen zu betrachten und grundsätzlicher zu formulieren. Dies soll hier nur anhand einiger weniger Beispiele erfolgen, um die dahinterstehende Idee zu verdeutlichen.

Solche grundlegenden Muster sind dabei nicht an eine bestimmte Ebene gebunden. Sie lassen sich im Prinzip auf allen Dekompositionsebenen eines Softwaresystems anwenden: von der Aufteilung eines Systems in Subsysteme und deploybare Komponenten über die innere Struktur einzelner Komponenten bis hin zu Modulen, Klassen und Funktionen.

Am Anfang steht der Wunsch, die Funktionalität von Software und Softwaresystemen zu strukturieren, um bei nicht trivialen Anwendungen separat handhabbare, kleinere, überschaubare Einheiten mit einem fest umrissenen funktionalen Fokus betrachten zu können.

### Interaktionsmuster

Teilt man Funktionalität auf, müssen die Teile (programmatisch) miteinander interagieren.
  
Naheliegend ist hier das grundlegende Beauftragungsmuster (Request-Response/Consumer-Provider). Auch wenn dies trivial erscheint, ist es doch die gemeinsame Basis nahezu aller anderen Muster.

Dabei wird zwischen den Einheiten eine Schnittstelle etabliert. Sie beschreibt:
   - die Funktion,
   - die zu übergebenden Daten,
   - die gelieferten Resultate
   - sowie die Vor- und Nachbedingungen.

Eine solche Interaktion kann in zwei Varianten erfolgen:
   - *synchron*: Der Aufrufer wartet, bis das Ergebnis des Aufrufs vorliegt und bekommt direkt die Ergebnisse geliefert.
   - *asynchron*: Der Aufrufer setzt einen Aufruf (Request) ab, wartet jedoch nicht auf dessen Erfüllung. Stattdessen wird ein separater Mechanismus zur Synchronisation mit dem Resultat verwendet.

Für die Resultatsynchronisation gibt es wiederum mehrere Muster:
   - Polling: Der Aufrufer fragt aktiv zu selbstgewählten Zeitpunkten, ob bereits ein Ergebnis vorliegt und ob die Operation abgeschlossen ist.
   - Callback: Bei Abschluss der Operation oder bei Verfügbarkeit von Zwischenresultaten erfolgt ein Callback an eine beim Aufruf mitgeteilte Operation.

Darüber lässt sich das Verhalten von Implementierungen für herkömmliche Prozeduraufrufe, objektbasierte Methodenaufrufe, Nachrichtenaustausch, Interaktion von Threads oder Coroutinen, aber auch die Beauftragung zwischen verteilten Komponenten, wie Client-Server-Beziehungen, HTTP(S) oder RPC-Requests (mit oder ohne Callbacks) ableiten und beschreiben.

Statt dedizierter Aufrufe kann die Interaktion auch durch die Übertragung eines Datenstroms (Stream)
erfolgen. Dieser kann strukturiert oder unstrukturiert, unidirektional oder bidirektional sein. Der Sender schickt einen Datenstrom an einen Empfänger, der ihn interpretiert und weiterverarbeitet, bis der Datenfluss endet.
Beide Seiten verwenden dabei Beauftragungen zum Senden oder Empfangen von Datenblöcken. Umgekehrt kann eine Beauftragung auch über ein Protokoll auf einem Datenstrom als Verbindung zwischen zwei Elementen erfolgen.

Dabei wird jedoch die Abstraktionsebene gewechselt. Dies zeigt zweierlei:
- Bei der Beschreibung und Betrachtung solcher Muster muss darauf geachtet werden, nicht verschiedene Abstraktionsebenen oder Detaillierungsgrade zu vermischen, um sauber zwischen einem Muster und seiner Implementierung zu unterscheiden.
- Auf verschiedenen Architektur-, Dekompositions- oder Abstraktionsebenen können die Muster gemischt werden. Das gilt insbesondere auch für Systeme und Subsysteme.

Wie leicht diese Ebenen vermischt werden und welche widersprüchlichen Vorstellungen daraus entstehen, zeigt der Artikel [Über die Schwierigkeit, Architekturmuster genau zu erfassen](clientserver.md) am Beispiel der Client-Server-Architektur.

### Strukturelle Muster

Basierend auf den grundlegenden Interaktionsmustern können weiterführende strukturelle Muster zur Partitionierung von funktionalen Elementen definiert werden.

#### Geschichtete Architektur (n-tier)

Architekturelemente werden aufeinander aufbauenden Schichten zugeordnet. Die Beauftragungsrichtung ist dabei auf eine Richtung beschränkt, von der obersten Schicht abwärts bis zur untersten Schicht. Je nach Variante können parallele Schichten existieren oder Aufrufe Schichten überspringen. 

Im Bereich der abstrakten Systemarchitektur dienen als Elemente autonom agierende Komponenten, die als verschiedene Prozesse auch auf unterschiedliche Rechner verteilt werden können. Dabei werden IPC-Mechanismen oder Netzwerkprotokolle verwendet. Am bekanntesten dürfte hier die 3-Tier-Architektur sein, bei der zwischen Präsentationsebene (UI), Applikation und Datenbank unterschieden wird.

Im Bereich der Softwarearchitektur werden Softwaremodule oder Klassen derartigen Schichten zugeordnet, die die Aufrufrichtung (Funktionen/Module) beschränken. Es kann sich aber auch analog zur abstrakten Systemarchitektur um parallele Ausführungseinheiten handeln (z. B. Threads, Go-Routinen), die über Kanäle (Channels) oder ähnliche Mechanismen programmintern interagieren.

#### Pipeline-Muster

Hierbei durchlaufen Daten nacheinander eine Folge von Verarbeitungseinheiten, um zu einem finalen Ergebnis zu kommen.

Dies ist ein typisches Muster im Bereich der abstrakten Systemarchitektur, bei der autonome Komponenten über Datenströme miteinander verbunden werden. Die Eingangsdaten werden durch alle Verarbeitungsschritte geleitet, dabei können Daten modifiziert, zusätzlich generiert oder gefiltert werden.

Aber auch im Bereich der Softwarearchitektur können analoge Szenarien gefunden werden. Ein typisches Beispiel ist eine Schleife über Eingangsdaten, die an eine geschachtelte Aufrufkette von Verarbeitungsfunktionen übergeben werden. Dabei dienen Resultate eines vorherigen Schritts als Argumente für den jeweils folgenden Verarbeitungsschritt.

#### Schwarzes-Brett-Muster

Hierbei dient ein zentrales Element (das schwarze Brett, z. B. eine Datenbank) als Datenquelle für mehrere unabhängige Verarbeitungseinheiten. Informationen werden über die Veränderung eines gemeinsam genutzten Zustandsmodells in der Datenquelle ausgetauscht.

Im Bereich der abstrakten Systemarchitektur kann es z. B. als eine gemeinsame Datenbank, genutzt durch autonome typ- oder funktionsspezifische Verarbeitungskomponenten, umgesetzt werden. Als Beispiel kann hier die Kubernetes-Controller-APIServer-Architektur zur Umsetzung eines deklarativen Provisionierungssystems dienen.

In der Softwarearchitektur handelt es sich üblicherweise um gemeinsam genutzte Speicherbereiche oder Objektmodelle.

Strukturell handelt es sich damit im Prinzip um eine spezielle Ausprägung des Schichtenmusters mit nur zwei Schichten: Die Verarbeitungseinheiten bilden die obere, die gemeinsame Datenquelle die untere Schicht, und Aufrufe erfolgen nur von oben nach unten. Betrachtet man dagegen die Anordnung der Elemente, gruppieren sich diese sternförmig um das zentrale Element. Damit bildet das Muster den Übergang zur Sternarchitektur.

#### Sternarchitektur oder Hub-and-Spoke

Wie beim Schwarzes-Brett-Muster ordnen sich mehrere Elemente um ein zentrales Element an, das nun allerdings als zentraler Vermittler und nicht nur als reiner Datenspeicher fungiert. Daten und Aufträge können über das zentrale Element an andere verbundene Elemente weitergeleitet werden.

In der abstrakten Systemarchitektur entspricht das beispielsweise einer zentralen Vermittlungskomponente, etwa einem Message-Router oder API-Gateway. In Ausführungsumgebungen findet sich das Muster z. B. als Sterntopologie von Netzwerken wieder.

Im Bereich der Softwarearchitektur fallen z. B. Plugin-Modelle unter dieses Muster, bei denen ein zentraler stabiler funktionaler Kern durch Plugins oder die Implementierung von Erweiterungspunkten (statisch oder dynamisch) ergänzt werden kann. 

#### Event-Bus / Publish-Subscribe

Eine spezialisierte Variante der Sternarchitektur ist ein Event-Bus. Hier reduziert sich das zentrale Element auf die Propagierung von Zustandsänderungen. Verbundene Elemente liefern typisierte Ereignisse oder Zustandsänderungen an andere Elemente, die sich auf für sie interessante Ereignisse registrieren können. Erzeuger und Konsumenten von Ereignissen müssen hierbei nichts voneinander wissen (Entkopplung). 

In der abstrakten Systemarchitektur findet sich der Event-Bus als autonome zentrale Komponente wieder, wie z. B. Redis Pub/Sub oder RabbitMQ, an der sich andere Komponenten registrieren können, um Events zu senden und zu empfangen.

Ein typisches Beispiel ist die Registrierung von Callbacks für spezifische Ereignisse, entweder zentral oder dezentral direkt an Modulen oder Objekten, wie sie häufig in UI-Frameworks wie Java Swing verwendet werden.

#### Objekttyp-basierte Architektur

In diesem Muster werden die Elemente nach klar abgrenzbaren funktionalen Einheiten gegliedert; jedes Element fasst Operationen und Daten unter einem gemeinsamen Dach zusammen. Die Elemente repräsentieren damit bestimmte Typen oder Typgruppen von durch das System verwendeten Objekten und behandeln jeweils alle Objekte ihres Typs. Auf Systemebene ist das Prinzip auch als ressourcenorientierte Architektur bekannt.

Das Muster liegt dem Domain-Driven Design zugrunde, wie es aus der Softwarearchitektur bekannt ist, lässt sich jedoch auch auf die abstrakte Systemarchitektur anwenden.

In der abstrakten Systemarchitektur entspricht es der Microservice-Architektur, bei der ein System nach funktionalen Einheiten strukturiert wird und jeder Service die entsprechenden Operationen mit den dazu notwendigen spezifischen Zuständen (Daten) kapselt. Damit löst sich auch die eingangs festgestellte doppelte Zuordnung auf: Ein Microservice ist als deploybare Einheit Element der abstrakten Systemarchitektur, während seine innere Struktur Gegenstand der Softwarearchitektur ist. Der Zuschnitt der Services orientiert sich dabei häufig an den *Bounded Contexts* des Domain-Driven Design. In spezielleren Fällen können die Daten auch ausgelagert werden (z. B. nach dem Schwarzes-Brett-Muster).

In der Softwarearchitektur entspricht es einem objektbasierten oder -orientierten Design, etwa mit Entitäten und Aggregaten im Sinne des Domain-Driven Design.

#### Kombinatorik

Solche Muster treten häufig in Kombinationen auf, sowohl auf unterschiedlichen Granularitätsebenen als auch auf der gleichen. So dient z. B. der Kubernetes-API-Server sowohl dem Zugriff auf die gemeinsame Datenbasis (Data Plane) als auch der Registrierung der Controller für Zustandsänderungen an dieser Datenbasis. Dabei unterscheiden wir zwischen der *Data Plane* als Datenhaltung, der *Control Plane* als Gesamtheit der Controller und der *Work Plane* als der durch die Control Plane aufgebauten Umgebung. Das weicht bewusst von der in Kubernetes üblichen Zweiteilung ab, in der API-Server und Datenhaltung zur Control Plane zählen.
Der API-Server setzt also sowohl das Schwarzes-Brett-Muster als auch das Event-Bus-Muster um, indem er selbst als Lieferant von Ereignissen dient.

### Replikationsmuster

Die bisher beschriebenen Muster orientieren sich an der Partitionierung oder Verteilung anhand der Funktion von Einheiten (vertical distribution).
Es kann jedoch auch eine Verteilung der Daten vorgenommen werden (horizontal distribution).
Dabei werden die Daten, die zu einer funktionalen Komponente gehören, auf mehrere Instanzen dieser
Komponente verteilt.

Randfälle sind reine Datenlieferanten und rein funktionale Einheiten ohne eigene Daten.

Generell werden dabei die entsprechenden Komponenten horizontal skaliert, um den Durchsatz der Auftragsbearbeitung zu erhöhen oder den Disk/Memory-Fussabdruck einer einzelnen Instanz zu verringern. 

In solchen Szenarien müssen zwei Bereiche unterschieden werden:
- Wie erfolgt die gemeinsame Datenhaltung?
- Wie wird der Zustand einer Folge von Beauftragungen behandelt?

#### Datenhaltung

Dazu ergeben sich verschiedene Szenarien:

- **Skalierung rein funktionaler Komponenten**

  Hält eine Komponente keine zu persistierenden Daten, kann eine beliebige Instanz derselben Komponente jeden Auftrag/Aufruf bearbeiten. Aufrufe können von nutzenden Komponenten an potenziell jede Instanz gerichtet werden.

  Um transparent für den Aufrufer zu bleiben, kann dies durch einen Load-Balancer erfolgen. Werden auch die Aufrufer horizontal skaliert, kann man stattdessen jeder Aufrufer-Instanz feste Instanzen zuordnen (lokale Gruppen mit fester Nutzungsbeziehung) oder beliebige Kombinationen daraus verwenden.


  <p align="center">
  <img src="../media/functional.png" style="width:40%" />
  </p>


  Eine solche Replikation kann sowohl auf Ebene der abstrakten Systemarchitektur erfolgen als auch im Rahmen der Softwarearchitektur innerhalb eines Programms. Im zweiten Fall sind parallele Mechanismen, wie z. B. Threads oder Go-Routinen, beteiligt. Das Load-Balancing wird typischerweise über Queues erreicht. Als typisches Beispiel können Webserver dienen, bei denen Requests durch mehrere Threads bearbeitet werden.

- **Zustandsbehaftete Komponenten**

  Soll eine Komponente skaliert werden, die eigene Daten mit Bedeutung über die einzelne Instanz hinaus hält (anders als z. B. Metriken), gibt es zwei grundsätzliche Muster, diese Daten auf die Instanzen zu verteilen. Die dritte Möglichkeit ist, sie auszulagern. In den ersten beiden Fällen wird im Gegensatz zu rein funktionalen Komponenten typischerweise eine Interaktion zwischen den Instanzen notwendig.

  Hierbei sind sowohl Komponenten, die Funktionen und Daten kombinieren, als auch reine Datenhaltungskomponenten (z. B. etcd) möglich. Im zweiten Fall reduziert sich die API der Komponente auf das Management von Daten. 

  - **Replikation der Daten**

    Jede Instanz der Komponente hält eine Kopie des gesamten benötigten Datenbestands. Änderungen müssen entsprechend über alle Instanzen repliziert werden. Das kann z. B. über Protokolle wie Raft erfolgen.

  - **Verteilung der Daten**

    Jede Instanz enthält nur einen definierten Teil der Daten. Benötigt eine Instanz Daten anderer Instanzen, muss sie diese dort beschaffen. Das geschieht üblicherweise über Peer-to-Peer-Architekturen, z. B. über indexbasierte Architekturen, Hyper-Cube-Architekturen oder ringbasierte Systeme wie Chord.

  - **Auslagerung der Daten**

    Statt selbst Daten zu halten, kann auf eine Kombination anderer Muster zurückgegriffen werden. Es ist also kein eigenständiges Muster, sondern die Kombination der Skalierung rein funktionaler Komponenten mit einem vertikalen Verteilungsmuster. Die Instanzen selbst werden zu rein funktionalen Komponenten und die Datenhaltung wird in eine gemeinsam benutzte Schicht verlagert. Diese kann z. B. eine zentrale Datenbank sein oder eine Komponente zur verteilten Datenhaltung entsprechend dem vorigen Fall. 

Daneben sind beliebige Kombinationen möglich, z. B. die Verwendung eines Caches für häufig benötigte Daten, die als Original nicht auf der jeweiligen Instanz gespeichert sind.

#### Session-basierte Beauftragung

Nicht nur die der Komponente zugrundeliegende Datenhaltung ist als Zustand einer Instanz zu betrachten. Auch eine Folge von Aufträgen kann einen temporären Zustand benötigen. Er muss weder als Systemzustand persistiert noch mit anderen Folgen geteilt werden, dient dem Auftragnehmer aber als Zwischenspeicher für die zusammengehörigen Aufträge. Ein solcher Zustand wird typischerweise als Session bezeichnet.

Für eine solche session-basierte Komponente muss gewährleistet werden, dass die verarbeitende Instanz Zugriff auf den Session-Zustand hat. Das kann über unterschiedliche Mechanismen erfolgen:
- *Der Session-Zustand wird als Teil des Komponentenzustands betrachtet und z. B. über eine Session-Id oder eine User-Identität identifiziert.*
  Eine Session-Id ist nur sinnvoll, falls eine Session im Falle eines Abbruchs durch den Nutzer wieder fortgesetzt werden kann und/oder ein Session-Timeout verwendet wird, um verwaiste Sessions aus dem Komponentenzustand wieder entfernen zu können. Die Verwendung von statischen Keys, wie z. B. einer User-Identität, knüpft die Session hingegen an einen externen Lebenszyklus.
- *Der Session-Zustand wird beim Auftraggeber gehalten.*
  Er wird jeder Beauftragung mitgegeben und das Ergebnis einer Operation liefert den neuen Zustand oder eine Zustandsänderung. (Im Falle von Web-UIs kann dies z. B. über Cookies oder URL-Parameter erfolgen.) Damit kann jeder Auftrag wieder frei über verfügbare Instanzen verteilt werden.
- *Der Session-Zustand wird in einer Instanz gehalten.*
  Dazu muss sichergestellt werden, dass alle Aufträge im Rahmen einer Session durch die gleiche Instanz abgewickelt werden. Eine solche Instanz kann dann wieder (abgesehen vom Session-Zustand) als nicht zustandsbehaftet betrachtet werden.
  - *Verbindungsorientierte Session.*
    Beauftragungen im Rahmen einer Session werden über eine stehende Verbindung zwischen den beteiligten Parteien abgewickelt. Ein Abbruch dieser Verbindung muss erkannt werden, um den Zustand wieder entfernen zu können.
  - *Erhalten der Zuordnung zwischen Auftraggeber und ausführender Instanz durch die Lastverteilung.*
    Ein Auftraggeber wird durch eine Id identifiziert, die von der Lastverteilung verwendet wird, um Folgeaufträge an die gleiche Instanz weiterzuleiten. Auch hierbei wird ein Session-Timeout benötigt, damit die Instanz in der Lage ist, verwaiste Sessions wieder zu entfernen. Bei Load-Balancern heisst dieses Verhalten typischerweise Stickiness bzw. Session-Affinität; die Zuordnung erfolgt z. B. über die Quell-IP-Adresse oder ein Cookie. In Kubernetes lässt sich das für *Services* konfigurieren, für *Ingress*-Ressourcen abhängig vom verwendeten Ingress-Controller.
    
#### Caching

Neben diesen Mustern können die skalierten Instanzen auch lokale Caches unterhalten.
Hierbei müssen Mechanismen zur Cache-Konsistenz eingesetzt werden. 

Da typischerweise nicht alle Instanzen alle Daten benötigen, fordert jede Instanz nur die benötigten Teile an und hält sie über ein Event-Bus-Muster aktuell. 

### Abbildung

Diese grundlegenden Muster werden dann spezifisch in den jeweiligen Architekturbereichen umgesetzt.
Dazu werden spezielle Kommunikationsmechanismen und Verteilungsszenarien verwendet.
Damit ergeben sich spezifische Musterabbildungen für die Bereiche. Für unterschiedliche Szenarien
können sich dabei durchaus unterschiedliche Umsetzungen des gleichen Musters ergeben, deren grundsätzliches Verhalten sich jedoch immer durch die zugrundeliegenden Muster beschreiben lässt. Auch hier wird, wie beim Verhältnis von Komponente und Komponentenmodell im Artikel [Der Begriff der Komponente](component.md#trennung-von-komponente-und-komponentenmodell), eine abstrakte Beschreibung erst durch die Bindung an einen Kontext kontrolliert konkretisiert.

## Fazit

Eine klare Trennung von Verantwortungsbereichen, wie sie die Zuordnung der Modelle zu Entwicklung und Betrieb zeigt, lässt sich auch auf den Architekturbegriff übertragen.
Durch die Unterscheidung zwischen abstrakter und konkreter Systemarchitektur ist es möglich, die verschiedenen Domänen der Systemarchitektur sauber zu trennen.
Zu einer abstrakten Systemarchitektur, die die Möglichkeiten eines Softwaresystems beschreibt, lassen sich so verschiedene konkrete Systemarchitekturen für unterschiedliche Typen von Ausführungsumgebungen modellieren.
Das Deployment-Modell beschreibt schliesslich die Instanziierung einer konkreten Systemarchitektur in einer konkreten Ausführungsumgebung, das Runtime-Komponenten-Modell den daraus entstehenden, beobachtbaren Laufzeitzustand. Die Übergänge zwischen diesen Ebenen bilden Sollbruchstellen, an denen die Verantwortung je nach Szenario zwischen Hersteller, Plattform-Team und Betreiber wechseln kann.

Die wichtigste Wirkung dieser Gliederung ist jedoch begrifflicher Natur: Sie gibt den beteiligten Parteien eine gemeinsame Sprache. Erst wenn die Bereiche benannt und mit einer definierten Bedeutung versehen sind, lässt sich überhaupt über sie reden. Nur dann lassen sich Zuständigkeiten zuordnen und die Sollbruchstellen als Schnittstellen zwischen den Parteien explizit ausprägen und verhandeln. Ohne diese begriffliche Trennung wäre all das nicht möglich.

Die Beschreibung grundlegender Architekturmuster macht die Gemeinsamkeiten von System- und Softwarearchitektur sichtbar. Die Muster werden wiederverwendbar und übertragbar. Ausserdem kann klar zwischen Implementierungsvarianten und den zugrundeliegenden Mustern unterschieden werden.

## Anhang A: Glossar

**Abbildung.** Überführung der Elemente der abstrakten Systemarchitektur in Elementkombinationen eines bestimmten Typs von Ausführungsumgebung. Ihr Ergebnis ist eine konkrete Systemarchitektur.

**Abstrakte Systemarchitektur.** Gliederung der Software in autonome, deploybare Softwarekomponenten mit ihren Fähigkeiten und den Regeln, die für ihre Instanziierung gelten, unabhängig von einer Ausführungsumgebung. Sie beschreibt die Komponenten nach aussen und bildet die explizite Schnittstelle zur konkreten Systemarchitektur.

**Ausführungsumgebung.** Menge aller technischen und logischen Elemente und deren Provisionierungsschnittstelle, die beim Deployment eines Softwaresystems genutzt werden können, um die Software in konkrete Instanzen auf dieser Umgebung zu überführen, z. B. dedizierte Rechner, ein IaaS-Provider oder Kubernetes. Ausführungsumgebungen können ineinander geschachtelt sein. Ein anderer gängiger Begriff dafür ist *Laufzeitumgebung* (*runtime environment*).

**Data Plane, Control Plane, Work Plane.** Unterscheidung zwischen der Datenhaltung (Data Plane), der Gesamtheit der Controller (Control Plane) und der durch die Control Plane aufgebauten Umgebung (Work Plane). Sie weicht bewusst von der in Kubernetes üblichen Zweiteilung ab.

**Deployment-Modell.** Instanziierung einer konkreten Systemarchitektur auf einer bestimmten Instanz des Typs von Ausführungsumgebung, für den die Architektur entworfen wurde. Es ist kein Architekturmodell.

**Grundlegendes Architekturmuster.** Muster, das unabhängig vom Architekturbereich beschrieben wird und sich im Prinzip auf allen Dekompositionsebenen eines Softwaresystems umsetzen lässt, in der abstrakten Systemarchitektur ebenso wie in der Softwarearchitektur, z. B. das Schichten-, Pipeline- oder Schwarzes-Brett-Muster.

**Instanziierung.** Überführung einer konkreten Systemarchitektur in Elemente einer bestimmten Instanz einer Ausführungsumgebung. Ihr Ergebnis ist ein Deployment-Modell.

**Interpretationsebene.** Ebene, auf der ein Begriff verwendet wird: zur Bezeichnung eines Typs bzw. einer Klasse beliebig instanziierbarer Elemente (Typ-Ebene), zur Bezeichnung konkreter Instanzen (Instanzebene) oder hybrid für eine im Prinzip beliebige Instanz innerhalb eines Systems.

**Konkrete Systemarchitektur.** Ergebnis der Abbildung der abstrakten Systemarchitektur auf die Elementtypen eines bestimmten Typs von Ausführungsumgebung. Sie beschreibt, wie das System auf diesem Typ von Ausführungsumgebung deployt werden kann, und ist gewissermassen eine Instanz der abstrakten Systemarchitektur für diesen Typ.

**Logische Elemente.** Künstliche Deployment-Konstrukte, die die Ausführungsumgebung selbstständig auf andere logische und letztlich technische Elemente abbildet, z. B. ein Kubernetes-*Deployment*, aus dem *Pods* entstehen.

**Möglichkeitsraum.** Menge der konkreten Systemarchitekturen, die eine abstrakte Systemarchitektur zulässt. Self-Adaptation bewegt sich immer innerhalb dieses Raums.

**Runtime-Komponenten-Modell.** Vollständige Menge der Elemente einer Ausführungsumgebung (Instanz), die zu einem bestimmten Zeitpunkt zu einem Softwaresystem gehören, mit ihren Beziehungen zueinander und zu den Elementen des Deployment-Modells. Es wird nicht entworfen, sondern kann nur beobachtet werden.

**Self-Adaptation.** Selbstständige Anpassung eines laufenden Systems an veränderte Bedingungen. Unterschieden werden drei Klassen: Anpassung der Anwendung, Änderung des Deployment-Modells und Änderung des Runtime-Komponenten-Modells.

**Softwarearchitektur.** Beschreibung der inneren Struktur der Softwarekomponenten, also wie Code-Bestandteile wie Funktionen, Module oder Klassen zu Software bzw. Softwarekomponenten zusammengesetzt werden.

**Sollbruchstelle.** Übergang zwischen zwei Modellen, an dem die Verantwortung von einer Partei auf eine andere übergehen kann. Sie ist zugleich die Schnittstelle, an der Anforderungen zwischen den Parteien verhandelt werden, und trägt nur, wenn sie explizit ausgeprägt ist.

**Technische Elemente.** Direkte technische Elemente zur Ausführung von Systemoperationen und Funktionen, z. B. IP-Adressen, VMs, Container, Prozesse,  Load-Balancer oder Netzwerke.

## Anhang B: Verwandte Ansätze

Einzelne Aspekte der hier beschriebenen Gliederung finden sich auch in anderen Arbeiten und Spezifikationen. Sie behandeln jedoch jeweils nur einen Teil der Fragestellung. (Ergebnis einer Suche mit Anthropic Claude)

**Klassische Architektursichten.** Die *Physical View* im 4+1-Sichtenmodell von Kruchten beschreibt die Abbildung der Software auf die Hardware und entspricht damit dem herkömmlichen, ungeteilten Begriff der Systemarchitektur, wie er in den Problembereichen beschrieben wurde. Die Verteilungssicht in arc42 beschreibt die technische Infrastruktur und die Abbildung der Bausteine darauf; bei mehreren Umgebungen (z. B. Entwicklung, Test, Produktion) soll sie für jede Umgebung erstellt werden. C4 unterscheidet in seinen Deployment-Diagrammen ausdrücklich zwischen den Elementen des statischen Modells und deren Instanzen (*software system instances*, *container instances*) in einer bestimmten Umgebung. Beide beschreiben damit im Kern das, was hier Deployment-Modell heisst. Eine von der Ausführungsumgebung unabhängige abstrakte Systemarchitektur und eine konkrete Systemarchitektur für einen Typ von Ausführungsumgebung sehen sie nicht als eigenständige Modelle vor.

**Model Driven Architecture (MDA).** Die OMG unterscheidet zwischen einem plattformunabhängigen Modell (PIM) und plattformspezifischen Modellen (PSM), die durch eine Abbildung aus dem PIM entstehen. Strukturell entspricht das dem Verhältnis von abstrakter und konkreter Systemarchitektur. MDA zielt allerdings auf die Erzeugung von Implementierungen für Middleware-Plattformen und nicht auf das Deployment auf Ausführungsumgebungen oder die Zuordnung von Verantwortungsbereichen.

**TOSCA.** Die OASIS-Spezifikation TOSCA unterscheidet Node Types, Topology Templates und das Instance Model eines laufenden Services. Das entspricht weitgehend der Abfolge von Elementtypen einer Ausführungsumgebung, konkreter Systemarchitektur bzw. Deployment-Modell und Runtime-Komponenten-Modell. TOSCA versteht sich ausdrücklich als technologie- und herstellerneutrale Sprache. Über abstrakte Node Templates, die der Orchestrator erst beim Deployment durch konkrete Umsetzungen ersetzt, lässt sich auch eine von der konkreten Plattform unabhängige Ebene beschreiben. Im Vordergrund steht aber die Topologie eines Services, nicht die Fähigkeiten und Beschränkungen der Komponenten im Sinne der abstrakten Systemarchitektur.

**Essential Deployment Metamodel (EDMM).** Das an der Universität Stuttgart aus der Analyse von 13 Deployment-Technologien abgeleitete EDMM beschreibt Deployments unabhängig von einer bestimmten Deployment-Technologie und lässt sich in konkrete Technologien wie Terraform, Ansible oder Kubernetes überführen. Es abstrahiert damit vom Werkzeug, mit dem eine Installation umgesetzt wird, nicht aber vom Typ der Ausführungsumgebung: Ein EDMM-Modell beschreibt weiterhin konkrete Komponenten wie VMs eines bestimmten Anbieters oder einen bestimmten Datenbankdienst. Es entspricht damit eher einer werkzeugneutral formulierten konkreten Systemarchitektur.

**Open Application Model (OAM) und Score.** OAM trennt *Components*, die von der Entwicklung bereitgestellt werden, von *Traits* wie Autoscaling, Upgrade-Strategien oder Ingress-Routing, die laut Spezifikation Belange des Betriebs (*operator concerns*) darstellen und von der Rolle des Application Operators ergänzt werden. Die Referenzimplementierung ist KubeVela. Score, ein Sandbox-Projekt der CNCF, zieht eine ähnliche Grenze zwischen der vom Entwickler verantworteten, umgebungsunabhängigen Beschreibung eines Workloads und der umgebungsspezifischen Umsetzung durch die Plattform; die Spezifikation versteht sich ausdrücklich als Vertrag zwischen Entwicklung und Betrieb. Beide setzen damit die Idee der Sollbruchstelle als Spezifikationsformat um; die Workload-Beschreibung wirkt gewissermassen als Vertrag zwischen Entwicklung und Plattform-Team.

**Models@run.time.** Diese Forschungsrichtung versteht ein Laufzeitmodell als kausal verbundene Selbstrepräsentation eines laufenden Systems, die dessen Struktur, Verhalten oder Ziele abbildet und zur Laufzeit manipuliert werden kann; sie dient als Grundlage für Self-Adaptation im Sinne von MAPE-K. Im Vordergrund stehen dabei häufig Verhaltensmodelle, etwa Markov-Ketten oder Warteschlangenmodelle zur Bewertung und Vorhersage von Qualitätseigenschaften. Das Runtime-Komponenten-Modell ist dagegen ein rein strukturelles, beobachtetes Modell der tatsächlich vorhandenen Elemente. Es berührt sich am ehesten mit architekturbasierten Ansätzen der Self-Adaptation wie Rainbow, die ein Architekturmodell des laufenden Systems als Grundlage für Anpassungen verwenden.

**Muster.** Dass sich Architektur- und Entwurfsmuster vor allem in der Granularität ihrer Elemente unterscheiden, wird in der Literatur häufig festgestellt. Eine systematische Rückführung auf gemeinsame grundlegende Muster, wie sie hier skizziert wird, ist dagegen wenig verbreitet.

Gegenüber diesen Ansätzen liegt der Schwerpunkt dieses Artikels auf drei Punkten: der Herleitung der Gliederung aus dem Typ/Instanz-Dilemma des Systemarchitekturbegriffs, der variablen Zuordnung der Modelle zu unterschiedlichen Parteien über explizite Sollbruchstellen und der Bedeutung der begrifflichen Trennung als gemeinsame Sprache. Die genannten Spezifikationen lassen sich in diesem Rahmen als konkrete Ausprägungen einzelner Ebenen oder Übergänge einordnen.

### Quellen

- P. Kruchten: [The 4+1 View Model of Architecture](https://www.ics.uci.edu/~michele/Teaching/INF117-S08/Krutchten%204+1View%20SWArch.pdf), IEEE Software 12(6), 1995
- [arc42](https://arc42.org/) und [C4 Model](https://c4model.com/)
- OMG: [Model Driven Architecture (MDA)](https://www.omg.org/mda/specs.htm)
- OASIS: [TOSCA Version 2.0](https://docs.oasis-open.org/tosca/TOSCA/v2.0/TOSCA-v2.0.html)
- M. Wurster et al.: [The Essential Deployment Metamodel: A Systematic Review of Deployment Automation Technologies](https://arxiv.org/abs/1905.07314) ([DOI 10.1007/s00450-019-00412-x](https://doi.org/10.1007/s00450-019-00412-x))
- [Open Application Model Specification](https://github.com/oam-dev/spec)
- [Score Specification](https://github.com/score-spec/spec) und [Dokumentation](https://docs.score.dev/docs/)
- N. Bencomo, S. Götz, H. Song: [Models@run.time: a guided tour of the state of the art and research challenges](https://publications.aston.ac.uk/id/eprint/37117), Software and Systems Modeling 18(5), 2019
- D. Garlan et al.: [Rainbow: Architecture-Based Self-Adaptation with Reusable Infrastructure](https://www.cs.cmu.edu/~able/publications/computer04/), IEEE Computer 37(10), 2004

## Anhang C: Literatur und erwähnte Technologien

### Literatur

- M. van Steen, A. S. Tanenbaum: [Distributed Systems](https://www.distributed-systems.net/), 3. Auflage, 2017
- E. Gamma, R. Helm, R. Johnson, J. Vlissides: *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994
- E. Evans: *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003
- J. O. Kephart, D. M. Chess: *The Vision of Autonomic Computing*, IEEE Computer 36(1), 2003 (Ursprung des MAPE-K-Modells)
- D. Ongaro, J. Ousterhout: [In Search of an Understandable Consensus Algorithm](https://www.usenix.org/node/184041), USENIX ATC 2014 (Raft, siehe auch [raft.github.io](https://raft.github.io/))
- I. Stoica et al.: [Chord: A Scalable Peer-to-peer Lookup Service for Internet Applications](https://pdos.csail.mit.edu/archive/6.824-2012/papers/stoica-chord.pdf), ACM SIGCOMM 2001
- M. Fowler: [CQRS](https://martinfowler.com/bliki/CQRS.html)

### Kubernetes und Umfeld

- [Kubernetes](https://kubernetes.io/), insbesondere [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) und [Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Cluster Autoscaler](https://github.com/kubernetes/autoscaler)
- [kcp](https://github.com/kcp-dev/kcp)
- [Gardener](https://gardener.cloud/)
- [Helm](https://helm.sh/)
- [Container Network Interface (CNI)](https://www.cni.dev/) und [Container Storage Interface (CSI)](https://github.com/container-storage-interface/spec)
- [etcd](https://etcd.io/)

### Amazon Web Services

- [Amazon EC2 Auto Scaling](https://aws.amazon.com/ec2/autoscaling/)
- [Application Load Balancer](https://aws.amazon.com/elasticloadbalancing/application-load-balancer/)
- [Elastic IP Addresses](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

### Messaging und weitere

- [Apache Kafka](https://kafka.apache.org/), [NATS](https://nats.io/), [RabbitMQ](https://www.rabbitmq.com/), [Redis](https://redis.io/)
- [NGINX](https://nginx.org/)
- [Java Swing](https://docs.oracle.com/javase/tutorial/uiswing/)







