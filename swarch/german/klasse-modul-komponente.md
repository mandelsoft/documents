# Konversation mit Claude zum Unterschied zwischen Klasse, Modul und Komponente

> > was ist laut Parnas der Hauptzweck von Modulen?
>
> Nach David Parnas ist der Hauptzweck von Modulen das Geheimnisprinzip (Information Hiding): Jedes Modul verbirgt eine Entwurfsentscheidung, die schwierig ist oder sich wahrscheinlich ändern wird, vor den anderen Modulen. Nach außen zeigt es nur eine Schnittstelle, die möglichst wenig über das Innenleben verrät.
>
> Das bringt vor allem drei Vorteile:
>
> - Änderbarkeit: Ändert sich eine Entscheidung (z. B. eine Datenstruktur), muss idealerweise nur ein Modul angepasst werden.
> - Verständlichkeit: Man kann ein Modul verstehen, ohne die Interna der anderen zu kennen.
> - Unabhängige Entwicklung: Teams können parallel arbeiten, sobald die Schnittstellen feststehen.
>
> In seinem Aufsatz On the Criteria To Be Used in Decomposing Systems into Modules (1972) wendet sich Parnas damit gegen eine Zerlegung nach den Verarbeitungsschritten eines Programms (wie in einem Flussdiagramm). Stattdessen soll man entlang der verborgenen Entwurfsentscheidungen zerlegen.
>
> Merksatz für eine Prüfung: Der Hauptzweck von Modulen ist, änderungsanfällige Entwurfsentscheidungen hinter stabilen Schnittstellen zu verbergen.
>
> > wie passt das zum Begriff der Komponente?
>
> Der Komponentenbegriff baut auf Parnas' Geheimnisprinzip auf und stellt zusätzliche Anforderungen. Die bekannteste Definition stammt von Clemens Szyperski: Eine Komponente ist eine Kompositionseinheit mit vertraglich spezifizierten Schnittstellen und ausschließlich expliziten Kontextabhängigkeiten. Sie kann unabhängig ausgeliefert (deployt) und von Dritten mit anderen Komponenten zusammengesetzt werden.
>
> Aspekt	Modul (nach Parnas)	Komponente (nach Szyperski)
> Hauptziel	Entwurfsentscheidungen verbergen	Wiederverwendung durch Komposition
> Schnittstelle	verrät möglichst wenig über das Innere	zusätzlich vertraglich spezifiziert
> Abhängigkeiten	sollen gering sein	benötigte Schnittstellen und Umgebung sind explizit angegeben
> Zeitpunkt	vor allem Entwurf und Entwicklung	auch Auslieferung und Betrieb
> Wer setzt zusammen?	meist das eigene Projekt	auch Dritte, die das Innere nicht kennen

> Der Zusammenhang: Weil Dritte eine Komponente nur über ihre Schnittstellen nutzen sollen, ist das Geheimnisprinzip eine Voraussetzung. So lässt sie sich auch gegen eine andere austauschen, die denselben Vertrag erfüllt.
> 
> Der Unterschied: Nicht jedes Modul ist eine Komponente. Ein Modul kann Parnas' Kriterium perfekt erfüllen und trotzdem stillschweigend eine bestimmte Umgebung voraussetzen oder nur zusammen mit dem Gesamtsystem auslieferbar sein. Eine Komponente muss neben den angebotenen auch die benötigten Schnittstellen offenlegen.
>

Nicht Teil der Diskussion:
- Auch eine Komponente (in einem System) kann so speziell sein, dass sie nur in einem bestimmten Systemkontext sinnvoll verwendbar ist.
- Auch in diversen Modulsystemen sind Abhängigkeiten beschrieben, natürlich auch explizit in technischen Modulen. Sie sind wichtig, um ihre Komposition planen und bewerten zu können. Sie zur Definition des Begriffs einfach wegzulassen und das als prinzipiellen Unterschied zu verwenden, halte ich nicht für zulässig oder wenigstens für unfair.

>Merksatz: Eine Komponente ist ein Modul im Sinne des Geheimnisprinzips, das zusätzlich unabhängig auslieferbar und durch Dritte komponierbar ist.
>
> Der Begriff wird allerdings nicht einheitlich verwendet. Falls deine Vorlesung eine eigene Definition hat, solltest du dich an diese halten.
>

Das Folgende hatte ich zwar nicht angenommen, aber schauen wir mal:

> > Kann eine Klasse als Modul angesehen werden?
>
> Ja, eine Klasse kann ein Modul im Sinne von Parnas sein, sie ist es aber nicht automatisch.
> 
> Was dafür spricht: Eine Klasse bietet die passenden Mittel. Sie hat eine öffentliche Schnittstelle und kann Datenstrukturen und Algorithmen als private kapseln. Verbirgt eine Klasse Warteschlange zum Beispiel, ob intern ein Array oder eine verkettete Liste verwendet wird, erfüllt sie das Geheimnisprinzip.
> 
> Wann es nicht passt:
>
> Kein echtes Geheimnis: Die Klasse hat öffentliche Attribute oder reicht über Getter und Setter ihre interne Struktur einfach durch.

Naja, Schnittstelle ist Schnittstelle. Wie grob oder fein sie ist, ist keine Frage der Ebene oder des Umsetzungskontexts.

> Geheimnis auf mehrere Klassen verteilt: Müssen bei einer Änderung mehrere eng verflochtene Klassen gemeinsam angepasst werden, bildet eher die Gruppe (z. B. ein Paket) das Modul.
> Mehrere Geheimnisse in einer Klasse: Eine überladene Klasse, die viele unabhängige Entwurfsentscheidungen bündelt, ist schlecht modularisiert.

Schön, aber ist das dann ein gutes Design? Shit happens.

> Parnas' Begriff ist also nicht an ein Sprachkonstrukt gebunden. Er versteht ein Modul vor allem als Zuständigkeit bzw. Arbeitspaket. Das kann eine Funktionsgruppe, eine Klasse, ein Paket oder ein ganzes Subsystem sein.
>
> Und als Komponente? Eine einzelne Klasse ist meist keine Komponente im Sinne Szyperskis, weil ihre benötigten Abhängigkeiten oft nicht explizit sind (etwa wenn sie intern mit new konkrete andere Klassen erzeugt) und sie selten einzeln ausgeliefert wird. Eine Komponente besteht typischerweise aus mehreren Klassen.
>

So etwas habe ich auch bei Komponenten. Während der Verwendung anderer Komponenten werden dort häufig (oder auch gerade) Objekte in der entsprechenden Domäne angesprochen oder erzeugt (das ist gerade die Idee hinter dem REST-Prinzip). Der Punkt "Abhängigkeiten" ist schon weiter oben behandelt.

Machen wir mal mit der Vererbung weiter:

> > wie passt da die Vererbung rein?
>
> Vererbung steht in einem Spannungsverhältnis zum Geheimnisprinzip: Eine Unterklasse hängt oft nicht nur von der Schnittstelle der Oberklasse ab, sondern auch von deren Innenleben. Man sagt deshalb, Vererbung durchbricht die Kapselung.
>
> Das Problem der fragilen Basisklasse (Java-artiger Pseudocode):
>
> ```java
> class Liste {
> void add(E e)       { /* ... */ }
> void addAll(List es) { for (E e : es) add(e); }
> }
> 
> class ZaehlendeListe extends Liste {
> int anzahl = 0;
> @Override void add(E e)       { anzahl++; super.add(e); }
> @Override void addAll(List es) { anzahl += es.size(); super.addAll(es); }
> }
> ```
>
> `addAll` zählt hier doppelt, weil die Oberklasse intern add aufruft. Ändert sie dieses Detail, ändert sich das Verhalten der Unterklasse. Eine eigentlich verborgene Entwurfsentscheidung ist also nicht mehr verborgen.
>
>Folgen für den Modulbegriff:
>
> Eine Klasse hat damit zwei Schnittstellen: eine für Benutzer (public) und eine für Erben (zusätzlich protected sowie das Überschreibverhalten).
> Nutzt eine Unterklasse Interna der Oberklasse, bilden beide eher gemeinsam ein Modul.
>
> Wie man es entschärft:
>
> Komposition statt Vererbung: ZaehlendeListe hält eine Liste als privates Attribut und delegiert an sie. Dann zählt nur deren Schnittstelle.
> Liskovsches Substitutionsprinzip: Unterklassen müssen den Vertrag der Oberklasse einhalten.
> Vererbung bewusst entwerfen: das Überschreibverhalten dokumentieren oder die Vererbung verbieten (final).
> Von Schnittstellen erben: Ein interface ohne Implementierung legt keine Interna offen.
>
> Vererbung kann das Geheimnisprinzip aber auch unterstützen: Wer nur gegen den abstrakten Obertyp programmiert, weiß nicht, welche konkrete Unterklasse dahintersteckt (Polymorphie). Diese Wahl ist dann das verborgene Geheimnis.
>
> Merksatz: Schnittstellenvererbung hilft beim Verbergen, Implementierungsvererbung gefährdet es.
>
> >Vererbung kann aber das Verhalten der Oberklasse oder besser der Instanzen der Oberklasse nicht ändern. Eine abgeleitete Klasse kann auch nicht auf Interna der Oberklasse zugreifen, sondern nur auf die dafür freigegebene Schnittstelle. Diese ist sicherlich umfangreicher als die öffentliche Schnittstelle. Aber das ändert ja nichts am prinzipiellen Geheimnisprinzip. Die Typbeziehung ist dann eine ganz andere Dimension, die auch über Interfaces (Java/Go) durch unterschiedliche Klassen erreicht werden kann.
>
> Dem stimme ich größtenteils zu, mit einer Einschränkung.
>
> Richtig ist: Eine Unterklasse ändert weder die Oberklasse noch das Verhalten ihrer direkten Instanzen, und auf private Elemente kann sie nicht zugreifen. Die protected-Schnittstelle ist einfach eine zweite, umfangreichere Schnittstelle. Auch hinter ihr kann man Geheimnisse verbergen. "Vererbung durchbricht die Kapselung" war so pauschal zu stark formuliert.
>
> Die Einschränkung: Eine Abhängigkeit von Interna kann auch ohne Zugriff entstehen. Im Beispiel benutzt `ZaehlendeListe` nur freigegebene Methoden. Ob sie richtig zählt, hängt trotzdem davon ab, ob `addAll` intern add aufruft. Durch das Überschreiben wird dieser Selbstaufruf beobachtbar: Für Instanzen der Unterklasse läuft der geerbte Code der Oberklasse in die neue Methode.
> 
> Das Geheimnisprinzip bleibt als Prinzip also gültig, aber die Schnittstelle zu den Erben muss mehr festlegen als Signaturen:
>
> Entweder wird der Selbstaufruf Teil des Vertrags. Dann ist er kein Geheimnis mehr und darf nicht beliebig geändert werden.
> Oder er bleibt unspezifiziert. Dann darf sich keine Unterklasse darauf verlassen, was sich beim Überschreiben schwer sicherstellen lässt.
> Oder die Oberklasse verhindert die Abhängigkeit, etwa indem addAll eine private Hilfsmethode statt der überschreibbaren add aufruft.
>
> Zur Typbeziehung: Einverstanden, Subtyping und Wiederverwendung von Implementierung sind zwei verschiedene Dimensionen. Java koppelt sie bei extends und bietet mit implements die reine Typbeziehung. Go trennt noch deutlicher: Interfaces werden strukturell erfüllt, und Klassenvererbung gibt es nicht, nur Einbettung (Embedding). Dabei ruft eine Methode des eingebetteten Typs nie eine gleichnamige Methode des äußeren Typs auf, sodass das gezeigte Problem dort nicht auf diesem Weg entsteht.
>
> Präziser formuliert: Vererbung hebt das Geheimnisprinzip nicht auf, macht es aber anspruchsvoller, die Schnittstelle vollständig zu spezifizieren, sobald überschreibbare Methoden intern aufgerufen werden.
>
> > Die Einschränkung kann ich nicht akzeptieren. Dabei geht es generell um die Einhaltung eines Benutzungs-Kontrakts, wenn ich den nicht einhalte, ist das ein Fehler. Und das trifft genauso auf ein reguläres Modul zu, das mehrere Operationen, Klassen anbietet. Und abgesehen davon kann ein Modul auch Klassen (auch zur Vererbung) anbieten.
>
> Im Prinzipiellen hast du recht. Verlässt sich `ZaehlendeListe` darauf, dass addAll intern `add` aufruft, ohne dass der Vertrag das zusichert, dann ist die Unterklasse fehlerhaft. Das ist dasselbe wie bei einem Aufrufer, der sich bei einem gewöhnlichen Modul auf eine nicht zugesicherte Reihenfolge oder ein zufälliges Verhalten verlässt. Das Geheimnisprinzip ist damit nicht verletzt, sondern der Benutzungsvertrag.
>
> Auch der Mechanismus ist nicht auf Vererbung beschränkt. Callbacks oder übergebene Objekte (etwa beim Observer-Muster) führen ebenfalls dazu, dass ein Modul fremden Code aufruft. Dann muss der Vertrag regeln, wann das geschieht und was dieser Code tun darf.

Besser hätte ich es auch nicht sagen können.

>
> Und ein Modul kann natürlich Klassen zur Vererbung anbieten. Deren Erben-Schnittstelle samt Vertrag gehört dann zur Modulschnittstelle, alles Übrige bleibt Geheimnis.
>
> Von meiner Einschränkung bleibt damit nur eine praktische Beobachtung, kein prinzipieller Einwand: Bei Vererbung wird der Vertrag leicht unvollständig formuliert. Ohne Zusicherung zum Selbstaufruf kann man beim Überschreiben von add und addAll nicht korrekt mitzählen. Wer das ermöglichen will, muss es spezifizieren. Joshua Bloch rät deshalb in Effective Java, Klassen entweder für Vererbung zu entwerfen und zu dokumentieren oder sie zu verbieten.
> 

Ich gebe gerne zu, dass bei Klassen die Kopplung sicher enger ist. Aber auch zwischen Modulen kann es unterschiedliche Kopplungsgrade geben.

> Zusammengefasst:
>
> Ein Modul verbirgt Entwurfsentscheidungen hinter einer Schnittstelle mit Vertrag.
> Es kann dabei Operationen, Klassen und auch vererbbare Klassen anbieten.
> Benutzer und Erben dürfen sich nur auf den Vertrag verlassen.
> Vererbung ändert daran nichts, sie erweitert nur das, was der Vertrag regeln muss.
>
> > Also kann man im Prinzip eine Klasse auch als Modul ansehen. Mangelnde Spezifikation ist ja generell ein Problem. Und gerade bei Klassen ist eine genaue Spezifikation zur korrekten Verwendung erforderlich

Ich würde jetzt nicht unbedingt so weit gehen, den Komponentenbegriff bis auf diesen Detaillierungsgrad runterzubrechen, aber nun, er würde trotzdem passen.

>
> Ja, eine Klasse kann im Prinzip als Modul angesehen werden, wenn sie eine Entwurfsentscheidung hinter einer spezifizierten Schnittstelle verbirgt. Und mangelnde Spezifikation ist ein allgemeines Problem jeder Modularisierung: Ohne sie weiß der Benutzer nicht, worauf er sich verlassen darf, und liest es dann doch aus der Implementierung ab.
>
> Bei Klassen ist eine genaue Spezifikation besonders wichtig, weil Signaturen vieles offenlassen:
>
> Zustand: Operationen wirken über den Objektzustand zusammen. Welche Aufrufreihenfolgen sind erlaubt?
> Verträge: Welche Vorbedingungen, Nachbedingungen und Klasseninvarianten gelten (Design by Contract nach Bertrand Meyer)?
> Identität und Aliasing: Darf ein übergebenes oder zurückgegebenes Objekt später verändert werden?
> Vererbung: Was darf überschrieben werden, und welche Selbstaufrufe sind zugesichert? Unterklassen dürfen Vorbedingungen nicht verschärfen und Nachbedingungen nicht abschwächen, und sie müssen die Invarianten erhalten.
> Nebenläufigkeit: Dürfen mehrere Threads dasselbe Objekt benutzen?

> Die Spezifikation sollte dabei abstrakt formuliert sein, also das Verhalten beschreiben, ohne die interne Darstellung preiszugeben. Eine Warteschlange wird etwa als Folge von Elementen beschrieben, nicht als Array mit Indizes. So bleibt die Implementierung austauschbar. Hier schließt sich der Kreis zu den abstrakten Datentypen: Eine gut spezifizierte Klasse ist die Implementierung eines solchen Typs und damit ein Modul ganz im Sinne von Parnas.
>

Doch zurück zur Komponente:

> > Und nun zur Komponente vs. Modul. Die Prinzipien wie Separation of Concern und Decoupling sind ja gemeinsame Eigenschaften. Auch die Wiederverwendbarkeit findet sich auf beiden Ebenen. Man kann also höchstens die separate Deploybarkeit als Unterschied anführen. Aber auch das ist ja lediglich eine Frage des zugrundeliegenden Verwendungsmodells. Komponenten wie Module werden in ihrem Kontext bzw. auf ihrer Ebene zur Verwendung instanziiert. Lediglich der Mechanismus, wie sie verwendet werden, ist unterschiedlich. Aber das ist ein Implementierungsdetail
>
> Bei den Entwurfsprinzipien stimme ich zu, beim Schluss nur teilweise. Separation of Concerns, lose Kopplung, Geheimnisprinzip und Wiederverwendbarkeit gelten auf beiden Ebenen. Aus logischer Sicht kann man eine Komponente als Modul mit besonderem Verwendungsmodell betrachten.
>
> Dieses Verwendungsmodell halte ich aber nicht für ein bloßes Implementierungsdetail, weil es Anforderungen an Entwurf und Spezifikation stellt:
>
> - Fremde Komposition: Wer zusammensetzt, kann den Quellcode meist nicht ändern. Auch die benötigten Schnittstellen müssen daher explizit und von außen bindbar sein.
> - Unabhängige Evolution: Komponenten werden getrennt versioniert und ausgetauscht. Kompatibilität muss gelten, ohne dass alles gemeinsam übersetzt und getestet wird.
> - Bindezeitpunkt: Wird erst beim Deployment oder zur Laufzeit gebunden, werden Fehlerbehandlung, Verfügbarkeit und gegebenenfalls Verteilung Teil des Vertrags.
> 
> Ob ein Aufruf technisch lokal oder über REST läuft, kann man oft verbergen. Dass die andere Seite fehlen, ausfallen oder in einer anderen Version vorliegen kann, dagegen nicht ohne Weiteres.
> 
> Allerdings können auch Module all das erfüllen, etwa eine Bibliothek, die Dritte nur über ihre Schnittstelle nutzen. Die Grenze ist also eher graduell.
>
> Beim Instanziieren wäre ich vorsichtig: Parnas' Modul ist zunächst eine Einheit des Entwurfs und muss nicht instanziierbar sein. Auch beim Komponentenbegriff gehen die Auffassungen auseinander. Szyperski sieht die Komponente als zustandslose Auslieferungseinheit, in UML oder bei SOFA und Fractal spricht man dagegen von Komponenteninstanzen.
>
> Eine vertretbare Position wäre: Modul und Komponente beruhen auf denselben Entwurfsprinzipien. Die Komponente ist ein Modul, dessen Schnittstellen und Kontextabhängigkeiten so vollständig festgelegt sind, dass es in einem bestimmten Komponentenmodell unabhängig ausgeliefert und gebunden werden kann. Der Unterschied liegt nicht im Prinzip der Modularisierung, sondern darin, wer wann bindet und was dafür zugesichert sein muss.
>
> > Ok, wenn man Modul nur als gedankliches Modell ansieht, stimme ich zu. Für ein Modul als Software-Einheit gelten deine 3 Punkte aber sowohl für Module als auch Komponenten:
> >
> > Die Wiederverwendung von Modulen erfolgt typischerweise nicht nach Inspektion des Codes. Oder sollte es nicht, denn dadurch würde ja direkt das Geheimnisprinzip verletzt. Ich darf also auf beiden Ebenen die Einsicht in den Code nicht als Kriterium verwenden.
> >
> > Unabhängigkeit der Entwicklung war Teil des Kernkonzepts von Modulen. Sie gilt aber umso mehr für Komponenten, da es sich um gröbere Elemente handelt, deren Wiederverwendung auch erst auf einer höheren Ebene und damit zu einem potenziell späteren Zeitpunkt erfolgt (Deploy-Time vs. Compile-Time).
>
> Beim Maßstab stimme ich zu: Auch ein Modul als Software-Einheit soll allein anhand seiner Spezifikation benutzt werden, und unabhängige Entwicklung gehört seit Parnas zum Kern. Einsicht in den Code und getrennte Entwicklung taugen also nicht als Unterscheidungsmerkmale.
> 
> Zwischen soll und muss sehe ich bei Software-Einheiten aber noch einen Rest:
>
> Benötigte Schnittstellen: Ein Modul kann das Geheimnisprinzip erfüllen und trotzdem ein bestimmtes anderes Modul fest importieren. Wer es wiederverwendet, muss genau dieses mitnehmen. Bei einer Komponente nach Szyperski sind die Abhängigkeiten explizit, und gebunden wird von außen. Ein Modul kann so entworfen sein (z. B. Functoren in ML), die Komponente muss es.

Das ist im Prinzip ein Punkt: Ein Modul kann entweder feste Abhängigkeiten definieren (z. B. auch Go-Module) oder eine Anbindung über Interfaces verwenden.
Aber selbst dann kann ich bei der Auflösung andere Module unterschieben, solange sie die gleiche Schnittstelle bereitstellen. Das ist also eigentlich eine Eigenschaft des
Bindens (in OSGi habe ich z. B. Paketabhängigkeiten, mache aber keine Annahme darüber, wer dieses Paket bereitstellt). Ich lege dadurch also eigentlich nur verwendete globale Namen fest. Was das alles bedeutet hängt also wieder an der Einbettung.

> Bindezeitpunkt: Wird zur Compile-Zeit gebunden, deckt der gemeinsame Build manche Unverträglichkeiten auf, etwa falsche Signaturen. Bei Bindung zur Deploy- oder Laufzeit muss das Komponentenmodell dafür eigene Prüfungen vorsehen. Verhaltensfehler findet der Compiler allerdings in beiden Fällen meist nicht, die Spezifikation braucht es also immer.
>
> Das sind keine neuen Prinzipien, sondern strengere Anforderungen an dieselben Prinzipien. Erfüllt eine Modul-Software-Einheit sie ebenfalls und passt sie in ein Verwendungsmodell mit später Bindung, dann sehe ich keinen Grund, sie nicht Komponente zu nennen.
>
> Als Fazit unserer Diskussion:
>
> Eine Komponente ist ein Modul. Was sie auszeichnet, ist das Verwendungsmodell: Es legt fest, in welcher Form sie ausgeliefert, wann und wie sie gebunden und instanziiert wird, und verlangt, dass alles dafür Nötige an der Schnittstelle spezifiziert ist.
>
> Das deckt sich mit deinem Argument vom Verwendungsmodell. Offen ist nur, ob man dessen Mechanismus "Implementierungsdetail" nennt. Für das Modularisierungsprinzip ist er das, für denjenigen, der eine konkrete Komponente entwirft, ist er eine verbindliche Randbedingung.
>
> > Auch die Bindung kann erst zur Laufzeit erfolgen, z. B. bei OSGi-Bundles. Das Aufdecken von formalen Inkompatibilitäten ist eine Frage des Bindezeitpunkts und keine Eigenschaft des Begriffs. Neben formalen Inkompatibilitäten gibt es ja auch noch Fehler bei der Kontrakt-Verwendung. Das entdeckt man generell erst zur Laufzeit.
> >
> > Modul und der (spezielle) Komponenten-Begriff haben ja durchaus ihren Sinn, da sie spezielle Annahmen über die Verwendungs-Umgebung hinzufügen. Aber dennoch gibt es einen (generellen) Komponentenbegriff, der eben die wesentlichen Prinzipien und Eigenschaften beschreibt, und diese sind unabhängig von der Verwendungs-Umgebung. Sie gelten auf allen Ebenen.
>
> Beim Bindezeitpunkt hast du recht: OSGi-Bundles werden zur Laufzeit gebunden und gelten zugleich als Module. Ob formale Inkompatibilitäten früh oder spät auffallen, hängt an der Bindung, nicht am Begriff. Und Vertragsverletzungen im Verhalten zeigen sich meist erst zur Laufzeit, sofern man sie nicht durch statische Verifikation nachweist.
> 
> Ein allgemeiner Komponentenbegriff unabhängig von der Verwendungsumgebung ist eine gut vertretbare Position. Er ließe sich so fassen:
>
> Eine Komponente ist eine Einheit, die ihr Inneres verbirgt, ihre angebotenen und benötigten Schnittstellen samt Verträgen festlegt und allein auf dieser Grundlage mit anderen komponiert werden kann.
>
> Das gilt auf allen Ebenen, von der Klasse über das Paket und das Bundle bis zum Service oder Teilsystem. Aus Komponenten zusammengesetzte Einheiten können wieder Komponenten sein (hierarchische Komposition). Spezielle Begriffe entstehen, indem man Annahmen hinzufügt:
>
> | Ausprägung	| zusätzliche Annahmen |
> |-------------|---------------------|
> | Klasse	| Instanziierung und Bindung durch Sprachmittel |
> | OSGi-Bundle |	Paketimporte und -exporte, Services, Lebenszyklus zur Laufzeit |
> | Microservice |	eigener Prozess, Kommunikation über das Netz, Teilausfälle |
>
>Dann stellt sich allerdings die Frage, was diesen allgemeinen Begriff noch vom Modul unterscheidet. Nach unserer Diskussion wenig: höchstens, dass die benötigten Schnittstellen ausdrücklich zum Begriff gehören und nicht nur zu gutem Moduldesign. Fordert man das auch vom Modul, fallen beide zusammen, und der Unterschied ist vor allem einer der Blickrichtung: Modul betont die Zerlegung und das Verbergen, Komponente die Zusammensetzung.

> Dabei weicht dieser allgemeine Begriff bewusst von Szyperski ab, der die unabhängige Auslieferung zur Definition zählt. In einem Text oder einer Vorlesung sollte man deshalb sagen, welchen Begriff man meint.

Naja, wenn ich genau diesen Begriff verwenden wollte, wäre die Diskussion ja unnötig.
Mein Ziel ist es vielmehr, den Komponentenbegriff auf allgemein gültige Eigenschaften zu reduzieren und sauber von den speziellen Eigenschaften zu trennen, die erst durch eine (typischerweise technische) Einbettung, also ein Komponentenmodell, hinzukommen. Das spricht nicht gegen spezielle Namen für bestimmte Kombinationen von Eigenschaften, wie sie sich bei solchen Einbettungen finden, etwa Bundle oder Microservice, denn auch Einbettungen lassen sich klassifizieren und für solche Klassen Eigenschaften festlegen. Gerade die Existenz solcher Klassen von Eigenschaftskombinationen rechtfertigt eigene Begriffe; vermeiden sollte man lediglich, sie mit dem nackten Begriff der Komponente zu bezeichnen. Die Trennung macht den Begriff Komponente wieder allgemein verwendbar, ohne eine konkrete Einbettung vorwegzunehmen, und erlaubt Aussagen, die ebenfalls davon unabhängig sind. Viele Aussagen über Komponenten oder Module erweisen sich bei genauerer Betrachtung oder leichter Verallgemeinerung auch in anderen Kontexten als gültig. Sie kann so Gemeinsamkeiten aufdecken, die sonst verborgen blieben.
