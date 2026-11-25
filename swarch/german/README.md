# System-Architecture vs Software-Architecture Revisited

## Zusammenfassung

Dieser Artikel arbeitet heraus, warum die traditionelle Unterscheidung zwischen Systemarchitektur und Softwarearchitektur im Kontext heutiger verteilter Anwendungen nur bedingt geeignet ist. Sie trennt nicht zwischen den Möglichkeiten einer Software und deren Umsetzung auf bestimmten Typen von Ausführungsumgebungen bzw. in konkreten Installationen und vermischt damit Verantwortungsbereiche, die heute zunehmend bei unterschiedlichen Parteien liegen.

Als Alternative wird die Systemarchitektur in eine abstrakte Systemarchitektur, die die deploybaren Komponenten mit ihren Fähigkeiten und Beschränkungen beschreibt, und konkrete Systemarchitekturen für bestimmte Typen von Ausführungsumgebungen aufgeteilt. Ergänzt werden sie durch das Deployment-Modell als Instanziierung in einer konkreten Umgebung und das Runtime-Komponenten-Modell als beobachtbaren Laufzeitzustand. Die Übergänge zwischen diesen Ebenen bilden Sollbruchstellen, an denen die Verantwortung zwischen Hersteller, Plattform-Team und Betreiber wechseln kann und Anforderungen verhandelbar werden. Erst die begriffliche Trennung schafft dafür eine gemeinsame Sprache.

Schliesslich wird gezeigt, dass viele Architektur- und Entwurfsmuster Ausprägungen derselben grundlegenden Muster sind, die sich unabhängig vom jeweiligen Architekturbereich beschreiben lassen.

## Einführung

Zunächst betrachten wir die gängige Definition der beiden Begriffe Systemarchitektur und Softwarearchitektur, indem wir ihre gängigen Kernaspekte gegenüberstellen.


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

   Die Softwarearchitektur ist konzeptionell ein Sub-Set der Systemarchitektur, fokussiert sich jedoch rein auf den digitalen und logischen Raum des Quellcodes.

   Typische Fragestellungen:
   - Wie ist die modulare Struktur eines Controllers oder Operators aufgebaut (z. B. Trennung von Reconcile-Loop, API-Definitionen und Business-Logik)?
   - Welche Entwurfsmuster (z. B. Observer, Factory, Adapter) werden verwendet, um lose Kopplung zu erreichen?
   - Wie wird Server-Side Apply oder ein API-Schema in Go für Custom Resource Definitions (CRDs) implementiert?

   Bezug: Sie sorgt dafür, dass der Code auch bei wachsender Komplexität erweiterbar, testbar und fehlerarm bleibt.

In verteilten Systemen (wie modernen Cloud-Plattformen) greifen beide Architekturen eng ineinander: Betrachten wir z. B. die Architektur eines Service-Providers auf Basis von kcp oder Kubernetes:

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

Wir betrachten hier seine Anwendung im technischen Bereich, insbesondere zur Beschreibung von funktionalen Einheiten. Hier ist er geprägt durch die Komposition von technischen Elementen bzw. dedizierten technischen Bauteilen zu einer eigenständigen funktionalen Einheit.

Auch wenn eine gewisse Funktion durch unterschiedliche Kompositionen
erreicht werden kann, ist ein System eines bestimmten Typs immer aus den gleichen Komponenten aufgebaut, die auf die gleiche Art und Weise miteinander interagieren. Dies ist eine wesentliche Eigenschaft, die sich auch in der Bedeutung des Begriffs Systemarchitektur niederschlägt. Wir werden sehen, dass in modernen Softwareumgebungen diese Eigenschaft nicht mehr zwingend vorhanden ist.

Mit dem Aufkommen von Software und damit Softwaresystemen wurde diese Bedeutung übernommen und hat sich auch in der Architektur von Softwaresystemen wiedergefunden.  

Software wurde zunächst als ein weiterer Bestandteil eines technischen Systems gesehen. Sie wurde typischerweise auf einem oder u. U. mehreren sorgsam gemanagten Computersystemen in einem relativ engen, durch die Entwicklung vorgegebenen Rahmen entwickelt und betrieben. Bei technischen Anwendungen war sie weiterhin tief mit den Gegebenheiten des zugrundeliegenden technischen Systems, wie Aktoren und Sensoren, verwoben.

Der Fokus lag also zunächst auf der Softwarearchitektur. Reine Desktop-Komponenten (z. B. MS Excel oder Adobe Acrobat) vereinen die Benutzerschnittstelle mit der kompletten Logik und u. U. auch die Daten-Persistenz. Systemarchitektur bedeutet hier, festzulegen, auf welcher Hardware das Softwareprodukt installierbar ist. Unter Umständen umfasst dies auch die Verteilung der Anwendung auf mehrere Prozesse. Auch hier ist die Architektur eines Systems eng mit der Software verbunden.

Der nächste Schritt waren zentralisierte Anwendungen mit Verwendern, die über ein u. U. spezifisches Netzwerk von anderen oder beliebigen Endbenutzer-Geräten auf die Anwendung zugreifen können. Im einfachsten Fall waren diese Client-Anwendungen simple generische Terminals, die
Inhalte von zentralen Servern wiedergegeben haben.

Die heutige Definition von System- und Softwarearchitektur gründet sich auf Erfahrungen und Softwarestrukturen aus diesen Zeiten, vor der allgegenwärtigen Verwendung von verteilter Software und agilen Deployment-Umgebungen.

Mit dem Aufkommen von Client-Server-Architekturen und später des Internets wurde diese Struktur generalisiert und erlaubte system-spezifische Frontend-Anwendungen. Als Beispiel kann hier das SAP R/3 gelten, aber auch der heute allgegenwärtige Webbrowser zur Anzeige von durch Web-Server bereitgestellten Inhalten fällt in diese Kategorie. Das Ergebnis sind 2- oder 3-stufige Systemarchitekturen, die ein Frontend, eine funktionale Server-Anwendung und eine Datenhaltung umfassen. Bei einem 2-stufigen Design geht die funktionale Einheit in
den beiden anderen Einheiten, unterschiedlich verschliffen, auf.

In solchen Szenarien ist das Systemdesign meist direkt und vollständig durch die Softwarestruktur vorgegeben und in der Hand der Softwareentwicklung. 

Das Deployment eines Softwaresystems richtet sich strikt an die Vorgaben der Entwicklung, lediglich Umgebungselemente, wie Server, Netzwerke oder Load-Balancer, werden bei einem Deployment dediziert verwaltet. Als Ergebnis entstand der Begriff der Systemarchitektur im Softwarebereich, als Beschreibung einer solchen Deploymentstruktur auf der einen Seite und der Strukturierung der Anwendung in autonom ablaufende Einheiten mit ihren Interaktionsbeziehungen auf der anderen Seite.

Die Verwendung des Begriffs 'verteiltes System' bezieht sich auf die Definition von van Steen und Tanenbaum ([Distributed Systems, 3. Auflage, 2017](https://www.distributed-systems.net/)):

> A distributed system is a collection of autonomous computing elements
that appears to its users as a single coherent system.

Trotz verteilter Anwendungen war die IT geprägt durch manuell verwaltete und mehr oder weniger statische IT-Landschaften. Sie bestanden aus sorgsam konfigurierten Servern mit ihren Softwareinstallationen. Auch heute sind solche Umgebungen noch weit verbreitet. Hosting-Anbieter und IT-Infrastrukturen wie die von VMware bauen darauf.

Hierbei wird bereits ein wesentlicher neuer Aspekt von Softwaresystemen im Vergleich zu traditionellen technischen Systemen deutlich. Software selbst ist ein rein passives Element. Es benötigt eine technische Umgebung zu seiner Ausführung: Speicher, Prozessoren oder, abstrakter, Computersysteme oder eine ganze IT-Infrastruktur.

Während zunächst beides, die Ausführungsumgebung und die Software, eng miteinander verzahnt waren, hat sich dieses Bild jedoch durch das Aufkommen elastischer Cloud-Umgebungen grundlegend gewandelt, seien es Public Clouds oder Private Clouds. Hier entstehen vollkommen neue und flexiblere Lösungen. In solchen elastischen Umgebungen können IT-Strukturen wie Server-Landschaften, Netzwerk-Architekturen und Softwareinstallationen dynamisch erzeugt und bei Bedarf automatisiert angepasst werden. Die Verteilung und das Deployment von Applikationen wird nicht mehr vollständig durch die Entwicklung bestimmt. Sie setzt lediglich den Rahmen, indem sie Möglichkeiten und Beschränkungen des Deployments definiert. Die Ausführungsumgebung nimmt zunehmend eine zumindest teilweise von der eigentlichen Software unabhängige Rolle ein.

Interessanterweise findet sich eine analoge Vorgehensweise zum Erhalt der Einheit von System- und Softwarearchitektur auch in solchen modernen Cloud-basierten Dev-Ops-Umgebungen wieder, indem zunehmend Dienste über zentrale Installationen konsumiert werden, ohne dass eine eigenständige Installation erforderlich ist. Die Entwicklung selbst oder wenigstens der Bereitsteller eines solchen Softwaresystems betreibt eine Instanz der jeweiligen Software. Auch hier liegt die Systemarchitektur im herkömmlichen Sinne direkt in einer Hand. 

Also, alles kein Problem? Leider nicht, da dabei zwei wesentliche Aspekte ausser Acht gelassen werden:
- In Softwaresystemen/Anwendungen werden zunehmend Softwarekomponenten verwendet, die von anderen Herstellern als Komponenten bereitgestellt werden, um in den technischen Ausführungsumgebungen des verwendenden Softwaresystems betrieben zu werden.
- Und im Rahmen der digitalen Souveränität wird es immer wichtiger, Dienste nicht nur über zentral (und fremd-) betriebene Dev-Ops-Umgebungen zu konsumieren, sondern als lokale Instanzen in einer beliebigen Anzahl wieder unabhängig voneinander zu betreiben.

Damit ergibt sich eine Verteilung der Verantwortung auf voneinander unabhängige Bereiche, wie es die obige Beschreibung der Verantwortungsbereiche wiedergegeben hat. Die Differenzierung zwischen der Software oder den Softwarekomponenten und ihrer Ausführungsumgebung wird damit relevant.

Als Folge führt die Definition des Architekturbegriffs in das allgegenwärtige Typ- oder Klasse- / Instanz-Dilemma. Ein Begriff kann auf zwei unterschiedlichen Interpretations-Ebenen verwendet werden: zur Bezeichnung eines Typs oder einer Klasse von beliebig instanziierbaren Elementen oder zur Bezeichnung der Instanzen selbst.

Häufig sind Aussagen mittels solcher Begriffe auf beiden Ebenen gültig, aber nicht immer. Auch findet meist eine hybride Verwendung statt, indem der Begriff zur Bezeichnung einer im Prinzip beliebigen Instanz im Rahmen eines Systems verwendet wird.

| Interpretation | Beispiel                                                                     |
|----------------|------------------------------------------------------------------------------|
| Beliebig       | Die Komponenten eines Softwaresystems sind in Form von Schichten angeordnet. | 
| Typ            | Die Komponente wird von Firma XYZ gewartet.                                  |
| Instanz        | In meiner Installation hat die Komponente XYZ ein Problem.                   |
| Hybrid         | Die Komponenten A und B laufen bei mir auf verschiedenen Rechnern.           |                 

Bei der Interpretation des Begriffs Softwarearchitektur ist die Interpretationsebene typischerweise immer der Typ, sofern es sich um die Beschreibung separat ausführbarer Elemente handelt, also der Software im eigentlichen Sinne, da die eigentlichen Instanzen immer erst durch das Ausführen der Software in einer spezifischen Ausführungsumgebung entstehen. Bei der Beschreibung von Code-Bestandteilen, wie Funktionen, Methoden, Modulen, Paketen oder Bibliotheken, sind hingegen die direkten Elemente eher als Instanzen anzusehen, die zu Programmen orchestriert werden.
Die Softwarearchitektur beschreibt also, wie Instanzen ihrer Elemente zu Software oder Softwarekomponenten komponiert werden, die selbst wieder im Rahmen einer Ausführungsumgebung instanziiert werden können. 

Bei der Systemarchitektur gestalten sich die Dinge daher nicht so einfach. Ist die Rede von der Software als die Menge der deploybaren Elemente (Typ) oder von Entscheidungen und Gegebenheiten in einer konkreten Installation bzw. Ausführungsumgebung (Instanz/Hybrid)?

Die Systemarchitektur, interpretiert auf der Typ-Ebene, beschreibt mögliche Deployment-Szenarien bzw. Eigenschaften und Beschränkungen der Software, die vorgeben, welche Möglichkeiten bei der Ausgestaltung einer Installation auf einem bestimmten technischen Typ von Ausführungsumgebung bestehen. Auf der Ebene der Instanz, bezogen auf die Software, wird der Begriff ebenfalls verwendet, nämlich für die Struktur einer Installation auf einem bestimmten Typ von Ausführungsumgebung. Diese ist jedoch keine von der Software unabhängige Architektur, sondern ein mögliches Ergebnis der Abbildung der Architekturelemente auf die Elemente eines bestimmten Typs von Ausführungsumgebung.

Eine solche Architektur für einen bestimmten Typ von Ausführungsumgebung kann sehr viel spezieller sein, als von der Entwicklung vorhergesehen, sofern die Regeln und Beschränkungen eingehalten werden. Auch kann es viele verschiedene solcher Architekturen geben, insbesondere, aber nicht ausschliesslich, weil unterschiedliche Ausführungsumgebungen unterschiedliche Elemente zur Umsetzung anbieten können.

Als Beispiel kann ein einfacher Webshop dienen, der aus zwei Komponenten besteht (die Präsentationskomponente, der Web-Browser, kann ausser Acht gelassen werden, da er unabhängig von der Anwendung installiert wird):
 - einer zentralen Datenhaltung
 - der eigentlichen Anwendung, die die Web-Seiten erzeugt

Die Systemarchitektur aus der Entwicklung (Vorgabe des Rahmens) beschreibt genau diese Elemente.
Allerdings enthält sie Details, die für mögliche Deployment-Szenarien relevant sind: 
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
   - eine AWS EC2 Auto Scaling Group mit einem Template zum Deployen der Anwendungs-Komponente
   - einen Application Load Balancer
   - ein lokales Netzwerk für die beiden Server zur internen Kommunikation
4. Auf einem Kubernetes-Cluster verwenden wir:
    - Container-Images für die beiden Komponenten
    - ein Deployment für die Applikation und ein StatefulSet mit PersistentVolumeClaim für die Datenhaltung
    - einen Service (ohne Stickiness)
    - einen Ingress für diesen Service (ohne Stickiness)
    - einen HorizontalPodAutoscaler für das Applikations-Deployment

Alle diese (konkreten) Architekturen sind komplett unterschiedlich, obwohl sie die gleichen Komponenten der Entwicklung verwenden. Damit ist genau die eingangs genannte Eigenschaft klassischer technischer Systeme aufgehoben: Ein Softwaresystem desselben Typs ist nicht mehr zwingend aus den gleichen Komponenten aufgebaut, die auf die gleiche Art und Weise miteinander interagieren. Die Art, wie die Softwarekomponenten umgesetzt wurden, eröffnet einen Möglichkeitsraum, ohne eine spezielle Umsetzung auf speziellen Ausführungsumgebungen vorherzusehen bzw. zu erzwingen.
Viele weitere Architekturen sind bestimmt möglich; auch andere Typen von Ausführungsumgebungen können andere konkrete Architekturen erlauben oder gar erfordern.

Was also beschreibe ich jetzt mit der Systemarchitektur? Verwende ich sie unabhängig von der Interpretationsebene (Typ/Instanz), wirft sie Zuständigkeitsbereiche unzulässigerweise zusammen und schränkt den Möglichkeitsraum unnötigerweise massgeblich ein.
Ist sie nur auf die Typ-Ebene der Software beschränkt, wird mit den Architekturen für bestimmte Typen von Ausführungsumgebungen ein kompletter und vor allem relevanter Architekturbereich von Architekturbetrachtungen ausgeschlossen. In keinem der beiden Fälle bildet die Systemarchitektur die Abbildung eines Softwaresystems auf Ausführungsumgebungen angemessen ab.

Damit ergeben sich zwei grundsätzliche Probleme:

I. Der Systemarchitekturbegriff repräsentiert die Architektur für bestimmte Typen von Ausführungsumgebungen und deren Instanziierung in konkreten Systeminstallationen im günstigsten Fall nicht angemessen.

II. Der Systemarchitekturbegriff verwischt den Bereich, der der Softwareentwicklung zugeordnet werden muss, mit Aspekten der Installationen, oder man schlägt den strukturellen Anteil der Systemarchitektur der Softwarearchitektur zu.

In beiden Fällen ergibt sich keine saubere Trennung der beiden Architekturbegriffe.

### Architekturmuster vs. Entwurfsmuster

Ein weiteres Problem offenbart ein Blick in die architekturellen Muster in den Bereichen System- und Softwarearchitektur. Typischerweise ist dann von Architekturmustern und Entwurfsmustern zur Unterscheidung der beiden Bereiche die Rede.

Der Hauptunterschied zwischen Architekturmustern und Entwurfsmustern (Design Patterns) liegt im Skalierungsbereich (Scope) und der Ebene des Systemdesigns, auf der sie operieren. Kurz gefasst: Architekturmuster bestimmen die globale Struktur des gesamten Systems, während Entwurfsmuster die lokale Struktur einzelner Komponenten oder Klassen regeln.

Der Vergleich im Überblick:

| Dimension     | Architekturmuster (Architectural Patterns)                                     | Entwurfsmuster (Design Patterns)                                      |
|---------------|--------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| Ebene (Scope) | Makro-Ebene (systemweit / subsystemübergreifend)                               | Mikro-Ebene (einzelne Klassen, Module, Funktionen)                    |
| Fokus         | Grundstruktur, Deployment, Kommunikation, Skalierbarkeit, Systemgrenzen        | Code-Organisation, Wiederverwendbarkeit, lose Kopplung auf Code-Ebene |
| Auswirkung    | Bestimmt fundamentale Systemeigenschaften (z. B. Fehlertoleranz, Latenz)      | Beeinflusst die Wartbarkeit und Erweiterbarkeit des Quellcodes        |
| Änderbarkeit  | Nachträglich extrem aufwendig zu ändern (zieht oft Re-Design nach sich)        | Relativ einfach durch Refactoring anzupassen                          |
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
1. n-Tier-Architektur: Die Softwarekomponenten interagieren entlang eines Schichten-Modells.
  - Entwurfsmuster: Über eine Präsentations-, Domänen- und Daten-Schichtung gliedert sich die Struktur einer Softwarekomponente anhand aufeinander aufbauender Funktionalitäten.
  - Architekturmuster: n-Tier-Architektur bezeichnet in verteilten Systemen die physische Verteilung der Schichten auf verschiedene Rechnerknoten im Netzwerk (z. B. ein 3-Tier-Modell mit Client-Maschine, Applikationsserver-Cluster und separatem Datenbankserver).
2. Objekttyp-basierte Architektur: Die einzelnen Teile sind anhand der Bedeutung ihrer Daten und darauf agierender Operationen gekapselt.
  - Entwurfsmuster: Objektorientierte Strukturierung des Codes in Klassen und deren Instanzen und u. U. unterstützt durch Vererbung.
  - Architekturmuster: Micro-Service-Architekturen organisiert nach abgeschlossenen Funktionsbereichen zusammen mit ihren Daten.
3. Vermittlung von Kommunikation: Mediator $\leftrightarrow$ Enterprise Service Bus (ESB) / Event Broker
  - Entwurfsmuster (Mediator): Reduziert die direkten Abhängigkeiten zwischen mehreren Klassen, indem ein zentrales Mediator-Objekt eingeführt wird. Alle Kommunikationspartner sprechen nur noch mit dem Mediator, statt direkt miteinander.
   Auch Formen der Inversion of Control, etwa Callback-Registrierungen, lassen sich als eine Art Event-Bus verstehen. Das kann über einen separaten Mediator über Selektoren erfolgen oder aber durch kontext-spezifische Registrierungen (z. B. Java Swing).
  - Architekturmuster (ESB / Event Broker / Message Broker): Skaliert dieses Prinzip auf verteilte Microservices oder Subsysteme. Ein zentraler Message-Broker (wie Kafka, NATS oder RabbitMQ) oder ein ESB entkoppelt die Dienste, sodass Sender und Empfänger keine Punkt-zu-Punkt-Verbindungen kennen müssen.
4. Trennung von Zuständigkeit und Daten: Model-View-Controller (MVC) $\leftrightarrow$ Client-Server-Architektur
 - Entwurfsmuster (MVC): Teilt eine einzelne Anwendungskomponente strikt in Datenhaltung (Model), Darstellung (View) und Steuerung (Controller) auf.
 - Architekturmuster (Client-Server/Layered): Wendet diese strikte Rollentrennung auf das gesamte System oder Netzwerk an. Der Client übernimmt die Präsentations- und Eingabelogik (View/Controller), während der Server als eigenständiger Knoten für Datenhaltung und Geschäftslogik zuständig ist (Model) und weiter zwischen Diensten zur Umsetzung der Geschäftslogik und dem Geschäftsmodell unterscheiden kann.
5. Asynchrone Entkopplung: Observer $\leftrightarrow$ Publish-Subscribe (Pub/Sub) / Event-Driven Architecture
  - Entwurfsmuster (Observer): Ein Objekt (Subject) führt eine Liste von abhängigen Objekten (Observers) und benachrichtigt diese automatisch bei Zustandsänderungen (Publish-Subscribe im Kleinen).
  - Architekturmuster (Event-Driven / Pub-Sub): Hebt dieses Prinzip auf Systemebene. Dienste oder Microservices publizieren Events in einen Event-Stream oder Message-Bus, und andere Dienste abonnieren diese Events, ohne dass der Absender die Empfänger kennen muss.
6. Synchrone vs. asynchrone Beauftragung
 - Entwurfsmuster: Durch die Verwendung von Kanälen (Channels) werden Beauftragungen von der Resultat-Erzeugung durch Threads oder ähnliche parallele Ausführungseinheiten entkoppelt.
 - Architekturmuster: z. B. Verwendung von Prozessen zur Beauftragung über IPC oder Shared-Memory-Mechanismen auf einem Rechner.
7. Einheits-Schnittstelle für komplexe Subsysteme: Facade $\leftrightarrow$ API Gateway / Backend for Frontend (BFF)
 - Entwurfsmuster (Facade): Bietet eine vereinfachte, einheitliche Schnittstelle zu einer komplexen Gruppe von Klassen oder einem Subsystem.
 - Architekturmuster (API Gateway / BFF): Dient als einheitlicher Einstiegspunkt für eine Microservice-Architektur. Das Gateway verbirgt die Vielzahl interner Dienste (Auth-Dienste, Fachdienste) hinter einer einzigen Schnittstelle und kümmert sich um Routing, Lastverteilung und Aggregation.
8. Austauschbare Algorithmen: Strategy $\leftrightarrow$ Microservice-Architektur / Plugin-Architektur
 - Entwurfsmuster (Strategy): Ermöglicht es, das Verhalten eines Objekts zur Laufzeit auszutauschen, indem austauschbare Algorithmen hinter einer einheitlichen Schnittstelle gekapselt werden.
 - Architekturmuster (Microservices / Plugin-Architektur): Verfolgt dasselbe Prinzip auf Systemebene. Eine Funktion wird hinter einer standardisierten Schnittstelle gekapselt, sodass ihre Implementierung ausgetauscht werden kann, ohne dass das Gesamtsystem davon berührt wird, solange die Schnittstelle eingehalten wird. Bei Microservices kann so ein einzelner Dienst durch eine alternative Implementierung ersetzt werden. Bei einer Plugin-Architektur stehen typischerweise sogar mehrere Implementierungen gleichzeitig zur Auswahl, z. B. die Netzwerk- und Storage-Plugins von Kubernetes (CNI, CSI).
9. Zugriffskontrolle und Vorverarbeitung: Proxy $\leftrightarrow$ API-Gateway / Reverse Proxy (z. B. Nginx)
 - Entwurfsmuster (Proxy): Schaltet ein Stellvertreter-Objekt vor das eigentliche Objekt, um Zugriffe zu kontrollieren, Daten zu cachen oder Lazy Loading zu ermöglichen.
 - Architekturmuster (Reverse Proxy / API Gateway): Schaltet einen Server vor die eigentliche Anwendungsarchitektur, um netzwerkweit Sicherheitsprüfungen, SSL-Termination, Caching und Lastverteilung (Load Balancing) durchzuführen.

Damit ergibt sich ein drittes Problemfeld:

III. Vermischung von grundlegenden Architekturmustern mit deren Implementierung oder Anwendung in den verschiedenen Architekturbereichen.

Im Ergebnis werden Muster immer wieder neu erfunden bzw. unter neuen Namen beschrieben, statt die Umsetzungsmöglichkeiten grundlegender Muster in den verschiedenen Bereichen zielgerichtet auszuloten und Ähnlichkeiten auf den verschiedenen Ebenen auszunutzen. So wird dasselbe Prinzip der Benachrichtigung über Zustandsänderungen im Code als Observer bzw. Listener, auf Systemebene als Publish-Subscribe über einen Message-Broker und in Kubernetes als Watch-Mechanismus des API-Servers jeweils eigenständig beschrieben.

Besonders deutlich werden die Äquivalenzen bei der Programmierung paralleler Programme: Go-Routinen, die über Channels miteinander kommunizieren, entsprechen autonomen Diensten, die über Message-Queues kommunizieren, und ein Pool von Worker-Threads an einer gemeinsamen Queue entspricht horizontal skalierten, zustandslosen Instanzen hinter einem Load-Balancer.

## Klare Trennung der Bedeutung der Begriffe

Die Punkte I. und II. beziehen sich beide auf die unscharfe Trennung zwischen den Rollen im Rahmen der Systemarchitektur und deren Zuordnung von verschiedenen Verantwortungsbereichen bzw. Kontexten.

Zunächst scheint es angebracht, zwischen den Möglichkeiten und Fähigkeiten einer Architektur und deren Umsetzung oder Abbildung auf einer konkreten Ausführungsumgebung zu unterscheiden, also zwischen der Ebene der reinen Software als instanziierbarer Ausführungseinheit und ihrer Umsetzung für einen bestimmten Typ von Ausführungsumgebung bzw. in einer konkreten Installation.

### Ausführungsumgebung

Eine Ausführungsumgebung ist dabei wie folgt definiert:
> Eine *Ausführungsumgebung* ist die Menge aller technischen und logischen Elemente und deren Provisionierungs-Schnittstelle, die im Rahmen des Deployments eines Softwaresystems verwendet werden können, um die Software in konkrete Instanzen auf dieser Umgebung überführen zu können.

Das können im einfachsten Fall dedizierte Computer mit ihren Netzwerken und IP-Adressen sein oder auch dynamische Umgebungen wie IaaS-Provider (z. B. AWS) oder komplexere Systeme zur transparenten Verteilung von Softwarebestandteilen auf unabhängige Ausführungselemente, wie z. B. Kubernetes.

> Mit *technischen Elementen* sind direkte technische Elemente zur Ausführung von Systemoperationen und Funktionen gemeint, also z. B. IP-Adressen, VMs, Load-Balancer oder Netzwerke. *Logische Elemente* sind künstliche Deployment-Konstrukte, die durch die Ausführungsumgebung selbstständig auf andere logische und letztlich technische Elemente abgebildet werden.

### Splitten des Begriffs der Systemarchitektur

<p align="center">
  <img src="../media/separation.png" style="width:50%" />
  </p>

Auch hier muss wieder zwischen den verschiedenen Interpretationsebenen unterschieden werden. 
Häufig wird die Ebene aus dem Kontext deutlich. Wenn es allerdings gerade um die Bedeutung der verschiedenen Ebenen in Relation zueinander geht, muss explizit auf die gemeinte Ebene Bezug genommen werden.
Auch wenn es nicht unbedingt nötig wäre, soll im Folgenden das Gemeinte möglichst explizit benannt werden.

Um die Ausführungsumgebung auf der Typ-Ebene zu berücksichtigen, also die Menge der unterstützten Elementtypen, wird der Begriff der Systemarchitektur in zwei verschiedene Architekturbereiche unterteilt:

> Die *abstrakte Systemarchitektur* beschreibt in Ergänzung der Softwarearchitektur die Gliederung der Software in autonome strukturelle Softwarekomponenten mit ihren Fähigkeiten und Regeln in Bezug auf ihre möglichen Instanziierungen.

Dazu zählen insbesondere Angaben, ob und wie eine solche autonome Komponente horizontal skalierbar ist und nach welchen Regeln potenzielle Zustände behandelt werden (müssen).

Die abstrakte Systemarchitektur ist damit klar von der Softwarearchitektur getrennt (vgl. Problem II), auch wenn beide typischerweise in der Verantwortung der Entwicklung liegen. Während die Softwarearchitektur die innere Struktur der Komponenten beschreibt, beschreibt die abstrakte Systemarchitektur die Komponenten nach aussen als deploybare Einheiten, mit genau den Fähigkeiten und Beschränkungen, die für ihre Abbildung auf Ausführungsumgebungen relevant sind. Sie ist ein eigenständiges Modell und bildet die explizite Schnittstelle zur konkreten Systemarchitektur.

> Die *konkrete Systemarchitektur* ist das Ergebnis der Abbildung der Elemente der abstrakten Systemarchitektur auf Element-Kombinationen eines spezifischen Typs von Ausführungsumgebung. Elemente sind hierbei gedachte Instanzen von durch die Ausführungsumgebung unterstützten Elementtypen.

Angewendet auf das bereits weiter oben genannte Beispiel würde das grob beispielsweise Folgendes bedeuten:

Als Ausführungsumgebung (Typ) soll Kubernetes dienen. Die Applikationskomponente wird auf ein *Deployment* abgebildet, die Datenbankkomponente auf ein *StatefulSet* mit *PersistentVolumeClaim*. Das Applikations-*Deployment* wird mit einem *Service* verbunden, der über einen *Ingress* (non-sticky) verbunden wird. Zur Skalierbarkeit wird ein *HorizontalPodAutoscaler* verwendet.

Mit der konkreten Systemarchitektur ist jetzt beschrieben, wie unsere Software auf einem bestimmten Typ von Ausführungsumgebung zum Laufen gebracht werden kann. Um dies jetzt wirklich zu tun, muss die konkrete Systemarchitektur auf konkreten Elementen einer konkreten Ausführungsumgebung (Instanz), also eines konkreten Kubernetes-Clusters, instanziiert werden. Die konkrete Systemarchitektur beschreibt also nicht, welche konkreten Elemente in einem konkreten Cluster in welchem konkreten Namensraum dieses Clusters zu einer Instanz des Softwaresystem-(Typ)s beitragen.

### Deployment-Modell

Um zu beschreiben, wie eine konkrete Systemarchitektur auf einer konkreten Instanz eines bestimmten Typs von Ausführungsumgebung instanziiert wird, ist ein weiteres Modell notwendig. Es ist kein Architekturmodell, da es lediglich eine Instanziierung der bereits beschriebenen konkreten Systemarchitektur für eine dedizierte Instanz der Ausführungsumgebung ist. Wir nennen es Deployment-Modell.

> Ein *Deployment-Modell* beschreibt die Instanziierung einer konkreten Systemarchitektur auf einer Instanz des Typs von Ausführungsumgebung, für den die Architektur entworfen wurde.

Die Elemente eines Deployment-Modells sind damit durch den Typ der Ausführungsumgebung und die für eine solche Umgebung entworfene konkrete Systemarchitektur vorgegeben.

Damit ergeben sich drei aufeinander aufbauende Ebenen:
- Die *abstrakte Systemarchitektur* beschreibt die deploybaren Softwarekomponenten mit ihren Fähigkeiten und Beschränkungen, unabhängig von einer Ausführungsumgebung.
- Eine *konkrete Systemarchitektur* beschreibt, wie das System auf einem bestimmten Typ von Ausführungsumgebung deployt werden kann. Sie ist gewissermassen eine Instanz der abstrakten Systemarchitektur für diesen Typ.
- Ein *Deployment-Modell* beschreibt die Instanziierung einer konkreten Systemarchitektur auf einer dedizierten Instanz der Ausführungsumgebung. Es ist damit die Instanz der konkreten Systemarchitektur in dieser Umgebung.


<p align="center">
  <img src="../media/deploymentmodel.png" style="width:60%" />
  </p>

Im obigen Szenario wird also das *Deployment* der Applikations-Komponente mit dem Namen *webshop* im Namensraum *myshop* des Clusters *k8s* instanziiert. Auch die Identität einer Ausführungsumgebung (hier k8s) kann eine Rolle spielen, falls Softwaresysteme mehrere Cluster überspannen.

Nun kommen die logischen Elemente einer Ausführungsumgebung ins Spiel. Nicht alle Elemente unserer konkreten Systemarchitektur für Kubernetes beschreiben bereits technische Elemente auf der eigentlichen Ausführungsebene. Ein *Deployment* spezifiziert, welche *Images* (also unsere Softwarekomponenten) in welcher Konfiguration und Skalierung laufen sollen. Die konkrete Skalierung selbst wird durch den Autoscaler bestimmt. Die Ausführungsumgebung selbst sorgt dafür, dass entsprechende technische Ausführungselemente (hier *Pods*) erzeugt werden. Es handelt sich damit um ein solches logisches Element.

Das Deployment-Modell, selbst als Modell zur Beschreibung von konkreten Elementen, beschreibt also nicht alle technischen Elemente, die zu einem bestimmten Zeitpunkt in der Umgebung existieren; mehr noch: Die Menge der technischen Elemente ist über die Zeit variabel. Das Modell ist also nicht ausreichend, um ein laufendes System vollständig zu beschreiben. Dennoch ist es relevant, da es beschreibt, wie die konkrete Systemarchitektur auf einer konkreten Ausführungsumgebung instanziiert wird.

### Runtime-Komponenten-Modell

Da ein Deployment-Modell potenziell höherwertige (logische) Elemente beschreibt, die von der Ausführungsumgebung verwendet werden, um weitere logische und/oder technische Elemente zu erzeugen, wird die tatsächliche Umsetzung einer konkreten Systemarchitektur auf einer konkreten Ausführungsumgebung (Instanz) nicht vollständig beschrieben.
Es muss also durch ein weiteres Modell ergänzt werden, das in Bezug auf die Elemente des Deployment-Modells variable weitere Elemente der Ausführungsumgebung umfassen kann.

<p align="center">
  <img src="../media/runtimecomponentmodel.png" style="width:70%" />
  </p>

> Das *Runtime-Komponenten-Modell* beschreibt die vollständige Menge an Elementen einer Ausführungsumgebung (Instanz) eines Softwaresystems, ihre Beziehungen zueinander und ihre Beziehung zu den Elementen des Deployment-Modells zu einem bestimmten Zeitpunkt.

Dieses Modell ist kein manuell entworfenes Modell; seine Elemente entstehen aus der Kombination des Deployment-Modells und Aktionen der Ausführungsumgebung selbst. Es
kann also nur beobachtet werden. Dabei ist es notwendig, dass die Ausführungsumgebung die Zuordnung von technischen Elementen zu den Elementen des Deployment-Modells erlaubt.

Unter Umständen sind dabei mehrere Infrastruktur-Schichten eingeschlossen. So erzeugt ein *Service*, der von ausserhalb des Clusters erreichbar sein soll, je nach der für den Cluster verwendeten Infrastruktur beispielsweise einen Load-Balancer der Infrastruktur. Dieser ist auf der Cluster-Ebene nicht direkt sichtbar, sondern nur durch Attribute auf beiden Seiten identifizierbar. 

Das Runtime-Komponenten-Modell kann sich über viele Detaillierungsgrade erstrecken. Je nach Betrachtungsweise könnten auch die Hypervisoren der Kubernetes-Knoten und deren Umsetzung auf Seiten der verwendeten Infrastruktur mit eingeschlossen werden. Ausführungsumgebungen sind also typischerweise ineinander geschachtelt. Beispielsweise lebt ein Datenbank-Schema (als Umgebung für Tabellen) in einer Datenbank, die auf VMs eines IaaS-Providers läuft. Diese wiederum liegen jeweils auf einem oder mehreren Hypervisoren. Praktischerweise wird diese Schichtung aber nur bis zu den für den Beobachtenden interessanten (oder auch beeinflussbaren oder sichtbaren) Schichten verfolgt.

### Zuordnung der Verantwortlichkeiten

Mit dieser Gliederung lassen sich die Verantwortungsbereiche, die in der herkömmlichen Zweiteilung vermischt werden, klar zuordnen:

| Modell | Interpretationsebene | Verantwortlich |
|---|---|---|
| Softwarearchitektur | Typ | Entwicklung der jeweiligen Softwarekomponente |
| Abstrakte Systemarchitektur | Typ (unabhängig von der Ausführungsumgebung) | Entwicklung bzw. Hersteller des Softwaresystems |
| Konkrete Systemarchitektur | Typ (für einen Typ von Ausführungsumgebung) | Hersteller (z. B. als mitgelieferte Referenz-Deployments) oder Betreiber bzw. Plattform-Teams |
| Deployment-Modell | Instanz | Betreiber der jeweiligen Installation |
| Runtime-Komponenten-Modell | Instanz (zu einem Zeitpunkt) | wird von der Ausführungsumgebung erzeugt und vom Betrieb beobachtet |

Die konkrete Systemarchitektur bildet dabei die Schnittstelle zwischen Entwicklung und Betrieb. Sie kann vom Hersteller für verbreitete Typen von Ausführungsumgebungen bereitgestellt werden, kann aber ebenso von einem Betreiber für eine eigene Umgebung entworfen werden. Voraussetzung dafür ist, dass die abstrakte Systemarchitektur die Fähigkeiten und Beschränkungen der Komponenten vollständig beschreibt. Gerade für Komponenten anderer Hersteller und für den souveränen Betrieb lokaler Instanzen ist diese Trennung entscheidend. In DevOps-Szenarien, in denen Entwicklung und Betrieb in einer Hand liegen, fallen die Verantwortungsbereiche dagegen wieder zusammen; die Unterscheidung der Modelle bleibt aber auch dort sinnvoll, da sie die Abhängigkeit von einem bestimmten Typ von Ausführungsumgebung sichtbar macht.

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

Logische Elemente einer Ausführungsumgebung stellen einen generischen Aspekt der Selbst-Anpassung dar.
Alle Aktionen, die rein auf der Ebene der Ausführungsumgebung unter Zuhilfenahme von Standard-Metriken
erfolgen können, können bereits auf dieser Ebene gelöst werden.

Self-Adaptation lässt sich damit entlang der eingeführten Modelle in drei grundsätzliche Klassen aufteilen:

1. *Anpassung der Anwendung:* Spezifische Anwendungskomponenten werden über speziell dafür vorgesehene Schnittstellen beeinflusst, etwa durch Konfiguration oder Verhaltenssteuerung. Diese Anpassungen sind applikationsspezifisch und müssen von der Software selbst vorgesehen sein.
2. *Änderung des Deployment-Modells:* Die Instanziierung der konkreten Systemarchitektur wird verändert, z. B. durch zusätzliche Instanzen von Komponenten oder die Ausdehnung auf weitere Umgebungen. Dies liegt in der Verantwortung des Betriebs bzw. einer von ihm eingesetzten Steuerung.
3. *Änderung des Runtime-Komponenten-Modells:* Die Ausführungsumgebung passt auf Basis ihrer eigenen Mechanismen und der logischen Elemente des Deployment-Modells die technischen Elemente selbstständig an.

In unserem Beispiel der Kubernetes-Ausführungsumgebung findet die dritte Klasse sogar auf mehreren Ebenen statt:
- *Bezogen auf die Anwendungsinstanz:* Durch Metriken an den generierten Pods und umgebungsspezifischen Fehlersituationen (z. B. Crash wegen Speichermangel oder Problemen auf Cluster-Knoten) werden Pods entfernt oder hinzugefügt, um Fehlersituationen oder sich verändernden Nutzungsprofilen Rechnung zu tragen. Die Anpassung betrifft zwar die Anwendung, wird aber vollständig durch Mechanismen der Ausführungsumgebung umgesetzt. Die Anwendungskomponenten haben dazu höchstens Metriken bereitzustellen. Das Änderungsmanagement entsprechend dem MAPE-K-Modell wird komplett durch die Umgebung gewährleistet und erfordert keine anwendungsspezifische Lösung.
- *Bezogen auf die Ausführungsumgebung selbst:* Der Kubernetes-Cluster agiert als seine eigene Anwendung und kann sich verändernden Last- oder Fehlersituationen anpassen, indem z. B. über einen Cluster-Autoscaler weitere Knoten hinzugefügt werden, um einer sich verändernden Zahl an Pods Rechnung zu tragen.

Änderungen des Deployment-Modells (Klasse 2) sind beispielsweise erforderlich, falls keine entsprechenden logischen Elemente in der Ausführungsumgebung bereitgestellt werden oder strukturelle Änderungen des Deployments erforderlich werden. Dies könnte z. B. die Ausbreitung des Deployments auf mehrere Kubernetes-Cluster sein oder das Deployment weiterer spezifischer Softwareinstanzen für spezielle Nutzungsprofile oder weiterer Nutzer.

Solche Anpassungen sind allerdings nur möglich, wenn sie in der Architektur vorgesehen sind. Für die Ausbreitung auf mehrere Cluster muss die abstrakte Systemarchitektur eine Verteilung der betroffenen Komponenten erlauben, und die konkrete Systemarchitektur muss eine entsprechende Umsetzung vorsehen, etwa eine clusterübergreifende Lastverteilung. Der Anpassungsplan der Self-Adaptation nimmt dann lediglich eine Erweiterung des Deployment-Modells vor. Ein Beispiel dafür ist Gardener, ein Kubernetes-as-a-Service-System (KaaS). Seine Architektur sieht vor, dass Teile seines Deployments auf weitere Cluster (sogenannte Seeds) in beliebigen Regionen und bei unterschiedlichen Hyperscalern ausgedehnt werden können. Die dazu notwendigen Änderungen führt Gardener vollständig selbstständig aus; angestossen wird eine solche Erweiterung heute allerdings meist noch durch eine einfache manuelle Anforderung. Für eine echte Self-Adaptation fehlt im Prinzip nur ein weiterer Controller, der die Erzeugung neuer Seeds bei verändertem Nutzungsprofil auslöst. Self-Adaptation bewegt sich damit immer innerhalb des Möglichkeitsraums, den die Architektur eröffnet.

## Grundlegende Architekturmuster

<p align="center">
  <img src="../media/patterns.png" style="width:50%" />
  </p>

Der dritte Problembereich bezieht sich auf die architekturellen Muster und ihre Bedeutung in den beiden Architekturbereichen der abstrakten Systemarchitektur und der Softwarearchitektur. Wie wir gesehen haben, lassen sich viele, wenn nicht sogar die meisten der in diesen Bereichen identifizierten Muster als technische Umsetzungen grundsätzlicherer Struktur- und Interaktions-Muster betrachten.

Es bietet sich daher an, diese Muster zunächst unabhängig von den beiden Architekturbereichen zu betrachten und grundsätzlicher zu formulieren. Dies soll hier nur anhand einiger weniger Beispiele erfolgen, um die dahinterstehende Idee zu verdeutlichen.

Das absolute Basis-Muster entsteht direkt aus dem Wunsch der Strukturierung der Funktionalität von Software und Softwaresystemen, um bei nicht trivialen Anwendungen separat handhabbare, kleinere Einheiten mit einem fest umrissenen funktionalen Fokus betrachten zu können.

### Interaktionsmuster

Eine Separierung bedingt eine (programmatische) Interaktion zwischen den beteiligten Elementen.
  
Offensichtlich ist hier das Basis-Beauftragungs-Muster (Request-Response/Consumer-Provider). Auch wenn dies trivial erscheint, ist es doch die gemeinsame Basis nahezu aller anderen Muster.

Hierbei wird eine funktionale Einheit in mehrere Einheiten geteilt, zwischen denen eine Schnittstelle etabliert wird, die die
   - Funktion,
   - zu übergebenden Daten,
   - gelieferten Resultate,
   - sowie die Vor- und Nachbedingungen, 
beschreiben.

Eine solche Interaktion kann in zwei Varianten erfolgen:
   - synchron: Der Aufrufer wartet, bis das Ergebnis des Aufrufs vorliegt und bekommt direkt die Ergebnisse geliefert.
   - asynchron: Der Aufrufer setzt einen Aufruf (Request) ab, wartet jedoch nicht auf dessen Erfüllung. Stattdessen wird ein separater Mechanismus zur Synchronisation mit dem Resultat verwendet.

Für die Resultat-Synchronisation gibt es wiederum mehrere Muster:
   - Polling: Der Aufrufer fragt aktiv zu selbstgewählten Zeitpunkten, ob bereits ein Ergebnis vorliegt und ob die Operation abgeschlossen ist.
   - Callback: Bei Abschluss der Operation oder bei Verfügbarkeit von Zwischenresultaten erfolgt ein Callback an eine beim Aufruf mitgeteilte Operation.

Darüber lässt sich das Verhalten von Implementierungen für herkömmliche Prozeduraufrufe, objekt-basierte Methodenaufrufe, Interaktion von Threads oder Coroutinen, aber auch die Beauftragung zwischen verteilten Komponenten, wie Client-Server-Beziehungen, HTTP(S)-Requests (mit oder ohne Callbacks) ableiten und beschreiben.

Statt dedizierter Aufrufe kann die Interaktion auch durch die Übertragung eines Datenstroms (Stream)
erfolgen. Dieser kann strukturiert oder unstrukturiert, unidirektional oder bidirektional sein. Das sendende Element sendet einen Strom von Daten an einen Empfänger, der dort interpretiert und weiterverarbeitet wird, bis der Datenfluss beendet ist.
Beide Seiten verwenden dabei Beauftragungen zum Senden oder Empfangen von Daten-Häppchen. Umgekehrt kann eine Beauftragung auch über ein Protokoll auf einem Datenstrom als Verbindung zwischen zwei Elementen erfolgen.

Dabei wird jedoch die Abstraktionsebene gewechselt. Dies zeigt zweierlei:
- Bei der Beschreibung und Betrachtung solcher Muster muss darauf geachtet werden, nicht verschiedene Abstraktionsebenen oder Detaillierungsgrade zu vermischen, um sauber zwischen Muster und seiner Implementierung zu unterscheiden.
- Auf verschiedenen Architektur- oder Abstraktions-Ebenen können die Muster gemischt werden. Das gilt insbesondere auch für Systeme und Sub-Systeme.

### Strukturelle Muster

Basierend auf den Basis-Interaktionsmustern können weiterführende strukturelle Muster zur Partitionierung von funktionalen Elementen definiert werden.

#### Geschichtete Architektur (n-tier)

Architekturelemente werden aufeinander aufbauenden Schichten zugeordnet. Die Beauftragungsrichtung ist dabei auf eine Richtung beschränkt, von der obersten Schicht abwärts bis zur untersten Schicht. Je nach Varianten können parallele Schichten existieren oder Aufrufe Schichten überspringen. 

Im Bereich der abstrakten Systemarchitektur dienen als Elemente autonom agierende Komponenten, die als verschiedene Prozesse auch auf unterschiedliche Rechner verteilt werden können. Dabei werden IPC-Mechanismen oder Netzwerk-Protokolle verwendet. Am bekanntesten dürfte hier die 3-Tier-Architektur sein, bei der zwischen Präsentations-Ebene (UI), Applikation und Datenbank unterschieden wird.

Im Bereich der Softwarearchitektur werden Softwaremodule oder Klassen derartigen Schichten zugeordnet, die die Aufruf-Richtung (Funktionen/Module) beschränken. Es kann sich aber auch analog zur abstrakten Systemarchitektur um parallele Ausführungseinheiten handeln (z. B. Threads, Go-Routinen), die über Kanäle (Channels) oder ähnliche Mechanismen programmintern interagieren.

#### Pipeline-Muster

Hierbei durchlaufen sukzessive Daten eine Folge von Verarbeitungseinheiten, um zu einem finalen Ergebnis zu kommen.

Dies ist ein typisches Muster im Bereich der abstrakten Systemarchitektur, bei der autonome Komponenten über Datenströme miteinander verbunden werden. Die Eingangs-Daten werden durch alle Verarbeitungsschritte geleitet, dabei können Daten modifiziert, zusätzlich generiert oder gefiltert werden.

Aber auch im Bereich der Softwarearchitektur können analoge Szenarien gefunden werden. Ein typisches Beispiel ist eine Schleife über Eingangsdaten, die an eine geschachtelte Aufrufkette von Verarbeitungs-Funktionen übergeben werden. Dabei dienen Resultate eines oberen Schritts als Argumente für den jeweils folgenden Verarbeitungsschritt.

#### Schwarzes-Brett-Muster

Hierbei dient ein zentrales Element (das schwarze Brett, z. B. eine Datenbank) als Datenquelle für mehrere unabhängige Verarbeitungseinheiten. Informationen werden über die Veränderung eines gemeinsam genutzten Zustandsmodells in der Datenquelle ausgetauscht.

Im Bereich der abstrakten Systemarchitektur kann es z. B. als eine gemeinsame Datenbank, genutzt durch autonome typ- oder funktionsspezifische Verarbeitungskomponenten, umgesetzt werden. Als Beispiel kann hier die Kubernetes-Controller-APIServer-Architektur zur Umsetzung eines deklarativen Provisionierungs-Systems dienen.

In der Softwarearchitektur handelt es sich üblicherweise um gemeinsam genutzte Speicherbereiche oder Objekt-Modelle.

Strukturell handelt es sich damit im Prinzip um eine spezielle Ausprägung des Schichten-Musters mit nur zwei Schichten: Die Verarbeitungseinheiten bilden die obere, die gemeinsame Datenquelle die untere Schicht, und Aufrufe erfolgen nur von oben nach unten. Betrachtet man dagegen die Anordnung der Elemente, gruppieren sich diese sternförmig um das zentrale Element. Damit bildet das Muster den Übergang zur Stern-Architektur.

#### Stern-Architektur oder Hub-and-Spoke

Wie beim Schwarzes-Brett-Muster ordnen sich mehrere Elemente um ein zentrales Element an, das nun allerdings als zentraler Vermittler und nicht nur als reiner Datenspeicher fungiert. Daten und Aufträge können über das zentrale Element an andere verbundene Elemente weitergeleitet werden.

In der abstrakten Systemarchitektur entspricht das beispielsweise einer zentralen Vermittlungskomponente, etwa einem Message-Router oder API-Gateway. In Ausführungsumgebungen findet sich das Muster z. B. als Stern-Topologie von Netzwerken wieder.

Im Bereich der Softwarearchitektur fallen z. B. Plugin-Modelle unter dieses Muster, bei denen ein zentraler stabiler funktionaler Kern durch Plugins oder die Implementierung von Erweiterungs-Punkten (statisch oder dynamisch) ergänzt werden kann. 

#### Event-Bus / Publish-Subscribe

Eine spezialisierte Variante der Sternarchitektur ist ein Event-Bus. Hier reduziert sich das zentrale Element auf die Propagierung von Zustandsänderungen. Verbundene Elemente liefern typisierte Ereignisse oder Zustandsänderungen an andere Elemente, die sich auf für sie interessante Ereignisse registrieren können. Erzeuger und Konsumenten von Ereignissen müssen hierbei nichts voneinander wissen. 

In der abstrakten Systemarchitektur findet sich der Event-Bus als autonome zentrale Komponente wieder, wie z. B. Redis Pub/Sub oder RabbitMQ, an der sich andere Komponenten registrieren können, um Events zu senden und zu empfangen.

Ein typisches Beispiel ist die Registrierung von Callbacks für spezifische Ereignisse, entweder zentral oder dezentral direkt an Modulen oder Objekten, wie sie gerne in UI-Frameworks wie Java Swing verwendet werden.

#### Objekttyp-basierte Architektur

Die Strukturierung der Elemente orientiert sich in diesem Muster an klar zu separierenden funktionalen Einheiten und fasst Operationen und Daten unter einem gemeinsamen Dach zusammen. Die Elemente repräsentieren damit bestimmte Typen oder Typ-Gruppen von durch das System verwendeten Objekten und behandeln jeweils alle Objekte ihres Typs. Auf Systemebene ist das Prinzip auch als ressourcen-orientierte Architektur bekannt.

Das Muster liegt dem Domain-Driven Design zugrunde, wie es aus der Softwarearchitektur bekannt ist, lässt sich jedoch auch auf die abstrakte Systemarchitektur anwenden.

In der abstrakten Systemarchitektur entspricht es der Micro-Service-Architektur, bei der ein System nach funktionalen Einheiten strukturiert wird und jeder Service die entsprechenden Operationen mit den dazu notwendigen spezifischen Zuständen (Daten) kapselt. Damit löst sich auch die eingangs festgestellte doppelte Zuordnung auf: Ein Microservice ist als deploybare Einheit Element der abstrakten Systemarchitektur, während seine innere Struktur Gegenstand der Softwarearchitektur ist. Der Zuschnitt der Services orientiert sich dabei häufig an den *Bounded Contexts* des Domain-Driven Design. In spezielleren Fällen können die Daten auch ausgelagert werden (z. B. nach dem Schwarzes-Brett-Muster).

In der Softwarearchitektur entspricht es einem objekt-basierten oder -orientierten Design, etwa mit Entitäten und Aggregaten im Sinne des Domain-Driven Design.

#### Kombinatorik

Solche Muster treten häufig in Kombinationen auf, sowohl auf unterschiedlichen Granularitäts-Ebenen als auch auf der gleichen. So dient z. B. der Kubernetes-API-Server sowohl dem Zugriff auf die gemeinsame Datenbasis (Data Plane) als auch der Registrierung der Controller für Zustandsänderungen an dieser Datenbasis. Dabei unterscheiden wir zwischen der *Data Plane* als Datenhaltung, der *Control Plane* als Gesamtheit der Controller und der *Work Plane* als der durch die Control Plane aufgebauten Umgebung. Das weicht bewusst von der in Kubernetes üblichen Zweiteilung ab, in der API-Server und Datenhaltung zur Control Plane zählen.
Der API-Server setzt also sowohl das Schwarze-Brett-Muster als auch das Event-Bus-Muster um, indem er selbst als Lieferant von Ereignissen dient.

### Replikationsmuster

Die bisher beschriebenen Muster orientieren sich an der Partitionierung oder Verteilung anhand der Funktion von Einheiten (vertical distribution).
Es kann jedoch auch eine Verteilung der Daten vorgenommen werden (horizontal distribution).
Dabei werden die Daten, die zu einer funktionalen Komponente gehören, auf mehrere Instanzen dieser
Komponente verteilt.

Als Randfälle kann es sich dabei auch um reine Daten-Lieferanten handeln oder um rein funktionale Einheiten.

Generell werden dabei die entsprechenden Komponenten horizontal skaliert, um den Durchsatz der Auftragsbearbeitung zu erhöhen oder den Disk/Memory-Fussabdruck einer einzelnen Instanz zu verringern. 

In solchen Szenarien müssen zwei Bereiche unterschieden werden:
- Wie erfolgt die gemeinsame Datenhaltung?
- Wie wird der Zustand einer Folge von Beauftragungen behandelt?

#### Datenhaltung

Dazu ergeben sich verschiedene Szenarien:

- **Skalierung rein funktionaler Komponenten**

  Hält eine Komponente keine zu persistierenden Daten, kann eine beliebige Instanz der gleichen Komponenten jeden Auftrag/Aufruf bearbeiten. Aufrufe können von nutzenden Komponenten an potenziell jede Instanz gerichtet werden.

  Um transparent für den Aufrufer zu bleiben, kann dies durch einen Load-Balancer erfolgen. Werden auch die Aufrufer horizontal skaliert, können stattdessen auch lokale Cluster mit einer festen Benutzungsbeziehung verwendet werden oder beliebige Kombinationen daraus.


  <p align="center">
  <img src="../media/functional.png" style="width:40%" />
  </p>


  Eine solche Replikation kann sowohl auf Ebene der abstrakten Systemarchitektur erfolgen als auch im Rahmen der Softwarearchitektur innerhalb eines Programms. Im zweiten Fall sind parallele Mechanismen, wie z. B. Threads oder Go-Routinen, beteiligt. Das Load-Balancing wird typischerweise über Queues erreicht.

- **Zustandsbehaftete Komponenten**

  Soll eine Komponente skaliert werden, die selbst eigene Daten hält, die nicht nur eine instanzlokale Bedeutung haben (wie z. B. Metriken), bestehen prinzipiell zwei Muster, die Daten auf die Instanzen zu verteilen, sowie als dritte Möglichkeit deren Auslagerung. In den ersten beiden Fällen wird im Gegensatz zu rein funktionalen Komponenten typischerweise eine Interaktion zwischen den Instanzen notwendig.

  Hierbei sind sowohl Komponenten, die Funktionen und Daten kombinieren, als auch reine Datenhaltungskomponenten (z. B. etcd) möglich. Im zweiten Fall reduziert sich die API der Komponente auf das Management von Daten. 

  - **Replikation der Daten**

    Jede Instanz der Komponente hält eine Kopie des gesamten benötigten Datenbestands. Änderungen müssen entsprechend über alle Instanzen repliziert werden. Das kann z. B. über Protokolle wie Raft erfolgen.

  - **Verteilung der Daten**

    Jede Instanz enthält nur einen definierten Teil der Daten. Werden Daten aus anderen Instanzen benötigt, müssen diese von anderen Instanzen beschafft werden. Das geschieht üblicherweise über Peer-to-Peer-Architekturen, z. B. über index-basierte Architekturen, Hyper-Cube-Architekturen oder ring-basierte Systeme wie Chord.

  - **Auslagerung der Daten**

    Statt selbst Daten zu halten, kann auf eine Kombination anderer Muster zurückgegriffen werden. Es ist also kein eigenständiges Muster, sondern die Kombination der Skalierung rein funktionaler Komponenten mit einem vertikalen Verteilungsmuster. Die Instanzen selbst werden zu rein funktionalen Komponenten und die Datenhaltung wird in eine gemeinsam benutzte Schicht verlagert. Diese kann z. B. eine zentrale Datenbank sein oder eine Komponente zur verteilten Datenhaltung entsprechend dem vorigen Fall. 

#### Session-basierte Beauftragung

Nicht nur die der Komponente zugrundeliegende Datenhaltung ist als Zustand einer Instanz zu betrachten. Auch Folgen von Beauftragungen können einen temporären Zustand benötigen, der zwar weder als Systemzustand persistiert werden muss noch mit anderen derartigen Folgen geteilt wird, aber als Zwischenspeicher für den gemeinsamen Zustand einer Folge von Aufträgen von einem Auftragnehmer benötigt wird. Dies wird typischerweise als Session bezeichnet.

Für eine solche session-basierte Komponente muss gewährleistet werden, dass die verarbeitende Instanz Zugriff auf den Session-Zustand hat. Das kann über unterschiedliche Mechanismen erfolgen:
- *Der Session-Zustand wird als Teil des Komponenten-Zustands betrachtet und z. B. über eine Session-Id oder eine User-Identität identifiziert.*
  Eine Session-Id ist nur sinnvoll, falls eine Session im Falle eines Abbruchs durch den Verwender wieder fortgesetzt werden kann und/oder ein Session-Timeout verwendet wird, um verwaiste Sessions aus dem Komponenten-Zustand wieder entfernen zu können. Die Verwendung von statischen Keys, wie z. B. einer User-Identität, knüpft die Session hingegen an einen externen Lebenszyklus.
- *Der Session-Zustand wird beim Auftraggeber gehalten.*
  Er wird jeder Beauftragung mitgegeben und das Ergebnis einer Operation liefert den neuen Zustand oder eine Zustandsänderung. (Im Falle von Web-UIs kann dies z. B. über Cookies oder URL-Parameter erfolgen.) Damit kann jeder Auftrag wieder frei über verfügbare Instanzen verteilt werden.
- *Der Session-Zustand wird in einer Instanz gehalten.*
  Dazu muss sichergestellt werden, dass alle Aufträge im Rahmen einer Session durch die gleiche Instanz abgewickelt werden. Eine solche Instanz kann dann wieder (abgesehen vom Session-Zustand) als nicht zustandsbehaftet betrachtet werden.
  - *Verbindungsorientierte Session.*
    Beauftragungen im Rahmen einer Session werden über eine stehende Verbindung zwischen den beteiligten Parteien abgewickelt. Ein Abbruch dieser Verbindung muss erkannt werden, um den Zustand wieder entfernen zu können.
  - *Erhalten der Zuordnung zwischen Auftraggeber und ausführender Instanz durch die Lastverteilung.*
    Ein Auftraggeber wird durch eine Id identifiziert, die von der Lastverteilung verwendet wird, um Folge-Aufträge an die gleiche Instanz weiterzuleiten. Auch hierbei wird ein Session-Timeout benötigt, damit die Instanz in der Lage ist, verwaiste Sessions wieder zu entfernen. Bei Load-Balancern heisst dieses Verhalten typischerweise Stickiness bzw. Session-Affinität; die Zuordnung erfolgt z. B. über die Quell-IP-Adresse oder ein Cookie. In Kubernetes lässt sich das für *Services* konfigurieren, für *Ingress*-Ressourcen abhängig vom verwendeten Ingress-Controller.
    
#### Caching

Neben diesen Mustern können die skalierten Instanzen auch lokale Caches unterhalten.
Hierbei müssen Mechanismen zur Cache-Konsistenz eingesetzt werden. 

Da typischerweise nicht alle Instanzen alle Daten benötigen, können benötigte Teile angefordert werden und mit einem Event-Bus-Muster Änderungen an diesen Daten eingearbeitet werden. 

### Abbildung

Diese generellen Muster werden dann spezifisch in den jeweiligen Architekturbereichen umgesetzt.
Dazu werden spezielle Kommunikations-Mechanismen und Verteilungs-Szenarien verwendet.
Damit ergeben sich spezifische Muster-Abbildungen für die Bereiche. Für unterschiedliche Szenarien
können sich dabei durchaus unterschiedliche Umsetzungen des gleichen Musters ergeben, deren grundsätzliches Verhalten sich jedoch immer durch die zugrundeliegenden Muster beschreiben lässt.

## Fazit

Eine klare Trennung von Verantwortungsbereichen, wie sie die Zuordnung der Modelle zu Entwicklung und Betrieb zeigt, kann verwendet werden, um auch den Architekturbegriff entsprechend zu strukturieren.
Durch die Unterscheidung zwischen abstrakter und konkreter Systemarchitektur ist es möglich, die verschiedenen Domänen der Systemarchitektur sauber zu trennen.
Dabei wird auch die Installation von Software auf konkreten Ausführungsumgebungen separat beschreibbar und ermöglicht für eine abstrakte Systemarchitektur, die die Möglichkeiten eines Softwaresystems beschreibt, die Modellierung verschiedener konkreter Systemarchitekturen für unterschiedliche Ausführungsumgebungen.
Das Deployment-Modell beschreibt schliesslich die Instanziierung einer konkreten Systemarchitektur in einer konkreten Ausführungsumgebung. Die Übergänge zwischen diesen Ebenen bilden Sollbruchstellen, an denen die Verantwortung je nach Szenario zwischen Hersteller, Plattform-Team und Betreiber wechseln kann.

Die wichtigste Wirkung dieser Gliederung ist jedoch begrifflicher Natur: Sie gibt den beteiligten Parteien eine gemeinsame Sprache. Erst wenn die Bereiche benannt und mit einer definierten Bedeutung versehen sind, lässt sich überhaupt über sie reden. Nur dann lassen sich Zuständigkeiten zuordnen und die Sollbruchstellen als Schnittstellen zwischen den Parteien explizit ausprägen und verhandeln. Ohne diese begriffliche Trennung wäre all das nicht möglich.

Durch die Beschreibung von generellen Architekturmustern werden die Gemeinsamkeiten zwischen System- und Softwarearchitektur und deren Verhalten hervorgehoben. Die Muster werden wiederverwendbar und übertragbar. Ausserdem kann klar zwischen Implementierungsvarianten und den zugrundeliegenden Mustern unterschieden werden.







