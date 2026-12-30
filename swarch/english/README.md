# System-Architecture vs Software-Architecture Revisited

The original German version can be found [here](../german/README.md). This English version was translated with the help of Anthropic Claude.

## Abstract

This article shows why the traditional distinction between system architecture and software architecture is of limited use in the context of today's distributed applications. It fails to separate what software can do from how it is implemented on particular types of execution environments or in concrete installations, thereby conflating areas of responsibility that increasingly lie with different parties today.

As an alternative, the article splits system architecture into an abstract system architecture, which describes the deployable components with their capabilities and constraints, and concrete system architectures for particular types of execution environments. These are complemented by the deployment model as an instantiation in a concrete environment, and the runtime component model as an observable runtime state. The transitions between these levels form designated cut points: places where responsibility can shift between vendor, platform team, and operator, and where requirements become negotiable. Only this conceptual separation provides the common language needed for this.

Finally, the article shows that many architectural and design patterns are manifestations of the same fundamental patterns, which can be described independently of any particular architectural domain.

## Introduction

We begin with the common definitions of system architecture and software architecture, contrasting their core aspects.


|Dimension|System Architecture|Software Architecture|
|---------|-----------------|-------------------|
|Scope|Macro level: the overall system, including hardware, software, networks, physical infrastructure, and operational processes.|Micro level: the code, modules, libraries, frameworks, and data structures within the software application(s).|
|Components|Physical servers, cloud infrastructure (IaaS/PaaS), load balancers, database clusters, network topologies, clients, and external interfaces.|Software modules, classes, functions, APIs, microservices, database schemas, design patterns, and control flows.|
|Main focus|Scalability, high availability, physical deployment topologies, hardware resources, security perimeters, and operational stability.|Maintainability, testability, coupling and cohesion, extensibility, code quality, and design principles (SOLID, etc.).|

1. System Architecture (The Big Picture)

   System architecture defines how the various building blocks of an overall solution work together, regardless of whether they are software or hardware.

   Typical questions:
   - How is a Kubernetes infrastructure stretched across multiple hyperscalers or on-premises data centers?
   - How are the network security zones (DMZ, internal networks) defined?
   - How are replication and failover of system components such as storage clusters or databases physically safeguarded?

   Relevance: It sets the guardrails within which the software can run in the first place. Hardware constraints, latencies, and physical topologies often dictate what is feasible.


2. Software Architecture (The Code Realm)

   Conceptually, software architecture is a subset of system architecture, but it focuses purely on the logical space of the source code.

   Typical questions:
   - How is the modular structure of a controller or operator organized (e.g., separation of reconcile loop, API definitions, and business logic)?
   - Which design patterns (e.g., Observer, Factory, Adapter) are used to achieve loose coupling?
   - How is Server-Side Apply or an API schema in Go implemented for Custom Resource Definitions (CRDs)?

   Relevance: It ensures that the code remains maintainable, extensible, testable, and low in defects even as complexity grows.

In distributed systems (such as modern cloud platforms), the two architectures are closely intertwined. Consider, for example, the architecture of a service provider based on kcp or Kubernetes:

The system architecture ensures that the control plane runs with high availability across multiple regions, defines load balancer topologies, and specifies the storage backends.

Within this system, the software architecture determines how the individual controller managers process their reconcile cycles asynchronously, how API exports are defined, and how in-memory caching mechanisms are implemented.

Software architecture answers the question of "how" at the code level; system architecture answers it within the broader framework of infrastructure and operations.

This suggests incorporating another dimension: responsibility. A typical assignment looks like this:

|Dimension|System Architecture|Software Architecture|
|---------|-----------------|-------------------|
|Responsibility|System architects, infrastructure/cloud engineers, DevOps specialists.|Software architects, lead developers, software engineers.|

This is where a fundamental tension in the two-way split becomes apparent. On the one hand, the two areas depend on each other: a software architecture cannot be designed without enabling certain deployment scenarios, and, conversely, the installation of a software system on a particular execution environment cannot be planned independently of the chosen software architecture. On the other hand, operating a software system, which is where the deployment scenarios are decided, may be the responsibility of different people than developing the software components involved. The following sections examine the problems that arise from this.

## Problem Areas

### Context of System Architecture

The term system architecture is much older than its use in software engineering. It describes how systems are built from individual elements and how these elements relate to one another.

The concept of a system appears in many contexts. Whether in engineering, biology, social sciences, or mathematics, it can be described in general terms as follows:

> A system is, in general, the entirety of elements that are related to one another and together act as a functional unit, and whose interplay gives rise to new properties or behaviors that no element possesses on its own (emergence).

The following discussion focuses on the technical domain. Here, a system denotes a self-contained functional unit composed of technical parts.

Even though a given function can be achieved through different compositions, a system of a particular type is always built from the same components, interacting in the same manner. This essential characteristic is also reflected in the meaning of the term system architecture. As we will see, it no longer necessarily holds in modern software environments.

When software, and with it software systems, emerged, this meaning was adopted and reflected in their architecture.

Software was initially seen as just another part of a technical system. It typically ran on one or a few carefully managed computers, within a tight scope defined by development. In technical applications, it was also deeply interwoven with the characteristics of the underlying technical system, such as actuators and sensors.

The focus was therefore initially on software architecture. Central system installations and later pure desktop applications (e.g., MS Excel or Adobe Acrobat) are locally accessed, used and operated and combine the user interface with all of the logic and, in some cases, data persistence. In this setting, system architecture means determining which hardware the software product can be installed on. Sometimes this also includes distributing the application across multiple processes. Again, the architecture of the system is closely tied to the software.

The next step was central applications that users access from their own devices over a network. In the simplest case, these clients were generic terminals that displayed content from central servers.

With the advent of client-server architectures and, later, the internet, this structure was generalized, allowing system-specific frontend applications. SAP R/3 is one example, but today's ubiquitous web browser, which displays content provided by web servers, also falls into this category. The result is 2-tier or 3-tier system architectures comprising a frontend, a functional server application, and data storage. In a 2-tier design, the application logic is split between the frontend and the data storage.

In such scenarios, the system design is usually dictated directly and entirely by the software structure and lies in the hands of software development.

Deployment strictly follows the specifications set by development; only environment elements such as servers, networks, or load balancers are managed separately. This is how the term system architecture emerged in the software domain. It describes two things: the structure of such a deployment, and the decomposition of the application into autonomously running units and their interactions.

The term "distributed system" is used here as defined by van Steen and Tanenbaum ([Distributed Systems, 3rd edition, 2017](https://www.distributed-systems.net/)):

> A distributed system is a collection of autonomous computing elements
that appears to its users as a single coherent system.

Even with distributed applications, IT was long characterized by manually managed, more or less static IT landscapes consisting of carefully configured servers and their software installations. Such environments are still widespread today; hosting providers and IT infrastructure platforms such as VMware's build their business models around this.

Today's definitions of system and software architecture are rooted in the experience and software structures of that era, a time before distributed software in agile deployment environments became ubiquitous. However, as these environments evolve, the traditional definitions become increasingly misaligned with the scenarios they are meant to describe.

A first sign of this is a fundamental difference between software systems and traditional technical systems: software itself is a purely passive element. It needs a technical environment in which to run: memory, processors, or, more abstractly, computer systems or an entire IT infrastructure and its abstractions provided by hyperscalers.

Initially, the execution environment and the software were tightly coupled. Elastic cloud environments, whether public or private, have changed this fundamentally. In such environments, IT structures such as server fleets, network architectures, and software installations can be provisioned dynamically and adapted automatically as needed. The distribution and deployment of applications are no longer fully determined by development, which merely sets the framework by defining the possibilities and constraints of deployment. The execution environment thus becomes increasingly independent of the software.

Interestingly, the traditional interpretation of system and software architecture is often preserved even in modern cloud-based DevOps environments: services are provided and consumed centrally, without the need for a separate installation. Development, or at least the provider, operates the software itself. Here, system architecture in the traditional sense is still in the hands of a single party.

So, no problem at all? Not quite, because this overlooks two essential aspects:
- Applications increasingly use components from other vendors, which are operated in the application's own execution environment.
- In the context of digital sovereignty, it is becoming increasingly important not only to consume services through centrally (and externally) operated DevOps environments, but also to operate any number of independent local instances.

Responsibility is thus genuinely distributed across independent areas, as the table above suggests. It therefore becomes crucial to distinguish between the software itself and its installation on an execution environment.

As a result, the concept of architecture runs into the familiar dilemma of type (or class) versus instance. A term can be used at two different levels of interpretation: to denote a type or class of arbitrarily instantiable elements, or to denote the instances themselves.

Statements using such terms often hold at both levels, but not always. Such terms are also frequently used in a hybrid way, that is, to refer to any instance of that type  within a system.

| Interpretation | Example                                                     |
|----------------|-------------------------------------------------------------|
| Arbitrary      | The components of a software system are arranged in layers. |
| Type           | The component is maintained by company Acme corp.           |
| Instance       | In my installation, component XYZ has a problem.            |
| Hybrid         | In my setup, components A and B run on different machines.  |

The article [The Concept of a Component](component.md) shows how many layers this dilemma has even for the term component itself.

For software architecture, the level of interpretation is usually the type, as far as separately executable elements are concerned, that is, software in the strict sense. Instances only come into existence when the software is executed in a particular execution environment. Code elements such as functions, methods, modules, packages, or libraries, by contrast, are better regarded as instances that are composed into programs.
Software architecture thus describes how instances of its elements are composed into software or software components, which in turn can be instantiated within an execution environment.

For system architecture, things are not so simple. Are we talking about the software as the set of deployable elements (type), or about decisions and circumstances in a concrete installation or execution environment (instance/hybrid)?

Interpreted at the type level, system architecture describes possible deployment scenarios, or more precisely, properties and constraints of the software that determine the options for designing an installation on a particular technical type of execution environment. The term is also used at the instance level with respect to the software, that is, for the structure of an installation on a particular type of execution environment. However, this structure is not an architecture independent of the software, but one possible result of mapping the architectural elements onto the elements of a particular type of execution environment.

Such an architecture designed for a particular type of execution environment can be far more specific than development anticipated, provided it respects their rules and constraints. There can also be many such architectures, in particular, but not only, because different execution environments may offer different elements for the implementation.

Consider a simple web shop consisting of two components (the presentation component, the web browser, can be disregarded because it is installed independently of the application):
 - central data storage
 - the actual application that generates the web pages

The system architecture provided by development (which sets the framework) describes exactly these elements.
Additionally, it also includes details relevant to potential deployment scenarios:
- session state is kept in cookies or URL parameters
- data storage is provided by an SQL database

This allows for very different concrete architectures for deployments on different types of execution environments:
1. Both components run on one server and communicate via Unix domain sockets
2. On AWS, we use:
   - one server for each of the two components
   - an Elastic IP for the application server
   - a local network for internal communication between the two servers
3. Alternatively, on AWS, we use:
   - one server for data storage
   - an AWS EC2 Auto Scaling group with a template for deploying the application component
   - an Application Load Balancer
   - a local network for internal communication between the two servers
4. On a Kubernetes cluster, we use:
    - container images for the two components
    - a *Deployment* for the application and a *StatefulSet* with a *PersistentVolumeClaim* for data storage
    - a *Service* (without stickiness)
    - an *Ingress* for this *Service* (without stickiness)
    - a *HorizontalPodAutoscaler* for the application *Deployment*

All these (concrete) architectures are fundamentally different, even though they use the same components from development. This is precisely where the property of classical technical systems mentioned earlier breaks down: a software system of a given type is no longer necessarily built from the same technical components, interacting in the same way. The way the software components are implemented opens up a space of possibilities without necessarily prescribing a particular implementation on a particular execution environment.
Many other architectures are conceivable; other types of execution environments may also allow or even require other concrete architectures.

So what does system architecture actually describe? If it is used without regard to the level of interpretation (type/instance), it mixes responsibilities and needlessly restricts the space of possibilities.
If it is restricted to the type level of the software, the architectures for particular types of execution environments are left out, and with them an entire, particularly relevant architectural domain. Either way, system architecture fails to adequately capture the mapping of a software system onto execution environments.

This leads to two fundamental problems:

I. The concept of system architecture represents the architecture for particular types of execution environments, and its instantiation in concrete system installations, inadequately at best.

II. The concept of system architecture conflates aspects that fall within the responsibility of software development with aspects of installation. Or alternatively, the structural part of system architecture is subsumed under software architecture.

In either case, there is no clean separation between the two architectural concepts.

### Architectural Patterns vs. Design Patterns

Another problem becomes apparent when looking at the patterns of the two domains. To differentiate them, literature typically distinguishes between architectural patterns and design patterns.

The main difference between architectural patterns and design patterns lies in their scope and in the level of system design at which they operate. In short: architectural patterns determine the global structure of the entire system, while design patterns govern the local structure of individual, programs, components or classes.

The comparison at a glance:

| Dimension     | Architectural Patterns                                                          | Design Patterns                                                        |
|---------------|---------------------------------------------------------------------------------|------------------------------------------------------------------------|
| Scope         | Macro level (system-wide / across subsystems)                                   | Micro level (individual classes, modules, functions)                   |
| Focus         | Basic structure, deployment, communication, scalability, system boundaries      | Code organization, reusability, loose coupling at the code level       |
| Impact        | Determines fundamental system properties (e.g., fault tolerance, latency)       | Affects the maintainability and extensibility of the source code       |
| Changeability | Extremely costly to change after the fact (often requires a redesign)           | Relatively easy to adapt through refactoring                           |
| Examples      | Microservices, event-driven architecture, layered architecture, CQRS            | Singleton, Factory, Strategy, Observer, Adapter (Gang of Four)         |

1. *Architectural patterns (macro level).*
  An architectural pattern is a fundamental blueprint for organizing a software system. It determines how coarse-grained building blocks (services, layers, nodes) communicate with one another and where data is processed or stored.

   - Characteristics: Concerns the entire system or large subsystems. Has a direct impact on non-functional requirements (NFRs) such as throughput, availability, security, and scalability.

   - Typical examples: Layered architecture (layered / n-tier): separation into presentation, business logic, and data storage. Event-driven architecture (EDA): loosely coupled services that communicate via asynchronous events (e.g., via Kafka or NATS). Microservices: decomposition of an application into independently deployable, specialized services. Client-server / peer-to-peer: fundamental distribution models.


2. *Design patterns (micro level).*
  A design pattern describes a proven, reusable solution to a concrete, locally confined programming problem within a module or component. The classic collection comes from the Gang of Four (GoF).

   - Characteristics: Solves problems at the level of classes, objects, interfaces, or functions. Is independent of the chosen overall architecture (a singleton works equally well in a monolithic and in a microservice architecture).

   - Classifications and examples:
     - Creational patterns: Control object creation (e.g., Factory Method, Singleton, Builder).
     - Structural patterns: Combine classes and objects into larger structures (e.g., Adapter, Decorator, Facade).
     - Behavioral patterns: Govern communication and the distribution of responsibilities between objects (e.g., Strategy, Observer, Command).

Tellingly, microservices appear on both sides of the common comparisons: as part of software architecture (see the table in the introduction) and as an architectural pattern of system architecture. This alone shows that the boundary between the two domains is not cleanly drawn in the traditional view.

On closer inspection, however, the differences along these dimensions do not necessarily affect the underlying patterns. The patterns are simply implemented differently in the two domains. One should therefore distinguish between the patterns themselves and their implementations, or implementation patterns, in the two domains.

Although architectural patterns (macro level) and design patterns (micro level) operate at different scales, many of them are based on the same fundamental principles of computer science: decoupling, abstraction, distribution of responsibilities, and flow control. Some design patterns are essentially conceptual equivalents or building blocks of architectural patterns that have merely been lifted into a system-wide or network-wide context.

Here are some pairs of essentially analogous patterns:
1. n-tier architecture: The software components interact along a layer model.
  - Design pattern: The structure of a software component is organized into presentation, domain, and data layers whose functionality builds on one another.
  - Architectural pattern: In distributed systems, n-tier architecture refers to the physical distribution of the layers across different computing nodes in the network (e.g., a 3-tier model with a client machine, an application server cluster, and a separate database server).
2. Object-type-based architecture: The individual parts are encapsulated according to the meaning of their data and the operations acting on it.
  - Design pattern: Object-oriented structuring of the code into classes and their instances, possibly supported by inheritance.
  - Architectural pattern: Microservice architectures organized by self-contained functional areas together with their data.
3. Mediating communication: Mediator $\leftrightarrow$ Enterprise Service Bus (ESB) / Event Broker
  - Design pattern (Mediator): Reduces the direct dependencies between multiple classes by introducing a central mediator object. All communication partners talk only to the mediator instead of directly to one another.
   Forms of inversion of control, such as callback registrations, can also be understood as a kind of event bus. This can be done through a separate mediator using selectors or through context-specific registrations (e.g., Java Swing).
  - Architectural pattern (ESB / Event Broker / Message Broker): Scales this principle to distributed microservices or subsystems. A central message broker (such as Kafka, NATS, or RabbitMQ) or an ESB decouples the services so that senders and receivers do not need to know about point-to-point connections.
4. Separation of responsibility and data: Model-View-Controller (MVC) $\leftrightarrow$ client-server architecture
 - Design pattern (MVC): Strictly divides a single application component into data management (model), presentation (view), and control (controller).
 - Architectural pattern (client-server/layered): Applies this strict separation of roles to the entire system or network. The client takes over the presentation and input logic (view/controller), while the server, as an independent node, is responsible for data management and business logic (model) and can further distinguish between services implementing the business logic and the business model. This assignment, however, only describes the usual manifestation with a human user; what actually defines the client-server pattern is examined in the article [On the Difficulty of Pinning Down Architectural Patterns](clientserver.md).
5. Asynchronous decoupling: Observer $\leftrightarrow$ Publish-Subscribe (Pub/Sub) / event-driven architecture
  - Design pattern (Observer): An object (subject) maintains a list of dependent objects (observers) and notifies them automatically of state changes (publish-subscribe on a small scale).
  - Architectural pattern (event-driven / pub-sub): Lifts this principle to the system level. Services or microservices publish events to an event stream or message bus, and other services subscribe to these events without the sender needing to know the receivers.
6. Synchronous vs. asynchronous requests
 - Design pattern: Using channels decouples requests from the generation of results by threads or similar parallel execution units.
 - Architectural pattern: e.g., using processes for requests via IPC or shared-memory mechanisms on a single machine.
7. Unified interface for complex subsystems: Facade $\leftrightarrow$ API Gateway / Backend for Frontend (BFF)
 - Design pattern (Facade): Provides a simplified, unified interface to a complex group of classes or a subsystem.
 - Architectural pattern (API Gateway / BFF): Serves as a single entry point for a microservice architecture. The gateway hides the multitude of internal services (auth services, domain services) behind a single interface and handles routing, load balancing, and aggregation.
8. Interchangeable algorithms: Strategy $\leftrightarrow$ microservice architecture / plugin architecture
 - Design pattern (Strategy): Makes it possible to change the behavior of an object at runtime by encapsulating interchangeable algorithms behind a uniform interface.
 - Architectural pattern (microservices / plugin architecture): Follows the same principle at the system level. A function is encapsulated behind a standardized interface so that its implementation can be replaced without affecting the overall system, as long as the interface is respected. With microservices, an individual service can thus be replaced by an alternative implementation. With a plugin architecture, several implementations are typically even available at the same time, e.g., the network and storage plugins of Kubernetes (CNI, CSI).
9. Access control and preprocessing: Proxy $\leftrightarrow$ API Gateway / Reverse Proxy (e.g., Nginx)
 - Design pattern (Proxy): Places a surrogate object in front of the actual object to control access, cache data, or enable lazy loading.
 - Architectural pattern (Reverse Proxy / API Gateway): Places a server in front of the actual application architecture to perform security checks, SSL termination, caching, and load balancing across the network.

This gives rise to a third problem area:

III. Fundamental architectural patterns are conflated with their implementation or application in the various architectural domains.

As a result, patterns are repeatedly reinvented or described under new names, instead of systematically exploring how fundamental patterns can be implemented in the various domains and exploiting similarities across levels. For example, the same principle of notification about state changes is described separately as Observer or Listener in code, as publish-subscribe via a message broker at the system level, and as the watch mechanism of the API server in Kubernetes.

The equivalences become particularly clear in parallel programming: goroutines that communicate via channels correspond to autonomous services that communicate via message queues, and a pool of worker threads on a shared queue corresponds to horizontally scaled, stateless instances behind a load balancer.

## Clearly Separating the Meaning of the Terms

Problems I and II have a common cause: system architecture fails to separate different roles cleanly and to assign them clearly to the appropriate areas of responsibility.

A first step is to distinguish between the possibilities and capabilities of an architecture and its implementation on, or mapping onto, a concrete execution environment: that is, between the level of pure software as an instantiable unit of execution and its implementation for a particular type of execution environment or in a concrete installation.

### Execution Environment

An execution environment is defined as follows:
> An *execution environment* is the set of all technical and logical elements, together with their provisioning interface, that can be used when deploying a software system to create concrete instances of the software in this environment.

In the simplest case, this can be dedicated computers with their networks and IP addresses; it can also be dynamic environments such as IaaS providers (e.g., AWS) or more complex systems, such as Kubernetes, that transparently distribute software parts across independent execution elements.

> *Technical elements* are elements used directly to execute system operations and functions, e.g., IP addresses, VMs, load balancers, or networks. *Logical elements* are artificial deployment constructs that the execution environment automatically maps onto other logical and, finally, technical elements.

### Splitting the Concept of System Architecture

<p align="center">
  <img src="../media/separation.png" style="width:50%" />
  </p>

Here, again, the different levels of interpretation must be distinguished.
The level is often clear from the context. However, when the relationship between the levels is the very point, the intended level must be stated explicitly.
In what follows, the level is therefore named as explicitly as possible, even where this is not strictly necessary.

To take the execution environment into account at the type level, that is, the set of supported element types, system architecture is split into two distinct architectural domains:

> The *abstract system architecture* complements the software architecture by describing the decomposition of the software into autonomous, deployable software components with their capabilities and the rules governing their instantiation.

This includes, in particular, information on whether and how such an autonomous component can be scaled horizontally and how any state it holds is (or must be) handled.

The abstract system architecture is thus clearly separated from the software architecture (cf. Problem II), even though both are typically the responsibility of development. While the software architecture describes the internal structure of the components, the abstract system architecture describes the components from the outside as deployable units, specifying exactly those capabilities and constraints that are relevant for mapping them onto execution environments. It forms an independent model and serves as the explicit interface to concrete system architecture.

> The *concrete system architecture* is the result of mapping the elements of the abstract system architecture onto element combinations according to a specific type of execution environment. Elements here are conceptual instances of element types supported by the execution environment.

Applied to the web shop example above, this would roughly mean the following:

Suppose Kubernetes is the execution environment (type). The application component is mapped onto a *Deployment*, the database component onto a *StatefulSet* with a *PersistentVolumeClaim*. The application *Deployment* is exposed through a *Service*, which in turn is made published externally through an *Ingress* (non-sticky). A *HorizontalPodAutoscaler* handles scaling.

The concrete system architecture now describes how the web shop can be run on a particular type of execution environment. To actually install it, the concrete system architecture must be instantiated on a particular instance of the execution environment, that is, on a particular Kubernetes cluster. What the concrete system architecture does not describe, however, is which elements in which cluster and namespace contribute to an instance of the software system.

The separation thus follows the same approach as the relationship between component and component model in the article [The Concept of a Component](component.md#separating-component-and-component-model): a description that is independent of the execution environment is only concretized in a controlled way by binding it to a context. The type of execution environment takes on the role of the component model.

### Deployment Model

To describe how a concrete system architecture is instantiated on a concrete instance of a particular type of execution environment, another model is needed. It is not an architectural model, because it merely instantiates the concrete system architecture already described for a dedicated instance of the execution environment. We call it the deployment model.

> A *deployment model* describes the instantiation of a concrete system architecture on an instance of the type of execution environment for which the architecture was designed.

The elements of a deployment model are thus determined by the type of execution environment and by the concrete system architecture designed for such an environment.

This yields three levels, each building on the previous one:
- The *abstract system architecture* describes the deployable software components with their capabilities and constraints and their relation to each other, independently of any execution environment.
- A *concrete system architecture* describes how the system described by the abstract system architecture can be deployed on a particular type of execution environment. It is, in a sense, an instance of the abstract system architecture for this type.
- A *deployment model* describes the instantiation of a concrete system architecture on a dedicated instance of the execution environment. It is thus the instance of the concrete system architecture in this environment.


<p align="center">
  <img src="../media/deploymentmodel.png" style="width:60%" />
  </p>

In the scenario above, the *Deployment* of the application component is instantiated with the name *webshop* in the namespace *myshop* of the cluster *k8s*. The identity of an execution environment (here k8s) can also play a role if software systems span multiple clusters.

This is where the logical elements of an execution environment enter the picture. Not every element of the web shop's concrete system architecture for Kubernetes directly describes a technical element at the execution level. A *Deployment* specifies which *images* (i.e., the software components of the web shop) are to run in which configuration and at what scale. The actual scale is determined by the autoscaler. The execution environment itself ensures that the corresponding technical execution elements (here *Pods*) are created. The *Deployment* is therefore such a logical element.

Although the deployment model describes concrete elements, it does not capture all technical elements existing in the environment at a given point in time. Moreover, this set of elements may change over time. The model is therefore not sufficient to describe a running system completely. It is nevertheless relevant, because it describes how the concrete system architecture is instantiated on a concrete execution environment.

### Runtime Component Model

A deployment model can contain higher-level, logical elements from which the execution environment creates further logical and/or technical elements on its own. It therefore does not completely describe the actual implementation of a concrete system architecture on an instance of the execution environment. It must be complemented by another model capturing these variable elements created by the execution environment.

<p align="center">
  <img src="../media/runtimecomponentmodel.png" style="width:70%" />
  </p>

> The *runtime component model* describes the complete set of elements within an instance of an execution environment belonging to a software system at a specific point in time, including their relationships to one another and to the elements of the deployment model.

This model is not designed by hand; its elements arise from the combination of the deployment model and the actions of the execution environment itself. It can therefore only be observed. This requires that the execution environment allows technical elements to be traced back to the corresponding elements of the deployment model.

Hereby, several infrastructure layers may be involved. For example, depending on the infrastructure used for the cluster, a *Service* that is meant to be reachable from outside the cluster creates a load balancer in the infrastructure. This load balancer is not directly visible at the cluster level, but can only be correlated through matching attributes on both sides.

The runtime component model can span many levels of detail. Depending on the point of view, the hypervisors of the Kubernetes nodes and their implementation in the underlying infrastructure could also be included. Execution environments are thus typically nested within one another. For example, a database schema (as an environment for tables) lives in a database that runs on VMs of an IaaS provider. These in turn run on one or more hypervisors. In practice, however, this layering is traced only as deep as is relevant to the observer (or as far as the observer can see or influence it).

### Assigning Responsibilities

With this structure, the areas of responsibility that the traditional two-way split mixes together can be clearly assigned:

| Model | Level of Interpretation | Responsible                                                                       |
|---|---|-----------------------------------------------------------------------------------|
| Software architecture | Type | Development of the software component                                             |
| Abstract system architecture | Type (independent of the execution environment) | Development or vendor of the software system                                      |
| Concrete system architecture | Type (for a type of execution environment) | Vendor (e.g., as bundled reference deployments) or operator or platform teams     |
| Deployment model | Instance | Operator of the installation                                                      |
| Runtime component model | Instance (at a point in time) | Dynamically generated by the execution environment and observed during operations |

The concrete system architecture thus forms the interface between the development of the software and its operation. It can be provided by the vendor for common types of execution environments, but it can equally be designed by an operator for their own environment. The prerequisite is that the abstract system architecture completely describes the capabilities and constraints of the components to enable this possibility for the operational area. This separation is especially crucial for components from other vendors and for the sovereign operation of local instances. In DevOps scenarios, where development and operations are in the same hands, the areas of responsibility coincide again; even there, however, distinguishing the models remains useful, because it makes the dependency on a particular type of execution environment visible.

#### Variable Assignment and Cut Points

The transitions between the models mark cut points: deliberately designed points of separation at which responsibility can pass from one party to another. Which party is responsible for which models is not fixed, but depends on the scenario:

- **The vendor supplies only the software.** The vendor is responsible for the software architecture and the abstract system architecture. Concrete system architectures are created by the operator or provided by third parties, for example, by a community for a particular platform or by a cloud provider as a managed service. The cut point lies between the abstract and the concrete system architecture.
- **The vendor also supplies concrete system architectures.** In addition to the software, the vendor provides ready-made implementations for common types of execution environments, e.g., Helm charts or Kubernetes operators, infrastructure templates for IaaS providers. The operator is then responsible only for the deployment model, i.e., the instantiation in their environment. The cut point then shifts to the transition between the concrete system architecture and the deployment model.
- **Platform team within the company.** An internal platform team designs concrete system architectures tailored to the organization's platform for both internal and third-party software. Operations teams running individual installations maintain only deployment models. Here, the concrete system architecture lies with a third party rather than with development or with the operation of the individual installation. Especially when proprietary and purchased software run together in the company's own installation, the platform team should use this position to pursue an architecture that is as uniform as possible; for example for networking, security, monitoring, or data storage, regardless of which concrete system architectures the individual vendors provide.
- **Integrating third-party components.** If a software system uses components from other vendors, their abstract system architecture becomes part of its own. The concrete system architecture of the overall system must adhere to the capabilities and constraints of all components involved without being able to influence their development.
- **DevOps or SaaS.** All models are in the same hands, and the cut points are initially not visible. If, however, the system later also needs to run as a local instance in third-party environments, e.g., for reasons of digital sovereignty, the abstract and concrete system architectures must be separated from each other after the fact. This is usually costly if the separation was not built in from the start.

For a cut point to actually hold, the higher level must in each case be described completely and explicitly. The web shop example shows why: the decision to keep the session state in cookies or URL parameters is what makes concrete system architectures without stickiness possible in the first place. If such a property remains implicit, or if, conversely, a component tacitly assumes stickiness or local persistent storage, another party cannot design a viable concrete system architecture. The software then works only in the environment for which it was originally intended.

A cut point is thus also an interface between the parties involved. At this interface, requirements can be formulated and negotiated in both directions: an operator or platform team can demand certain capabilities from the vendor, such as horizontal scalability without stickiness, while the vendor in turn can place requirements on the execution environment. Like any interface, however, it only holds if it is made explicit. A cut point that exists only implicitly offers no basis for such negotiation; conflicts and incompatibilities then only surface during implementation.

This also places requirements on vendors. The fewer assumptions an abstract system architecture makes about its later implementation, and the more clearly it names the remaining constraints, the better the software is to integrate into a given, uniform concrete system architecture, such as one defined by a platform team. The quality of an abstract system architecture is therefore measured not only by the software itself, but also by the range of concrete system architectures it permits.

Achieving this requires explicitly naming these architectural domains and establishing defined meanings for them. Only the conceptual separation of abstract system architecture, concrete system architecture, and deployment model creates a common language in which the parties can discuss responsibilities, cut points, and requirements. With the traditional, undivided concept of system architecture, this is not possible: what cannot be distinguished can be neither assigned nor negotiated.

### Self-Adaptation

Following the models introduced above, self-adaptation can be divided into three basic classes:

1. *Application adaptation:* Specific application components are adjusted via exposed interfaces, for example, through configuration or behavior control. These adaptations are application-specific and must be built into the software itself.
2. *Change of the deployment model:* The instantiation of the concrete system architecture is modified, e.g., by scaling component instances or expanding across additional environments. This is the responsibility of operations or of a control mechanism it employs as part of system management.
3. *Change of the runtime component model:* The execution environment adapts the technical elements on its own, based on its own mechanisms and the logical elements of the deployment model.

Some of the logical elements of an execution environment already belong to the third class; they constitute a generic form of self-adaptation. This does not apply to elements that merely describe a formal mapping onto a static group of other (technical) elements, but specifically to those that describe a dynamic adaptation based on the current state of the system. The *HorizontalPodAutoscaler* in Kubernetes is an example of this. Any adaptation that can be achieved with standard metrics alone at the level of the execution environment is thus handled by the environment itself.

In our example of the Kubernetes execution environment, the third class even operates at several levels:
- *With respect to the application instance:* Based on the metrics of the *Pods* and on environment-specific errors (e.g., out-of-memory crashes or problems on cluster nodes), *Pods* are added or removed to handle failure recovery or changing usage profiles. Although the adaptation affects the application, it is implemented entirely by mechanisms of the execution environment. At most, the application components need to expose metrics. The MAPE-K control loop is handled entirely by the environment and requires no application-specific solution.
- *With respect to the execution environment itself:* Here, the Kubernetes cluster is itself the application and adapts to changing load or error situations, for example by adding further nodes via a cluster autoscaler to accommodate a changing number of *Pods*.

Changes to the deployment model (class 2) are required, for example, if the execution environment offers no suitable logical elements or if structural changes to the deployment become necessary. This could mean extending the deployment to several Kubernetes clusters, or adding software instances for particular usage profiles or new user groups.

However, such adaptations are only possible if they are supported by the underlying architecture. To extend to several clusters, the abstract system architecture must allow the components concerned to be distributed, and the concrete system architecture must provide for a corresponding implementation, such as cross-cluster load balancing. The adaptation plan then merely extends the deployment model. One example is Gardener, a Kubernetes-as-a-Service (KaaS) system. Its architecture allows parts of its deployment to be extended to further clusters (so-called seeds) in any region and with different hyperscalers. Gardener carries out the necessary changes entirely on its own; today, however, such an extension is usually still triggered by a simple manual request. In principle, all that is missing for genuine self-adaptation is an additional controller that triggers the creation of new seeds when the usage profile changes. Self-adaptation thus always moves within the space of possibilities that the architecture opens up.

## Fundamental Architectural Patterns

<p align="center">
  <img src="../media/patterns.png" style="width:50%" />
  </p>

The third problem area concerns architectural patterns and their meaning in the two architectural domains of abstract system architecture and software architecture. As we have seen, many, if not most, of the patterns identified in these domains can be regarded as technical implementations of more fundamental structural and interaction patterns.

It therefore makes sense to first consider these patterns independently of the two architectural domains and to formulate them at a more fundamental level. Here, we do so only for a few examples, to illustrate the underlying idea.

Such fundamental patterns are not tied to a particular level. In principle, they apply across all levels of decomposition within a software system: from the division of a system into subsystems and deployable components, through the internal structure of individual components, down to modules, classes, and functions.

The starting point is the desire to structure the functionality of software and software systems so that, in non-trivial applications, smaller, manageable units with a clearly defined functional focus can be handled separately.

### Interaction Patterns

When functionality is split up, the parts must programmatically interact with one another.

The obvious candidate here is the basic request pattern (request-response/consumer-provider). Trivial as it may seem, it is the common foundation of almost all other patterns.

To this end, the units agree on an interface that describes:
   - the function,
   - the data to be passed,
   - the results returned,
   - the preconditions and postconditions.

Such an interaction comes in two variants:
   - *synchronous*: The caller blocks until the result of the call is available and receives it directly.
   - *asynchronous*: The caller issues a call (request) but does not wait for it to be fulfilled. Instead, a separate mechanism is used to synchronize with the result.

For result synchronization, there are several common patterns:
   - Polling: The caller actively asks, at times of its own choosing, whether a result is already available and whether the operation has completed.
   - Callback: When the operation completes, or when intermediate results become available, a callback is made to an operation specified together with the call.

From these primitives, one can derive and describe conventional procedure calls, object-based method calls, message passing, and interacting threads or coroutines, but also requests between distributed components, such as client-server relationships, HTTP(S), or RPC requests (with or without callbacks).

Instead of dedicated calls, the interaction can also take place by transmitting a data stream. The stream can be structured or unstructured, unidirectional or bidirectional. The sender sends a data stream to a receiver, which interprets and processes it until the data flow ends.
Both sides use requests to send or receive blocks of data. Conversely, a request can also be made via a protocol on a data stream serving as the connection between two elements.

In doing so, however, the level of abstraction changes. This highlights two key considerations:
- When describing and examining such patterns, care must be taken not to mix different levels of abstraction or detail, to distinguish cleanly between a pattern and its implementation.
- Patterns can be mixed across different architectural, decomposition, or abstraction levels. This applies in particular to systems and subsystems.

How easily these levels get mixed up, and what contradictory notions result, is shown in the article [On the Difficulty of Pinning Down Architectural Patterns](clientserver.md), using client-server architecture as an example.

### Structural Patterns

Based on the fundamental interaction patterns, further structural patterns for partitioning functional elements can be defined.

#### Layered Architecture (n-tier)

Architectural elements are assigned to layers that build on one another. Requests are restricted to one direction, from the top layer down to the bottom layer. Depending on the variant, parallel layers may exist, or calls may skip layers.

In the domain of abstract system architecture, the elements are autonomously acting components that, as separate processes, can also be distributed across different machines. IPC mechanisms or network protocols are used for this. The best-known example is probably the 3-tier architecture, which distinguishes between the presentation tier (UI), the application, and the database.

In the domain of software architecture, software modules or classes are assigned to such layers, restricting the direction of calls (functions/modules). As in abstract system architecture, however, the elements can also be parallel execution units (e.g., threads, goroutines) that interact within the program via channels or similar mechanisms.

#### Pipeline Pattern

Data passes through a sequence of processing units, one after another, to produce a final result.

This is a typical pattern in the domain of abstract system architecture, in which autonomous components are connected to one another via data streams. The input data is passed through all processing steps, during which data can be modified, enriched, or filtered.

Analogous scenarios exist in software architecture. A common example is a data processing loop feeding input into a nested sequence of processing functions, where the output of one stage serves as the input argument for the next.

#### Blackboard Pattern

Here, a central element (the blackboard, e.g., a database) serves as the data source for several independent processing units. Information is exchanged by changing a shared state model in the data source.

In the domain of abstract system architecture, it can be implemented, for example, as a shared database used by autonomous type-specific or function-specific processing components. One example is the Kubernetes controller/API server architecture for implementing a declarative provisioning system.

In software architecture, it usually takes the form of shared memory areas or object models.

Structurally, this is essentially a special case of the layer pattern with only two layers: the processing units form the upper layer, the shared data source the lower layer, and calls are made only from top to bottom. In terms of their arrangement, however, the elements are grouped in a star around the central element. The pattern thus forms the transition to the star architecture.

#### Star Architecture or Hub-and-Spoke

As with the blackboard pattern, several elements are arranged around a central element, but this element now acts as a central intermediary rather than merely as a data store. Data and requests can be forwarded via the central element to other connected elements.

In abstract system architecture, this corresponds, for example, to a central brokering component such as a message router or API gateway. In execution environments, the pattern can be found, for example, as the star topology of networks.

In the domain of software architecture, plugin models, for example, fall under this pattern: a central, stable functional core can be extended by plugins or by implementing extension points (statically or dynamically).

#### Event Bus / Publish-Subscribe

A specialized variant of the star architecture is an event bus. Here, the central element is reduced to propagating state changes. Connected elements deliver typed events or state changes to other elements, which can subscribe for the events that interest them. Producers and consumers of events do not need to know anything about one another (decoupling).

In abstract system architecture, the event bus appears as an autonomous central component, such as Redis Pub/Sub or RabbitMQ, with which other components can register in order to publish and consume events.

A typical example is the registration of callbacks for specific events, either centrally or decentrally, directly on modules or objects, as is commonly seen in UI frameworks such as Java Swing.

#### Object-Type-Based Architecture

In this pattern, the elements are organized according to clearly delimitable functional units; each element brings operations and data together under one roof. The elements thus represent particular types or groups of types of objects used by the system, and each handles all objects of its type. At the system level, the principle is also known as resource-oriented architecture.

The pattern underlies domain-driven design, as known from software architecture, but it can also be applied to abstract system architecture.

In abstract system architecture, it corresponds to the microservice architecture, in which a system is structured according to functional units and each service encapsulates the corresponding domain logic together with the specific state (data) they require. This also resolves the double assignment noted at the beginning: as a deployable unit, a microservice is an element of the abstract system architecture, while its internal structure is the subject of software architecture. The services are often cut along the *bounded contexts* of domain-driven design. In more specialized cases, the data can also be externalized (e.g., according to the blackboard pattern).

In software architecture, it corresponds to an object-based or object-oriented design, for example, with entities and aggregates in the sense of domain-driven design.

#### Combinations

Such patterns frequently occur in combination, both at different levels of granularity and at the same level. For example, the Kubernetes API server serves both to access the shared data store (data plane) and to register the controllers for state changes to this data store. Here we distinguish between the *data plane* as data storage, the *control plane* as the entirety of the controllers, and the *work plane* as the environment built up by the control plane. This deliberately deviates from the two-way split common in Kubernetes, in which the API server and data storage belong to the control plane.
The API server thus implements both the blackboard pattern and the event bus pattern, by acting itself as a source of events.

### Replication Patterns

The patterns described so far partition or distribute functionality across units (vertical distribution).
However, partitioning can also be applied to data (horizontal distribution). In this case, the data belonging to a functional component is distributed across several instances of this component.

Edge cases are pure data providers and purely functional units without data of their own.

Typically, the components concerned are scaled horizontally in order to increase the throughput of request processing or to reduce the disk/memory footprint of a single instance.

In such scenarios, two questions need to be addressed:
- How is shared data storage handled?
- How is the state of a sequence of requests handled?

#### Data Storage

Various scenarios arise here:

- **Scaling purely functional components**

  If a component holds no data that needs to be persisted, any instance of the same component can process any request/call. Components using it can direct calls to potentially any instance.

  To keep this transparent to the caller, a load balancer can be used. If the callers are also scaled horizontally, fixed instances can instead be assigned to each caller instance (local groups with a fixed usage relationship), or any combination of the two can be used.


  <p align="center">
  <img src="../media/functional.png" style="width:40%" />
  </p>


  Such replication can take place both at the level of abstract system architecture and within the scope of software architecture inside a program. In the latter case, parallel mechanisms such as threads or goroutines are involved. Load balancing is typically achieved via queues. A typical example is a web server that processes requests in multiple threads.

- **Stateful components**

  To scale a component that holds data of its own with significance beyond the individual instance (unlike, e.g., metrics), there are two basic patterns for distributing this data across the instances. The third option is to externalize it. In the first two cases, unlike with purely functional components, interaction between the instances is typically required.

  This applies both to components combining logic with data and to dedicated data storage components (e.g., etcd). In the latter case, the component API focuses exclusively on data management.

  - **Data replication**

    Each instance of the component holds a copy of the entire required data set. Changes must accordingly be replicated across all instances. This can be done, for example, using consensus protocols such as Raft.

  - **Data partitioning**

    Each instance contains only a designated shard of the overall dataset. If an instance needs data from other instances, it must obtain it from those peer nodes. This is usually done via peer-to-peer architectures, e.g., index-based architectures, hypercube architectures, or ring-based topologies such as Chord.

  - **Data externalization**

    Instead of holding data itself, a component can fall back on a combination of other patterns. It is therefore not a pattern in its own right, but the combination of scaling purely functional components with a vertical distribution pattern. The instances themselves become purely functional components, and data storage is moved to a shared layer. This can be, for example, a central database or a component for distributed data storage as in the previous case.

Any combination of these patterns is also possible, for example, caching frequently used data whose original is not stored on the given instance. 

#### Session-Based Requests

Component state is not limited to persistent domain data. A sequence of requests can also require transient state. It needs neither to be persisted as system state nor to be shared with other sequences, but it serves the provider as intermediate storage for the related requests. Such a state is typically called a session.

For such a session-based component, it must be ensured that the processing instance has access to the session state. This can be achieved through different mechanisms:
- *The session state is regarded as part of the component state and is identified, e.g., by a session ID or a user identity.*
  A session ID only makes sense if a session can be resumed after being interrupted by the user and/or if a session timeout is used so that orphaned sessions can be removed from the component state. Using static keys, such as a user identity, on the other hand, ties the session to an external life cycle.
- *The session state is maintained by the requester.*
  It is passed along with every request, and the result of an operation returns the new state or a state change. (In the case of web UIs, this can be done, e.g., via cookies or URL parameters.) This means that every request can again be distributed freely across the available instances.
- *The session state is held in one instance.*
  This requires that all requests within a session are handled by the same instance. Such an instance can then again be regarded as stateless (apart from the session state).
  - *Connection-oriented session.*
    Requests within a session are handled over a standing connection between the parties involved. A break in this connection must be detected so that the state can be removed.
  - *Preserving the assignment between requester and executing instance through load balancing.*
    A requester is identified by an ID that load balancing uses to forward follow-up requests to the same instance. Here, too, a session timeout is needed so that the instance is able to remove orphaned sessions. In load balancers, this behavior is typically called stickiness or session affinity; the assignment is made, e.g., via the source IP address or a cookie. In Kubernetes, this can be configured for *Services*, and for *Ingress* resources depending on the Ingress controller used.

#### Caching

In addition to these patterns, the scaled instances can also maintain local caches.
This requires mechanisms for cache consistency.

Since typically not all instances need all data, each instance requests only the parts it needs and keeps them up to date via an event bus pattern.

### Mapping

These fundamental patterns are then implemented specifically in their respective architectural domains, using domain-specific communication mechanisms and distribution scenarios.
This yields domain-specific pattern mappings. Different scenarios may well lead to quite different implementations of the same pattern, but their basic behavior can always be described by the underlying patterns. Here, too, as with the relationship between component and component model in the article [The Concept of a Component](component.md#separating-component-and-component-model), an abstract description is only concretized in a controlled way by binding it to a context.

## Conclusion

A clear separation of areas of responsibility, as shown by the assignment of the models to development and operations, can also be applied to the concept of architecture.
The distinction between abstract and concrete system architecture makes it possible to cleanly separate the different domains of system architecture.
Different concrete system architectures can thus be modeled for different types of execution environments, all based on a single abstract system architecture that describes what a software system can do.
Finally, the deployment model describes the instantiation of a concrete system architecture in a concrete execution environment, and the runtime component model describes the resulting observable runtime state. The transitions between these levels form cut points at which, depending on the scenario, responsibility can pass between vendor, platform team, and operator.

The most important effect of this structure, however, is conceptual: it gives the parties involved a common language. Only when the areas are named and given a defined meaning can they be talked about at all. Only then can responsibilities be assigned and the cut points be made explicit and negotiated as interfaces between the parties. Without this conceptual separation, none of this would be possible.

Describing fundamental architectural patterns makes the commonalities between system and software architecture visible. The patterns become reusable and transferable. In addition, a clear distinction can be made between implementation variants and the underlying patterns.

## Appendix A: Glossary

**Abstract system architecture.** Decomposition of the software into autonomous, deployable software components with their capabilities and the rules that apply to their instantiation, independently of any execution environment. It describes the components from the outside and forms the explicit interface to the concrete system architecture.

**Concrete system architecture.** Result of mapping the abstract system architecture onto the element types of a particular type of execution environment. It describes how the system can be deployed on this type of execution environment and is, in a sense, an instance of the abstract system architecture for this type.

**Cut point.** Transition between two models at which responsibility can pass from one party to another. It is at the same time the interface at which requirements are negotiated between the parties, and it only holds if it is made explicit.

**Data plane, control plane, work plane.** Distinction between data storage (data plane), the entirety of the controllers (control plane), and the environment built up by the control plane (work plane). It deliberately deviates from the two-way split common in Kubernetes.

**Deployment model.** Instantiation of a concrete system architecture on a particular instance of the type of execution environment for which the architecture was designed. It is not an architectural model.

**Execution environment.** Set of all technical and logical elements, together with their provisioning interface, that can be used when deploying a software system to create concrete instances of the software in this environment, e.g., dedicated computers, an IaaS provider, or Kubernetes. Execution environments can be nested within one another. Another common term for it is *runtime environment*.

**Fundamental architectural pattern.** A pattern that is described independently of the architectural domain and can, in principle, be implemented at every level of decomposition of a software system, in the abstract system architecture as well as in the software architecture, e.g., the layer, pipeline, or blackboard pattern.

**Instantiation.** Transformation of a concrete system architecture into elements of a particular instance of an execution environment. Its result is a deployment model.

**Level of interpretation.** The level at which a term is used: to denote a type or class of arbitrarily instantiable elements (type level), to denote concrete instances (instance level), or in a hybrid way for an essentially arbitrary instance within a system.

**Logical elements.** Artificial deployment constructs that the execution environment automatically maps onto other logical and, ultimately, technical elements, e.g., a Kubernetes *Deployment* from which *Pods* are created.

**Mapping.** Transformation of the elements of the abstract system architecture into element combinations of a particular type of execution environment. Its result is a concrete system architecture.

**Runtime component model.** Complete set of the elements of an execution environment (instance) that belong to a software system at a given point in time, with their relationships to one another and to the elements of the deployment model. It is not designed but can only be observed.

**Self-adaptation.** Autonomous adaptation of a running system to changed conditions. Three classes are distinguished: application adaptation, change of the deployment model, and change of the runtime component model.

**Software architecture.** Description of the internal structure of the software components, i.e., how code elements such as functions, modules, or classes are composed into software or software components.

**Space of possibilities.** The set of concrete system architectures that an abstract system architecture permits. Self-adaptation always moves within this space.

**Technical elements.** Elements used directly to execute system operations and functions, e.g., IP addresses, VMs, containers, processes, load balancers, or networks.

## Appendix B: Related Approaches

Individual aspects of the structure described here can also be found in other work and specifications. However, each of them addresses only part of the question. (Result of a search using Anthropic Claude)

**Classical architectural views.** The *physical view* in Kruchten's 4+1 view model describes the mapping of the software onto the hardware and thus corresponds to the traditional, undivided concept of system architecture as described in the problem areas. The deployment view in arc42 describes the technical infrastructure and the mapping of the building blocks onto it; where there are several environments (e.g., development, test, production), it should be created for each one. In its deployment diagrams, C4 explicitly distinguishes between the elements of the static model and their instances (*software system instances*, *container instances*) in a particular environment. Both thus essentially describe what is called the deployment model here. Neither provides for an abstract system architecture independent of the execution environment or a concrete system architecture for a type of execution environment as models in their own right.

**Model Driven Architecture (MDA).** The OMG distinguishes between a platform-independent model (PIM) and platform-specific models (PSM), which are derived from the PIM through a mapping. Structurally, this corresponds to the relationship between abstract and concrete system architecture. MDA, however, aims at generating implementations for middleware platforms, not at deployment onto execution environments or at assigning areas of responsibility.

**TOSCA.** The OASIS specification TOSCA distinguishes between node types, topology templates, and the instance model of a running service. This largely corresponds to the sequence of element types of an execution environment, concrete system architecture or deployment model, and runtime component model. TOSCA explicitly sees itself as a technology-neutral and vendor-neutral language. Abstract node templates, which the orchestrator replaces with concrete implementations only at deployment time, also make it possible to describe a level that is independent of the concrete platform. The focus, however, is on the topology of a service, not on the capabilities and constraints of the components in the sense of the abstract system architecture.

**Essential Deployment Metamodel (EDMM).** Derived at the University of Stuttgart from an analysis of 13 deployment technologies, EDMM describes deployments independently of a particular deployment technology, and its models can be transformed into concrete technologies such as Terraform, Ansible, or Kubernetes. It thus abstracts from the tool used to implement an installation, but not from the type of execution environment: an EDMM model still describes concrete components such as VMs from a particular provider or a particular database service. It therefore corresponds more closely to a concrete system architecture formulated in a tool-neutral way.

**Open Application Model (OAM) and Score.** OAM separates *components*, which are provided by development, from *traits* such as autoscaling, upgrade strategies, or ingress routing, which according to the specification represent *operator concerns* and are added by the application operator role. The reference implementation is KubeVela. Score, a CNCF sandbox project, draws a similar line between the environment-agnostic description of a workload, which is the developer's responsibility, and its environment-specific implementation by the platform; the specification explicitly sees itself as a contract between development and operations. Both thus implement the idea of the cut point as a specification format; the workload description acts, in a sense, as a contract between development and the platform team.

**Models@run.time.** This line of research understands a runtime model as a causally connected self-representation of a running system that reflects its structure, behavior, or goals and can be manipulated at runtime; it serves as the basis for self-adaptation in the sense of MAPE-K. The focus is often on behavioral models, such as Markov chains or queueing models for evaluating and predicting quality attributes. The runtime component model, by contrast, is a purely structural, observed model of the elements actually present. It comes closest to architecture-based approaches to self-adaptation such as Rainbow, which use an architectural model of the running system as the basis for adaptations.

**Patterns.** That architectural and design patterns differ mainly in the granularity of their elements is frequently noted in the literature. A systematic reduction to common fundamental patterns, as outlined here, is, by contrast, rare.

Compared with these approaches, this article focuses on three points: deriving the structure from the type/instance dilemma of the concept of system architecture, the variable assignment of the models to different parties via explicit cut points, and the significance of the conceptual separation as a common language. Within this framework, the specifications mentioned can be classified as concrete manifestations of individual levels or transitions.

### Sources

- P. Kruchten: [The 4+1 View Model of Architecture](https://www.ics.uci.edu/~michele/Teaching/INF117-S08/Krutchten%204+1View%20SWArch.pdf), IEEE Software 12(6), 1995
- [arc42](https://arc42.org/) and [C4 Model](https://c4model.com/)
- OMG: [Model Driven Architecture (MDA)](https://www.omg.org/mda/specs.htm)
- OASIS: [TOSCA Version 2.0](https://docs.oasis-open.org/tosca/TOSCA/v2.0/TOSCA-v2.0.html)
- M. Wurster et al.: [The Essential Deployment Metamodel: A Systematic Review of Deployment Automation Technologies](https://arxiv.org/abs/1905.07314) ([DOI 10.1007/s00450-019-00412-x](https://doi.org/10.1007/s00450-019-00412-x))
- [Open Application Model Specification](https://github.com/oam-dev/spec)
- [Score Specification](https://github.com/score-spec/spec) and [documentation](https://docs.score.dev/docs/)
- N. Bencomo, S. Götz, H. Song: [Models@run.time: a guided tour of the state of the art and research challenges](https://publications.aston.ac.uk/id/eprint/37117), Software and Systems Modeling 18(5), 2019
- D. Garlan et al.: [Rainbow: Architecture-Based Self-Adaptation with Reusable Infrastructure](https://www.cs.cmu.edu/~able/publications/computer04/), IEEE Computer 37(10), 2004

## Appendix C: Literature and Technologies Mentioned

### Literature

- M. van Steen, A. S. Tanenbaum: [Distributed Systems](https://www.distributed-systems.net/), 3rd edition, 2017
- E. Gamma, R. Helm, R. Johnson, J. Vlissides: *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley, 1994
- E. Evans: *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003
- J. O. Kephart, D. M. Chess: *The Vision of Autonomic Computing*, IEEE Computer 36(1), 2003 (origin of the MAPE-K model)
- D. Ongaro, J. Ousterhout: [In Search of an Understandable Consensus Algorithm](https://www.usenix.org/node/184041), USENIX ATC 2014 (Raft, see also [raft.github.io](https://raft.github.io/))
- I. Stoica et al.: [Chord: A Scalable Peer-to-peer Lookup Service for Internet Applications](https://pdos.csail.mit.edu/archive/6.824-2012/papers/stoica-chord.pdf), ACM SIGCOMM 2001
- M. Fowler: [CQRS](https://martinfowler.com/bliki/CQRS.html)

### Kubernetes and Ecosystem

- [Kubernetes](https://kubernetes.io/), in particular [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) and [Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Cluster Autoscaler](https://github.com/kubernetes/autoscaler)
- [kcp](https://github.com/kcp-dev/kcp)
- [Gardener](https://gardener.cloud/)
- [Helm](https://helm.sh/)
- [Container Network Interface (CNI)](https://www.cni.dev/) and [Container Storage Interface (CSI)](https://github.com/container-storage-interface/spec)
- [etcd](https://etcd.io/)

### Amazon Web Services

- [Amazon EC2 Auto Scaling](https://aws.amazon.com/ec2/autoscaling/)
- [Application Load Balancer](https://aws.amazon.com/elasticloadbalancing/application-load-balancer/)
- [Elastic IP Addresses](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html)

### Messaging and Other

- [Apache Kafka](https://kafka.apache.org/), [NATS](https://nats.io/), [RabbitMQ](https://www.rabbitmq.com/), [Redis](https://redis.io/)
- [NGINX](https://nginx.org/)
- [Java Swing](https://docs.oracle.com/javase/tutorial/uiswing/)
