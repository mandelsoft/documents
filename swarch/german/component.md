# Der Begriff der Komponente

## Zusammenfassung

Der Begriff der Komponente ist in der Softwareentwicklung hoffnungslos überladen. Er bezeichnet Module, Bausteine, Subsysteme oder ganze Systeme und wechselt dabei unbemerkt zwischen Typ- und Instanz-Ebene. Dieser Artikel zeigt, dass die gängigen Bezeichnungen keine grundsätzlich verschiedenen Konzepte sind, sondern lediglich der Granularität, in der eine Komponente betrachtet wird, der Art ihrer Einbettung in ein System oder dem Fokus auf bestimmte ihrer Eigenschaften Rechnung tragen. Gemeinsam ist allen Ebenen die Definition als Teil, der eine Funktionalität repräsentiert, mit einem möglichst engen, dem Problem und der Ebene angemessenen Fokus als Massstab. Daraus folgt ein Grundsatz für den Schnitt von Komponenten – klare Abgrenzung und geringere Kopplung als innere Kohäsion –, der sich von gängigen, eher zielorientierten Kriterien wie unabhängiger Deploybarkeit oder Team-Zuordnung unterscheidet. Für die Ausgestaltung der Schnittstelle ist entsprechend nicht ihre Breite massgeblich, sondern die gekapselte funktionale Domäne: Eine an ihr statt am aktuellen Verwendungskontext ausgerichtete Schnittstelle entkoppelt auch die Weiterentwicklung der Verwender, verlangt aber eine bewusste Abwägung gegen den Mehraufwand. Auch die klassischen Definitionen von Modul und Komponente, etwa von Parnas oder Szyperski, lassen sich in dieses Begriffsverständnis einordnen. Einzelne ihrer Aussagen sind dafür sinnvoll verallgemeinert zu interpretieren, andere zieht der Artikel in ihrer speziellen Bedeutung begründet in Zweifel.

Um die Interpretationsebene eindeutig benennen zu können, unterscheidet der Artikel zwischen Komponente (Typ-Ebene) und Komponentenversion (Instanzebene), wobei die Instanzebene immer relativ zur jeweils betrachteten Beziehung ist. Schliesslich trennt das Komponentenmodell die Funktionalität einer Komponente vom Umgang mit ihren Versionen: Die Komponentenversion wird dort durch einen Behälter mit einer eigenen Schnittstelle repräsentiert, und Eigenschaften wie separate Auslieferung oder der technische Vorgang der Installation oder des Austauschs gehören zum Komponentenmodell, nicht zur Komponente selbst. Der Artikel zielt damit weniger auf eine schärfere Definition ab als auf eine Begriffswelt, die diese Unterscheidungen ausdrückbar macht: Präzise wird eine Aussage über Komponenten erst, wenn sie Ebene, Interpretation und Komponentenmodell mitbenennt.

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

Es ist bestimmt nicht übertrieben festzustellen, dass der Begriff Komponente selbst in diesem einen Bereich hoffnungslos überladen ist. Er wird in der System- oder Softwarearchitektur verwendet, auf ganz unterschiedlichen Ebenen, mit unterschiedlichen Perspektiven oder auch als Teil von spezifischen technischen Komponentenmodellen (z. B. OSGi). Dies liegt in der allgemeinen Natur des Begriffs selbst begründet.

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
   - *Autonomie*: Keine; direkt an das Modul gekoppelt, häufig ein Sprachkonstrukt zur Regelung von Sichtbarkeit.


- Die **Subkomponente** unterhalb einer Komponente (eine strukturierte Komponente)

   Analog zur Komponente, aber als feingranularer Baustein innerhalb einer Komponente.

   - *Fokus*: Funktionale Dekomposition einer Komponente (White-Box-Sicht).
   - *Ebene*: Innere Struktur einer Komponente.
   - *Zeitpunkt*: Wie die umgebende Komponente.
   - *Autonomie*: An die umgebende Komponente gekoppelt.


- Das **Subsystem** zwischen Komponente und Gesamtsystem (das Teilsystem)

   Ein Subsystem ist ein abgegrenzter Teilbereich eines grösseren Systems, der selbst wie ein eigenständiges System aufgebaut ist (aus mehreren Komponenten und Modulen besteht), aber eine spezifische, untergeordnete, aber eigenständige Gesamtfunktion für das Hauptsystem erfüllt.

   - *Fokus*: Funktionale Dekomposition und Verantwortungsbereich (Domain Bounding).
   - *Ebene*: Grobstruktur innerhalb eines Systems.
   - *Zeitpunkt*: Deployment / Laufzeit.
   - *Autonomie*: Höher als bei einer einzelnen Komponente; ein Subsystem kapselt oft eine eigene Domäne oder Schicht und hat eine eigene interne Architektur.
   - *Beispiel*: Das gesamte Zahlungsverkehrssubsystem innerhalb einer E-Commerce-Plattform (bestehend aus Komponenten für Kreditkartenprüfung, PayPal-Integration und Rechnungslegung).


Die Trennung zwischen den verschiedenen Architekturebenen ist relativ unscharf und oft lediglich durch technische Beschränkungen gegeben.
So ist z. B. in Go ein Modul die einzige versionierbare und als solche referenzierbare Einheit. Es ist in Pakete unterteilt, die im Rahmen der referenzierten Modulversion andere Pakete referenzieren. Auf Systemebene ist es eine Frage der Perspektive, ob ein Element als Subsystem oder doch eher als Komponente eines Systems betrachtet wird.

Die Einordnung einer bestimmten Funktionalität hängt also entweder an ihrer technischen Repräsentation oder ist eine Frage der Perspektive. Es gibt keine starren physischen Grenzen zwischen Modul, Subkomponente, Komponente, Subsystem und System. Es handelt sich um ein skalierbares Abstraktionsmodell, das sich grob an bestimmten Rollen orientiert:

- Modul: Die technische Code-Einheit (Dateien, Verzeichnisse, Namespaces).
- Komponente: Die funktionale Bausteineinheit (Schnittstelle + beliebige innere Realisierung).
- Subsystem: Eine grosse Komponente, die einen ganzen Fach- oder Schichtenbereich als eigenständiges Teilsystem kapselt.
- System: Das übergeordnete Gefüge aus all dem.

Je gröber die Betrachtung, desto eher wird aus einem komplexen Subsystem wieder eine einfache Komponente – und je feiner, desto eher wird aus einer vermeintlichen "Komponente" ein ganzes Subsystem mit eigener innerer Struktur.

Hinzu kommt, dass letztlich alle Ebenen die Grundbedeutung einer Komponente widerspiegeln. Den Begriff nur für eine Ebene zu verwenden, ist daher eher praktisch als durch intrinsische Eigenschaften begründet.

Was also macht eine Komponente aus? Und wie ist sie aufgebaut?

## Eigenschaften von Komponenten

### Begriffsbestimmung

Um uns dem Begriff der Komponente zu nähern, beginnen wir mit seiner ursprünglichen Wortbedeutung: Teil eines Ganzen.
Als solcher erhält der Begriff eine spezifische Bedeutung im Kontext des Gesamtzusammenhangs. In einer technischen Umgebung bedeutet das eine bestimmte Funktionalität. Als Teil eines Ganzen ist in der physischen Welt allerdings meist ein konkretes Objekt gemeint. Damit gerät der Begriff in das unvermeidliche Dilemma zwischen Typ (oder Klasse) und Instanz. Er kann also die rein abstrakte Funktionalität beschreiben, ohne eine bestimmte Implementierung oder Instanziierung in einem konkreten System zu meinen, oder eine bestimmte Implementierung, die in einem Gesamtsystem verwendet wird. Das wird z. B. im Go-Modulsystem deutlich: Hier sind Module versionsbehaftete Struktureinheiten. Bei der Verwendung wird aber immer eine konkrete Version des Moduls referenziert. Die Interpretationsebene hängt also implizit am Bedeutungszusammenhang; dieser kann eindeutig sein, muss es aber nicht. Typisch ist auch eine hybride Verwendung, bei der der Begriff verwendet wird, um über den Typ eine bestimmte Instanz oder seine Rolle in einem System zu benennen.

Erschwert wird eine eindeutige Benennung der Interpretationsebene noch durch die Verwendung des Typs zur Charakterisierung oder Klassifikation der Komponente. In UML wird z. B. zwischen «Subsystem» und «Service» bei Komponenten oder «Executable» und «Library» bei den Artefakten unterschieden, die sie manifestieren. Diese Information kann dann von einem Generator verwendet werden, um verschiedene Umsetzungen zu erzeugen. Das macht die genaue sprachliche Benennung der jeweils gemeinten Bedeutung extrem schwierig.

Da sich diese weitere Interpretation des Begriffs Komponententyp im Wesentlichen auf konkrete Komponentenmodelle bezieht und ein Attribut darstellt, können wir sie bei der Betrachtung einer allgemeinen Komponente aussen vor lassen, dürfen den Begriff aber nicht zur Unterscheidung zwischen der Typ- und Instanz-Ebene verwenden.

Halten wir fest: Es muss also zwischen Typ- und Instanzebene unterschieden werden. Um den Begriff möglichst unabhängig davon zu definieren, wählen wir die Definition so, dass sie möglichst auf beiden Ebenen gültig ist.

> Eine **Komponente** repräsentiert eine möglichst eng umrissene Funktionalität.

Sie beschreibt, enthält oder implementiert also eine solche Funktionalität. Das „möglichst“ gehört dabei nicht zur Begriffsbestimmung, sondern ist ein Massstab: Komponente ist jeder Teil, der eine Funktionalität repräsentiert; wie eng diese umrissen ist, entscheidet darüber, wie gut der Schnitt ist. Möglichst eng heisst dabei nicht so eng wie irgend möglich, sondern dem Problem und der Ebene angemessen; wo diese Grenze liegt, bleibt eine Entwurfsentscheidung. Auf Typ-Ebene ist damit immer die allgemeine Rolle oder abstrakte Funktionalität gemeint, die die Komponente in einem Gesamtsystem einnimmt oder einnehmen kann. Bezogen auf die Komponente beschreibt die Interpretation als Instanz eine Version der Komponente. Zur genaueren Unterscheidung der Ebenen verwenden wir dann einen eigenen Begriff:


> Eine **Komponentenversion** beschreibt eine bestimmte Umsetzung der durch die Komponente repräsentierten Funktionalität und ihre konkreten Schnittstellen, sowohl die bereitgestellte (Provided Interface) als auch die geforderte Schnittstelle (Required Interface).

Die abstrakte Funktionalität, beschrieben durch die Komponente (Typ), erlaubt höchstens qualitative Aussagen über die Schnittstelle. Was auf der Ebene der Komponente festgelegt ist, bindet dabei alle ihre Versionen: die allgemeine Funktionalität ebenso wie gegebenenfalls zugesicherte Eigenschaften, etwa nichtfunktionale wie das Zeitverhalten. Eine Version konkretisiert dies in einer speziellen Schnittstelle und kann weitere Eigenschaften zusichern, die nur für sie gelten. Eine konkrete Schnittstellenbeschreibung ist nur im Rahmen einer Version möglich, da sich sowohl die Aussenansicht als auch die Anforderungen von Version zu Version unterscheiden können. Das ist der Grundgedanke der *semantischen Versionierung* (Semantic Versioning). Damit gehören auch die konkreten (oder technischen) Abhängigkeiten allein zur Version, auch wenn die Komponente selbst bereits bestimmte funktionale Abhängigkeiten implizieren kann.

Eine Komponentenversion ist dabei jede einzelne Umsetzung, nicht nur ein Glied einer zeitlichen Folge. Im Konfigurationsmanagement unterscheidet man entsprechend zwischen Revisionen, die aufeinander folgen, und Varianten, die nebeneinander bestehen. Varianten können sich ihrerseits in mehreren Dimensionen unterscheiden, etwa nach der Plattform, die sich selbst weiter aufspalten kann (in Go z. B. nach Betriebssystem und Prozessorarchitektur), oder nach funktionalen Eigenschaften wie Genauigkeit oder Auflösung; jede dieser Varianten kann wiederum in mehreren Revisionen vorliegen, die selbst wiederum baumartig organisiert sein können. Der Versionsraum ist damit mehrdimensional. Für die weitere Betrachtung ist diese Unterscheidung allerdings nicht von zentraler Bedeutung: Revisionen wie Varianten sind Komponentenversionen.

Eine Komponentenversion beschreibt also eine bestimmte Instanz einer Komponente. Damit können wir die verschiedenen Bedeutungen des Begriffs eindeutig benennen:
- *Komponententyp*: Die Klassifikation einer Komponente in einem gegebenen Klassifikationsschema. Gemeint ist ein Typ-Attribut, nicht die Interpretation auf der Typ-Ebene; der Begriff eignet sich deshalb nicht, um diese zu bezeichnen.
- *Komponente* (Typ-Ebene): Eine Identität, die eine bestimmte abstrakte Funktionalität repräsentiert. Sie ist ein gedankliches Konstrukt ohne eigene Repräsentation; ausgedrückt wird sie nur durch ihren Namen, der für die Bedeutung steht, die ihre Versionen gemeinsam haben. Der Begriff kann auch hybrid verwendet werden, wenn die Unterscheidung von der Komponentenversion nicht relevant ist oder sich aus dem Zusammenhang ergibt; gemeint ist dann eine nicht näher bestimmte oder aus dem Zusammenhang eindeutige Version der Komponente. Auch dieser Artikel spricht in diesem Sinne verkürzt von Komponenten. Wo es dagegen gerade um die Ebenen geht, etwa in Definitionen, Kernaussagen und bei der Einordnung anderer Begriffe, wird die Ebene ausdrücklich benannt. Wiedergaben anderer Definitionen behalten dabei die Sprechweise ihrer Autoren; erst die Einordnung verwendet die hier eingeführten Begriffe.
- *Komponentenversion* (Instanzebene): Eine bestimmte Umsetzungsversion der durch die Komponente repräsentierten Funktionalität als Träger von Schnittstellen- und Abhängigkeitsdefinitionen.

Die Instanzebene ist dabei immer relativ zur jeweils betrachteten Beziehung zu verstehen: Bezogen auf die Komponente ist die Komponentenversion deren Instanz. Für eine Ausführungsumgebung ist sie dagegen selbst wieder ein Typ, der erst beim Deployment instanziiert wird. Dieses Verhalten kann sich auch über mehrere Ebenen fortsetzen. Was im üblichen Sprachgebrauch, etwa in UML oder in Architektursichten, als Komponenteninstanz bezeichnet wird, ist in diesem Sinne eine solche Laufzeitinstanz einer Komponentenversion.

Diese Definitionen sind unabhängig von der betrachteten Architekturebene. Die herkömmlichen Begriffe System, Komponente oder Modul sind also spezialisierte Begriffe, die stellvertretend die Granularität umschreiben, in der die Komponente in Bezug auf ein Gesamtsystem betrachtet wird. Dabei sollte auf jeder Ebene immer die Definition im Auge behalten werden, nämlich die eng umrissene Funktionalität. Dies bezieht sich aber immer ausschliesslich auf die jeweils betrachtete Ebene. Daraus ergibt sich folgender Grundsatz:

> Komponenten auf einer Ebene müssen sich klar voneinander abgrenzen und, im Vergleich zu ihrer inneren Kohäsion, eine geringere Kopplung untereinander haben.

Je feiner die Granularität, desto enger wird dabei der Fokus: Die Schnittstelle einer Komponente wird spezieller, ihre Wiederverwendbarkeit dagegen allgemeiner. Nach oben verhält es sich umgekehrt: Grössere Komponenten bieten eine umfassendere Funktionalität, sind dafür aber stärker an einen bestimmten Einsatzkontext gebunden. Ähnlich wie bei der Typkompatibilität in Programmiersprachen verhält sich die Schnittstelle also kovariant – sie verfeinert sich mit der Granularität –, die Wiederverwendbarkeit dagegen kontravariant: Sie wird in entgegengesetzter Richtung allgemeiner. Allgemeiner wiederverwendbar heisst dabei breiter einsetzbar, nicht unbedingt lohnender: Je kleiner eine Komponente ist, desto häufiger lässt sie sich einsetzen, desto weniger bringt aber die einzelne Verwendung, während der Aufwand für die Komposition steigt. Ab einem gewissen Punkt kippt das Verhältnis. Ob sich eine weitere Zerlegung lohnt, ist eine andere Frage: Sie entscheidet darüber, wann die Komponentisierung beendet wird, gehört aber nicht zum Komponentenbegriff.

Dieser Grundsatz ist damit zugleich die allgemeine Regel zur Komponentisierung (wie unterteile ich etwas in mehrere Teile?); er gilt auf allen Ebenen. Es geht also immer darum, eine lose Kopplung (Loose Coupling) und eine hohe Kohäsion (High Cohesion) zu erreichen, damit die Architektur wartbar und testbar bleibt und Ziele wie Skalierbarkeit überhaupt erst umsetzbar werden. Der dedizierte Fokus einer durch die Komponente repräsentierten Funktionalität erlaubt eine hohe innere Kohäsion sowie die Kapselung und Entkopplung von der internen Umsetzung. Die Forderung, dass der Bezug zu anderen Komponenten derselben Ebene geringer ist als der innere Zusammenhang, bedeutet eine möglichst lose Kopplung, um lokale Freiheitsgrade für Änderungen zu ermöglichen, ohne dass das ganze Geflecht betroffen ist. Damit sind bereits zwei Prinzipien einer guten (Software- bzw. System-)Architektur aufgegriffen:
*Decoupling* und *Separation of Concerns*. Wird nun die identifizierte Funktionalität einer Komponente aus ihrem ursprünglichen Verwendungszusammenhang herausgehoben und verallgemeinert, kann sie einem grösseren Kreis an Anwendungsszenarien zugänglich gemacht werden. Damit wird auch dem dritten zentralen Prinzip der Softwareentwicklung Rechnung getragen, der *Abstraktion*. Diese drei Prinzipien ergeben sich also unmittelbar aus der Definition einer Komponente und ihrem Massstab; die Abstraktion und damit die verbesserte Wiederverwendbarkeit wird dabei ermöglicht, ist aber nicht zwingend.

Aus der Definition folgt zugleich, was eine Komponente nach aussen zeigt. Da sie eine Funktionalität repräsentiert, legt die Komponente diese allgemein fest, und ihre Versionen konkretisieren sie in einer speziellen Schnittstelle, gegebenenfalls einschliesslich zugesicherter nichtfunktionaler Eigenschaften wie ihres Zeitverhaltens, aber nicht deren Umsetzung. Entscheidungen darüber, wie die Funktionalität umgesetzt ist, bleiben intern. Das entspricht dem Geheimnisprinzip (Information Hiding) nach Parnas, oft auch Kapselung genannt: Was verborgen ist, kann sich ändern, ohne dass die Verwender davon betroffen sind. Damit wird der Grundsatz, der festlegt, wo geschnitten wird, um eine Regel ergänzt, die festlegt, was an der Schnittstelle sichtbar wird. Durch diese Trennung wird es möglich, die Schnittstelle verschiedener Versionen kompatibel zu halten und damit Versionen austauschen zu können, ohne zwingend die Verwender anpassen zu müssen.

### Ausgestaltung der Schnittstelle

Der Schnitt legt fest, welche Funktionalität eine Komponente repräsentiert, das Geheimnisprinzip, dass ihre Umsetzung an der Schnittstelle nicht sichtbar wird. Offen bleibt damit, woran sich der Entwurf der Schnittstelle selbst orientiert. Naheliegend ist, sie an dem auszurichten, was die konkrete Komponentisierung von der Komponente verlangt, also an der Teilfunktionalität, die ihre aktuellen Verwender benötigen. Die Schnittstelle wäre dann zwar von der internen Umsetzung entkoppelt, aber weiterhin an den Verwendungskontext gebunden.

Tragfähiger ist es, die Schnittstelle an der gekapselten funktionalen Domäne auszurichten, also an dem Modell, in dem die abstrakte Funktionalität der Komponente selbst beschrieben ist, und zwar möglichst unabhängig von der im Rahmen der konkreten Komponentisierung verlangten Teilfunktionalität. Spezifische Bedürfnisse eines Verwenders werden auf seiner Seite abgebildet, etwa in einem Adapter. Die Schnittstelle wird damit in zwei Richtungen entkoppelt: nach innen von der Umsetzung (Geheimnisprinzip) und nach aussen vom Verwendungskontext. Den beiden Richtungen entsprechen zwei Formen der Entkopplung, die auf verschiedenen Ebenen liegen:

- *Entkopplung der Verwendung*: Eine Komponentenversion kann ohne Kenntnis ihrer Umsetzung verwendet und gegen eine kompatible Version ausgetauscht werden. Sie betrifft die Struktur der Software und wird bereits durch das Geheimnisprinzip erreicht; auch eine auf den Verwendungskontext zugeschnittene Schnittstelle leistet sie.
- *Entkopplung der Entwicklungsarbeit*: Verwender und verwendete Komponente können über die Versionen hinweg unabhängig voneinander weiterentwickelt werden, ohne dass jede neue Verwendung eine Erweiterung der Komponente nach sich zieht. Sie betrifft die Ebene der Entwicklungsorganisation, also die Arbeitspakete, und setzt zusätzlich die Entkopplung der Schnittstelle vom Verwendungskontext voraus.

Die zweite Form wird leicht übersehen. Sie liegt zwischen zwei Betrachtungsweisen, die üblicherweise getrennt behandelt werden: Modularität und Geheimnisprinzip gelten als Frage der Softwarestruktur, Koordination und Team-Zuordnung als Frage der Entwicklungsorganisation. Dass eine Entwurfsentscheidung an der Schnittstelle über die Kopplung der Entwicklungsarbeit entscheidet, fällt zwischen beide. Zudem zeigen sich ihre Folgen erst spät: nicht beim Entwurf, und auch nicht bei der Entwicklung,  sondern erst bei der nächsten Verwendung, die eine Erweiterung der Komponente verlangt. Die Kopplung erscheint dann als Planungs- oder Priorisierungsproblem, und die Diskussion dreht sich darum, wer die Erweiterung wann umsetzt, statt darum, wie die Schnittstelle zugeschnitten ist. Diese Form der Kopplung ist in der Praxis gut zu beobachten: de Souza und Redmiles beschreiben, wie Entwickler andere Teams bitten, ihre Schnittstellen um benötigte Services zu erweitern, und diese Erweiterungen wegen abweichender Zeitpläne teils selbst umsetzen. Evans behandelt die Beziehung, in der die Prioritäten der Verwender in die Planung des Lieferanten einfliessen, als eigenes Muster (*Customer/Supplier*) und stellt ihr mit *Open-host Service* ein für alle Verwender offenes Protokoll gegenüber, bei dem eigentümliche Bedürfnisse einzelner Verwender in eigenen Adaptern abgebildet werden.

Für die Ausrichtung an der Domäne sprechen zwei Gründe:

- Sie ist Teil der Abstraktion: Die Funktionalität wird auch an der Schnittstelle aus ihrem ursprünglichen Verwendungszusammenhang herausgelöst und damit weiteren Verwendungen zugänglich.
- Sie ist Voraussetzung für die Entkopplung der Entwicklungsarbeit. Ist die Schnittstelle auf die aktuellen Verwender zugeschnitten, muss für jede Weiterentwicklung eines Verwenders potenziell auch jede verwendete Komponente um Domänenlogik ergänzt werden, damit sie im neuen Kontext nutzbar ist. Die Arbeitspakete orientieren sich dann nicht mehr an den Komponenten, sondern greifen über sie hinweg: Gekoppelt sind nicht die Komponenten in ihrem Schnitt, sondern die Arbeitspakete ihrer Weiterentwicklung. Auch wenn diese Form der Entkopplung für den strukturellen Schnitt selbst nicht relevant ist, ist sie bei der Komponentisierung kein belangloser Randaspekt.

Dem steht ein Aufwand gegenüber. Die Ausrichtung an der Domäne bedeutet zusätzliche Arbeit an der Domäne, und die Schnittstelle wird breiter, als es im konkreten Fall erforderlich wäre. Breiter heisst dabei, dass sie die Funktionalität vollständiger abdeckt, nicht dass sie unspezifischer wird; dass sich die Schnittstelle mit feinerer Granularität spezialisiert, bleibt davon unberührt. Das steht in einem Spannungsverhältnis zum agilen Grundsatz, die Entwicklungsarbeit an den konkreten Anforderungen auszurichten, wie ihn etwa YAGNI („You Aren't Gonna Need It“) formuliert. Fowler bezieht YAGNI zwar nur auf Fähigkeiten für vermutete künftige Anforderungen und nimmt Aufwand aus, der die Software leichter änderbar macht. Das entschärft das Spannungsfeld aber kaum: Gerade ein an der Domäne statt am Verwendungskontext ausgerichteter Schnittstellenentwurf setzt ein gutes Verständnis der Domäne voraus und nicht nur des konkreten Problems. Er spart zwar spätere Entwicklungsarbeit, ist aber selbst aufwendig. Dieses Spannungsfeld ist kritisch und muss bei der Entwurfsentscheidung genau abgewogen werden; schon Parnas verlangt, den Entwurfsaufwand nur dann zu treiben, wenn er sich bei späteren Änderungen auszahlt, und die Entscheidung bewusst zu treffen, statt sie sich ergeben zu lassen.

Je unabhängiger eine Komponente von potenziellen Verwendungsszenarien entwickelt werden soll, desto weiter muss sich diese Entscheidung Richtung Domänenabdeckung verschieben. Dies gilt insbesondere für Bibliotheken, deren konkrete Verwendungskontexte der Entwicklung typischerweise überhaupt nicht bekannt sind. Eine Fokussierung auf die Abdeckung der zugrundeliegenden funktionalen Domäne ist hier essenziell.

Einen Ausgleich beschreibt Ousterhout mit Modulen, die „somewhat general-purpose“ sind: Die Schnittstelle ist allgemein genug für mehrere Verwendungen, die Implementierung deckt dagegen nur den aktuellen Bedarf ab. Die zusätzliche Arbeit an der Domäne fällt dann vor allem beim Entwurf der Schnittstelle an; die Umsetzung kann schrittweise folgen, ohne inkompatible Änderungen der Schnittstelle zu erfordern, sodass die bisherigen Verwender nicht betroffen sind. Die Weiterentwicklung einzelner Verwender bleibt allerdings an die der verwendeten Komponente gekoppelt, denn deren Umsetzung muss für neue Verwendungen weiterhin ergänzt werden. Ist der Schnittstellenentwurf dagegen an die konkreten Verwendungen gebunden, erfordert eine notwendige Vervollständigung der Domänenlogik oft inkompatible Änderungen der Schnittstelle und damit Änderungsaufwand bei allen Verwendern.

Die Breite der Schnittstelle ist dabei kein Kriterium für den Schnitt. Massgeblich ist der Fokus der gekapselten Funktionalität; erfordert er es, darf die Schnittstelle auch breiter werden. Eine schmale Schnittstelle ist also kein Ziel an sich und eine breite kein Hinweis auf einen schlechten Schnitt, solange sie eine fokussierte Funktionalität vollständig abbildet und nicht mehrere vermischt.

Wie die Abstraktion insgesamt ist die Ausrichtung an der Domäne keine Voraussetzung für eine Komponente, sondern eine Entwurfsentscheidung, die ihre Wiederverwendbarkeit und die unabhängige Weiterentwicklung der Verwender ermöglicht. Den Schnitt selbst berührt sie nicht.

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
     Eine Komponente sollte klar einem Team zugeordnet werden können. Conway’s Law besagt, dass die Architektur eines Systems oft der Kommunikationsstruktur der Organisation entspricht: Wenn ein Team allein für eine Komponente verantwortlich ist, minimiert dies Schnittstellenprobleme und den Kommunikationsaufwand.

Kohäsion, Kopplung und eine klare Verantwortlichkeit fallen dabei mit den oben genannten Prinzipien zusammen; unabhängige Deploybarkeit, Skalierbarkeit, Fehlertoleranz oder Team-Zuordnung beschreiben dagegen Ziele. In dieser Aufzählung kommen also viele Kriterien, oder besser Indikatoren, vor, die mehr den Zielen entsprechen, die mit der Trennung von Komponenten erreicht werden sollen. Solche Kriterien sind allerdings nur bedingt zur Definition einer Komponente geeignet, denn sie führen nicht unbedingt zu einem guten Schnitt von Komponenten, während die konsequente Anwendung der vorher genannten Prinzipien immer zu einer (u. U. kontextabhängig) sinnvollen, wenn auch nicht eindeutigen Komponentenbildung führt, die dann die anderen Kriterien umsetzbar macht. Vorausgesetzt ist allerdings, dass die Funktionalität einer Komponente selbst sinnvoll festgelegt ist; das ergibt sich nicht automatisch, sondern bleibt eine Entwurfsentscheidung, für die die Prinzipien den Massstab liefern. Umsetzbar soll hier bedeuten, dass die Strukturierung sie ermöglicht und ihnen nicht widerspricht, sie in einem konkreten Kontext aber nicht vorhanden sein müssen. So sind Komponenten z. B. eine sinnvolle Sollbruchstelle zur Team-Zuordnung, können aber auch durch ein einzelnes Team entwickelt werden. Ähnliches gilt für die Austauschbarkeit: Ob sie ein angestrebtes Ziel oder in einem Kontext Wirklichkeit ist und ob ein Austausch im laufenden System unterstützt wird, hängt von den Gegebenheiten und der konkreten Implementierung ab; für den Schnitt der Komponenten spielt sie nur eine untergeordnete Rolle.

Wie ein Schnitt nach Zielen scheitern kann, zeigen Microservices, die vorrangig nach technischen Gesichtspunkten wie Skalierung oder Deployment geschnitten werden, etwa ein Service pro Entität oder pro technischer Schicht. Fachlich zusammengehörige Logik verteilt sich dann über mehrere Services, die nur gemeinsam geändert und ausgeliefert werden können, intensiv miteinander kommunizieren und sich Daten teilen. Das Ergebnis wird gerne als verteilter Monolith bezeichnet: Gerade das Ziel der unabhängigen Deploybarkeit wird verfehlt, weil der Schnitt nicht der Funktionalität folgt. Umgekehrt ermöglicht ein Schnitt nach eng umrissener Funktionalität Services, die sich unabhängig ändern und damit auch unabhängig ausliefern lassen.

Bei der Einbeziehung von Zielen (z. B. dynamische Austauschbarkeit) in den Komponentenbegriff wird seine Bedeutung um Aspekte der Einbettung einer Komponente in eine (vor allem technische) Umgebung erweitert, ohne dass ihre Rolle als Strukturierungselement davon betroffen wäre. Das führt direkt zum Komponentenbegriff in expliziten Komponentenmodellen und damit zum Umgang mit Komponentenversionen.

### Repräsentation von Komponentenversionen

Schauen wir uns jetzt den Bereich der Softwareentwicklung etwas genauer an.
Hier gibt es neben dem abstrakten Komponentenbegriff auch noch rein technische Komponentenmodelle auf Code-Ebene. Ein Beispiel ist OSGi. Es beschreibt *Bundles* als nachladbare Komponenten (Module) in einer Java-VM-Umgebung. Ein Bundle bündelt eine Menge von Klassen und beschreibt Abhängigkeiten (mit Versionsbereichen), entspricht also im Prinzip einem Modul. Als solches hat es einen Namen, also den Namen der Komponente (als Typ), und eine Version (es enthält Implementierungen und ist somit eine Komponente, interpretiert als Instanz). Das Abhängigkeitsmodell agiert auf Paketebene mit API-Versionen, die unabhängig von den Bundle-Versionen sind. Aus dieser Sicht repräsentiert das Bundle in der hier definierten Begriffswelt also eine Komponentenversion, und die Pakete übernehmen die Rolle der Module. Je nach Blickwinkel lässt sich ein Bundle als Modul oder als Repräsentation einer Komponentenversion einordnen – ein weiteres Beispiel für die Mehrdeutigkeit des Begriffs.

Entscheidend ist hier aber nicht die eindeutige Begriffseinordnung (auf Basis der ursprünglichen Definitionen), sondern eine weitere Eigenschaft einer Komponentenversion. In OSGi hat das Bundle einen Lebenszyklus, der von der umgebenden Infrastruktur verwaltet wird: Es kann installiert, aufgelöst/gebunden, gestartet, gestoppt und wieder deinstalliert werden. Das heisst, das Bundle bildet einen Rahmen mit einer eigenen Schnittstelle. Diese Schnittstelle ist für alle Bundles gleich; sie wird durch ihre Einbettung in eine Infrastruktur definiert und ist komplett von der funktionalen Rolle des Inhalts entkoppelt.

Dies ist eine wesentliche Eigenschaft technischer Komponentenmodelle. Man kann mit Komponentenversionen auf eine Art und Weise umgehen, die nichts mit der durch sie implementierten Funktionalität zu tun hat. Dieser Umgang wird durch eine Schnittstelle beschrieben, die nicht die einzelne Komponentenversion festlegt, sondern das Komponentenmodell für alle Komponentenversionen, und zwar über die Art, wie es Komponentenversionen repräsentiert (siehe die folgende Definition). Über diese Repräsentation bietet jede Komponentenversion die Schnittstelle ihrer Verwaltungsumgebung an. Diese Umgebung ist die durch ein spezielles Komponentenmodell vorgegebene Infrastruktur.

Für OSGi (als Laufzeitmodell) ist dies die OSGi-Runtime, die in der Lage ist, den Lebenszyklus eines Bundles zu verwalten und zu steuern. Ein Komponentenmodell muss sich aber nicht zwingend auf ein Laufzeitmodell beschränken. Es kann sich z. B. auch um ein reines Beschreibungsmodell für Softwareartefakte handeln, wie OCM (Open Component Model). Auch hier beschreibt das Komponentenmodell Komponenten und Komponentenversionen (im Prinzip auf jeder Granularitätsebene, da Komponentenversionen andere Komponentenversionen enthalten können – technisch als Aggregation über Referenzen, nicht als Abhängigkeiten), allerdings nicht mit der Absicht, sie auszuführen. Ziel ist vielmehr, Gruppen von technischen Artefakten (z. B., um im Beispiel zu bleiben, OSGi-Bundles oder Container-Images, Executables, Installer, Dokumentation), die im Sinne der Komponentendefinition in engem inhaltlichem Zusammenhang stehen, zu beschreiben und technisch zwischen verschiedenen Umgebungen transportieren zu können. Dabei sind die enthaltenen Artefakte potenziell für ganz verschiedene Deployment-Umgebungen gedacht, stehen aber alle mit der durch die Komponente beschriebenen Funktionalität in Beziehung: Eine Deployment-Beschreibung geht an ein Deployment-System (als Zielumgebung), um die ebenfalls enthaltenen Deployment-Artefakte auf einer Ausführungsumgebung (als Zielumgebung für das eigentliche System) zu installieren.

> Ein **Komponentenmodell** ist ein Rahmenwerk, das Komponenten und ihre Versionen repräsentiert und den Umgang mit ihnen regelt, und zwar auf einer Ebene ausserhalb der durch die Komponenten repräsentierten Funktionalitäten. Dazu definiert es eine Behälterklasse: Jede Komponentenversion wird im Komponentenmodell durch eine Instanz dieser Klasse, einen **Behälter**, repräsentiert, über dessen Schnittstelle mit ihr umgegangen wird.

Das Komponentenmodell legt also fest, wie der Inhalt eines Behälters, unabhängig von der durch die Komponente beschriebenen Funktionalität, zu interpretieren ist und wie mit Versionen umgegangen werden kann.

Der Begriff ist in diesem Sinne etabliert, aber leicht misszuverstehen: Gemeint ist nicht ein Modell der Komponenten eines bestimmten Systems, wie es etwa ein UML-Komponentendiagramm beschreibt. Technisch steht dahinter eine Infrastruktur zur Verwaltung von Komponentenversionen, eine Komponentenversions-Verwaltungsinfrastruktur, wenn man einen sperrigen Namen dafür will: Das Komponentenmodell legt sie fest; seine Implementierungen stellen sie als Verwaltungsumgebung bereit. Dieselbe Unterscheidung treffen Heineman und Councill zwischen dem Komponentenmodell, das Standards für Interaktion und Komposition festlegt, und seiner Implementierung, der Software, die zur Ausführung modellkonformer Komponenten nötig ist; dort allerdings bezogen auf die Ausführung, während der Begriff hier auch Modelle wie OCM umfasst. Einen Überblick über verbreitete Komponentenmodelle, darunter auch OSGi, geben Crnković, Sentilles, Vulgarakis und Chaudron.

> Eine Komponente dient im Komponentenmodell als Identität für alle zusammengehörenden Versionen, über die diese benannt und ausgewählt werden. Der Behälter enthält die Repräsentation einer Komponentenversion; seine Schnittstelle ist dabei einzig durch das Komponentenmodell definiert.

Im Rahmen eines Komponentenmodells ist eine Komponentenversion damit zweifach eingeordnet. Funktional ist sie eine Version ihrer Komponente, also der Komponente, deren Funktionalität sie umsetzt und die im Komponentenmodell durch ihre Identität repräsentiert wird, in OSGi z. B. eine bestimmte Version einer Logging-Komponente. Im Umgang wird sie durch eine Instanz der Behälterklasse repräsentiert, die das Komponentenmodell unabhängig von Identität und Funktionalität dieser Komponente für alle Versionen gleich definiert, in OSGi das Bundle mit seinem Lebenszyklus. Beide Einordnungen sind unabhängig voneinander: Die Komponente bestimmt, *was* der Behälter enthält, die Behälterklasse, *wie* mit ihm umgegangen wird. Dieser Umgang ist seinerseits eine eigenständige Funktionalität, nämlich die des Komponentenmodells. Damit lässt sich auch das Komponentenmodell wieder als Komponente betrachten, deren Versionen die Behälterklasse samt der Verwaltungsumgebung umsetzen, die mit ihren Instanzen umgeht, in OSGi etwa die Releases der Spezifikation und ihre Implementierungen. Für die Ausführung schliesslich wird die Komponentenversion in einer Ausführungsumgebung instanziiert und ist für diese selbst wieder ein Typ (siehe [Begriffsbestimmung](#begriffsbestimmung)).

Im Rahmen eines Komponentenmodells steht eine Komponente also nicht nur für eine bestimmte Funktionalität, die nach einem Deployment ausgeführt werden kann; ihre Versionen werden auch durch Behälter repräsentiert, deren Schnittstelle beschreibt, wie ein Verwender sie verwalten kann. Dabei muss die Ausführung der Komponentenfunktionalität nicht im Mittelpunkt stehen oder überhaupt notwendig sein. Komponentenmodelle können sich auch auf Phasen im Lebenszyklus einer Komponente ausserhalb einer Ausführungsumgebung beziehen, wie z. B. OCM auf Beschreibung (einschliesslich Stückliste) und Transport.

Damit wird allerdings eine begriffliche Lücke sichtbar. Der Begriff Komponentenversion steht bisher für zwei verschiedene Dinge: einerseits für eine bestimmte Umsetzung der Funktionalität einer Komponente mit ihren Schnittstellen, unabhängig davon, ob und wie mit ihr umgegangen wird; andererseits für die Einheit, die ein Komponentenmodell benennt, auswählt, ausliefert und austauscht. Beides fällt nicht notwendig zusammen. Dieselbe Umsetzung kann in verschiedenen Komponentenmodellen repräsentiert sein, etwa als OSGi-Bundle und zugleich als Artefakt in einer OCM-Komponentenversion. Und die Pakete eines Go-Moduls sind funktional eigene Komponenten, werden im Komponentenmodell von Go aber nur als Teile der Modulversion versioniert. Um beide Bedeutungen unterscheiden zu können, spezialisieren wir den Begriff:

> Eine **abstrakte Komponentenversion** beschreibt eine bestimmte Umsetzung der durch die Komponente repräsentierten Funktionalität mit ihren konkreten Schnittstellen, unabhängig von einem Komponentenmodell.

> Eine **konkrete Komponentenversion** ist die Kombination aus einem Behälter und der darin enthaltenen Repräsentation einer abstrakten Komponentenversion in einer durch das Komponentenmodell bestimmten Form, etwa einem Format.

„Abstrakt“ bedeutet hier unabhängig von einem Komponentenmodell, nicht die Typ-Ebene: Auch die abstrakte Komponentenversion ist eine Instanz ihrer Komponente. Eine abstrakte Komponentenversion kann mehrere konkrete haben, in verschiedenen Komponentenmodellen oder, bei verschachtelten Modellen, auf verschiedenen Stufen. Umgekehrt repräsentiert eine konkrete Komponentenversion genau eine abstrakte. Enthält ein Behälter mehrere funktionale Teile, wie die Modulversion in Go ihre Pakete, so bildet er zusammen mit seinem Inhalt die konkrete Version einer zusammengesetzten Komponente, deren Teile im Komponentenmodell keine eigenen Versionen haben.

Wie die Komponente selbst hat auch die abstrakte Komponentenversion keine eigene Repräsentation: Sie kann nur in Form konkreter Komponentenversionen existieren. Zwischen Komponentenmodellen kann es aber Transformationen geben, die aus einer konkreten Komponentenversion eine andere derselben abstrakten erzeugen. In C etwa ist der Verbund aus Header und Quelldatei bereits eine konkrete Komponentenversion, in einem bestimmten Format, also im Rahmen eines Modells; die Übersetzung erzeugt daraus eine Objektdatei, und der Verbund aus Header und Objektdatei ist eine weitere konkrete Komponentenversion derselben abstrakten, in einem anderen Modell. Die Schnittstelle bleibt dabei erhalten, nur die Form der Umsetzung ändert sich. Eine solche Transformation ist keine Instanziierung: Sie bleibt auf derselben Ebene, während die Instanziierung in einer Ausführungsumgebung die Ebene wechselt.

Kennzeichnend für eine Transformation ist, dass sie nicht die Umsetzung verändert, sondern nur ihre Form. Die durch die abstrakte Komponentenversion zugesicherten Eigenschaften bleiben damit erhalten; nicht zugesicherte, etwa das Zeitverhalten einer optimierten Übersetzung, können sich ändern. Verändert ein Schritt dagegen die Umsetzung, entsteht eine neue abstrakte Komponentenversion. Von der Transformation zu unterscheiden ist die Verschachtelung, bei der eine konkrete Komponentenversion unverändert in den Behälter eines anderen Komponentenmodells übernommen wird, wie die OSGi-Bundles in einer OCM-Komponentenversion; und die Komposition, bei der aus mehreren Komponentenversionen die einer zusammengesetzten Komponente entsteht, wie beim Binden mehrerer Objektdateien zu einer Bibliothek, oft im selben Schritt wie eine Transformation. Gleichwertig sind die Repräsentationen dabei nicht: Was mit einer konkreten Komponentenversion möglich ist, legt ihr Komponentenmodell fest. Aus der Quellform lassen sich weitere Plattformvarianten erzeugen, aus der Objektdatei nicht mehr; Transformationen sind daher typischerweise gerichtet.

Das erlaubt nun auch, die bisher nur allgemein beschriebenen Varianten genauer einzuordnen. Revisionen und funktionale Varianten unterscheiden sich in ihrer Umsetzung und sind damit verschiedene abstrakte Komponentenversionen. Übersetzt man dagegen dieselbe Quelle für verschiedene Plattformen, entstehen verschiedene konkrete Komponentenversionen derselben abstrakten; die Plattform gehört dabei zum Komponentenmodell. Das gilt auch, wenn die Quelle plattformspezifische Teile enthält, solange die durch die abstrakte Komponentenversion zugesicherten Eigenschaften auf allen Plattformen gelten.

Der Begriff Komponentenversion bleibt als hybrider Oberbegriff erhalten, wo die Unterscheidung nicht relevant oder aus dem Kontext klar ist. Die funktionalen Aussagen, etwa zu Schnittstellen und Abhängigkeiten, beziehen sich auf die abstrakte, alles, was den Umgang betrifft, also Auslieferung, Bindung, Lebenszyklus einschliesslich Instanziierung und Austausch, auf die konkrete Komponentenversion.

<p align="center">
  <img src="../media/component-representation-de.svg" style="width:80%" /><br/>
  <em>Komponente, abstrakte und konkrete Komponentenversion in einem Komponentenmodell (eine Stufe)</em>
  </p>

Die Abbildung zeigt nur eine Stufe. Da Deployment allgemein die Übernahme in eine Zielumgebung bezeichnet, kann sich die linke Seite fortsetzen: Was in einer Zielumgebung als Instanz entsteht, kann für die nächste wieder ein Typ sein, und jede Stufe kann ihr eigenes Komponentenmodell haben. Die Zielumgebung ist dann zugleich die Verwaltungsumgebung des Komponentenmodells der nächsten Stufe, und die entstandene Instanz wird dort durch einen Behälter repräsentiert, ist also eine konkrete Komponentenversion. Im Prinzip lässt sich die Kette beliebig fortsetzen; sie endet beim untersten Komponentenmodell, das für die jeweilige Fragestellung relevant ist.

Ein durchgehendes Beispiel zeigt, wie die Begriffe zusammenwirken. Eine Logging-Komponente liege in Version 1.2 vor. Diese abstrakte Komponentenversion existiert nur in ihren konkreten Formen:
- Der Java-Quellcode mit seiner Build-Beschreibung ist eine konkrete Komponentenversion im Komponentenmodell des Build-Systems, z. B. Maven.
- Die Übersetzung erzeugt daraus ein Bundle-Archiv, eine weitere konkrete Komponentenversion derselben abstrakten, nun im Austauschformat von OSGi (Transformation).
- Das Bundle wird zusammen mit den Bundles einer Anwendung, die es verwendet, unverändert in eine OCM-Komponentenversion aufgenommen (Verschachtelung). Diese ist die konkrete Version einer zusammengesetzten Komponente, der Anwendung (Komposition).
- Beim Deployment überführt ein Deployment-System die OCM-Komponentenversion in seine Umgebung. Dort entsteht eine Instanz, etwa eine Installation, die im Komponentenmodell des Deployment-Systems wieder eine konkrete Komponentenversion ist (Instanziierung).
- Das Deployment-System installiert die enthaltenen Bundles in einer OSGi-Runtime. Sie ist Zielumgebung des Deployment-Systems und zugleich Verwaltungsumgebung des Laufzeitmodells von OSGi: Die installierten Bundles sind dort Behälter mit Lebenszyklus, also wieder konkrete Komponentenversionen (erneute Instanziierung). Austauschformat und Laufzeitmodell sind dabei zwei eng gekoppelte Komponentenmodelle, die eine Spezifikation gemeinsam festlegt. Erst beim Start entstehen in der Java-VM Laufzeitinstanzen mit eigenem Zustand.

Über alle Schritte hinweg bleibt es dieselbe abstrakte Komponentenversion Logging 1.2. Transformation, Verschachtelung und Komposition bleiben auf derselben Ebene, nur die Instanziierungen wechseln sie. Die Komponentenmodelle sind dabei entsprechend verschachtelt.

Diese Definitionen erlauben nun eine klare Trennung der abstrakten Funktionalität einer Komponente vom Umgang mit ihren Versionen. Eigenschaften, die gerne bestimmten Komponentenbegriffen zugeschrieben werden, etwa
- dass sie separat geliefert werden können oder
- dass sie separat zur Laufzeit ersetzt werden können,

sind eher Eigenschaften des Komponentenmodells, nicht aber der Komponente selbst, die eine Funktionalität beschreibt. Allerdings muss eine Komponentenversion u. U. gewisse Voraussetzungen erfüllen, um derartige Eigenschaften zu ermöglichen. Diese sind aber typischerweise bereits durch die Definition des Versionsbegriffs abgedeckt. Sie schliesst z. B. eine Spezifikation der Schnittstelle ein. Durch Verwendung einer semantischen Versionierung an dieser Stelle kann die Kompatibilität beim Austausch gegen eine andere Version derselben Komponente zumindest formal zugesichert werden. Die prinzipielle Austauschbarkeit ergibt sich damit bereits aus der Definition von Komponente und Komponentenversion; was ein Austausch im Einzelnen bedeutet und welche Rolle das Komponentenmodell dabei spielt, beschreibt der Abschnitt [Austausch von Komponenten](#austausch-von-komponenten).

Auch die Art und Weise, wie die Verwendung (der Funktionalität) einer Komponente technisch aussieht, hängt am umgebenden Komponentenmodell und nicht am Begriff der Komponente selbst.
Ein Beispiel sind die Beschreibungen von Compile-Time-Abhängigkeiten über Modullokationen und Versionen in Go, die durch die Compiler-Umgebung auf Netzwerk- oder Dateisystemadressen und Zugriffsprotokolle (z. B. HTTP(S)) abgebildet werden.

Bei den drei genannten Komponentenmodellen sehen Verwendung und Umgang mit Komponenten ganz unterschiedlich aus:

| Aspekt               | Go-Modulsystem                       | OCM                                                                      | OSGi                                                      |
|----------------------|--------------------------------------|--------------------------------------------------------------------------|-----------------------------------------------------------|
| Format               | Quelldateien in Repositories         | Komponentendeskriptor und Artefakte (Blobs) in Repositories              | JAR-Dateien (Bundles)                                     |
| Abhängigkeiten       | Beschrieben im Deskriptor (`go.mod`) | Artefaktspezifisch, als separate Artefakte oder als Teil der Artefakte   | Beschrieben im Deskriptor (`MANIFEST.MF`), auf Paketebene |
| Verwendungszeitpunkt | Compile-Time                         | Auslieferung (Transport) und Installation                                | Runtime                                                   |
| Verwendungskontext   | Komposition von Programmen           | Bereitstellung von Artefakten zur Installation in Zielumgebungen         | Einbinden zur Ausführung in einer Java-VM                 |

Der hier definierte Komponentenbegriff bleibt davon jedoch unberührt: In allen drei Komponentenmodellen repräsentiert eine Komponente eine eng umrissene Funktionalität, und eine Komponentenversion wird durch einen Behälter repräsentiert, der deren Umsetzung enthält.

Andere Eigenschaften, wie z. B. die Wiederverwendbarkeit, liegen bereits in der Definition und ihrem Massstab begründet. Sie sind jedoch nicht zwingend, da eine Komponente so speziell sein kann, dass sie nur in einem bestimmten Systemkontext einsetzbar ist. Das nimmt ihr aber nicht die Eigenschaft, eine Komponente zu sein.

Der Fokus dieses Artikels liegt auf Software. Die Begriffe sind aber nicht an sie gebunden und lassen sich auf Hardware übertragen: Auch eine Hardwarekomponente repräsentiert eine Funktionalität, liegt in Versionen vor, etwa in Revisionen und Varianten, und muss nicht nur über ihre Schnittstellen verdrahtet, sondern auch beschafft und in eine technische Umgebung wie ein Rack oder eine bestimmte Topologie eingepasst werden. Die Rolle des Komponentenmodells übernehmen dann die Regeln dieser Umgebung: Ein Formfaktor wie der 19-Zoll-Einschub legt, unabhängig von der Funktion des Geräts, Abmessungen, Befestigung und Anschlüsse fest und entspricht damit der Behälterklasse; das einzelne Gerät in dieser Bauform ist der Behälter, der eine bestimmte Hardwareversion repräsentiert.

### Austausch von Komponenten

Die prinzipielle Austauschbarkeit ergibt sich, wie im Abschnitt [Repräsentation von Komponentenversionen](#repräsentation-von-komponentenversionen) gezeigt, bereits aus der Unterscheidung von Komponente und Komponentenversion; ob und wie ein Austausch tatsächlich erfolgt, regelt das Komponentenmodell. Was der Austausch einer Komponente dabei bedeutet, lässt sich nun genauer fassen. Technisch findet ein Austausch immer auf Versionsebene statt: Eine verwendete Komponentenversion wird durch eine andere ersetzt. Das kann eine andere Version derselben Komponente sein (Versionsaustausch) oder eine Version einer anderen Komponente, die dieselbe Funktionalität repräsentiert (Austausch der Komponente); nur im zweiten Fall ändert sich auch die Komponente auf der Typ-Ebene.

Unabhängig davon kann die Kompatibilität auf zwei Wegen entstehen: Entweder ist die neue Version mit der bisher verwendeten kompatibel, dann bleiben die verwendenden Komponenten unverändert; oder es werden zusammen mit ihr angepasste Versionen der verwendenden Komponenten in einem bestimmten Kompositionskontext bereitgestellt. Im ersten Fall ist die Kompatibilität eine Eigenschaft der Versionen, im zweiten wird sie erst durch die Komposition hergestellt.

| | 1: kompatibel | 2: durch die Komposition hergestellt            |
|---|---|-------------------------------------------------|
| **A: dieselbe Komponente** (Versionsaustausch) | z. B. Patch- oder Minor-Version | z. B. Major-Version mit angepassten Verwendern  |
| **B: andere Komponente** (Austausch der Komponente) | z. B. anderer Treiber für eine standardisierte Schnittstelle (JDBC) | z. B. Migration auf eine alternative Bibliothek |

Die Tabelle beschreibt, *ob* ein Austausch möglich ist und was dafür angepasst werden muss. *Wie* er technisch erfolgt, ob beim Build, beim Deployment oder zur Laufzeit, ist dagegen eine Eigenschaft des Komponentenmodells.

### Zusammenfassung des Komponentenbegriffs

Wir fassen den hier entwickelten Komponentenbegriff in fünf Kernaspekten zusammen; sie dienen im Folgenden auch als Massstab für die Einordnung der traditionellen Begriffe:

1. **Eng umrissene Funktionalität**: Eine Komponente ist ein Teil eines Ganzen, der eine Funktionalität repräsentiert, und zwar auf jeder Ebene. Massstab für einen guten Schnitt ist ein möglichst enger, dem Problem und der Ebene angemessener Fokus; je enger er ist, desto breiter ist die Komponente einsetzbar.
2. **Komponente und Komponentenversion**: Die Komponente steht auf der Typ-Ebene für die abstrakte Funktionalität. Die Komponentenversion ist eine bestimmte Umsetzung mit bereitgestellten und geforderten Schnittstellen und damit Träger der Abhängigkeiten. Die Instanzebene ist dabei relativ: Für eine Ausführungsumgebung ist die Komponentenversion selbst wieder ein Typ, der dort zur Ausführung instanziiert wird.
3. **Grundsatz der Komponentisierung**: Komponenten einer Ebene grenzen sich klar ab und sind untereinander schwächer gekoppelt als in sich selbst. Daraus folgt die Trennung der Zuständigkeiten. Die Abstraktion, also das Herauslösen der Funktionalität aus ihrem ursprünglichen Verwendungszusammenhang, verallgemeinert die Wiederverwendbarkeit weiter und entkoppelt die Schnittstelle vom konkreten Verwendungskontext ([Ausgestaltung der Schnittstelle](#ausgestaltung-der-schnittstelle)). Das erhält die Unabhängigkeit auch für zukünftige Entwicklungen, ist aber nicht zwingend.
4. **Geheimnisprinzip**: Die Komponente spezifiziert ihre Funktionalität allgemein, ihre Versionen konkretisieren sie in einer speziellen Schnittstelle; zugesicherte Eigenschaften wie das Zeitverhalten können auf beiden Ebenen festgelegt sein. Spezifiziert wird jeweils nicht die Umsetzung; Entscheidungen darüber bleiben intern und können sich ändern, ohne die Verwender zu betreffen.
5. **Komponentenmodell**: Der Umgang mit Komponentenversionen gehört zum Komponentenmodell, also Format, Auslieferung, Transport, Bindung, Lebenszyklus (einschliesslich Instanziierung) und Austausch. Die Komponentenversion wird dort durch einen Behälter repräsentiert, dessen eigenständige, von der enthaltenen Komponentenversion unabhängige Funktionalität das Komponentenmodell festlegt; das Komponentenmodell lässt sich damit selbst wieder als Komponente betrachten. Behälter und die darin enthaltene Repräsentation der abstrakten Komponentenversion bilden zusammen eine konkrete Komponentenversion; diese abstrakte Komponentenversion kann nur in Form konkreter Komponentenversionen existieren, die sich durch Transformationen zwischen Komponentenmodellen ineinander überführen lassen.

## Einordnung der traditionellen Begriffe

Die eingangs beschriebene Verwendung von Modul und Komponente geht auf einige klassische Definitionen zurück. Im Folgenden soll gezeigt werden, dass sie sich in den hier beschriebenen Komponentenbegriff einordnen lassen, indem sie jeweils einen bestimmten Aspekt betonen oder Eigenschaften eines bestimmten Komponentenmodells in die Definition aufnehmen. Einzelne Aussagen sind dabei verallgemeinert zu interpretieren; wo der Artikel eine Aussage in ihrer speziellen Bedeutung in Zweifel zieht, begründet er das.

Vor dem Hintergrund der [Kernaspekte](#zusammenfassung-des-komponentenbegriffs) betrachten wir nun die klassischen Begriffe der Reihe nach: zwei Modulbegriffe, den von Parnas als Einheit des Entwurfs und den technischen der Programmiersprachen und Build-Systeme, sowie drei Komponentenbegriffe, nämlich die von McIlroy und Szyperski und den der UML. Für jeden werden zunächst die Kernpunkte seiner Definition aufgezählt und anschliessend den Kernaspekten zugeordnet. Eine [Übersicht](#übersicht) am Ende des Abschnitts fasst zusammen, aus welchem Kernaspekt die einzelnen Eigenschaften folgen.

### Modul nach Parnas (1972)

- Ein Modul ist eine Einheit des Entwurfs, kein Unterprogramm und damit an kein bestimmtes Sprachkonstrukt gebunden; Parnas fasst es als Arbeitszuweisung auf („a responsibility assignment rather than a subprogram“).
- Jedes Modul verbirgt eine schwierige oder sich voraussichtlich ändernde Entwurfsentscheidung (Geheimnisprinzip, Information Hiding).
- Seine Schnittstelle verrät möglichst wenig über das Innere.
- Zerlegt wird nach Entwurfsentscheidungen, nicht nach Verarbeitungsschritten.
- Abhängigkeiten beschreibt er als eigene Relation („uses“ bzw. „depends upon“), oft nur auf einen Teil eines anderen Moduls bezogen; eine Hierarchie ist erwünscht, aber unabhängig von einer sauberen Zerlegung.
- Nutzen: getrennte Entwicklung, Änderbarkeit und Verständlichkeit.

Das Geheimnisprinzip ist hier als eigener [Kernaspekt](#zusammenfassung-des-komponentenbegriffs) (4) enthalten. Parnas begründet es mit der Änderbarkeit: Zerlegt man nach Entwurfsentscheidungen, die sich ändern können, liegt alles, was von einer solchen Entscheidung abhängt, in einem Modul (hohe innere Kohäsion), und seine Schnittstelle legt möglichst wenig fest (geringe Kopplung). Das Modul repräsentiert dabei eine eng umrissene Funktionalität; sein Geheimnis sind die Entscheidungen über deren Umsetzung. Damit führt das Geheimnisprinzip in der Regel zum selben Schnitt wie der enge funktionale Fokus. Dass Parnas das Modul zugleich als Arbeitszuweisung auffasst, vermischt allerdings zwei Ebenen: die Strukturierung der Software und die Organisation der Entwicklungsarbeit. Zum Komponentenbegriff gehört nur die erste. Ein guter Schnitt sorgt dafür, dass Änderungen an einer Komponente gut isolierte Arbeitsaufgaben ergeben, und ermöglicht so eine Zuordnung zu Teams; er wird dadurch aber nicht begründet. Das entspricht der [Unterscheidung von Kriterien und Zielen](#ziele-vs-kriterien).

Für die getrennte Entwicklung, die Parnas mit der Arbeitszuweisung verbindet, ist das Geheimnisprinzip des Aufsatzes von 1972 zudem notwendig, aber nicht hinreichend. Es entkoppelt die Verwender von der Umsetzung eines Moduls, nicht aber das Modul von seinen Verwendern: Ist seine Schnittstelle auf die Teilfunktionalität zugeschnitten, die die aktuellen Verwender benötigen, zieht die Weiterentwicklung eines Verwenders Änderungen am Modul nach sich, und die Arbeitspakete greifen wieder über die Module hinweg. Erst eine an der funktionalen Domäne ausgerichtete Schnittstelle macht die Module auch in dieser Richtung unabhängig (siehe [Ausgestaltung der Schnittstelle](#ausgestaltung-der-schnittstelle)). Parnas hat diese Richtung später selbst ergänzt: Ausgehend von Programmfamilien (1976) verlangt er 1979 Schnittstellen, die für alle Varianten gültig bleiben und gegenüber den erwarteten Änderungen unempfindlich sind, denn „the interface must be general but the contents should not be“; ein Modul habe keinen Grund zu „wissen“, wie viele andere Programme es verwenden (1979). Den Mehraufwand stellt er dabei ausdrücklich unter Vorbehalt: Er lohnt nur, wenn er sich bei späteren Änderungen auszahlt, und die Entscheidung darüber müsse bewusst fallen. Die Verbindung zur Arbeitszuweisung zieht er dort allerdings nicht; sein Gegenstand ist die Familie eines Systems, nicht die getrennte Weiterentwicklung seiner Verwender.

### Modul als Sprach- oder Build-Einheit (z. B. Modula-2, Go, Java)

- Ein Modul ist eine technische Code-Einheit mit eigenem Namen.
- Es trennt exportierte von internen Symbolen (Sichtbarkeit).
- Es deklariert Abhängigkeiten zu anderen Modulen, in Go zusätzlich mit Versionen.
- Gebunden wird je nach Modulsystem zur Compile-Time oder zur Kompositionszeit, also beim Erstellen des Executables (Build-Zeit), beim Programmstart oder dynamisch zur Laufzeit (wie in OSGi).

Hier kommt zum Modul ein Komponentenmodell hinzu, das festlegt, wie Module referenziert, aufgelöst und gebunden werden. Ein solches Modul ist damit eine Komponente auf Code-Ebene im Rahmen dieses Komponentenmodells. Gebunden wird dabei immer eine konkrete Modulversion, also eine konkrete Komponentenversion. Wie sie bestimmt wird, legt das Komponentenmodell fest: In Go wird sie explizit referenziert, in OSGi über Versionsbereiche aufgelöst, in Java oder Modula-2 ergibt sie sich aus der Umgebung, etwa aus dem Klassen- bzw. Modulpfad oder den Suchpfaden von Compiler und Linker.

### Komponente nach McIlroy (1968)

- Softwarebausteine nach dem Vorbild industriell gefertigter Bauteile („Mass Produced Software Components“)
- angeboten in Katalogen als Familien von Routinen
- abgestuft bzw. parametrisierbar nach Genauigkeit, Robustheit, Allgemeinheit und Zeit-/Platzverhalten
- Ziel: Wiederverwendung statt Neuentwicklung

Im Vordergrund steht die Wiederverwendung. Im hier beschriebenen Sinne ist die Wiederverwendbarkeit eine mögliche Folge des engen funktionalen Fokus, der definierten Schnittstelle und der Abstraktion, aber nicht zwingend: Eine Komponente kann auch eine spezielle Kapselung für einen bestimmten Kontext sein, ohne dass sich daraus ein Widerspruch zum Komponentenbegriff ergibt.

Technisch sind die Varianten einer Familie Versionen derselben Komponente, und zwar Varianten im Sinne des Konfigurationsmanagements (siehe [Begriffsbestimmung](#begriffsbestimmung)). Ob man sie als Versionen einer Komponente oder als eigene, enger gefasste Komponenten betrachtet, ist wie bei den Architekturebenen eine Frage der Granularität: Aus Sicht der Familie sind es Versionen, aus Sicht des einzelnen Einsatzes eigene Komponenten mit unterschiedlichen zugesicherten Eigenschaften. Auch Szyperski betrachtet etwa eine an eine andere Sprache angepasste (lokalisierte) Fassung einer Komponente als andere, aber verwandte Komponente und vergleicht ihre Beziehung mit der zwischen Release-Versionen.

### Komponente nach Szyperski (1998)

- Eine Komponente ist eine Kompositionseinheit.
- Ihre Schnittstellen sind vertraglich spezifiziert, sowohl nach innen (bereitgestellt, für die Beauftragung der Komponente) als auch nach aussen (gefordert, für ihre Abhängigkeiten).
- Sie hat ausschliesslich explizite Kontextabhängigkeiten.
- Sie ist unabhängig auslieferbar (deploybar).
- Sie kann von Dritten komponiert werden.
- Sie hat keinen (von aussen) beobachtbaren Zustand.

Im Wortlaut der 1996 auf dem Workshop on Component-Oriented Programming (WCOP) im Rahmen der ECOOP erarbeiteten Definition, die Szyperski im Buch übernimmt: „A software component is a unit of composition with contractually specified interfaces and explicit context dependencies only. A software component can be deployed independently and is subject to composition by third parties.“

Der erste Punkt, die Kompositionseinheit, ist die Komponente als Teil eines Ganzen, betrachtet aus der Richtung der Zusammensetzung; dass sie sich als Einheit komponieren lässt, folgt aus ihrer klaren Abgrenzung. Der zweite und dritte Punkt beschreiben die Komponentenversion als Träger der bereitgestellten und geforderten Schnittstellen. Dass die Kontextabhängigkeiten explizit sind, unterscheidet die Komponente dabei nicht grundsätzlich vom Modul, denn Abhängigkeiten beschreibt schon Parnas als eigene Relation, und auch Modulsysteme deklarieren sie. Ob dabei eine bestimmte andere Einheit festgelegt wird oder nur eine Schnittstelle, die verschiedene Einheiten bereitstellen können, ist eine Frage der Bindung und damit des Komponentenmodells: In OSGi wird z. B. nur das benötigte Paket (als Namensraum) benannt, nicht das Bundle, das es bereitstellt.

Der vierte und fünfte Punkt betreffen vor allem den Umgang mit der Komponentenversion: Die unabhängige Auslieferung setzt eine klare Abgrenzung voraus; Szyperski leitet aus ihr sogar die Kapselung ab. Im hier beschriebenen Sinne ist es umgekehrt: Die Abgrenzung ist das Kriterium, die Auslieferbarkeit ein Ziel, das sie ermöglicht (siehe [Ziele vs. Kriterien](#ziele-vs-kriterien)); die Auslieferung selbst gehört zum Komponentenmodell. Auch die Komposition durch Dritte setzt zunächst nur voraus, dass die Komponente allein über ihre Schnittstellen nutzbar ist; erst die späte Bindung gehört wieder zum Komponentenmodell. Zusammen kennzeichnen sie eine Klasse von Komponentenmodellen, in denen der Behälter einer Komponentenversion separat ausgeliefert und spät gebunden wird.

Der letzte Punkt gehört zu den charakteristischen Eigenschaften, die Szyperski neben der unabhängigen Auslieferung und der Komposition durch Dritte nennt: Eine Komponente hat keinen (von aussen) beobachtbaren Zustand. Damit grenzt er die Komponente vom Objekt ab. Im hier verwendeten Sinne ist das allerdings kein Merkmal, das Komponenten von anderen Einheiten wie Modulen unterscheidet, sondern eine Frage der Ebene: Eine Komponentenversion legt für alle ihre Variablen, ob global oder in Objekten, nur einen Anfangszustand fest. Dieser ist für alle Instanzen gleich; erst in den Instanzen zur Laufzeit entwickelt sich der Zustand unabhängig voneinander weiter. Szyperski spricht entsprechend von der Trennung des unveränderlichen „Plans“ von den veränderlichen „Instanzen“: Im Beispiel eines Datenbankservers ist das Serverprogramm die Komponente, die von ihm verwalteten Daten sind eine Instanz. Gibt es nur eine solche Instanz, wird sie nach Szyperski leicht mit dem Konzept verwechselt; das ist die hybride Verwendung aus dem Abschnitt [Begriffsbestimmung](#begriffsbestimmung). Das entspricht der relativen Instanzebene: Die Komponentenversion ist für die Ausführungsumgebung ein Typ, instanziiert wird sie erst dort. Ein Objekt ist Instanz einer Klasse; vergleichbar mit einer Komponentenversion ist damit eher die Klasse oder die Implementierung des Objekts, nicht das Objekt.

Szyperski grenzt die Komponente ausdrücklich vom Modul ab: Modularität sei Voraussetzung, für Komponenten brauche es aber zusätzliche Regeln. Ein Modul könne über globale Variablen beobachtbaren Zustand haben, hänge oft statisch von Implementierungen anderer Module ab und bringe keine Ressourcen mit. Den Schnitt selbst betrifft keine dieser Regeln; ihn bestimmen auch bei Szyperski die Modularitätskriterien, die er auf Parnas zurückführt, darunter maximale Kohäsion und minimale Abhängigkeiten. Globale Variablen sind technisch Teil der bereitgestellten Schnittstelle und unterscheiden sich darin nicht von Objekten, die eine Komponente bereitstellt; ihre Daten gibt es erst in einer Laufzeitinstanz. Bei Modulen fallen Laden und Instanziieren nur zusammen; das Modul wird dann, wie oben beschrieben, leicht mit seiner einzigen Instanz verwechselt. Die Regel trennt also nicht Komponente und Modul, sondern die Komponentenversion als unveränderlichen Plan von ihren Instanzen. Dabei sind drei Ebenen beteiligt, die Komponente (als Typ), die Version (als Instanz der oberen Ebene und als Typ für ihre Installationen) und die Installation bzw. Laufzeitinstanz (als Instanz der Version, die dafür auf der mittleren Ebene wieder als Typ interpretiert wird; siehe [Begriffsbestimmung](#begriffsbestimmung)). Wie instanziiert wird, implizit beim Laden oder explizit als Objekte, legt ebenso wie die Bindung an Verträge statt an Implementierungen und das Mitliefern von Ressourcen das Komponentenmodell fest.

Die Deploybarkeit bezieht Szyperski auf die Ausführungsumgebung, also auf den Schritt zu einem laufenden System. Der Begriff lässt sich aber auch auf allgemeinere Zielumgebungen beziehen. In OCM etwa bedeutet das Deployment einer Komponentenversion ihre Übernahme in ein Deployment-System, aus dem heraus sie erst später installiert wird. Die Zielumgebung ist hier eine Verwaltungsumgebung, und das Deployment findet auf einer übergeordneten Ebene statt, vor jeder Ausführung. Das ist kein Widerspruch zu Szyperski, sondern eine Verallgemeinerung: Welche Zielumgebung gemeint ist, legt das Komponentenmodell fest; die Ausführungsumgebung ist nur eine davon. Deployment heisst dabei allgemein die Übernahme in eine Zielumgebung; erst in einer Ausführungsumgebung ist damit eine Instanziierung verbunden.

Häufig wird für Komponenten zudem eine binäre Form verlangt. Streng genommen wären danach etwa Go-Module, die als Quellcode verwendet werden, keine Komponenten. Auch das ist aber eine Annahme über die Einbettung, und „binär“ darf dabei nicht zu eng verstanden werden: Verallgemeinert bezeichnet es die Form, die die jeweilige Zielumgebung ohne weiteren Herstellungsschritt verarbeiten kann. Für eine Ausführungsumgebung ist das ein Binärformat, für den Build mit der Go-Toolchain dagegen der Quellcode, und bei interpretierten Sprachen ist der Quellcode sogar die Auslieferungsform für die Ausführung. Welches Format gilt, legt das Komponentenmodell fest (vgl. die Zeile „Format“ in der Tabelle der Komponentenmodelle im Abschnitt [Repräsentation von Komponentenversionen](#repräsentation-von-komponentenversionen)). Auch die Kapselung hängt nicht am Binärformat: Das Geheimnisprinzip verlangt, dass nur die Schnittstelle verwendet wird, nicht, dass das Innere für einen Betrachter unzugänglich ist. Ein Binärformat erzwingt die Kapselung technisch, begründet sie aber nicht. Dasselbe gilt für weitere Gründe, die für ein Binärformat angeführt werden, etwa die Sprachunabhängigkeit über standardisierte Binärformate wie bei COM oder .NET oder den Schutz geistigen Eigentums: Ersteres ist eine Eigenschaft bestimmter Komponentenmodelle, Letzteres ein geschäftliches Ziel; beides gehört nicht zum Komponentenbegriff selbst.

### Komponente in UML (UML 2)

- Eine Komponente ist ein modularer Teil eines Systems.
- Sie kapselt ihren Inhalt.
- Sie bietet Schnittstellen an und benötigt welche (Provided und Required Interfaces).
- Ihre Manifestation, ein Artefakt, ist in ihrer Umgebung ersetzbar.
- Sie ist durch eine Komponente mit kompatiblen Schnittstellen ersetzbar.

Im Wortlaut: „A Component represents a modular part of a system that encapsulates its contents and whose manifestation is replaceable within its environment.“ Ausführlicher heisst es: „A Component is a substitutable unit that can be replaced at design time or run-time by a Component that offers equivalent functionality based on compatibility of its Interfaces.“

UML kennt dabei keine Komponenten auf Typ-Ebene, sondern nur auf Versionsebene: Eine UML-Beschreibung gibt einen bestimmten Stand eines Systems wieder, und jede Komponente darin hat konkrete bereitgestellte und geforderte Schnittstellen. Die Typ-Ebene ergibt sich erst über die Namensgleichheit einer Komponente in verschiedenen Ständen der Systembeschreibung. Die Stereotypen «Specification» und «Realization» erlauben zwar, eine Spezifikation von mehreren Umsetzungen zu trennen; auch die Spezifikation hat aber konkrete Schnittstellen und liegt damit auf Versionsebene, ihre Umsetzungen sind Versionen mit gleicher Schnittstelle. Typ und Instanz unterscheidet UML deshalb nur gegenüber dem laufenden System: Die Komponente ist der Typ ihrer Instanzen zur Laufzeit. Das entspricht der relativen Instanzebene aus dem Abschnitt [Begriffsbestimmung](#begriffsbestimmung), nach der eine Komponentenversion für die Ausführungsumgebung selbst wieder ein Typ ist. Die Ersetzbarkeit durch eine Komponente mit kompatiblen Schnittstellen entspricht dem Fall B.1 (siehe den Abschnitt [Austausch von Komponenten](#austausch-von-komponenten)), den UML über gemeinsame Interfaces sogar direkt ausdrücken kann. Ein Austausch gegen eine Komponente mit inkompatiblen Schnittstellen (B.2) ist in UML dagegen kein Ersetzen, sondern ein neuer Stand der Systembeschreibung mit angepassten verwendenden Komponenten. Den Umgang mit Komponentenversionen beschreibt UML dagegen nicht: Es modelliert die Elemente selbst, ihre Beziehungen und, in Deployment-Diagrammen, die Verteilung ihrer Artefakte auf Knoten, aber nicht, wie diese dorthin gelangen, installiert oder ausgetauscht werden. Die Ersetzbarkeit der Manifestation, also des Artefakts, wird damit zwar als Eigenschaft genannt; ihre technische Durchführung, etwa das Einspielen einer anderen JAR-Datei, gehört aber zum Komponentenmodell und liegt ausserhalb von UML.

### Übersicht

Die beschriebenen Eigenschaften der traditionellen Begriffe lassen sich damit jeweils aus den Kernaspekten 1 bis 4 ableiten oder dem Komponentenmodell (5) zuordnen:

| Eigenschaft | Begriff | folgt aus |
|---|---|---|
| Zerlegung nach Entwurfsentscheidungen | Modul (Parnas) | 1, 3: Funktionalität mit hoher innerer Kohäsion; 4: verborgene Entwurfsentscheidungen |
| Geheimnisprinzip, Schnittstelle verrät wenig | Modul (Parnas) | 4 |
| Abhängigkeiten als eigene Relation | Modul (Parnas), Modul (Sprache, Build-System) | 2: geforderte Schnittstellen der Komponentenversion |
| Arbeitszuweisung, getrennte Entwicklung | Modul (Parnas) | Ziel auf der Ebene der Entwicklungsorganisation, ermöglicht durch 3 und 4; 4 allein ist nicht hinreichend, hinzukommen muss die Entkopplung der Schnittstelle vom Verwendungskontext (3) |
| Sichtbarkeit exportierter Symbole | Modul (Sprache, Build-System) | 2, 4: bereitgestellte Schnittstelle, Geheimnisprinzip; technische Durchsetzung: 5 |
| Versionen | Modul (Sprache, Build-System) | 2: Komponentenversion; ihre Bestimmung: 5 |
| Bindung zur Compile- oder Kompositionszeit (Build, Programmstart, Laufzeit) | Modul (Sprache, Build-System) | 5 |
| Wiederverwendung | McIlroy | 1: enger funktionaler Fokus; 3: Abstraktion; möglich, aber nicht zwingend |
| Familien abgestufter Varianten | McIlroy | 2: Varianten als Versionen derselben Komponente; als eigene Komponenten betrachtet: Frage der Granularität (1) |
| Kataloge | McIlroy | 2: Auswahl allein nach der Spezifikation von Komponente und Version; 5: Bereitstellung und Beschaffung |
| Kompositionseinheit | Szyperski | 1, 3: Teil eines Ganzen, klar abgegrenzt |
| vertraglich spezifizierte Schnittstellen | Szyperski | 2, 4 |
| explizite Kontextabhängigkeiten | Szyperski | 2; die Art der Bindung: 5 |
| kein (von aussen) beobachtbarer Zustand | Szyperski | 2: gilt für jede Komponentenversion; sie legt nur den Anfangszustand fest, Zustand haben erst die Instanzen |
| unabhängige Deploybarkeit | Szyperski | 3, 4: klare Abgrenzung als Voraussetzung; Auslieferung selbst: 5 |
| Komposition durch Dritte | Szyperski | 2, 4: Nutzung allein über die Schnittstelle; die späte Bindung: 5 |
| modularer Teil eines Systems | UML | 1 |
| Kapselung | UML | 4 |
| Provided und Required Interfaces | UML | 2 |
| Komponente mit konkreten Schnittstellen | UML | 2: Komponentenversion; Typ-Ebene nur über Namensgleichheit in verschiedenen Ständen der Systembeschreibung |
| ersetzbare Manifestation, Ersetzbarkeit durch kompatible Komponenten | UML | 2: Austausch der Komponente (B.1); tatsächlicher Austausch der Manifestation: 5 |

Ein Widerspruch in der Sache entsteht dabei nicht. Einige Aussagen sind allerdings verallgemeinert zu lesen, etwa Szyperskis Deploybarkeit, die sich auf allgemeinere Zielumgebungen beziehen lässt. Andere zieht der Artikel in ihrer speziellen Bedeutung in Zweifel, etwa Parnas’ Arbeitszuweisung sowie Szyperskis Zustandskriterium und seine Ableitung der Kapselung aus der Auslieferbarkeit; sie gehen jeweils auf eine Vermischung von Ebenen zurück. Die traditionellen Begriffe unterscheiden sich vom hier beschriebenen nicht in den Prinzipien der Zerlegung, sondern nur in drei Punkten: in der Granularität, auf die sie sich beziehen, im Fokus auf bestimmte Eigenschaften und in den Annahmen über die Einbettung, die sie in die Definition aufnehmen. Die Granularität entspricht der Ebene, auf der eine Komponente betrachtet wird, die Annahmen über die Einbettung dem Komponentenmodell. Der Fokus hebt jeweils Eigenschaften hervor, die sich aus der allgemeinen Definition ergeben oder durch sie ermöglicht werden: die Änderbarkeit bei Parnas, die Sichtbarkeit beim Modul als Sprach- oder Build-Einheit, die Wiederverwendung bei McIlroy, die Komposition bei Szyperski sowie Kapselung und Ersetzbarkeit bei UML. In den klassischen Definitionen stehen Modul und Komponente dabei, neben der Granularität, eher für eine Blickrichtung als für verschiedene Dinge: Das Modul betont die Zerlegung und das Verbergen, die Komponente die Zusammensetzung. Beide beschreiben dieselbe Einheit, eine möglichst eng umrissene Funktionalität; wo, wie bei Szyperski, zusätzliche Anforderungen gestellt werden, betreffen sie die Interpretationsebene oder die Einbettung, nicht den Schnitt.

## Fazit

Der Begriff der Komponente ist nicht deshalb so schwer zu fassen, weil er unscharf wäre, sondern weil er so allgemein ist und gleichzeitig gerne mit speziellen technischen Mechanismen oder Kontexten verbunden wird. „Teil eines Ganzen“ trifft auf jeder Ebene zu: auf das Paket ebenso wie auf das Modul, die Komponente im engeren Sinne, das Subsystem und letztlich auch auf das System als Teil einer grösseren Umgebung. Die herkömmlichen Bezeichnungen sind daher keine grundsätzlich verschiedenen Konzepte, sondern Namen für die Granularität, in der eine Komponente gerade betrachtet wird, oder für die Rolle, die sie in einem System einnimmt. Je nach gewählter Granularität wird aus dem einen das andere.

Was alle Ebenen verbindet, ist die Definition als Teil, der eine Funktionalität repräsentiert, mit einem möglichst engen, dem Problem und der Ebene angemessenen Fokus als Massstab. Aus ihr ergeben sich zugleich die Regeln der Komponentisierung: Jede Komponente grenzt sich durch einen klaren Fokus von ihren Nachbarn auf derselben Ebene ab und ist mit ihnen schwächer gekoppelt als in sich. Viele gängige Kriterien wie unabhängige Deploybarkeit, Skalierbarkeit oder Team-Zuordnung beschreiben dagegen Ziele, die ein guter Schnitt ermöglicht, aber nicht begründet. Entsprechend richtet sich die Schnittstelle nicht nach ihrer Breite oder nach der Teilfunktionalität, die die aktuellen Verwender benötigen, sondern nach der gekapselten funktionalen Domäne. Erst diese Entkopplung nach aussen macht, zusammen mit dem Geheimnisprinzip, auch die Weiterentwicklung der Verwender unabhängig; ihr Mehraufwand muss allerdings bewusst gegen die konkreten Anforderungen abgewogen werden.

Die eigentliche Schwierigkeit liegt in der Interpretationsebene. Ohne Kontext bleibt offen, ob mit „Komponente“ eine Klassifikation, eine abstrakte Funktionalität oder eine konkrete Umsetzung gemeint ist. Die Unterscheidung von Komponente und Komponentenversion macht diese Ebenen benennbar; der Komponententyp bezeichnet dagegen lediglich ein Klassifikationsattribut und keine eigene Interpretationsebene. Dabei ist die Instanzebene immer relativ zur jeweils betrachteten Beziehung: Was bezogen auf eine Komponente eine Instanz ist, die Komponentenversion, ist für die Ausführungsumgebung wieder ein Typ, der erst beim Deployment instanziiert wird.

Schliesslich trennt das Komponentenmodell die Funktionalität einer Komponente vom Umgang mit ihren Versionen. Die Komponentenversion wird dort durch einen Behälter mit einer eigenen, vom Komponentenmodell definierten Schnittstelle repräsentiert. Eigenschaften wie separate Auslieferung, Austauschbarkeit zur Laufzeit oder der Transport zwischen Umgebungen gehören damit zum Komponentenmodell und nicht zur Komponente selbst. Das gilt für Software-Bundles und Artefaktbeschreibungen wie OCM ebenso wie für Hardware, die beschafft, verbaut und in eine Topologie eingepasst wird. Beide Sichten sollten deshalb nicht vermischt werden: Die Komponente als Kapselung einer fokussierten Funktionalität bestimmt, *was* zusammengehört; das Komponentenmodell, das Komponentenversionen durch Behälter repräsentiert, regelt, *wie* damit umgegangen wird. Wer etwa den Zuschnitt einer Komponente lediglich danach ausrichtet, was sich im Rahmen eines bestimmten Komponentenmodells gemeinsam ausliefern oder austauschen lässt, verwischt diese Trennung.

Ziel dieser Betrachtung ist also nicht, einen griffigeren Komponentenbegriff durch weitere Spezialisierung zu finden, sondern im Gegenteil, ihn von unnötigem Ballast zu befreien und die so entstehende abstrakte Definition mit ihren Eigenschaften durch die Bindung an einen Verwendungskontext, ein Komponentenmodell, kontrolliert zu konkretisieren. Dasselbe Vorgehen liegt der Trennung von abstrakter und konkreter Systemarchitektur zugrunde (siehe [Systemarchitektur und Softwarearchitektur – neu betrachtet](README.md#splitten-des-begriffs-der-systemarchitektur)): Auch dort wird eine von der Ausführungsumgebung unabhängige Beschreibung erst durch die Abbildung auf einen bestimmten Typ von Ausführungsumgebung konkretisiert, der damit die Rolle eines Komponentenmodells übernimmt. Ebenso werden dort grundlegende Architekturmuster von ihren Umsetzungen unterschieden, die je nach Architekturbereich und Kontext verschieden ausfallen können, deren Verhalten sich aber immer durch das zugrundeliegende Muster beschreiben lässt (siehe [Abbildung](README.md#abbildung); am Beispiel des Client-Server-Musters siehe [Über die Schwierigkeit, Architekturmuster genau zu erfassen](clientserver.md#fazit)).

Die Trennung macht den Begriff Komponente wieder allgemein verwendbar, ohne eine konkrete Einbettung vorwegzunehmen, und erlaubt Aussagen, die ebenfalls davon unabhängig sind. Viele Aussagen über Komponenten oder Module erweisen sich bei genauerer Betrachtung oder leichter Verallgemeinerung auch in anderen Kontexten als gültig. Die Trennung kann so Gemeinsamkeiten aufdecken, die sonst verborgen blieben.
Umgekehrt lassen sich Aussagen, die auf einem an ein bestimmtes Komponentenmodell gebundenen Komponentenbegriff beruhen, typischerweise nicht einfach übertragen.

Damit fügen sich auch die klassischen Definitionen von Parnas, McIlroy, Szyperski oder UML ein; sie unterscheiden sich nicht in den Prinzipien der Zerlegung. Einzelne ihrer Aussagen sind dafür verallgemeinert zu lesen, andere halten in ihrer speziellen Bedeutung einer Trennung der Ebenen nicht stand. Das Begriffsgebäude trennt die Aspekte, die in ihnen verbunden sind, und beschreibt, wie sie mit dem allgemeinen Begriff in Beziehung stehen: als Folgen der Definition, als Ziele, die ein guter Schnitt ermöglicht, oder als Eigenschaften eines Komponentenmodells.

Das spricht nicht gegen spezielle Namen für bestimmte Kombinationen von Eigenschaften, wie sie sich bei bestimmten Einbettungen finden, etwa Bundle oder Microservice, denn auch Einbettungen lassen sich klassifizieren und für solche Klassen Eigenschaften festlegen. Gerade die Existenz solcher Klassen von Eigenschaftskombinationen rechtfertigt eigene Begriffe; vermeiden sollte man lediglich, sie mit dem nackten Begriff der Komponente zu bezeichnen. Dabei sollte man eher über solche Klassen sprechen, als konkrete Einbettungen selbst zum Prototyp eines Begriffs zu machen. Konkrete Einbettungen wie OSGi oder OCM dienen dann der Motivation und als Beispiele, an denen sich eine solche Klasse veranschaulichen lässt.

Wer über Komponenten spricht, sollte also immer mitsagen, auf welcher Ebene, in welcher Interpretation und im Rahmen welches Komponentenmodells. Erst dann wird aus einem überladenen Begriff ein präzises Werkzeug.

## Referenzen

Die aktuelle Version dieses Dokuments findet sich unter [https://github.com/mandelsoft/documents/blob/main/swarch/german/component.md](https://github.com/mandelsoft/documents/blob/main/swarch/german/component.md).

### Traditionelle Begriffe von Modul und Komponente

- D. L. Parnas: *On the Criteria To Be Used in Decomposing Systems into Modules*, Communications of the ACM 15(12), 1972, [DOI 10.1145/361598.361623](https://doi.org/10.1145/361598.361623) (Geheimnisprinzip)
- D. L. Parnas: *On the Design and Development of Program Families*, IEEE Transactions on Software Engineering SE-2(1), 1976, S. 1–9, [DOI 10.1109/TSE.1976.233797](https://doi.org/10.1109/TSE.1976.233797)
- D. L. Parnas: *Designing Software for Ease of Extension and Contraction*, IEEE Transactions on Software Engineering SE-5(2), 1979, S. 128–138, [DOI 10.1109/TSE.1979.234169](https://doi.org/10.1109/TSE.1979.234169)
- M. D. McIlroy: [Mass Produced Software Components](https://www.cs.dartmouth.edu/~doug/components.txt), in P. Naur, B. Randell (Hrsg.): [Software Engineering, Report on a Conference Sponsored by the NATO Science Committee](http://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF), Garmisch, 1968
- C. Szyperski: *Component Software: Beyond Object-Oriented Programming*, Addison-Wesley, 1998 (2. Auflage mit D. Gruntz und S. Murer, 2002), Kapitel 4, insbesondere Abschnitte 4.1.1 (S. 36–37) und 4.1.4 (S. 39–40)
- C. Szyperski, C. Pfister: *Workshop on Component-Oriented Programming, Summary*. In: M. Mühlhäuser (Hrsg.): *Special Issues in Object-Oriented Programming – ECOOP'96 Workshop Reader*, dpunkt, 1997 (Ursprung der WCOP-Definition)
- N. Wirth: *Programming in Modula-2*, Springer, 1982
- [Java Platform Module System (JSR 376)](https://openjdk.org/projects/jigsaw/spec/)
- OMG: [Unified Modeling Language, Version 2.5.1](https://www.omg.org/spec/UML/2.5.1/), formal/17-12-05, 2017, Abschnitt 11.6 (Components), insbesondere 11.6.3.1

### Komponentenmodelle und Spezifikationen

- G. T. Heineman, W. T. Councill (Hrsg.): *Component-Based Software Engineering: Putting the Pieces Together*, Addison-Wesley, 2001 (Komponentenmodell und seine Implementierung)
- I. Crnković, S. Sentilles, A. Vulgarakis, M. R. V. Chaudron: *A Classification Framework for Software Component Models*, IEEE Transactions on Software Engineering 37(5), 2011, S. 593–615, [DOI 10.1109/TSE.2010.83](https://doi.org/10.1109/TSE.2010.83)
- OSGi Alliance / Eclipse Foundation: [OSGi Specifications](https://docs.osgi.org/specification/) (Bundles, Lebenszyklus, Package-Abhängigkeiten)
- [Open Component Model (OCM)](https://ocm.software/) und [OCM-Spezifikation](https://github.com/open-component-model/ocm-spec)
- [Go Modules Reference](https://go.dev/ref/mod)
- OMG: [Unified Modeling Language (UML)](https://www.omg.org/spec/UML/) (Komponentendiagramme, Stereotypen)
- T. Preston-Werner: [Semantic Versioning](https://semver.org/)

### Architektur und Typsysteme

- A. Cockburn: [Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- B. Liskov, J. Wing: *A Behavioral Notion of Subtyping*, ACM Transactions on Programming Languages and Systems 16(6), 1994, [DOI 10.1145/197320.197383](https://doi.org/10.1145/197320.197383) (Ko- und Kontravarianz bei der Typkompatibilität)
- J. Ousterhout: *A Philosophy of Software Design*, Yaknyam Press, 2018, Kapitel 6 („General-Purpose Modules are Deeper“)
- M. Fowler: [Yagni](https://martinfowler.com/bliki/Yagni.html), 2015

### Kriterien für den Komponentenschnitt

- W. P. Stevens, G. J. Myers, L. L. Constantine: *Structured Design*, IBM Systems Journal 13(2), 1974, [DOI 10.1147/sj.132.0115](https://doi.org/10.1147/sj.132.0115) (Kohäsion und Kopplung)
- R. C. Martin: [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html), 2014
- E. Evans: *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003 (Bounded Context)
- E. Evans: [*Domain-Driven Design Reference*](https://www.domainlanguage.com/ddd/reference/), Domain Language, 2015 (Customer/Supplier Development, Open-host Service)
- C. R. B. de Souza, D. F. Redmiles: *An Empirical Study of Software Developers’ Management of Dependencies and Changes*, ICSE 2008, S. 241–250, [DOI 10.1145/1368088.1368122](https://doi.org/10.1145/1368088.1368122), Abschnitt 4.2.3
- M. E. Conway: [How Do Committees Invent?](https://www.melconway.com/Home/Committees_Paper.html), Datamation 14(4), 1968 (Conway's Law)
- M. T. Nygard: [*Release It!*](https://pragprog.com/titles/mnee2/release-it-second-edition/), 2nd edition, Pragmatic Bookshelf, 2018; siehe auch M. Fowler: [Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)

### Erwähnte Technologien

- [React](https://react.dev/) und [Angular](https://angular.dev/) (UI-Komponenten)
- [CoreDNS Plugins](https://coredns.io/plugins/)
