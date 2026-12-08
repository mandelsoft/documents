# Über die Schwierigkeit, Architekturmuster genau zu erfassen, am Beispiel der Client-Server-Architektur

Client-Server gilt als gängiges Architekturmuster. Es wird gerne als Beauftragungsbeziehung zwischen zwei autonom betriebenen Instanzen verstanden.
Ein Client verwendet über ein Netzwerk eine durch einen Server bereitgestellte Funktionalität. Als solches wäre es eine Umsetzung eines simplen Beauftragungsmusters auf der Ebene der Systemarchitektur. Die Schwierigkeit dabei lässt sich an einer Konversation mit Gemini (frei verfügbares Standardmodell, 4. Dezember 2026) sehr gut veranschaulichen:

## Ein Gespräch mit Gemini

> > Was bedeutet Client Server
>
>Client-Server (Client-Server-Modell) ist ein architektonisches Grundkonzept in der Informatik und im Netzwerkbereich, bei dem Aufgaben und Dienste innerhalb eines Netzwerks aufgeteilt werden. Die Kommunikation erfolgt nach dem Prinzip von Anfrage (Request) und Antwort (Response).
>
>Das Modell unterscheidet zwei Hauptrollen:
>
> - Client (Kunde/Anforderer): Das ist das Programm oder das Gerät (z. B. Ihr Webbrowser, eine Smartphone-App oder Ihr PC), das eine Dienstleistung oder Information anfordert. Der Client initiiert die Verbindung.
>
> - Server (Diener/Anbieter): Das ist ein leistungsstarker Computer oder eine Software, die im Hintergrund läuft, auf Anfragen wartet, diese verarbeitet und die gewünschten Daten oder Dienste bereitstellt (z. B. ein Webserver, der Internetseiten ausliefert, oder ein E-Mail-Server).
>
>Klassische Beispiele aus dem Alltag
> 1. Web-Browsing:
>
>    - Client: Ihr Browser (Safari, Firefox, Chrome) auf Ihrem Computer oder Smartphone.
>
>    - Server: Der Computer von Google, Wikipedia oder Amazon, auf dem die Website gespeichert ist. Wenn Sie eine Adresse eingeben, schickt Ihr Browser eine Anfrage an den Server, und der Server schickt Ihnen die Website als Antwort zurück.
>
> 2. E-Mail:
>
>    - Client: Ihr E-Mail-Programm (z. B. Apple Mail oder Outlook).
>
>    - Server: Der Mailserver Ihres Anbieters, der Ihre E-Mails speichert und verwaltet.
>
>Abgrenzung: Client-Server vs. Peer-to-Peer
> - Client-Server: Es gibt eine klare Rollenverteilung. Server sind meist zentralisiert und für viele Clients da (z. B. Zentrale Datenbank eines Unternehmens). Fällt der Server aus, steht der Dienst.
>
> - Peer-to-Peer (P2P): Alle Geräte (Peers) sind gleichberechtigt. Jedes Gerät kann sowohl Client als auch Server sein (z. B. bei BitTorrent oder manchen Blockchain-Netzwerken).
>
> > Inwiefern macht bei einer reinen Auftragsbeziehung die Unterscheidung zwischen thin und fat client Sinn?
>
>In einer reinen Auftragsbeziehung (z. B. zwischen Auftraggeber und Auftragnehmer, B2B-Projekten oder im klassischen Principal-Agent-Verhältnis) verschiebt sich die Bedeutung der Unterscheidung von rein technischen Latenzfragen hin zu vertraglichen, organisatorischen und risikoreichen Dimensionen.
>
>Hier macht die Trennung zwischen Thin und Fat Client vor allem in vier Bereichen Sinn:
>
> 1. Geistiges Eigentum (IP) und Know-how-Schutz
>    - Thin Client (Logik beim Auftragnehmer/Server): 
> 
>      Der Auftragnehmer behält die vollständige Kontrolle über den Quellcode, die Geschäftslogik und proprietäre Algorithmen. Der Client ist nur eine austauschbare Darstellungsschicht. Das schützt das Know-how des Auftragnehmers vor unautorisiertem Zugriff oder Reverse Engineering durch den Auftraggeber.
>
>    - Fat Client (Logik beim Auftraggeber):
> 
>      Der Auftragnehmer muss ausführbare Artefakte (Binaries, Quellcode, Container) an den Auftraggeber übergeben. Das wirft vertragliche Fragen bezüglich des Schutzes von Geschäftsgeheimnissen und Lizenzmodellen auf.
>
> 2. Betriebsverantwortung, Gewährleistung und SLAs
>    - Thin Client (SaaS / Managed Service):
> 
>      Der Auftragnehmer betreibt die Logik auf eigener Infrastruktur. Er steuert den Lifecycle, Updates und Fehlerbehebungen zentral. Die Gewährleistung lässt sich klar über Verfügbarkeits-SLAs (Service Level Agreements) definieren („Der Dienst läuft zu 99,9 % auf unseren Servern“).
> 
>    - Fat Client (On-Premises / Dezentral):
> 
>      Der Auftragnehmer liefert ein Produkt, aber der Betrieb findet in der Verantwortung des Auftraggebers statt. Tritt ein Fehler auf, entsteht sofort die Grauzone: Liegt es am gelieferten Code oder an der lokalen Ausführungsumgebung des Auftraggebers (Infrastruktur, Konfiguration, Berechtigungen)?
>
> 3. Datensouveränität und Compliance
>    - Thin Client:
>      Sensible Daten müssen an den Server des Auftragnehmers übertragen und dort verarbeitet werden. Das kollidiert in strengen Auftragsbeziehungen oft mit Datenschutzvorgaben (DSGVO, Geheimhaltungsvereinbarungen, Vertraulichkeitsstufen), da der Auftragnehmer physischen oder logischen Zugriff auf die Rohdaten erhält.
>
>    - Fat Client:
> 
>      Die Verarbeitung findet lokal beim Auftraggeber statt („Data at rest“ und „Data in transit“ verbleiben im geschützten Perimeter des Auftraggebers). Der Client holt sich im Idealfall nur anonymisierte Metadaten oder führt Berechnungen komplett offline aus.
>
> 4. Änderungsautonomie und Kopplungsgrad
>    - Thin Client:
> 
>      Änderungen an der Geschäftslogik können vom Auftragnehmer jederzeit zentral eingespielt werden, ohne dass der Auftraggeber aktiv mitwirken muss (Continuous Deployment).
>
>    - Fat Client:
>
>      Jedes Update erfordert einen Rollout-Prozess beim Auftraggeber. Dies führt zu Abhängigkeiten, Versionsfragmentierung (verschiedene Clients im Feld) und oft zu vertraglichen Streitigkeiten über Wartungsaufwände für Altreleases.


Gemini versteht die Auftragsbeziehung hier offenbar als Geschäftsbeziehung zwischen Auftraggeber und Auftragnehmer und nicht als technisches Aufrufmuster. Die genannten Gründe sind durchaus gut, haben aber nichts mit der Beauftragungsbeziehung zu tun, sondern mit der Platzierung der Domänenlogik oder der Daten. Fragen wir also nach:

> >Das würde aber heißen, dass man Domain Logic zwischen Client und Server verschiebt, bei einer reinen Beauftragungbeziehung würde man das aber doch niemals tun, da es sowohl Separation of Concern als auch der Kapselung widerspricht, das Client Server Muster muss also etwas mehr sein, als eine Beauftragungsbeziehung
>
> Absolut korrekt. Sie benennen damit exakt den Punkt, an dem eine rein begriffliche Analogie (wie „Auftragsbeziehung“) in die Irre führt und architektonisch gefährlich wird.
>
> Wenn man Client-Server nur als eine Art Remote-Beauftragung („Client schickt Zettel mit Aufgabe hin, Server rechnet und schickt Ergebnis zurück“) versteht, bricht man tatsächlich mit Separation of Concerns und Kapselung, sobald Domänenlogik verschoben wird.
>
> Genau deshalb ist das Client-Server-Muster eben mehr als eine reine Beauftragung:

Aha

> 1. Trennung von Authority und Projection (Nicht von Auftrag und Ausführung)
>
>    Im echten Client-Server-Modell findet keine willkürliche Verschiebung von Domänenlogik statt, weil die Rollen fundamental unterschiedlich definiert sind:
>
>    - Der Server ist die alleinige Instanz für Authority (Wahrheit und Invarianzen):
> 
>      Hier wohnt die komplette Domänenlogik, die Geschäftsregeln und der Zustand. Der Server entscheidet, ob eine Transaktion gültig ist.
>    - Der Client ist lediglich eine Projektions- und Interaktionsschicht:
>
>      Er hat keine eigene Domänenlogik. Was auf dem Client läuft, ist rein technische Anwendungs- oder Präsentationslogik (z. B. UI-Zustände, Routing, Formatierung, reaktives Feedback für den Nutzer).
>
> 2. Die Gefahr des "Fat Client" Anti-Patterns
> 
>    Wenn Entwickler anfangen, echte Domänenlogik in einen Fat Client zu verlagern (nur weil er "fett" an Rechenleistung ist), entsteht genau das von Ihnen beschriebene Problem: Die Kapselung bricht auf, Geschäftsregeln duplizieren sich oder widersprechen sich zwischen Client und Server, und die Datenintegrität ist gefährdet.
>
>    Ein sauberer Fat Client ändert nichts an der Domänenlogik; er übernimmt lediglich mehr Darstellungs- und Interaktionsverarbeitung (z. B. lokales Caching, aufwendiges Rendering), während die Geschäftsregeln unangetastet auf dem Server bleiben.
>
> 3. Warum das Client-Server-Muster über eine Auftragsbeziehung hinausgeht
> 
>    Eine reine Auftragsbeziehung (wie ein Funktionsaufruf oder eine synchrone RPC-Schnittstelle) ist zeitlich und logisch eng gekoppelt: Wer den Auftrag erteilt, wartet auf das Ergebnis und setzt meist voraus, dass der Ausführende die Regeln kennt.
>
>    Das Client-Server-Muster hingegen entkoppelt:
>
>    - Technologisch: Client und Server können auf völlig unterschiedlichen Stacks laufen und müssen nur das Protokoll kennen.
>    - Organisatorisch/Architektonisch: Der Server schützt seine Domäne vor dem Client. Der Client wird explizit nicht als vertrauenswürdiger Ausführer von Geschäftslogik betrachtet, sondern als potenziell unsicheres Endgerät, dessen Eingaben der Server validieren muss („Never trust the client“).

Nun, das ist durchaus auch in anderen Fällen sinnvoll, um die Konsistenz innerhalb des Domänenmodells sicherzustellen. Und auch die zeitliche Kopplung unterscheidet Client-Server nicht von einer Beauftragung: Eine typische Request-Response-Interaktion ist genauso synchron.

> Das Client-Server-Muster ist folglich keine vertragliche oder prozedurale Beauftragung, sondern eine strukturelle Entkopplung von Datenhoheit (Server) und Benutzerinteraktion (Client).
>

Nun kommen wir der Sache schon näher, fragen wir wieder nach:

> >  Das ist also der eigentliche Punkt. Der Client stellt eine Interaktionskomponente dar, als Vermittler zwischen der Server-Logik und einer Außenwelt (z.b. einem Enduser). Ist es dann aber nicht eigentlich eine Ausprägung des Adapter Design Patterns?
>
> Treffend analysiert. Aus Sicht der strukturellen Softwarearchitektur trifft diese Beobachtung den Nagel auf den Kopf: Der Client ist im Kern ein Adapter (oder ein Remote Facade / Anti-Corruption Layer), der zwei völlig inkompatible Welten miteinander verheiratet.
>
> Auf der einen Seite steht die menschliche Domäne (Kognition, Motorik, visuelle Wahrnehmung, analoge Absicht), auf der anderen Seite die maschinelle Domäne (Netzwerkprotokolle, TCP/IP, JSON/gRPC, deterministische Server-Logik). Da ein Mensch weder Binärdaten direkt einspeisen noch HTTP-Header interpretieren kann, schaltet sich der Client dazwischen und übersetzt die Schnittstellen.
>
> Dennoch gibt es feine, aber entscheidende architektonische Unterschiede zu einem klassischen GoF-Adapter (Gang of Four), die erklären, warum man hier von einem eigenständigen Muster spricht:
>
> 1. Wo die Analogie greift (Der Adapter-Kern)
> 
>    Schnittstellenkonversion: Der Client wandelt eine menschliche Interaktion („Klick auf Bestätigen“) in einen strukturierten Befehl (POST /orders, Payload: JSON) und die Antwort des Servers (Statuscode 200, JSON) in visuelle Realität (grüner Haken auf dem Bildschirm).
>    Entkopplung der Parteien: Weder der Server muss wissen, ob vor dem Client ein Mensch, ein Screenreader oder ein automatisiertes Skript sitzt, noch muss der Endnutzer das Datenbankschema des Servers verstehen.
>
> 2. Wo die Analogie biegt (Die Besonderheiten des Client-Server-Musters)
> 
>   Ein klassischer Adapter läuft im selben Adressraum (In-Process). Der Client im Client-Server-Muster sprengt diesen Rahmen durch drei dimensionale Herausforderungen:
>   - Die Netzwerkgrenze (Distributed Computing): Ein Adapter übersetzt Funktionsaufrufe im Speicher. Ein Client kommuniziert über ein unzuverlässiges, latenzbehaftetes Netzwerk. Er muss mit Timeouts, Paketverlusten, Verbindungsabbrüchen und asynchronen Zuständen umgehen.
>   - Lokaler State und Presentation Logic: Ein reiner Adapter ist meist zustandslos. Ein moderner Client verwaltet massig eigenen Zustand: UI-Zustände (geöffnete Menüs, Fokus), lokale Caches, temporäre Formulareingaben (noch vor dem Absenden) und clientseitige Validierungen für sofortiges User-Feedback.
>   - Asymmetrische Sicherheit (Untrusted Host): Der Server kontrolliert die Wahrheit, aber der Client läuft auf Hardware, die sich außerhalb der physischen und logischen Kontrolle des Serverbetreibers befindet (Endgerät des Nutzers). Daher ist der Client immer auch eine Schutzmauer (bzw. ein potenzielles Einfallstor), während ein klassischer In-Process-Adapter rein dem internen Design dient.
>
> Fazit
>
> Der Client ist funktional ein hochentwickelter, netzwerkübergreifender Adapter, der das menschliche Interaktionsmodell an die serverseitige Domänenarchitektur anpasst. Weil diese Übersetzung aber über Systemgrenzen hinweg mit eigener Logik, Zustandsverwaltung und Sicherheitsrisiken einhergeht, wurde sie als eigenständiges architektonisches Paradigma (Client-Server) formalisiert.

Es ist hier immer die Rede von einem menschlichen Interaktionsmodell, bei dem die interaktive Seite technisch von der Logikseite bzw. der Modellhoheit getrennt ist. Dabei bedeutet *Thin*, dass der Server mit jeder Antwort den Zustand der Interaktion und die möglichen nächsten Schritte vorgibt und der Client lediglich eine für den Benutzer verständliche Präsentation der Daten und Möglichkeiten zur Navigation anbietet. *Fat* hingegen verlagert die Interaktionslogik oder Teile davon an den Client; die Serverfunktionalität reduziert sich dann auf die eines Datenlieferanten und auf die gesicherte Ausführung von Modelländerungen. Das kann durchaus auch Teile der Domänenlogik umfassen, etwa Prüfungen, wenn dies die Interaktion unterstützt; die Datenhoheit bleibt dabei beim Server.

## Programmatische Clients

Ist das Client-Server-Muster also auf die Interaktion mit Benutzern zu reduzieren?

Eigentlich nicht, denn man spricht auch von Client-Server-Interaktion, wenn Anwendungen Dienste anderer Server oder Dienstleister (über ein Netzwerk) in Anspruch nehmen.
Wie verträgt sich das?

Dazu muss man sich andere technische Interaktionsformen anschauen. Ein wesentlicher Punkt wurde bereits von Gemini genannt: die technologische Entkopplung über ein Protokoll. Das wird insbesondere deutlich, wenn man die technische Seite und die daran beteiligten Rollen betrachtet:
- Ein Server (als Auftragnehmer oder Dienstleister) stellt eine Funktionalität über eine bestimmte technische Schnittstelle bereit. Diese beschreibt, über welches formale Protokoll die Funktionalität verwendet werden kann.
- Ein Client (als Auftraggeber oder Konsument) möchte diese Dienstleistung in seiner Umgebung in Anspruch nehmen.

Diese Umgebung kann aber nicht nur die Präsentation gegenüber einem menschlichen Benutzer sein, sondern auch eine technische Umgebung. Hier muss die Schnittstelle bzw. das Protokoll an die jeweilige technische Umgebung angebunden werden. Im Softwarebereich wird eine solche Funktion Client-Library genannt. Sie macht eine fremde, vorgegebene Schnittstelle in einer Zielumgebung nutzbar. Ein typisches Beispiel sind APIs, die ein Server über eine REST-Schnittstelle bereitstellt. Die Client-Library kapselt diese technische Schnittstelle und stellt Operationen und Datenstrukturen in einer bestimmten Programmierumgebung bereit, z. B. in Go oder Java. Das ist immer ein Adapter.

Im einfachsten Fall werden Operationen, die ein Verwender aufruft, direkt durch die Adaption (Datenformate und Operationsrepräsentation) an den Server weitergegeben. Das hört sich zunächst nach einem Thin-Client an. Allerdings werden auch hier typischerweise Modellelemente mit Mitteln der Zielumgebung repräsentiert, um sie dort zugänglich zu machen. Das Protokoll entkoppelt also zwar die Technologie, das Modell des Clients bildet aber das des Servers ab. Die Modelle sind damit gekoppelt: Der Client hängt vom Ressourcenmodell des Servers ab, nicht umgekehrt. Die Kopplung hängt somit nicht an der Unterscheidung zwischen *Thin* und *Fat*, sondern daran, in welchem Modell der Client seine Aufträge an den Server formuliert – hier im Ressourcenmodell des Servers selbst. Der Web-Browser dagegen formuliert sie über generische Links und Formulare und bleibt so trotz derselben Dicke lose gekoppelt. Weiter unten wird dies als Beauftragungsmodell genauer gefasst.
Darüber hinaus gibt es viele Abstufungen der Dicke: Es können Caches verwendet werden, oder die Library baut aus Datenabfragen ein lokales, fallspezifisches Datenmodell auf (wie ein Fat-Client im Web-Browser, z. B. in JavaScript), auf dem gewisse Operationen ohne Round-Trip zum Server abgearbeitet werden können. Die Datenhoheit liegt aber immer beim Server. Zudem werden die Libraries immer mächtiger und vereinen u. U. mehrere Adapter zu einem gemeinsamen Modell auf Client-Seite. Ein Beispiel sind Libraries zum Umgang mit Container-Images wie go-containerregistry oder oras-go, die auch gleich verschiedene Repository-Schnittstellen zum Zugriff auf solche Images adaptieren. Sie stellen dann eine Kombination aus dem Adapter-Muster und, in Form von Abstraktionen, dem Strategy-Muster dar.

Ist das noch ein Client-Server-Muster? Was ist also die genaue Bedeutung des Musters?
Und was ist mit der Verteilung der Kontrolle über die Interaktion zwischen Client und Server, wie sie am Beispiel des Web-Browsers gerne angeführt wird?

## Wo das übliche Bild nicht passt

Ein interessantes Beispiel, an dem eine Analogie zur Verteilung der Kontrolle bei einer Präsentationsschicht deutlich wird, ist Perforce. Dabei handelt es sich um ein Versionierungssystem, das vor dem Aufkommen von Git weit verbreitet war und z. B. in der Spieleentwicklung bis heute stark genutzt wird. Die Serverseite hat hier die vollständige Hoheit über die Versionen. Über ein Kommandozeilen-Tool können Versionen und ganze Verzeichnisinhalte zwischen Server und Client synchronisiert werden – ein typischer Fall, in dem ein Client einen Server benutzt, um Daten zu synchronisieren. Das hört sich nach einem Fat-Client an, der je nach Aufgabe die Schnittstelle des Servers verwendet, um das jeweilige Ziel zu erreichen. Jede neue Funktionalität auf der Serverseite würde also bedeuten, den Client, also das Kommandozeilen-Tool, entsprechend zu erweitern. Also genau der Nachteil, der typischerweise mit einem Fat-Client im Client-Server-Muster verbunden wird. Perforce umgeht dieses Problem jedoch: Statt eines Fat-Clients verwendet es einen generischen Thin-Client und überlässt die operative Kontrolle komplett dem Server. Wie bei einem Web-Browser wird nur das präsentiert (oder hier eben ausgeführt), was der Server vorgibt – so jedenfalls die übliche Sicht. Ob in beiden Fällen dasselbe geschieht und ob es sich dabei überhaupt um Kontrolle handelt, wird sich weiter unten zeigen.
Möglich wird das, indem der Client lediglich vom Server angeforderte Operationen auf der lokalen Seite (dem Gegenstück zur Präsentation beim Web-Browser) ausführt. Dazu werden nur wenige Grundoperationen benötigt:
- Ein- und Ausgaben (z. B. Meldungen, Passwortabfrage, Editor für Beschreibungen)
- Dateisystemoperationen:
  - Verzeichnisinhalte listen
  - Dateien anlegen, löschen, lesen und schreiben

Das gewünschte Kommando wird vom Client an den Server weitergegeben, seine Ausführung wird aber vom Server gesteuert: Er übermittelt entsprechende Anweisungen für die Client-Seite an das Kommandozeilen-Tool, das sie dort ausführt. Interessanterweise verkehren sich auf der Implementierungsebene also die Rollen von Client und Server.

Es ist also durchaus möglich, die Variationsbreite des Kontrollaspekts in programmatischen Kontexten umzusetzen. Aber gehört er zwingend zum Client-Server-Muster?

Noch deutlicher zeigt sich die Umkehr der Rollen beim X Window System (X11). Dort läuft der X-Server beim Benutzer: Er verwaltet Bildschirm, Tastatur und Maus und stellt Anzeige und Eingabe als Dienst bereit. Die Anwendung dagegen ist der X-Client, der sich, oft über das Netzwerk von einem entfernten Rechner aus, mit diesem Server verbindet und ihm sagt, was er zeichnen soll. Die Präsentation liegt hier also beim Server, die Domänenlogik der Anwendung beim Client.

Ist das dann überhaupt noch ein Client-Server-Muster, wenn die Präsentationslogik beim Server liegt und die Domäne beim Client?

## Der Kontrollaspekt

Mit einem Thin-Client wird gerne verbunden, dass die Kontrolle beim Server liegt. Genau genommen verbergen sich dahinter aber zwei verschiedene Dinge, und nur eines davon ist wirklich Kontrolle.

**Bestimmung des Adaptionszustands**: Der Client ist ein Adapter, der die Funktionalität des Servers in seiner Umgebung nutzbar macht und dafür einen eigenen Zustand hält, z. B. die angezeigte Seite, ein lokales Datenmodell oder einen Cache. Die Frage ist, wer diesen Zustand bestimmt. Bestimmt ihn vollständig der Server, führt jede Aktion über den Adapter zu einem neuen, durch den Server bestimmten Zustand (Thin-Adapter). Ein Beispiel ist der klassische Web-Browser, der jede Aktion an den Server weiterleitet und als Antwort eine neue Seite erhält. Je dicker der Adapter, desto mehr bestimmt er seinen Zustand aufgrund der Beauftragungen durch seinen Verwender selbst. Verwender ist, wer in der Zielumgebung mit dem Adapter interagiert: beim Browser ein Mensch, bei einer Client-Library Code. Unabhängig vom Grad gilt aber immer: Die Aktionen gehen vom Client aus, genauer von seinem Verwender. Es entsteht eine Kette von Beauftragungen in einer Richtung: Der Verwender beauftragt den Adapter, der Adapter den Server. Der Server bestimmt allenfalls den Zustand, steuert aber nicht, was als Nächstes geschieht.

**Kontrolle**: Einen Ablauf wirklich steuern kann nur, wer beauftragen kann. Hier soll das der Server sein, also die Instanz mit der Hoheit über die Ressource (bei Gemini *Authority*). Innerhalb der Client-Server-Beziehung kann er das nicht, denn dort geht jede Beauftragung vom Client aus. Möglich wird es nur durch eine Beauftragung entgegen der Richtung dieser Kette, also eine Umkehr der Rollen, wie bei Perforce, wo der Server den Client mit lokalen Operationen beauftragt. Eine solche Umkehr bedeutet aber immer einen Wechsel der Perspektive bzw. der Ebene. Bezogen auf die abstrakte Client-Server-Beziehung der oberen Ebene bleibt das Kommandozeilen-Tool der Client des Versionierungsdienstes; nur auf der unteren Ebene der Dateisystemoperationen ist es Auftragnehmer. Auf der oberen Ebene ist Client-Server dann kein Implementierungsmuster, sondern nur ein (abstraktes) Beziehungsmuster auf der Bedeutungsebene.

Damit reduziert sich das Client-Server-Muster auf Beauftragung und Adaption. *Thin* und *Fat* beschreiben dann nur noch, wer den Adaptionszustand bestimmt, wenn der Verwender des Adapters – ein Mensch oder Code – mit ihm interagiert: Beim *Thin*-Client gibt der Server ihn mit jeder Antwort vor; im Grenzfall führt der Client gar keinen eigenen. Je dicker der Client, desto mehr bestimmt er seinen Zustand aufgrund dieser Interaktionen selbst – und desto mehr Logik benötigt er dafür. Die Logik beim Client ist also Folge, nicht Kriterium. Mit Kontrolle hat das nichts zu tun: Auch beim *Thin*-Client gehen alle Aktionen vom Client aus. Die Kontrolle gehört gar nicht zum Muster; sie entsteht erst durch eine weitere Client-Server-Beziehung auf einer anderen Ebene.

## Das eigentliche Muster

Trennt man die Ebenen sauber, lässt sich das Muster einfach beschreiben:

> Das **Client-Server-Muster** beschreibt eine Beauftragungsbeziehung auf einer Ebene: Ein Server stellt eine Funktionalität über ein Protokoll bereit und hat die Hoheit über die dabei angebotene Ressource. Ein Client nimmt sie in Anspruch und macht sie durch Adaption in seiner Umgebung für seinen Verwender nutzbar. Dazu beauftragt er den Server über ein Beauftragungsmodell und kann einen Adaptionszustand in einem Zustandsmodell führen. Die Aktionen gehen dabei immer vom Client aus.

Ein Protokoll entspricht dabei einer Schnittstelle im weiteren Sinne: Es regelt, wie zwei Entitäten formal und inhaltlich miteinander interagieren. Eine solche Schnittstelle beschreibt nicht nur die Signaturen der einzelnen Operationen, sondern auch die Regeln, wie diese zusammenwirken und wie sie angesprochen und in Kombination verwendet werden müssen. Auch ein Prozeduraufruf folgt in diesem Sinne einem Protokoll, das festlegt, wie Parameter, Resultate und die Aktivität übertragen werden.

Zustands- und Beauftragungsmodell müssen dabei nicht übereinstimmen. Beim Web-Browser ist das Zustandsmodell HTML als Darstellungsmodell; das Beauftragungsmodell besteht aus formalen Aktionen und Daten (Links und Formulare, übertragen per HTTP), die über das Zustandsmodell definiert werden. Beide sind generisch, und der Browser ist damit, wie man es von einem Thin-Client erwartet, in der Regel unabhängig vom Ressourcenmodell des Servers; zur Ausnahme siehe unten. Eine Client-Library dagegen orientiert ihr Beauftragungsmodell am Ressourcenmodell des Servers. Ein Beauftragungsmodell gibt es dabei immer, auch wenn die Library kein Zustandsmodell führt, also nur durchreicht und damit ebenfalls *Thin* ist. *Thin* schliesst eine enge Kopplung an das Ressourcenmodell des Servers also nicht aus.

Entscheidend für die Kopplung an das Ressourcenmodell des Servers ist dabei allein das Beauftragungsmodell: Orientiert es sich ausschliesslich am Zustandsmodell des Adapters, ist die Kopplung lose; orientiert es sich am Ressourcenmodell des Servers, ist sie eng. Das zeigt die Single-Page-Application: Ihr Zustandsmodell (DOM) ist generisch, ihr Beauftragungsmodell (API) aber nicht, und sie ist damit eng gekoppelt. Ebenso wie ein Thin-Client eng gekoppelt sein kann, kann ein Fat-Client lose gekoppelt sein: Ein Feed-Reader bestimmt Lesestatus, Sortierung und Zusammenführung seiner Quellen selbst, beauftragt die Server aber nur über die Feed-URLs und Links seines generischen Zustandsmodells. Dasselbe gilt für einen Web-Crawler als programmatischen Client. Stimmen Zustands- und Ressourcenmodell überein, orientiert sich das Beauftragungsmodell zwangsläufig an beiden, und die Kopplung ist immer eng.

Ob das der Fall ist, ist allerdings eine Frage der Perspektive. Auch die Modelle standardisierter Protokolle dienen einem eigenen Zweck: HTML der Darstellung von Dokumenten, RSS der Veröffentlichung chronologischer Einträge, das X-Protokoll der Darstellung auf einem Bildschirm. Dient das Ressourcenmodell des Servers einem anderen Zweck und projiziert er es nur in ein solches Modell, wie ein Shop in HTML oder ein Issue-Tracker in RSS, unterscheiden sich Zustands- und Ressourcenmodell, und die Kopplung ist lose. Dient das Modell des Protokolls dagegen demselben Zweck wie das Ressourcenmodell des Servers, wie HTML für einen statischen Webserver, RSS für einen Podcast-Hoster, die OCI Distribution Specification für eine Container-Registry oder das X-Protokoll für den X-Server, orientiert sich das Beauftragungsmodell an diesem, über das Zustandsmodell (Web-Browser, Feed-Reader) oder direkt (oras-go, X-Client), und die Kopplung ist eng, nur eben an einen Standard statt an einen einzelnen Server. Ein solcher Standard entkoppelt von der konkreten Umsetzung des einzelnen Servers und macht die Server austauschbar, löst die Kopplung an das Ressourcenmodell aber nicht. Diese Kopplung ist also keine Eigenschaft des Musters, sondern des Beauftragungsmodells und seiner Bindung an die jeweiligen Modelle auf Seiten des Clients und des Servers. **Entscheidend für den Grad der Kopplung ist, ob das Beauftragungsmodell, direkt oder über das Zustandsmodell, demselben Zweck dient wie das Ressourcenmodell des Servers.** Dasselbe Beauftragungs- oder Zustandsmodell kann daher je nach Server zu loser oder enger Kopplung führen:

| Server | Ressourcenmodell | Beauftragungs- bzw. Zustandsmodell | Zweck | Client | Kopplung |
|---|---|---|---|---|---|
| Shop | Geschäftsmodell (Produkte, Warenkorb, Bestellungen) | Darstellungsmodell (HTML mit Links und Formularen) | verschieden | Web-Browser | lose |
| statischer Webserver | Darstellungsmodell (HTML-Dokumente) | Darstellungsmodell (HTML mit Links) | gleich | Web-Browser | eng |
| Issue-Tracker | Issue-Modell (Issues, Status, Kommentare) | Veröffentlichungsmodell (RSS) | verschieden | Feed-Reader | lose |
| Podcast-Hoster | Veröffentlichungsmodell (Podcasts, Episoden) | Veröffentlichungsmodell (RSS mit Enclosures) | gleich | Feed-Reader (Podcast-App) | eng |
| Container-Registry | Ablagemodell (Repositories, Manifeste, Blobs) | Ablagemodell (OCI Distribution Specification) | gleich | oras-go | eng |
| X-Server | Darstellungsmodell (Fenster, Pixmaps, Grafikkontexte, Ereignisse) | Darstellungsmodell (X-Protokoll) | gleich | X-Client | eng |

In jedem Fall ist die Kopplung einseitig: Der Server bleibt unabhängig von seinen Clients.

Im Kern ist das Muster also ein Adapter auf eine Einheit mit Hoheit über ihre Daten, der einen Adaptionszustand führen kann; auch ein leerer Zustand ist dabei nur eine Ausprägung. Auf der Serverseite kommt nichts weiter hinzu, denn die Datenhoheit folgt bereits aus der Kapselung, unabhängig davon, ob es sich um ein Objekt, einen Thread, einen Prozess oder ein ganzes System handelt. Client-Server ist damit kein Spezialfall, sondern die allgemeine Nutzungsbeziehung zwischen gekapselten Einheiten, betrachtet aus Sicht des Clients, der eine fremde Schnittstelle in seine Umgebung adaptiert. Dass man in der Praxis meist erst dann von Client-Server spricht, wenn eine technische Grenze wie ein Netzwerk oder ein Prozess diese Adaption sichtbar macht, ist eine Frage der Implementierung auf einer bestimmten Architekturebene (siehe [README](README.md)) und nicht des Musters selbst.

Die Eigenschaften, die dem Muster typischerweise zugeordnet werden, sind teilweise widersprüchlich: Der Server steuert, aber der Client handelt; die Präsentation liegt beim Client, bei X11 aber beim Server. Diese Widersprüche entstehen nur, weil verschiedene Bedeutungs- und Implementierungsebenen auf jeweils unterschiedliche Weise vermischt werden. Trennt man sie, gehört keine dieser Eigenschaften zum Muster selbst. Sie werden zu einfachen, eindeutigen Ausprägungen in voneinander unabhängigen Dimensionen:

| Dimension                           | Ausprägungen                                                                          |
|-------------------------------------|---------------------------------------------------------------------------------------|
| Zielumgebung der Adaption           | Mensch (Web-Browser, X-Server auf der oberen Ebene von X11), Programmierumgebung (Client-Library, X-Client) |
| Bestimmung des Adaptionszustands    | vollständig durch den Server (*Thin*) bis weitgehend durch den Client (*Fat*)             |
| Zustandsmodell                      | keines, generisch (z. B. HTML oder Dynpro als Darstellungsmodell), lokal abgebildetes Ressourcenmodell des Servers oder eigenes Anwendungsmodell |
| Beauftragungsmodell                 | aktionsbasiert, über das Zustandsmodell definiert (z. B. Links und Formulare), bis Ressourcenmodell des Servers (API); es allein bestimmt die Kopplung des Clients an das Ressourcenmodell des Servers |
| Ressource des Servers               | Domäne und Daten, Versionen (Perforce), Darstellung (X11), Dokumente (statischer Webserver) |
| Zeitliche Kopplung                  | synchron (Request-Response) oder asynchron (z. B. Ereignisse bei X11, die der Server nur für vom Client registrierte Ereignistypen liefert – also Callbacks im Sinne des Beauftragungsmusters) |
| Beauftragungstechnologie            | Prozeduraufruf, Kanal zwischen Threads, Interprozesskommunikation (z. B. lokaler Socket bei X11), Netzwerk; daraus ergeben sich die Anforderungen an den Umgang mit Ausfällen |

Die Kontrolle über die Aktionen gehört, wie oben gezeigt, nicht zu diesen Dimensionen. Systeme wie Perforce oder X11 sind deshalb keine Abweichungen vom Muster, sondern Kompositionen mehrerer solcher Beziehungen auf verschiedenen Ebenen.

### Einordnung der Beispiele

Bekannte Interpretationen des Musters erweisen sich damit als bestimmte Kombinationen dieser Ausprägungen. Die ersten vier Spalten zeigen die Ausprägungen der Dimensionen, die letzten beiden die Folgen daraus:

| Zustandsmodell | Beauftragungsmodell | Bestimmung des Adaptionszustands | Beauftragungstechnologie | *Kopplung an das Ressourcenmodell des Servers* | *Typische Interpretation* |
|---|---|---|---|---|---|
| keines | Ressourcenmodell des Servers | – (Grenzfall *Thin*) | Prozeduraufruf | eng | klassischer Adapter (GoF) |
| keines | Ressourcenmodell des Servers | – (Grenzfall *Thin*) | Kanal zwischen Threads | eng | Nutzung eines Threads mit eigenem Zustand (Goroutine, `gen_server`) |
| keines | Ressourcenmodell des Servers | – (Grenzfall *Thin*) | Netzwerk oder lokaler Socket | eng (das Ressourcenmodell kann selbst generisch sein, z. B. Darstellung bei X11) | einfache Client-Library, X-Client |
| eigenes Anwendungsmodell (Widget-Modell: Widget-Baum, Fokus, Layout) | Ressourcenmodell des Servers (X-Protokoll) | weitgehend durch den Client | Netzwerk oder lokaler Socket | eng (an den Standard); der Verwender des Toolkits ist nur an das Widget-Modell gekoppelt, bei mehreren Backends wie GTK oder Qt im Sinne des Strategy-Musters | X-Client mit Toolkit (Xt/Motif, GTK, Qt) |
| Ressourcenmodell des Servers, lokal abgebildet | Ressourcenmodell des Servers | weitgehend durch den Client | Prozeduraufruf | eng | zustandsbehafteter klassenbasierter Adapter |
| Ressourcenmodell des Servers, lokal abgebildet | Ressourcenmodell des Servers | weitgehend durch den Client | Netzwerk | eng | Client-Library mit lokalem Modell oder Cache, klassischer Fat-Client |
| eigenes, abstrahiertes Modell über mehrere Server | Ressourcenmodelle mehrerer Server, über Strategien ausgewählt | durch den Client | Netzwerk | eng (an jede adaptierte Schnittstelle, je Strategie); der Verwender ist dagegen nur an die gemeinsame Abstraktion gekoppelt | Client-Library mit mehreren Adaptern, z. B. für Container-Images (Adapter- und Strategy-Muster) |
| adapterspezifisch, generisch (HTML als Darstellungsmodell) | aktionsbasiert, über das Zustandsmodell definiert (Links, Formulare) | vollständig durch den Server | Netzwerk (HTTP) | lose | Web-Browser-Modell (Thin-Client) |
| adapterspezifisch, generisch (Dynpro als Darstellungsmodell) | aktionsbasiert, über das Zustandsmodell definiert (Funktionscodes, Eingabefelder) | vollständig durch den Server | Netzwerk (DIAG-Protokoll) | lose | SAP GUI für SAP R/3 (Thin-Client) |
| generisch (RSS/Atom) mit eigenem Zustand (Abonnements, Lesestatus) | aktionsbasiert, über das Zustandsmodell definiert (Feed-URLs, Links) | weitgehend durch den Client | Netzwerk (HTTP) | lose | Feed-Reader |
| generisch (HTML) mit eigenem Zustand (Index, besuchte Seiten) | aktionsbasiert, über das Zustandsmodell definiert (Links) | durch den Client | Netzwerk (HTTP) | lose | Web-Crawler |
| generisch (DOM) mit eigenem Anwendungsmodell | Ressourcenmodell des Servers (API) | durch den Client | Netzwerk (HTTP) | eng | Single-Page-Application (Fat-Client im Browser) |

Die lose Kopplung von Web-Browser, SAP GUI, Feed-Reader und Web-Crawler gilt gegenüber Servern, deren Ressourcenmodell einem anderen Zweck dient als das generische Zustandsmodell; dient es demselben Zweck, wie beim statischen Webserver oder beim Podcast-Hoster, ist die Kopplung eng (siehe oben).

Perforce und X11 fehlen in der Tabelle als Ganzes bewusst: Beide sind keine einzelne Kombination von Ausprägungen, sondern Kompositionen zweier Client-Server-Beziehungen mit umgekehrten Rollen auf verschiedenen Ebenen. Ihre obere Ebene ist jeweils eine abstrakte Beziehung auf der Bedeutungsebene, die durch die untere implementiert wird; für sich betrachtet entspräche sie bei X11 einem Thin-Client wie dem Web-Browser. In der Tabelle erscheint X11 deshalb nur mit seiner unteren Ebene, dem X-Client, mit und ohne Toolkit.

## Architektur- oder Softwaremuster?

Client-Server wird üblicherweise als Architekturmuster eingeordnet und damit von Entwurfsmustern innerhalb eines Programms, wie dem Adapter, abgegrenzt. Genauso argumentiert auch Gemini am Ende der Konversation, um die Einordnung als eigenständiges Muster zu retten: Ein klassischer Adapter laufe im selben Adressraum, ein Client müsse dagegen über ein unzuverlässiges Netzwerk kommunizieren und mit Timeouts und Verbindungsabbrüchen umgehen. Die beiden anderen Unterschiede, die Gemini nennt, sind bereits beantwortet: Der lokale Zustand des Clients ist der oben beschriebene Adaptionszustand, und die Prüfung der Eingaben („Never trust the client“) gilt für jede Einheit mit Hoheit über ihre Daten. Es bleiben also vor allem zwei Argumente: die Entkopplung über ein Netzwerk und die Notwendigkeit, mit Ausfällen umzugehen.

**Entkopplung über ein Netzwerk**: Das Netzwerk ist nur eine Beauftragungstechnologie unter mehreren und damit ein Implementierungsaspekt auf einer bestimmten Architekturebene. Auch innerhalb eines Programms lässt sich das Muster genauso verwenden, z. B. wenn mehrere Threads über Kanäle oder speicherbasierte, synchronisierte Austauschmechanismen interagieren. In Go ist eine Goroutine, die einen Zustand besitzt und Anfragen über Kanäle bedient, ein verbreitetes Idiom; in Erlang/OTP heisst die entsprechende Standardabstraktion sogar ausdrücklich `gen_server`. Es gelten dieselben Regeln: Ein Thread hat die Hoheit über seine Daten, andere nehmen seine Funktionalität über ein Protokoll in Anspruch. Selbst ein einfacher klassenbasierter Adapter kann einen Adaptionszustand führen, der sich genau nach diesen Regeln betrachten lässt, vom reinen Durchreichen (*Thin*) bis zu einem eigenen, selbst bestimmten Modell (*Fat*).

**Umgang mit Ausfällen**: Auch dieses Argument trägt nicht weit. Zum einen ist der Umgang mit Ausfällen eine Eigenschaft der eingesetzten Beauftragungstechnologie (Netzwerk vs. Prozeduraufruf) und nicht des Musters. Zum anderen muss man auch bei Prozeduraufrufen mit Problemen umgehen, z. B. mit Exceptions; sie sind nur technisch anders verursacht und anders sichtbar.

Gewichtiger ist der Einwand, dass ein entfernter Aufruf ein qualitativ anderes Fehlerbild hat: Bei einem Teilausfall kann das Ergebnis unbekannt bleiben – wurde der Auftrag nach einem Timeout ausgeführt oder nicht? Unter anderem damit begründen J. Waldo, G. Wyant, A. Wollrath und S. Kendall in *A Note on Distributed Computing* (Sun Microsystems Laboratories, SMLI TR-94-29, 1994), dass lokale und entfernte Aufrufe grundsätzlich verschieden seien. Doch auch dieses Fehlerbild entsteht nicht durch das Netzwerk, sondern dadurch, dass Client und Server unabhängig voneinander ablaufen. Zwei Threads, die über einen Kanal kommunizieren, haben dasselbe Problem: Der bedienende Thread kann hängen oder abbrechen, und der Client braucht einen Timeout. Nur beim synchronen Prozeduraufruf im selben Ablauf gibt es keinen Teilausfall. Auch hier bestimmt also die Beauftragungstechnologie das Fehlerbild, nicht das Muster. Zudem lässt sich die Absicherung auch bei unzuverlässiger Kommunikation in einer Kommunikationsschicht kapseln, etwa durch Wiederholungen idempotenter Aufträge, Bestätigungen oder Transaktionen, sodass das Muster oder dessen Ausprägung nicht zwingend involviert werden muss. Ganz verbergen lässt sich ein Ausfall zwar nicht; was nicht abgesichert werden kann, erscheint dann aber wie bei einem Prozeduraufruf als Fehler.

Client-Server ist damit weder ein Architektur- noch ein Softwaremuster im engeren Sinne, sondern ein allgemeines Beziehungsmuster, das auf jeder Architekturebene vorkommt. Seine Einordnung als Architekturmuster verdankt es allein der Architekturebene, auf der es am häufigsten implementiert und dadurch sichtbar wird.

## Fazit

Die Beispiele zeigen, dass die Schwierigkeit weniger im Muster selbst liegt als in der Art, wie es betrachtet und umgesetzt wird. Zwei Dinge werden dabei typischerweise vermischt:

1. **Abstraktionsebenen**: Client und Server sind Rollen in einer bestimmten Beziehung auf einer bestimmten Ebene. Bei X11 ist die Anwendung aus Sicht des Benutzers der Dienstleister, im Verhältnis zum Darstellungsdienst aber Client – und nur auf diese Ebene beziehen sich die Namen. Bei Perforce ist das Kommandozeilen-Tool bezogen auf den Versionierungsdienst Client, bezogen auf die lokalen Dateisystemoperationen dagegen Auftragnehmer des Servers. Die Implementierung verstärkt diese Vermischung, weil gerade die Protokolle der tieferen Ebene über das Netzwerk gehen und damit als Architekturgrenze sichtbar werden.

2. **Ein wörtliches Verständnis von Präsentation**: Nach dem Vorbild des Web-Browsers wird Präsentation mit der Darstellung für einen Menschen gleichgesetzt. Abstrakt bedeutet Präsentation aber, eine Funktionalität bzw. ein Modell in einer bestimmten Zielumgebung für einen Verwender nutzbar zu machen. Diese Umgebung kann ein Mensch sein oder eine Programmierumgebung wie bei der Client-Library oder beim X-Client. Bei X11 gilt das auf beiden Ebenen: Auf der unteren Ebene macht die Anwendung als X-Client den generischen Darstellungsdienst des X-Servers in ihrer Programmierumgebung nutzbar. Auf der oberen Ebene ist dagegen der X-Server der Adapter: Er macht die Domäne der Anwendung für den Benutzer nutzbar und gibt dessen Interaktionen als Ereignisse an die Anwendung weiter, während die Anwendung den Zustand der Anzeige vollständig bestimmt – ein Thin-Client wie der Web-Browser, mit der Darstellung als generischem Zustandsmodell. Die Präsentation liegt also auch bei X11 beim Client, nur eben beim Client der oberen Ebene. Die scheinbare Umkehr entsteht nur, wenn man beide Ebenen in eine Beziehung zusammenzieht.

Löst man beides auf, bleibt das oben beschriebene Muster aus Beauftragung und Adaption auf einer Ebene. Damit lassen sich auch die offenen Fragen beantworten:

- Die Client-Library ist ein Client im Sinne des Musters, denn sie macht die Funktionalität des Servers in einer technischen Umgebung nutzbar. Sie ist damit zugleich ein Adapter.
- X11 ist ein Client-Server-Muster, genauer eine Komposition zweier solcher Beziehungen mit umgekehrten Rollen des X-Servers.
- Die Kontrolle, die gerne mit einem Thin-Client verbunden wird, ist in Wahrheit nur die Bestimmung des Adaptionszustands; genau darin unterscheiden sich *Thin* und *Fat*. Eine echte Kontrolle über die Aktionen durch den Server gehört nicht zum Muster; sie erfordert eine Umkehr der Rollen und damit einen Ebenenwechsel.
- Die Kopplung des Clients an das Ressourcenmodell des Servers hängt nicht an *Thin* oder *Fat*, sondern allein daran, ob sein Beauftragungsmodell, direkt oder über das Zustandsmodell, demselben Zweck dient wie das Ressourcenmodell des Servers.
- Client-Server ist kein Architekturmuster im engeren Sinne. Netzwerk und Ausfallverhalten sind Eigenschaften der Beauftragungstechnologie; das Muster selbst kommt auf jeder Architekturebene vor.

Gerade bei Mustern, die als Architekturmuster gelten, fliesst also eine ganze Vielfalt von Aspekten und Interpretationsmöglichkeiten ein, da es sich typischerweise um umsetzungsspezifische Kombinationen aus fundamentaleren, implementierungsunabhängigen Mustern handelt. Beim Client-Server-Muster sind das vor allem die Beauftragung und die Adaption, verbunden mit einer Entkopplung über ein Protokoll. Genau fassen lässt sich ein solches Muster deshalb nur, wenn man angibt, auf welcher Ebene und in welcher Interpretation es gemeint ist.

Je genauer man ein Architekturmuster betrachtet, allgemeine oder plakative Beschreibungen seiner Eigenschaften hinterfragt und sie zu konkretisieren versucht, um eine präzise Beschreibung zu erhalten, desto komplexer wird die Sicht auf das Muster – auch wenn sein Kern dabei, wie hier, einfacher wird. Um Widersprüche zwischen verschiedenen Interpretationen und der Musterdefinition zu vermeiden, müssen die Eigenschaften als Ausprägungen unabhängiger Dimensionen identifiziert werden. Schlägt man auch nur eine Ausprägung einer Dimension dem Muster selbst zu, etwa die Darstellung für einen Menschen oder das Netzwerk als Beauftragungstechnologie, geraten die verschiedenen Interpretationen des Musters zwangsläufig in Widerspruch zueinander, hier etwa mit der Client-Library oder mit `gen_server`. Aus vermeintlich einfachen und offensichtlichen Mustern werden so teilweise komplexe Gebilde, die einen ganz neuen Möglichkeitsraum beschreiben – einen Raum, den zu erkunden sich lohnen kann.


## Glossar

**Adaption.** Nutzbarmachung der Funktionalität eines Servers für einen Verwender in einer Zielumgebung, etwa für einen Menschen oder in einer Programmierumgebung (vgl. Dimension „Zielumgebung der Adaption“). Abstrakt verstanden entspricht sie der Präsentation.

**Adaptionszustand.** Zustand, den ein Client als Adapter für die Nutzung des Servers führt, z. B. eine angezeigte Seite, ein lokales Modell oder ein Cache. Auch ein leerer Zustand ist eine Ausprägung.

**Anwendungsmodell.** Modell, in dem der Adapter die Funktionalität des Servers seinem Verwender in der Zielumgebung anbietet, z. B. die Benutzeroberfläche beim Web-Browser, Operationen und Datenstrukturen bei einer Client-Library oder Widgets bei einem Toolkit. Ohne Zustandsmodell wird es direkt aus dem Beauftragungsmodell abgebildet (einfache Client-Library), bei einem generischen Zustandsmodell generisch aus diesem (Web-Browser: HTML auf die Benutzeroberfläche). Andernfalls ist es selbst Teil des Zustandsmodells, das dann auch die Abbildung auf die Elemente des Beauftragungsmodells enthält (Toolkit: Widgets auf Fenster des X-Servers; Single-Page-Application). Es betrifft die Beziehung zwischen Verwender und Adapter, nicht die zwischen Adapter und Server.

**Ausprägung.** Konkreter Wert einer Dimension. Eigenschaften, die dem Client-Server-Muster üblicherweise zugeschrieben werden, sind Ausprägungen und keine Bestandteile des Musters.

**Beauftragungsbeziehung.** Beziehung, in der eine Einheit (Client) eine andere (Server) mit der Ausführung einer Funktionalität beauftragt. Grundlage des Client-Server-Musters.

**Beauftragungsmodell.** Modell, über das der Client den Server beauftragt. Es existiert immer, auch ohne Zustandsmodell, und bestimmt allein die Kopplung des Clients an das Ressourcenmodell des Servers. Es orientiert sich am Ressourcenmodell, wenn es demselben Zweck dient, unabhängig vom Grad der Abstraktion.

**Beauftragungstechnologie.** Technischer Mechanismus, über den beauftragt wird: Prozeduraufruf, Kanal zwischen Threads, Interprozesskommunikation oder Netzwerk. Aus ihr ergeben sich die Anforderungen an den Umgang mit Ausfällen.

**Bedeutungsebene.** Ebene, auf der eine Beziehung abstrakt betrachtet wird, unabhängig von ihrer Implementierung. Auf ihr kann Client-Server ein reines Beziehungsmuster sein.

**Bestimmung des Adaptionszustands.** Frage, wer den Zustand des Adapters bestimmt: vollständig der Server (*Thin*) bis weitgehend der Client (*Fat*), jeweils als Reaktion auf die Interaktion des Verwenders. Sie ist keine Kontrolle, denn die Aktionen gehen in jedem Fall vom Client aus.

**Client.** Rolle in einer Beauftragungsbeziehung: nimmt eine Funktionalität in Anspruch und macht sie durch Adaption in seiner Umgebung für seinen Verwender nutzbar. Die Aktionen gehen immer vom Client aus.

**Client-Server-Muster.** Beauftragungsbeziehung auf einer Ebene, in der ein Server eine Funktionalität über ein Protokoll bereitstellt und ein Client sie durch Adaption in seiner Umgebung nutzbar macht. Im Kern ein Adapter auf eine Einheit mit Hoheit über ihre Daten.

**Darstellungsmodell.** Generisches Modell, das der Darstellung dient, z. B. HTML oder Dynpro als Zustandsmodell, beim X-Server je nach Ebene als Ressourcen- oder Zustandsmodell.

**Datenhoheit.** Hoheit einer Einheit über ihre Daten bzw. die von ihr angebotene Ressource. Sie folgt bereits aus der Kapselung.

**Dimension.** Unabhängige Achse, entlang der sich Ausprägungen des Musters unterscheiden, z. B. Zielumgebung, Bestimmung des Adaptionszustands, Zustands- und Beauftragungsmodell oder Beauftragungstechnologie.

**Ebene.** Abstraktionsebene, auf der eine Client-Server-Beziehung betrachtet wird; bei Kompositionen wie Perforce oder X11 gibt es eine obere und eine untere Ebene. Davon zu unterscheiden ist die **Architekturebene** (Systemarchitektur bis Objekt, siehe [README](README.md)), auf der das Muster implementiert wird; es kann auf jeder Architekturebene vorkommen.

**Fat.** Ausprägung, bei der der Client seinen Adaptionszustand weitgehend selbst bestimmt. Die dafür nötige Logik beim Client ist Folge, nicht Kriterium.

**Komposition.** Zusammensetzung mehrerer Client-Server-Beziehungen auf verschiedenen Ebenen, oft mit umgekehrten Rollen, z. B. bei Perforce oder X11.

**Kontrolle.** Steuerung des Ablaufs durch Beauftragung. Sie gehört nicht zum Muster und ist für den Server nur durch eine Rollenumkehr auf einer anderen Ebene möglich.

**Kopplung (an das Ressourcenmodell des Servers).** Abhängigkeit des Clients vom Ressourcenmodell des Servers. Sie ist eng, wenn sich das Beauftragungsmodell am Ressourcenmodell orientiert, und lose, wenn es sich ausschliesslich am Zustandsmodell orientiert. Sie ist immer einseitig und unabhängig von *Thin* oder *Fat*. Sie ist relativ zum Server: Dasselbe Beauftragungs- oder Zustandsmodell kann dem Zweck seines Ressourcenmodells dienen oder einem anderen. Standardisierung entkoppelt nur von der konkreten Umsetzung des Servers.

**Protokoll.** Schnittstelle im weiteren Sinne: regelt formal und inhaltlich, wie zwei Entitäten interagieren, einschliesslich der Regeln für Zusammenwirken und Kombination von Operationen. Auch ein Prozeduraufruf folgt einem Protokoll.

**Ressourcenmodell.** Modell der Ressource, über die der Server die Hoheit hat, z. B. Domäne und Daten, Versionen oder Darstellung. Es liegt hinter der Schnittstelle und ist dort über das Beauftragungsmodell zugänglich, als abstrahierte Repräsentation oder nur als Projektion.

**Rollenumkehr.** Wechsel der Rollen von Client und Server auf einer anderen Ebene, z. B. wenn der Server den Client mit lokalen Operationen beauftragt. Sie bedeutet immer einen Ebenenwechsel.

**Server.** Rolle in einer Beauftragungsbeziehung: stellt eine Funktionalität über ein Protokoll bereit und hat die Hoheit über die angebotene Ressource.

**Thin.** Ausprägung, bei der der Server den Adaptionszustand des Clients mit jeder Antwort vollständig vorgibt; im Grenzfall führt der Client gar keinen eigenen. *Thin* schliesst eine enge Kopplung an das Ressourcenmodell des Servers nicht aus.

**Verwender.** Mensch oder Code, der in der Zielumgebung mit dem Adapter interagiert und ihn damit beauftragt. Verwender, Adapter und Server bilden eine Kette von Beauftragungen in einer Richtung; Kontrolle durch den Server erfordert eine Beauftragung entgegen dieser Richtung (Rollenumkehr).

**Zustandsmodell.** Modell, in dem der Client seinen Adaptionszustand führt. Es muss nicht mit dem Beauftragungsmodell übereinstimmen und kann fehlen. Es kann das Anwendungsmodell enthalten (siehe dort).

**Zweck (eines Modells).** Wozu ein Modell dient, z. B. Verkauf, Darstellung, Veröffentlichung oder Ablage. Dient das Beauftragungsmodell, direkt oder über das Zustandsmodell, demselben Zweck wie das Ressourcenmodell des Servers, ist die Kopplung eng, unabhängig von Abstraktion oder Standardisierung.

## Referenzen

Die aktuelle Version dieses Dokuments findet sich unter [https://github.com/mandelsoft/documents/blob/main/swarch/german/clientserver.md](https://github.com/mandelsoft/documents/blob/main/swarch/german/clientserver.md).

### Literatur

- E. Gamma, R. Helm, R. Johnson, J. Vlissides: *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994 (Adapter- und Strategy-Muster)
- J. Waldo, G. Wyant, A. Wollrath, S. Kendall: *A Note on Distributed Computing*, Sun Microsystems Laboratories, SMLI TR-94-29, 1994
- R. T. Fielding: [Architectural Styles and the Design of Network-based Software Architectures](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm), Dissertation, University of California, Irvine, 2000 (REST)

### Erwähnte Technologien und Produkte

- [Gemini](https://gemini.google.com/)
- [Perforce P4](https://www.perforce.com/products/p4) (früher Helix Core) und [Git](https://git-scm.com/)
- [X Window System](https://de.wikipedia.org/wiki/X_Window_System), [X.Org](https://www.x.org/) und die [X11-Protokollspezifikation](https://xorg.freedesktop.org/archive/X11R7.7/doc/xproto/x11protocol.html)
- Erlang/OTP: [`gen_server`](https://www.erlang.org/doc/apps/stdlib/gen_server.html)
- Go: [Effective Go – Share by communicating](https://go.dev/doc/effective_go#sharing) und [Share Memory By Communicating](https://go.dev/blog/codelab-share)
- WHATWG: [HTML Living Standard](https://html.spec.whatwg.org/) und [DOM Living Standard](https://dom.spec.whatwg.org/); IETF: [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [Single-Page-Application](https://developer.mozilla.org/en-US/docs/Glossary/SPA) (MDN)
- Feed-Formate: [RSS 2.0](https://www.rssboard.org/rss-specification) und [Atom (RFC 4287)](https://www.rfc-editor.org/rfc/rfc4287)
- [SAP R/3 bzw. SAP ERP](https://de.wikipedia.org/wiki/SAP_ERP), [Dynpro](https://de.wikipedia.org/wiki/Dynpro) und [SAP GUI](https://help.sap.com/docs/sap_gui_for_windows)
- Libraries für Container-Images: [go-containerregistry](https://github.com/google/go-containerregistry), [oras-go](https://github.com/oras-project/oras-go) ([ORAS](https://oras.land/)) und [containers/image](https://github.com/containers/image); Protokoll: [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec)
