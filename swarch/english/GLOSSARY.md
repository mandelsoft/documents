# Glossar Deutsch → Englisch

Verbindliche Terminologie für die englischen Fassungen von `../german/README.md`, `../german/component.md` und `../german/clientserver.md`.

**Regel für Übersetzung und stilistische Überarbeitung:** Die Begriffe in diesem Glossar werden durchgängig genau so verwendet. Synonyme oder stilistische Variationen sind nicht zulässig (z. B. nicht abwechselnd *execution environment* und *runtime platform*), da der Artikel von der präzisen Unterscheidung der Begriffe lebt.

Titel der englischen Fassung: **System-Architecture vs Software-Architecture Revisited**

## Modelle und Ebenen

| Deutsch | Englisch | Anmerkung |
|---|---|---|
| Systemarchitektur | system architecture | |
| Softwarearchitektur | software architecture | |
| abstrakte Systemarchitektur | abstract system architecture | |
| konkrete Systemarchitektur | concrete system architecture | |
| Deployment-Modell | deployment model | kein Architekturmodell, sondern Instanziierung |
| Runtime-Komponenten-Modell | runtime component model | |
| Ausführungsumgebung | execution environment | nie *runtime*, *platform* oder *runtime environment*; Anhang A nennt *runtime environment* als gängiges Synonym, damit andere Dokumente, die durchgängig diesen Begriff verwenden, ohne eigenen Bezug anschliessen können |
| Typ von Ausführungsumgebung | type of execution environment | |
| Instanz der Ausführungsumgebung | instance of an execution environment | |
| technische Elemente | technical elements | |
| logische Elemente | logical elements | |
| Elementtyp | element type | |
| Abbildung (abstrakt → konkret) | mapping | |
| abbilden auf | map onto | |
| Instanziierung (konkret → Deployment) | instantiation | |
| instanziieren | instantiate | |
| Interpretationsebene | level of interpretation | |
| Typ-Ebene | type level | |
| Instanzebene | instance level | |
| Typ/Instanz-Dilemma | type/instance dilemma | |
| deploybare Einheit / Komponente | deployable unit / component | |
| Fähigkeiten und Beschränkungen | capabilities and constraints | |
| Möglichkeitsraum | space of possibilities | |
| Provisionierungsschnittstelle | provisioning interface | |

## Verantwortung und Parteien

| Deutsch | Englisch | Anmerkung |
|---|---|---|
| Sollbruchstelle | cut point | beim ersten Auftreten *designated cut point* |
| Verantwortungsbereich | area of responsibility | |
| Zuständigkeit | responsibility | |
| Hersteller | vendor | Hersteller von Software |
| Betreiber | operator | Betreiber einer Installation |
| Plattform-Team | platform team | |
| Entwicklung | development | als Tätigkeit, nicht als Abteilung |
| Betrieb | operations | als Tätigkeit, nicht als Abteilung |
| Installation | installation | |
| digitale Souveränität | digital sovereignty | |
| gemeinsame Sprache | common language | |
| Spannungsfeld | tension | |

## Self-Adaptation

| Deutsch | Englisch | Anmerkung |
|---|---|---|
| Self-Adaptation | self-adaptation | |
| Anpassungsplan | adaptation plan | |
| Anpassung der Anwendung | application adaptation | Klasse 1 |
| Änderung des Deployment-Modells | change of the deployment model | Klasse 2 |
| Änderung des Runtime-Komponenten-Modells | change of the runtime component model | Klasse 3 |
| Nutzungsprofil | usage profile | |
| Data Plane / Control Plane / Work Plane | data plane / control plane / work plane | bewusst abweichend von Kubernetes |

## Muster

| Deutsch | Englisch | Anmerkung |
|---|---|---|
| Architekturmuster | architectural pattern | |
| Entwurfsmuster | design pattern | |
| grundlegende Architekturmuster | fundamental architectural patterns | Kapitelüberschrift |
| Interaktionsmuster | interaction patterns | |
| strukturelle Muster | structural patterns | |
| Replikationsmuster | replication patterns | |
| Musterabbildung | pattern mapping | |
| Dekompositionsebene | level of decomposition | |
| Beauftragung | request | |
| Beauftragungsmuster | request pattern | |
| Auftraggeber / Auftragnehmer | requester / provider | |
| Resultatsynchronisation | result synchronization | |
| Geschichtete Architektur | layered architecture (n-tier) | |
| Schichtenmodell | layer model | |
| Pipeline-Muster | pipeline pattern | |
| Schwarzes-Brett-Muster | blackboard pattern | etablierter englischer Name |
| Sternarchitektur | star architecture (hub-and-spoke) | |
| Event-Bus | event bus | |
| Objekttyp-basierte Architektur | object-type-based architecture | |
| Kombinatorik | combinations | Abschnittsüberschrift |
| Datenhaltung | data storage | |
| Replikation der Daten | data replication | |
| Verteilung der Daten | data partitioning | |
| Auslagerung der Daten | data externalization | |
| zustandsbehaftet | stateful | |
| rein funktionale Komponente | purely functional component | |
| Session-basierte Beauftragung | session-based requests | |
| Stickiness | stickiness (session affinity) | |
| Ausprägung (eines Musters) | manifestation | |

## Komponenten (`component.md`)

| Deutsch | Englisch | Anmerkung |
|---|---|---|
| Komponente | component | gedankliches Konstrukt; nur durch ihren Namen repräsentiert |
| Komponententyp | component type | Klassifikation, nicht Typ-Ebene |
| Komponentenversion | component version | Hybridbegriff: abstrakte oder konkrete Komponentenversion |
| funktionale Seite | functional side | Komponente, abstrakte Komponentenversion und abstraktes Exemplar: legen fest, was gemeint ist und wie eine Umsetzung es erbringt, unabhängig von der Form; ohne eigene Repräsentation; keine Ebene im Sinne von Typ- oder Instanzebene |
| Repräsentationsseite | representation side | konkrete Komponentenversion bzw. konkretes Exemplar: Behälter plus Repräsentation in der durch das Komponentenmodell bestimmten Form |
| abstrakte Komponentenversion | abstract component version | Umsetzung der Funktionalität mit konkreten Schnittstellen, unabhängig von einem Komponentenmodell; kann nur in Form konkreter Komponentenversionen existieren; „abstrakt“ meint nicht die Typ-Ebene |
| konkrete Komponentenversion | concrete component version | Behälter plus Repräsentation einer abstrakten Komponentenversion in der durch das Komponentenmodell bestimmten Form (z. B. Format); z. B. Plattformvarianten derselben abstrakten Komponentenversion; mehrere zur selben abstrakten auch im selben Komponentenmodell möglich (z. B. Plattform, Optimierung) |
| Transformation | transformation | erzeugt aus einer konkreten Komponentenversion eine andere derselben abstrakten in einem anderen Komponentenmodell (z. B. Übersetzung, *compilation*); keine Instanziierung; verändert nicht die Umsetzung, nur ihre Form, und erhält damit die durch die abstrakte Komponentenversion zugesicherten Eigenschaften; typischerweise gerichtet |
| Instanziierung | instantiation | überführt ein konkretes Exemplar (anfangs die konkrete Komponentenversion) in eine Zielumgebung und erzeugt beliebig viele neue, unterscheidbare Exemplare derselben abstrakten Komponentenversion, die dessen Zustandsbelegung übernehmen und um eigenen, belegbaren Zustand ergänzen (z. B. Parameter, die beim Deployment mit Konfigurationswerten belegt werden können); ob er tatsächlich verändert wird oder sich weiterentwickelt, ist zweitrangig; erzeugt wird die Instanz von der Zielumgebung (im Instanziierungsmodell der Verwaltungsumgebung des Zielmodells) aus den Daten des Ausgangsexemplars; Wechsel der Ebene; ist die Zielumgebung Verwaltungsumgebung eines Komponentenmodells, ist die Instanz dort wieder ein konkretes Exemplar (siehe Instanziierungsmodell) |
| abstraktes Exemplar | abstract specimen | abstrakte Komponentenversion zusammen mit einer Zustandsbelegung, unabhängig von einem Komponentenmodell; die abstrakte Komponentenversion selbst ist das anfängliche Exemplar (Belegung = Vorgabewerte ihrer Parameter) und trägt die Identität der Version; durch Instanziierung entstehende Exemplare erhalten ihre Identität von der Zielumgebung, die sie erzeugt; im Text kurz *Exemplar* (*specimen*) |
| konkretes Exemplar | concrete specimen | Behälter plus Repräsentation eines abstrakten Exemplars in der durch das Komponentenmodell bestimmten Form; die konkrete Komponentenversion ist das konkrete anfängliche Exemplar; ein Komponentenmodell geht genau genommen mit konkreten Exemplaren um |
| Artefaktmodell | artifact model | Komponentenmodell, dessen konkrete Komponentenversionen ruhende Artefakte sind (abgelegt, transportiert, ausgeliefert), z. B. Build-System, Image-Registry, OCM; Gegenstück: Ausführungsmodell; bewusst nicht *Beschreibungsmodell* (kollidiert mit Beschreibungsebene) |
| Ausführungsmodell | execution model | Komponentenmodell, dessen Verwaltungsumgebung eine Ausführungsumgebung ist (z. B. OSGi-Runtime, Prozess im Betriebssystem); auch *Laufzeitmodell* |
| Beschreibungsebene | description level | Ebene der Beschreibungen (z. B. UML- oder andere MOF-basierte Modelle); bringt nichts Reales hervor, hat aber eine eigene Typ- und Instanzebene (Bauplan / Inventarliste, digitaler Zwilling); UML-Instanzen sind bezogen auf die beschriebene Welt eher Prototypen auf der Typ-Ebene |
| beschriebene Welt | described world | das, was beschrieben wird und real ausgeliefert, verwaltet oder ausgeführt wird; Komponenten, Komponentenversionen, Komponentenmodelle und ihre Instanzen gehören dazu, auch wenn sie selbst Beschreibungen enthalten (z. B. OCM); Instanziierung im Artikel meint immer Instanziierung in der beschriebenen Welt |
| Instanziierungsmodell | instantiation model | zwei durch Instanziierung gekoppelte Komponentenmodelle (Ausgangs- und Zielmodell): die Zielumgebung des Ausgangsmodells ist Verwaltungsumgebung des Zielmodells, eine Instanz dort wieder ein konkretes Exemplar; typisch: Artefakt-/Ausführungsmodell (z. B. Programmdatei/Prozess, Image/Container, Bundle-Archiv/installiertes Bundle), Ausführung aber nicht zwingend |
| Ausgangsmodell / Zielmodell | origin model / target model | die beiden Komponentenmodelle eines Instanziierungsmodells; in einer Instanziierungskette ist ein Modell Zielmodell des einen und Ausgangsmodell des nächsten |
| Instanziierungskette | instantiation chain | Folge sich überlappender Instanziierungsmodelle; endet beim untersten für die Fragestellung relevanten Komponentenmodell |
| Verschachtelung (von Komponentenmodellen) | nesting | konkrete Komponentenversion unverändert im Behälter eines anderen Komponentenmodells (z. B. OSGi-Bundle in OCM-Komponentenversion); nicht *Einbettung*, die die Einbettung einer Komponente in eine Umgebung bezeichnet |
| Komponentenmodell | component model | |
| Behälter | envelope | bildet zusammen mit der Repräsentation einer abstrakten Komponentenversion die konkrete Komponentenversion im Komponentenmodell (Instanz der Behälterklasse); die Komponente selbst wird dort durch ihre Identität repräsentiert; bewusst nicht *container*: kollidiert mit OCI-Container (= Laufzeitinstanz) und EJB-/Servlet-Container (= Verwaltungsumgebung) |
| Behälterklasse | envelope class | vom Komponentenmodell definiert, für alle Versionen gleich |
| Formfaktor | form factor | bei Hardware Entsprechung der Behälterklasse, z. B. 19-Zoll-Einschub (*19-inch rack-mount unit*) |
| Komponentisierung | componentization | |
| Subkomponente | subcomponent | |
| Teilsystem | partial system | Synonym zu Subsystem nur in Klammern |
| bereitgestellte Schnittstelle | provided interface | |
| geforderte Schnittstelle | required interface | |
| Umgang mit (Komponentenversionen) | handling of | |
| Verwaltungsumgebung | management environment | Implementierung eines Komponentenmodells; verwaltet dessen Behälter; kann zugleich Zielumgebung des Ausgangsmodells eines Instanziierungsmodells sein |
| Zielumgebung (eines Deployments) | target environment | Ausführungs- oder Verwaltungsumgebung; Deployment = Übernahme in eine Zielumgebung |
| Auslieferung | delivery | |
| Bindung | binding | z. B. zur Compile-Zeit, späte Bindung = *late binding* |
| Arbeitszuweisung | work assignment | nach Parnas („responsibility assignment“); nicht *Zuständigkeit* |
| Geheimnisprinzip | information hiding | nach Parnas |
| Kompositionseinheit | unit of composition | nach Szyperski |
| Kontextabhängigkeiten | context dependencies | nach Szyperski |
| Kernaspekte (des Komponentenbegriffs) | core aspects | |
| Begriffsbestimmung (Abschnitt) | Definition | Abschnittsüberschrift; nicht mit den Kernaspekten verwechseln |
| Revision / Variante | revision / variant | Konfigurationsmanagement; beides sind Komponentenversionen (mehrdimensionaler Versionsraum: Revisionen × Variantendimensionen, z. B. Plattform, funktionale Eigenschaften) |
| Versionsaustausch | version replacement | Fall A: andere Version derselben Komponente |
| Austausch der Komponente | component replacement | Fall B: Version einer anderen Komponente gleicher Funktionalität |
| Kompositionskontext | composition context | |
| Kompositionszeit | composition time | Zeitpunkt der Komposition: Build-Zeit des Executables, Programmstart oder dynamisch zur Laufzeit (z. B. OSGi); neben Compile-Time |
| Abgrenzung (klare) | (clear) boundaries | nicht *separation* (= Trennung) |
| verteilter Monolith | distributed monolith | etablierter Begriff |
| Anfangszustand | initial state | von der Komponentenversion für alle Instanzen gleich festgelegt |
| Plan (unveränderlicher) | (immutable) plan | nach Szyperski; Komponentenversion im Gegensatz zu ihren Instanzen |
| Stand der Systembeschreibung | state of the system description | statt „Modell“, um die Verwechslung mit UML-Metaebenen zu vermeiden |
| Granularität / Granularitätsebene | granularity / level of granularity | |
| eng umrissene Funktionalität | narrowly defined (unit of) functionality | *functionality* als Massennomen; nicht *a functionality* |
| Ausgestaltung der Schnittstelle (Abschnitt) | Interface Design | Abschnittsüberschrift, Anker `#interface-design` |
| (gekapselte) funktionale Domäne | (encapsulated) functional domain | Modell, in dem die abstrakte Funktionalität der Komponente selbst beschrieben ist; Massstab für den Schnittstellenentwurf |
| Verwendungskontext | context of use | auch *Verwendungszusammenhang* → *context of use* |
| Teilfunktionalität | partial functionality | die von den aktuellen Verwendern benötigte Teilmenge |
| Entkopplung der Verwendung | decoupling of use | Ebene der Softwarestruktur; leistet das Geheimnisprinzip |
| Entkopplung der Entwicklungsarbeit | decoupling of the development work | Ebene der Entwicklungsorganisation; erfordert zusätzlich die Entkopplung vom Verwendungskontext |
| Arbeitspaket | work package | Ebene der Entwicklungsorganisation; nicht mit *Arbeitszuweisung* (Parnas) verwechseln |
| Weiterentwicklung (der Verwender) | further development (of the users) | |
| Domänenlogik / Domänenabdeckung | domain logic / covering the domain | |

## Client-Server (`clientserver.md`)

| Deutsch | Englisch | Anmerkung |
|---|---|---|
| Beauftragungsbeziehung | request relationship | |
| Adaption | adaptation | |
| Adaptionszustand | adaptation state | |
| Bestimmung des Adaptionszustands | determination of the adaptation state | Dimension *Thin*/*Fat*; bewusst nicht *control* |
| Kontrolle | control | nur Steuerung der Aktionen, erfordert Rollenumkehr |
| Beauftragungstechnologie | request technology | |
| Datenhoheit / Hoheit über ihre Daten | data authority / authority over its data | |
| Zustandsmodell | state model | Modell, in dem der Adapter seinen Adaptionszustand führt |
| Beauftragungsmodell | request model | Modell, über das der Client den Server beauftragt |
| Ressourcenmodell (des Servers) | resource model (of the server) | Modell der Ressource, über die der Server die Hoheit hat |
| Kopplung (an das Ressourcenmodell des Servers) | coupling (to the server's resource model) | statt „fachliche Kopplung“ bzw. *coupling at the domain level*; unabhängig von *Thin*/*Fat* |
| Anwendungsmodell | application model | Modell, in dem der Adapter seinem Verwender die Funktionalität anbietet; direkt aus dem Beauftragungsmodell (einfache Client-Library), generisch aus dem Zustandsmodell (Browser) oder selbst Teil des Zustandsmodells (Toolkit, SPA) |
| Zweck (eines Modells) | purpose | Kriterium für die Kopplung: dient das Beauftragungsmodell demselben Zweck wie das Ressourcenmodell? |
| Geschäftsmodell (eines Servers) | business model | Ressourcenmodell z. B. eines Shops; nicht *domain model* (= Domänenmodell) |
| Ablagemodell | storage model | |
| Veröffentlichungsmodell | publication model | |
| Widget-Modell | widget model | Zustandsmodell eines X-Clients mit Toolkit |
| statischer Webserver | static web server | |
| Darstellungsmodell | presentation model | z. B. HTML oder Dynpro als generisches Zustandsmodell, beim X-Server als Ressourcenmodell |
| Bedeutungsebene | level of meaning | |
| Ebene (einer Client-Server-Beziehung) | level | obere/untere Ebene bei Kompositionen |
| Architekturebene | architectural level | Systemarchitektur bis Objekt (README); nicht mit *level* einer Beziehung verwechseln |
| Auftraggeber (geschäftlich) | customer | nicht *client*, um Verwechslung mit dem technischen Client zu vermeiden |
| Komposition (von Client-Server-Beziehungen) | composition | mehrere Beziehungen auf verschiedenen Ebenen, z. B. Perforce, X11 |
| Rollenumkehr | reversal of roles | bedeutet immer einen Ebenenwechsel; nicht *role inversion* |
| programmatische Clients | programmatic clients | |
| Verwender (des Adapters bzw. der Library) | user (of the adapter / of the library) | Mensch oder Code; Kette Verwender → Adapter → Server |

## Konventionen

- Kubernetes-Ressourcen bleiben kursiv und im Original (*Deployment*, *StatefulSet*, *Service*, *Ingress*, *HorizontalPodAutoscaler*).
- Abkürzungen: „z. B.“ → *e.g.*, „d. h.“ → *i.e.*, „u. U.“ → *possibly* bzw. *in some cases*.
- Problem- und Klassennummern (I, II, III; Klasse 1–3) bleiben erhalten.
- Bilder werden wie in der deutschen Fassung über `../media/` eingebunden.
- Amerikanisches Englisch (*behavior*, *standardize*, *modeling*, *center*).
