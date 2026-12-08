# On the Difficulty of Pinning Down Architectural Patterns, Using Client-Server Architecture as an Example

The original German version can be found [here](../german/clientserver.md). This English version was translated with the help of Anthropic Claude. The conversation with Gemini was conducted in German; the quotes have been translated as well.

Client-server is considered a common architectural pattern. It is often understood as a request relationship between two independently operated instances.
A client uses functionality provided by a server over a network. As such, it would be an implementation of a simple request pattern at the level of system architecture. The difficulty with this can be illustrated very well by a conversation with Gemini (freely available default model, December 4, 2026):

## A Conversation with Gemini

> > What does client server mean
>
> Client-server (the client-server model) is a fundamental architectural concept in computer science and networking in which tasks and services are divided up within a network. Communication follows the principle of request and response.
>
> The model distinguishes two main roles:
>
> - Client (customer/requester): This is the program or device (e.g., your web browser, a smartphone app, or your PC) that requests a service or information. The client initiates the connection.
>
> - Server (servant/provider): This is a powerful computer or piece of software that runs in the background, waits for requests, processes them, and provides the requested data or services (e.g., a web server that delivers web pages, or an email server).
>
> Classic everyday examples
> 1. Web browsing:
>
>    - Client: Your browser (Safari, Firefox, Chrome) on your computer or smartphone.
>
>    - Server: The computer at Google, Wikipedia, or Amazon on which the website is stored. When you enter an address, your browser sends a request to the server, and the server sends the website back to you as a response.
>
> 2. Email:
>
>    - Client: Your email program (e.g., Apple Mail or Outlook).
>
>    - Server: Your provider's mail server, which stores and manages your emails.
>
> Distinction: client-server vs. peer-to-peer
> - Client-server: There is a clear division of roles. Servers are usually centralized and serve many clients (e.g., a company's central database). If the server fails, the service stops.
>
> - Peer-to-peer (P2P): All devices (peers) have equal rights. Each device can be both client and server (e.g., in BitTorrent or some blockchain networks).
>
> > To what extent does the distinction between thin and fat client make sense in a pure request relationship?
>
> In a pure request relationship (e.g., between customer and contractor, in B2B projects, or in the classic principal-agent relationship), the significance of the distinction shifts from purely technical questions of latency to contractual, organizational, and risk-related dimensions.
>
> Here, the separation between thin and fat client makes sense mainly in four areas:
>
> 1. Intellectual property (IP) and protection of know-how
>    - Thin client (logic with the contractor/server):
>
>      The contractor retains full control over the source code, the business logic, and proprietary algorithms. The client is merely an exchangeable presentation layer. This protects the contractor's know-how from unauthorized access or reverse engineering by the customer.
>
>    - Fat client (logic with the customer):
>
>      The contractor has to hand over executable artifacts (binaries, source code, containers) to the customer. This raises contractual questions regarding the protection of trade secrets and licensing models.
>
> 2. Operational responsibility, warranty, and SLAs
>    - Thin client (SaaS / managed service):
>
>      The contractor runs the logic on its own infrastructure. It controls the life cycle, updates, and bug fixes centrally. The warranty can be clearly defined via availability SLAs (service level agreements) ("The service runs 99.9% of the time on our servers").
>
>    - Fat client (on-premises / decentralized):
>
>      The contractor delivers a product, but operation is the customer's responsibility. If an error occurs, a gray area immediately arises: is it due to the delivered code or to the customer's local execution environment (infrastructure, configuration, permissions)?
>
> 3. Data sovereignty and compliance
>    - Thin client:
>      Sensitive data has to be transferred to the contractor's server and processed there. In strict request relationships, this often conflicts with data protection requirements (GDPR, non-disclosure agreements, confidentiality levels), since the contractor gains physical or logical access to the raw data.
>
>    - Fat client:
>
>      Processing takes place locally at the customer ("data at rest" and "data in transit" remain within the customer's protected perimeter). Ideally, the client only fetches anonymized metadata or performs computations entirely offline.
>
> 4. Autonomy of change and degree of coupling
>    - Thin client:
>
>      Changes to the business logic can be rolled out centrally by the contractor at any time, without the customer having to take an active part (continuous deployment).
>
>    - Fat client:
>
>      Every update requires a rollout process at the customer. This leads to dependencies, version fragmentation (different clients in the field), and often to contractual disputes about maintenance effort for old releases.


Gemini apparently understands the request relationship here as a business relationship between customer and contractor (the German term *Auftragsbeziehung* can mean both), not as a technical invocation pattern. The reasons given are good ones, but they have nothing to do with the request relationship; they concern where the domain logic or the data is placed. So let us ask again:

> > But that would mean moving domain logic between client and server, which you would never do in a pure request relationship, since it contradicts both separation of concern and encapsulation, so the client server pattern must be something more than a request relationship
>
> Absolutely correct. You have pinpointed exactly where a purely conceptual analogy (such as "request relationship") becomes misleading and architecturally dangerous.
>
> If you understand client-server merely as a kind of remote request ("the client sends over a note with a task, the server computes and sends back the result"), you do indeed break with separation of concerns and encapsulation as soon as domain logic is moved.
>
> This is precisely why the client-server pattern is more than a mere request:

Aha

> 1. Separation of authority and projection (not of request and execution)
>
>    In the real client-server model, there is no arbitrary shifting of domain logic, because the roles are defined in fundamentally different ways:
>
>    - The server is the sole instance of authority (truth and invariances):
>
>      This is where the complete domain logic, the business rules, and the state live. The server decides whether a transaction is valid.
>    - The client is merely a projection and interaction layer:
>
>      It has no domain logic of its own. What runs on the client is purely technical application or presentation logic (e.g., UI states, routing, formatting, reactive feedback for the user).
>
> 2. The danger of the "fat client" anti-pattern
>
>    When developers start moving real domain logic into a fat client (just because it is "fat" in computing power), exactly the problem you describe arises: encapsulation breaks down, business rules are duplicated or contradict each other between client and server, and data integrity is at risk.
>
>    A clean fat client does not change the domain logic; it merely takes on more presentation and interaction processing (e.g., local caching, elaborate rendering), while the business rules remain untouched on the server.
>
> 3. Why the client-server pattern goes beyond a request relationship
>
>    A pure request relationship (such as a function call or a synchronous RPC interface) is tightly coupled in time and logic: whoever issues the request waits for the result and usually assumes that the executing party knows the rules.
>
>    The client-server pattern, by contrast, decouples:
>
>    - Technologically: client and server can run on completely different stacks and only need to know the protocol.
>    - Organizationally/architecturally: the server protects its domain from the client. The client is explicitly not regarded as a trustworthy executor of business logic, but as a potentially insecure end device whose input the server must validate ("never trust the client").

Well, that is just as sensible in other cases, to ensure consistency within the domain model. Nor does coupling in time set client-server apart from a request: a typical request-response interaction is just as synchronous.

> Consequently, the client-server pattern is not a contractual or procedural request, but a structural decoupling of data authority (server) and user interaction (client).
>

Now we are getting closer. Let us ask again:

> > So that is the real point. The client is an interaction component, a mediator between the server logic and an outside world (e.g., an end user). But isn't it then really a manifestation of the adapter design pattern?
>
> Well analyzed. From the perspective of structural software architecture, this observation hits the nail on the head: at its core, the client is an adapter (or a remote facade / anti-corruption layer) that marries two completely incompatible worlds.
>
> On one side is the human domain (cognition, motor skills, visual perception, analog intent); on the other, the machine domain (network protocols, TCP/IP, JSON/gRPC, deterministic server logic). Since a human can neither feed in binary data directly nor interpret HTTP headers, the client steps in between and translates the interfaces.
>
> Nevertheless, there are subtle but crucial architectural differences from a classic GoF (Gang of Four) adapter, which explain why it is regarded as a pattern in its own right:
>
> 1. Where the analogy holds (the adapter core)
>
>    Interface conversion: the client turns a human interaction ("click on Confirm") into a structured command (POST /orders, payload: JSON), and the server's response (status code 200, JSON) into visual reality (a green check mark on the screen).
>    Decoupling of the parties: the server does not need to know whether a human, a screen reader, or an automated script sits in front of the client, nor does the end user need to understand the server's database schema.
>
> 2. Where the analogy bends (the special features of the client-server pattern)
>
>   A classic adapter runs in the same address space (in-process). The client in the client-server pattern breaks out of this frame through three dimensional challenges:
>   - The network boundary (distributed computing): an adapter translates function calls in memory. A client communicates over an unreliable network with latency. It must deal with timeouts, packet loss, dropped connections, and asynchronous states.
>   - Local state and presentation logic: a pure adapter is usually stateless. A modern client manages plenty of state of its own: UI states (open menus, focus), local caches, temporary form input (before submission), and client-side validation for immediate user feedback.
>   - Asymmetric security (untrusted host): the server controls the truth, but the client runs on hardware that lies outside the physical and logical control of the server operator (the user's end device). The client is therefore always also a protective wall (or a potential gateway for attacks), whereas a classic in-process adapter serves purely internal design.
>
> Conclusion
>
> Functionally, the client is a highly sophisticated, cross-network adapter that adapts the human interaction model to the server-side domain architecture. But because this translation across system boundaries comes with its own logic, state management, and security risks, it has been formalized as an architectural paradigm in its own right (client-server).

Throughout, the discussion is about a human interaction model in which the interactive side is technically separated from the logic side, or rather from authority over the model. *Thin* means that with every response the server dictates the state of the interaction and the possible next steps, while the client merely offers a presentation of the data and options for navigation that the user can understand. *Fat*, by contrast, moves the interaction logic, or parts of it, to the client; the server's functionality is then reduced to that of a data supplier and to the secure execution of model changes. This may well include parts of the domain logic, such as validations, if that supports the interaction; data authority nevertheless remains with the server.

## Programmatic Clients

So can the client-server pattern be reduced to interaction with users?

Not really, because we also speak of client-server interaction when applications use the services of other servers or service providers (over a network).
How does that fit together?

To answer this, we need to look at other forms of technical interaction. Gemini has already mentioned one key point: technological decoupling via a protocol. This becomes particularly clear when we look at the technical side and the roles involved:
- A server (as provider, i.e., service provider) provides functionality via a particular technical interface. This interface describes the formal protocol through which the functionality can be used.
- A client (as requester or consumer) wants to use this service in its own environment.

This environment, however, need not be a presentation to a human user; it can also be a technical environment. In that case, the interface, or the protocol, has to be bound to the respective technical environment. In software, such a function is called a client library. It makes a foreign, given interface usable in a target environment. A typical example is an API that a server provides via a REST interface. The client library encapsulates this technical interface and provides operations and data structures in a particular programming environment, e.g., in Go or Java. This is always an adapter.

In the simplest case, operations invoked by a user of the library are passed directly to the server via the adaptation (data formats and representation of operations). At first, this sounds like a thin client. However, model elements are typically represented here, too, with the means of the target environment in order to make them accessible there. So although the protocol decouples the technology, the client's model mirrors that of the server. The models are thus coupled: the client depends on the server's resource model, not the other way around. Coupling therefore does not hinge on the distinction between *thin* and *fat*, but on the model in which the client formulates its requests to the server—here, the server's resource model itself. The web browser, by contrast, formulates them via generic links and forms and thus remains loosely coupled despite being equally thin. Further below, this is captured more precisely as the request model.
Beyond that, there are many degrees of thickness: caches can be used, or the library can build a local, case-specific data model from queries (like a fat client in a web browser, e.g., in JavaScript), on which certain operations can be processed without a round trip to the server. Data authority, however, always remains with the server. Moreover, libraries are becoming ever more powerful and may combine several adapters into a common model on the client side. Examples are libraries for handling container images, such as go-containerregistry or oras-go, that also adapt various repository interfaces for accessing such images. They then represent a combination of the adapter pattern and, in the form of abstractions, the strategy pattern.

Is this still a client-server pattern? So what exactly does the pattern mean?
And what about the distribution of control over the interaction between client and server, which is often cited using the web browser as an example?

## Where the Usual Picture Does Not Fit

An interesting example that reveals an analogy to the distribution of control in a presentation layer is Perforce. Perforce is a version control system that was widespread before the rise of Git and is still heavily used today, for example in game development. Here, the server side has complete authority over the versions. A command-line tool can be used to synchronize versions and entire directory contents between server and client—a typical case of a client using a server to synchronize data. This sounds like a fat client that uses the server's interface, depending on the task, to achieve the respective goal. Every new piece of functionality on the server side would therefore mean extending the client, that is, the command-line tool, accordingly. This is exactly the drawback typically associated with a fat client in the client-server pattern. Perforce, however, avoids this problem: instead of a fat client, it uses a generic thin client and leaves operational control entirely to the server. As with a web browser, only what the server dictates is presented (or, in this case, executed)—at least according to the usual view. Whether the same thing happens in both cases, and whether it is control at all, will become clear further below.
This is made possible by having the client merely execute operations requested by the server on the local side (the counterpart of presentation in the web browser). Only a few basic operations are needed for this:
- Input and output (e.g., messages, password prompts, an editor for descriptions)
- File system operations:
  - listing directory contents
  - creating, deleting, reading, and writing files

The desired command is passed from the client to the server, but its execution is controlled by the server: the server sends corresponding instructions for the client side to the command-line tool, which executes them there. Interestingly, the roles of client and server are thus reversed at the implementation level.

So it is quite possible to implement the range of variation of the control aspect in programmatic contexts. But is control an essential part of the client-server pattern?

The reversal of roles is even more evident in the X Window System (X11). There, the X server runs on the user's side: it manages the screen, keyboard, and mouse, and provides display and input as a service. The application, by contrast, is the X client, which connects to this server, often over the network from a remote machine, and tells it what to draw. Here, presentation thus lies with the server, and the application's domain logic with the client.

Is this then still a client-server pattern at all, if the presentation logic lies with the server and the domain with the client?

## The Control Aspect

A thin client is commonly associated with control residing on the server. Strictly speaking, however, this covers two different things, and only one of them is really control.

**Determination of the adaptation state**: The client is an adapter that makes the server's functionality usable in its environment and maintains a state of its own for this purpose, e.g., the displayed page, a local data model, or a cache. The question is who determines this state. If the server determines it entirely, every action through the adapter leads to a new state determined by the server (thin adapter). One example is the classic web browser, which forwards every action to the server and receives a new page in response. The thicker the adapter, the more it determines its state itself on the basis of the requests it receives from its user. The user of the adapter is whoever interacts with it in the target environment: a human in the case of the browser, code in the case of a client library. Regardless of the degree, however, one thing always holds: actions originate with the client, or more precisely with its user. The result is a chain of requests in a single direction: the user issues requests to the adapter, and the adapter issues requests to the server. The server at most determines the state, but it does not control what happens next.

**Control**: Only a party that can issue requests can really control a flow. Here, that party is meant to be the server, as the authority over its resource. Within the client-server relationship, it cannot do so, since every request there originates with the client. This only becomes possible through a request issued against the direction of this chain, that is, a reversal of roles, as with Perforce, where the server instructs the client to perform local operations. Such a reversal, however, always means a change of perspective, or of level. With respect to the abstract client-server relationship at the upper level, the command-line tool remains the client of the version control service; only at the lower level of file system operations does it act as provider. At the upper level, client-server is then not an implementation pattern but merely an (abstract) relationship pattern at the level of meaning.

The client-server pattern is thus reduced to request and adaptation. *Thin* and *fat* then describe only who determines the adaptation state when the adapter's user—a human or code—interacts with it: with a *thin* client, the server dictates it with every response; in the limiting case, the client maintains no state of its own at all. The thicker the client, the more it determines its state itself on the basis of these interactions—and the more logic it needs to do so. Logic on the client is thus a consequence, not a criterion. None of this has anything to do with control: even with a *thin* client, all actions originate with the client. Control is not part of the pattern at all; it only arises through a further client-server relationship at a different level.

## The Actual Pattern

If the levels are cleanly separated, the pattern can be described simply:

> The **client-server pattern** describes a request relationship at a single level: a server provides functionality via a protocol and has authority over the resource it offers. A client uses it and makes it usable for its user in its own environment through adaptation. To do so, it issues requests to the server via a request model and can maintain an adaptation state in a state model. Actions always originate with the client.

A protocol here corresponds to an interface in the broader sense: it governs how two entities interact with each other, both formally and in terms of content. Such an interface describes not only the signatures of the individual operations, but also the rules for how they work together and how they must be invoked and used in combination. In this sense, a procedure call also follows a protocol, one that specifies how parameters, results, and the flow of control are transferred.

The state model and the request model need not coincide. In a web browser, the state model is HTML, a presentation model; the request model consists of formal actions and data (links and forms, transmitted via HTTP) that are defined via the state model. Both are generic, so the browser is, as one would expect of a thin client, generally independent of the server's resource model; for the exception, see below. A client library, by contrast, orients its request model toward the server's resource model. There is always a request model, even if the library maintains no state model, i.e., merely passes calls through and is thus *thin* as well. *Thin* therefore does not rule out tight coupling to the server's resource model.

Only the request model is decisive for coupling to the server's resource model: if it is oriented exclusively toward the adapter's state model, coupling is loose; if it is oriented toward the server's resource model, coupling is tight. The single-page application shows this: its state model (DOM) is generic, but its request model (API) is not, so it is tightly coupled. Just as a thin client can be tightly coupled, a fat client can be loosely coupled: a feed reader determines read status, ordering, and the merging of its sources itself, but issues requests to the servers only via the feed URLs and links of its generic state model. The same applies to a web crawler as a programmatic client. If the state model and the resource model coincide, the request model is necessarily oriented toward both, and coupling is always tight.

Whether that is the case, however, is a matter of perspective: the models of standardized protocols also serve a purpose of their own—HTML the presentation of documents, RSS the publication of chronological entries, the X protocol the display on a screen. If the server's resource model serves a different purpose and the server merely projects it into such a model, as a shop does into HTML or an issue tracker into RSS, the state model and the resource model differ, and coupling is loose. If, on the other hand, the protocol's model serves the same purpose as the server's resource model, as HTML does for a static web server, RSS for a podcast host, the OCI Distribution Specification for a container registry, or the X protocol for the X server, the request model is oriented toward it, either via the state model (web browser, feed reader) or directly (oras-go, X client), and coupling is tight—only to a standard instead of to a single server. Such a standard decouples from the concrete implementation of the individual server and makes servers interchangeable, but it does not loosen the coupling to the resource model. This coupling is thus not a property of the pattern but of the request model and how it is bound to the respective models on the client side and the server side. **What determines the degree of coupling is whether the request model, directly or via the state model, serves the same purpose as the server's resource model.** The same request or state model can therefore lead to loose or tight coupling depending on the server:

| Server | Resource model | Request or state model | Purpose | Client | Coupling |
|---|---|---|---|---|---|
| Shop | Business model (products, cart, orders) | Presentation model (HTML with links and forms) | Different | Web browser | Loose |
| Static web server | Presentation model (HTML documents) | Presentation model (HTML with links) | Same | Web browser | Tight |
| Issue tracker | Issue model (issues, status, comments) | Publication model (RSS) | Different | Feed reader | Loose |
| Podcast host | Publication model (podcasts, episodes) | Publication model (RSS with enclosures) | Same | Feed reader (podcast app) | Tight |
| Container registry | Storage model (repositories, manifests, blobs) | Storage model (OCI Distribution Specification) | Same | oras-go | Tight |
| X server | Presentation model (windows, pixmaps, graphics contexts, events) | Presentation model (X protocol) | Same | X client | Tight |

In any case, coupling is one-sided: the server remains independent of its clients.

At its core, the pattern is thus an adapter onto a unit with authority over its data, an adapter that can maintain an adaptation state; an empty state, too, is merely one manifestation. Nothing further is added on the server side, since authority over the data already follows from encapsulation, regardless of whether the unit is an object, a thread, a process, or an entire system. Client-server is therefore not a special case, but the general usage relationship between encapsulated units, viewed from the perspective of the client that adapts a foreign interface to its environment. That in practice we usually only speak of client-server once a technical boundary such as a network or a process makes this adaptation visible is a matter of implementation at a particular architectural level (see [README](README.md)), not of the pattern itself.

The properties typically attributed to the pattern are partly contradictory: the server controls, but the client acts; presentation lies with the client, but with X11 it lies with the server. These contradictions arise only because different levels of meaning and implementation are mixed in different ways. Once they are separated, none of these properties belongs to the pattern itself. They become simple, unambiguous manifestations along mutually independent dimensions:

| Dimension                         | Manifestations                                                                                              |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------|
| Target environment of adaptation  | Human (web browser, X server at the upper level of X11), programming environment (client library, X client) |
| Determination of the adaptation state | Entirely by the server (*thin*) to largely by the client (*fat*)                                            |
| State model                       | None, generic (e.g., HTML or Dynpro as the presentation model), a local mirror of the server's resource model, or an application model of its own |
| Request model                     | Action-based, defined via the state model (e.g., links and forms), to the resource model of the server (API); it alone determines the client's coupling to the server's resource model |
| Resource of the server            | Domain and data, versions (Perforce), display (X11), documents (static web server)                          |
| Coupling in time                  | Synchronous (request-response) or asynchronous (e.g., events in X11, which the server delivers only for event types the client has registered for—i.e., callbacks in the sense of the request pattern) |
| Request technology                | Procedure call, channel between threads, inter-process communication (e.g., local socket in X11), network; the requirements for dealing with failures follow from this |

Control over the actions, as shown above, is not one of these dimensions. Systems such as Perforce or X11 are therefore not deviations from the pattern, but compositions of several such relationships at different levels.

### Classifying the Examples

Well-known interpretations of the pattern thus turn out to be particular combinations of these manifestations. The first four columns show the manifestations of the dimensions, the last two their consequences:

| State model | Request model | Determination of the adaptation state | Request technology | *Coupling to the server's resource model* | *Typical interpretation* |
|---|---|---|---|---|---|
| None | Resource model of the server | – (limiting case of *thin*) | Procedure call | Tight | Classic adapter (GoF) |
| None | Resource model of the server | – (limiting case of *thin*) | Channel between threads | Tight | Use of a thread with its own state (goroutine, `gen_server`) |
| None | Resource model of the server | – (limiting case of *thin*) | Network or local socket | Tight (the resource model may itself be generic, e.g., display in X11) | Simple client library, X client |
| Application model of its own (widget model: widget tree, focus, layout) | Resource model of the server (X protocol) | Largely by the client | Network or local socket | Tight (to the standard); the toolkit's user is coupled only to the widget model, and with several backends such as GTK or Qt in the sense of the strategy pattern | X client with toolkit (Xt/Motif, GTK, Qt) |
| Resource model of the server, mirrored locally | Resource model of the server | Largely by the client | Procedure call | Tight | Stateful class-based adapter |
| Resource model of the server, mirrored locally | Resource model of the server | Largely by the client | Network | Tight | Client library with a local model or cache, classic fat client |
| Abstract model of its own spanning several servers | Resource models of several servers, selected via strategies | By the client | Network | Tight (to each adapted interface, one per strategy); the library's user, by contrast, is coupled only to the shared abstraction | Client library with several adapters, e.g., for container images (adapter and strategy patterns) |
| Adapter-specific, generic (HTML as the presentation model) | Action-based, defined via the state model (links, forms) | Entirely by the server | Network (HTTP) | Loose | Web browser model (thin client) |
| Adapter-specific, generic (Dynpro as the presentation model) | Action-based, defined via the state model (function codes, input fields) | Entirely by the server | Network (DIAG protocol) | Loose | SAP GUI for SAP R/3 (thin client) |
| Generic (RSS/Atom) with state of its own (subscriptions, read status) | Action-based, defined via the state model (feed URLs, links) | Largely by the client | Network (HTTP) | Loose | Feed reader |
| Generic (HTML) with state of its own (index, visited pages) | Action-based, defined via the state model (links) | By the client | Network (HTTP) | Loose | Web crawler |
| Generic (DOM) with an application model of its own | Resource model of the server (API) | By the client | Network (HTTP) | Tight | Single-page application (fat client in the browser) |

The loose coupling of the web browser, SAP GUI, feed reader, and web crawler applies to servers whose resource model serves a different purpose than the generic state model; if it serves the same purpose, as with the static web server or the podcast host, coupling is tight (see above).

Perforce and X11 as a whole are deliberately absent from the table: neither is a single combination of manifestations; both are compositions of two client-server relationships with reversed roles at different levels. In each case, the upper level is an abstract relationship at the level of meaning that is implemented by the lower one; considered on its own, in X11 it would correspond to a thin client like the web browser. X11 therefore appears in the table only with its lower level, the X client, with and without a toolkit.

## Architectural or Software Pattern?

Client-server is usually classified as an architectural pattern and thereby set apart from design patterns within a program, such as the adapter. This is exactly how Gemini argues at the end of the conversation in order to rescue the classification of client-server as a pattern in its own right: a classic adapter runs in the same address space, whereas a client has to communicate over an unreliable network and deal with timeouts and dropped connections. The two other differences Gemini mentions have already been addressed: the client's local state is the adaptation state described above, and validating input ("never trust the client") applies to every unit with authority over its data. This leaves two main arguments: decoupling via a network, and the need to deal with failures.

**Decoupling via a network**: The network is just one request technology among several and thus an implementation aspect at a particular architectural level. The pattern can be used in exactly the same way within a program, e.g., when several threads interact via channels or via memory-based, synchronized exchange mechanisms. In Go, a goroutine that owns some state and serves requests via channels is a common idiom; in Erlang/OTP, the corresponding standard abstraction is even explicitly called `gen_server`. The same rules apply: a thread has authority over its data, and others use its functionality via a protocol. Even a simple class-based adapter can maintain an adaptation state that can be examined according to exactly these rules, from simply passing calls through (*thin*) to a model of its own whose state it determines itself (*fat*).

**Dealing with failures**: This argument does not get very far either. First, dealing with failures is a property of the request technology used (network vs. procedure call), not of the pattern. Second, procedure calls also require dealing with problems, e.g., exceptions; they are merely caused and surfaced differently at the technical level.

A weightier objection is that a remote call has a qualitatively different failure mode: with a partial failure, the outcome may remain unknown—was the request executed after a timeout or not? This is one of the reasons J. Waldo, G. Wyant, A. Wollrath, and S. Kendall give in *A Note on Distributed Computing* (Sun Microsystems Laboratories, SMLI TR-94-29, 1994) for arguing that local and remote calls are fundamentally different. Yet this failure mode, too, is not caused by the network, but by the fact that client and server run independently of each other. Two threads communicating via a channel have the same problem: the serving thread can hang or abort, and the client needs a timeout. Only a synchronous procedure call within the same flow of control is free of partial failure. Here, too, it is the request technology that determines the failure mode, not the pattern. Moreover, even with unreliable communication, safeguarding can be encapsulated in a communication layer, e.g., through retries of idempotent requests, acknowledgments, or transactions, so that the pattern or its manifestation does not necessarily have to be involved. A failure cannot be hidden completely, but whatever cannot be safeguarded then surfaces as an error, just as with a procedure call.

Client-server is thus neither an architectural nor a software pattern in the narrower sense, but a general relationship pattern that occurs at every architectural level. It owes its classification as an architectural pattern solely to the architectural level at which it is most frequently implemented and thereby becomes visible.

## Conclusion

The examples show that the difficulty lies less in the pattern itself than in how it is viewed and implemented. Two things are typically mixed up:

1. **Levels of abstraction**: Client and server are roles in a particular relationship at a particular level. In X11, the application is the service provider from the user's point of view, but a client in relation to the display service—and the names refer only to this level. In Perforce, the command-line tool is a client with respect to the version control service, but a provider for the server with respect to the local file system operations. Implementation reinforces this confusion, because it is precisely the protocols of the lower level that cross the network and thus become visible as an architectural boundary.

2. **A literal understanding of presentation**: Following the model of the web browser, presentation is equated with display for a human. In abstract terms, however, presentation means making functionality, or a model, usable for the adapter's user in a particular target environment. This environment can be a human or a programming environment, as with the client library or the X client. In X11, this applies at both levels: at the lower level, the application, as X client, makes the X server's generic display service usable in its programming environment. At the upper level, by contrast, the X server is the adapter: it makes the application's domain usable for the human user and passes the user's interactions on to the application as events, while the application entirely determines the state of the display—a thin client like the web browser, with the display as a generic state model. So in X11, too, presentation lies with the client, just with the client of the upper level. The apparent reversal arises only when both levels are collapsed into a single relationship.

Once both are untangled, what remains is the pattern described above: request and adaptation at a single level. This also answers the open questions:

- The client library is a client in the sense of the pattern, since it makes the server's functionality usable in a technical environment. It is thus at the same time an adapter.
- X11 is a client-server pattern, or more precisely a composition of two such relationships in which the X server plays opposite roles.
- The control commonly associated with a thin client is in fact only the determination of the adaptation state; this is precisely where *thin* and *fat* differ. Real control over the actions by the server is not part of the pattern; it requires a reversal of roles and thus a change of level.
- The client's coupling to the server's resource model does not depend on *thin* or *fat*, but solely on whether its request model, directly or via the state model, serves the same purpose as the server's resource model.
- Client-server is not an architectural pattern in the narrower sense. The network and failure behavior are properties of the request technology; the pattern itself occurs at every architectural level.

Especially with patterns regarded as architectural patterns, a wide variety of aspects and possible interpretations thus come into play, since they are typically implementation-specific combinations of more fundamental, implementation-independent patterns. For the client-server pattern, these are above all request and adaptation, combined with decoupling via a protocol. Such a pattern can therefore only be pinned down precisely if one states at which level, and in which interpretation, it is meant.

The more closely one examines an architectural pattern, questions general or catchy descriptions of its properties, and tries to make them concrete in order to arrive at a precise description, the more complex one's view of the pattern becomes—even if, as here, its core becomes simpler in the process. To avoid contradictions between different interpretations and the definition of the pattern, its properties have to be identified as manifestations along independent dimensions. Attributing even a single manifestation of one dimension to the pattern itself, such as display for a human or the network as request technology, inevitably brings the various interpretations of the pattern into conflict with one another, here for instance with the client library or with `gen_server`. Seemingly simple and obvious patterns thus sometimes turn into complex structures that describe an entirely new space of possibilities—one that may well be worth exploring.

## Glossary

**Adaptation.** Making a server's functionality usable for the adapter's user in a target environment, e.g., for a human or in a programming environment (cf. the dimension "target environment of adaptation"). Understood abstractly, it corresponds to presentation.

**Adaptation state.** State that a client maintains as an adapter for using the server, e.g., a displayed page, a local model, or a cache. An empty state is also a manifestation.

**Application model.** Model in which the adapter offers the server's functionality to its user in the target environment, e.g., the user interface in a web browser, operations and data structures in a client library, or widgets in a toolkit. Without a state model, it is mapped directly from the request model (simple client library); with a generic state model, it is mapped generically from that model (web browser: HTML onto the user interface). Otherwise, it is itself part of the state model, which then also contains the mapping onto the elements of the request model (toolkit: widgets onto windows of the X server; single-page application). It concerns the relationship between the user and the adapter, not that between the adapter and the server.

**Client.** Role in a request relationship: uses a piece of functionality and makes it usable for its user in its environment through adaptation. Actions always originate with the client.

**Client-server pattern.** Request relationship at a single level in which a server provides functionality via a protocol and a client makes it usable in its environment through adaptation. At its core, an adapter onto a unit with authority over its data.

**Composition.** Combination of several client-server relationships at different levels, often with reversed roles, e.g., in Perforce or X11.

**Control.** Control of a flow by issuing requests. It is not part of the pattern and is only possible for the server through a reversal of roles at another level.

**Coupling (to the server's resource model).** The client's dependence on the server's resource model. It is tight if the request model is oriented toward the resource model, and loose if it is oriented exclusively toward the state model. It is always one-sided and independent of *thin* or *fat*. It is relative to the server: the same request or state model can serve the purpose of its resource model or a different one. Standardization only decouples from the server's concrete implementation.

**Data authority.** A unit's authority over its data, or over the resource it offers. It already follows from encapsulation.

**Determination of the adaptation state.** The question of who determines the adapter's state: entirely the server (*thin*) to largely the client (*fat*), in each case in response to the user's interaction. It is not control, since actions always originate with the client.

**Dimension.** Independent axis along which manifestations of the pattern differ, e.g., target environment, determination of the adaptation state, state and request model, or request technology.

**Fat.** Manifestation in which the client largely determines its adaptation state itself. The logic this requires on the client is a consequence, not a criterion.

**Level.** Level of abstraction at which a client-server relationship is considered; compositions such as Perforce or X11 have an upper and a lower level. To be distinguished from the **architectural level** (system architecture down to the object, see [README](README.md)) at which the pattern is implemented; the pattern can occur at every architectural level.

**Level of meaning.** Level at which a relationship is considered abstractly, independently of its implementation. At this level, client-server can be a pure relationship pattern.

**Manifestation.** Concrete value of a dimension. Properties commonly attributed to the client-server pattern are manifestations, not parts of the pattern.

**Presentation model.** Generic model used for presentation, e.g., HTML or Dynpro as a state model; in the X server, depending on the level, as the resource model or the state model.

**Protocol.** Interface in the broader sense: governs, formally and in terms of content, how two entities interact, including the rules for how operations work together and are combined. A procedure call also follows a protocol.

**Request model.** Model via which the client issues requests to the server. It always exists, even without a state model, and alone determines the client's coupling to the server's resource model. It is oriented toward the resource model if it serves the same purpose, regardless of the degree of abstraction.

**Request relationship.** Relationship in which one unit (client) requests another (server) to perform some functionality. The basis of the client-server pattern.

**Request technology.** Technical mechanism used for requests: procedure call, channel between threads, inter-process communication, or network. The requirements for dealing with failures follow from it.

**Resource model.** Model of the resource over which the server has authority, e.g., domain and data, versions, or display. It lies behind the interface and is accessible there via the request model, either as an abstracted representation or merely as a projection.

**Purpose (of a model).** What a model serves, e.g., selling, presentation, publication, or storage. If the request model, directly or via the state model, serves the same purpose as the server's resource model, coupling is tight, regardless of abstraction or standardization.

**Reversal of roles.** Swapping the roles of client and server at another level, e.g., when the server instructs the client to perform local operations. It always means a change of level.

**Server.** Role in a request relationship: provides functionality via a protocol and has authority over the resource it offers.

**State model.** Model in which the client maintains its adaptation state. It need not coincide with the request model and may be absent. It can contain the application model (see that entry).

**Thin.** Manifestation in which the server entirely dictates the client's adaptation state with every response; in the limiting case, the client maintains no state of its own at all. *Thin* does not rule out tight coupling to the server's resource model.

**User (of the adapter).** Human or code that interacts with the adapter in the target environment and thereby issues requests to it. User, adapter, and server form a chain of requests in a single direction; control by the server requires a request against this direction (reversal of roles).

## References

The current version of this document can be found at [https://github.com/mandelsoft/documents/blob/main/swarch/english/clientserver.md](https://github.com/mandelsoft/documents/blob/main/swarch/english/clientserver.md).

### Literature

- E. Gamma, R. Helm, R. Johnson, J. Vlissides: *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994 (adapter and strategy patterns)
- J. Waldo, G. Wyant, A. Wollrath, S. Kendall: *A Note on Distributed Computing*, Sun Microsystems Laboratories, SMLI TR-94-29, 1994
- R. T. Fielding: [Architectural Styles and the Design of Network-based Software Architectures](https://ics.uci.edu/~fielding/pubs/dissertation/top.htm), doctoral dissertation, University of California, Irvine, 2000 (REST)

### Technologies and Products Mentioned

- [Gemini](https://gemini.google.com/)
- [Perforce P4](https://www.perforce.com/products/p4) (formerly Helix Core) and [Git](https://git-scm.com/)
- [X Window System](https://en.wikipedia.org/wiki/X_Window_System), [X.Org](https://www.x.org/), and the [X11 protocol specification](https://xorg.freedesktop.org/archive/X11R7.7/doc/xproto/x11protocol.html)
- Erlang/OTP: [`gen_server`](https://www.erlang.org/doc/apps/stdlib/gen_server.html)
- Go: [Effective Go – Share by communicating](https://go.dev/doc/effective_go#sharing) and [Share Memory By Communicating](https://go.dev/blog/codelab-share)
- WHATWG: [HTML Living Standard](https://html.spec.whatwg.org/) and [DOM Living Standard](https://dom.spec.whatwg.org/); IETF: [RFC 9110 – HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110)
- [Single-page application](https://developer.mozilla.org/en-US/docs/Glossary/SPA) (MDN)
- Feed formats: [RSS 2.0](https://www.rssboard.org/rss-specification) and [Atom (RFC 4287)](https://www.rfc-editor.org/rfc/rfc4287)
- [SAP R/3, now SAP ERP](https://en.wikipedia.org/wiki/SAP_ERP), [Dynpro](https://en.wikipedia.org/wiki/Dynpro), and [SAP GUI](https://help.sap.com/docs/sap_gui_for_windows)
- Libraries for container images: [go-containerregistry](https://github.com/google/go-containerregistry), [oras-go](https://github.com/oras-project/oras-go) ([ORAS](https://oras.land/)), and [containers/image](https://github.com/containers/image); protocol: [OCI Distribution Specification](https://github.com/opencontainers/distribution-spec)
