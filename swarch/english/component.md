# The Concept of a Component: From Functionality to Runtime Instance

The original German version can be found [here](../german/component.md). This English version was translated with the help of Anthropic Claude.

## Abstract

In software development, the term component is hopelessly overloaded. It is used for modules, building blocks, subsystems, or entire systems, sometimes for a functionality, sometimes for an artifact, sometimes for a running instance, and in the process it silently shifts between the type level and the instance level. Starting from a general definition, this article develops a consistent conceptual framework that covers the life cycle of software, from functionality through source and artifact to the runtime instance. Within it, common terms can be located at their respective level, and it becomes clear why the same name denotes different things depending on the level.

The foundation is the definition of a component as a part that represents a unit of functionality, with the yardstick of a focus that is as narrow as possible, yet appropriate to the problem and the level. According to this definition, the common labels do not denote fundamentally different concepts; they reflect the granularity, the embedding, or the focus on particular properties. The definition yields a principle for cutting components (clear boundaries, and coupling weaker than internal cohesion) that differs from goal-oriented criteria such as independent deployability or team assignment; accordingly, the interface is aligned with the encapsulated functional domain, not with the current context of use.

The conceptual framework builds on this. Component and component version separate the type level from the instance level, where the instance level is relative to the relationship under consideration. The component model separates the functionality from the handling of its versions: it represents them by envelopes, and properties such as delivery, installation, or replacement belong to it, not to the component. An abstract component version exists only in concrete forms, which arise from one another through transformation, nesting, and composition on the same level. Only instantiation changes the level: it creates specimens with an assignable state of their own and thereby couples component models into instantiation chains. The classical definitions of Parnas, McIlroy, Szyperski, and UML can also be placed in this way; some of their statements are to be read in a generalized way, others rest on a mixing of levels. A statement about components becomes precise only when it also names the level, the interpretation, and the component model.

## General Usage

The term component is used in many contexts and fields:

- Computer science / software development: reusable software building blocks with well-defined interfaces (component-based development, UI components in React/Angular, hardware components such as CPU or RAM)
- Engineering / mechanical engineering / electronics: parts and assemblies (e.g., resistors, capacitors, vehicle components)
- Mathematics / physics: components of a vector (e.g., x, y, z), connected components in graph theory, force components
- Chemistry: constituents of a mixture or material system (e.g., two-component adhesives, multi-component systems)
- Statistics: e.g., principal component analysis (PCA), components of a time series (trend, seasonality, residual)
- Medicine / pharmacy: blood components (red blood cells, plasma), active ingredient components of vaccines
- Business / logistics: parts in bills of materials and supply chains, component suppliers
- Linguistics: semantic components (semes)
- Music / art: elements of a composition (melody, harmony, rhythm)
- Psychology / sociology: components of attitudes (cognitive, affective, behavioral)


A component (Latin *componere*, to put together) generally denotes a part of a larger whole.
Here, we look at components in a technical context, and in software development in particular.

It is certainly no exaggeration to say that the term component is hopelessly overloaded even within this single field. It is used in system and software architecture, at very different levels, from different perspectives, or as part of specific technical component models (e.g., OSGi). This is rooted in the general nature of the term itself.

In system and software architecture, the term is commonly used to describe a particular structural level. Usually, three basic levels are distinguished; the following profiles reproduce this division as it is found in textbooks and in practice. How firm its boundaries really are is examined afterwards:
1. The **module** (the software architecture view)

   A module serves to organize, encapsulate, and reuse source code.

   - *Focus*: Static structure, code organization, namespaces, and dependency management.
   - *Level*: Software architecture.
   - *Point in time*: Compile time / build time.
   - *Autonomy*: None; as a pure code structure, it can only be used as part of a component within a system.
   - *Visibility*: Determines which symbols (functions, types, classes) are exported or kept internal.
   - *Example*: A Go module (go.mod) or a specific directory of related functions that is versioned and imported as a unit.


2. The **component** (the architectural view)

   A component is a self-contained system element with a clear, contractually guaranteed interface (contract) that encapsulates specific responsibilities.

   - *Focus*: Encapsulation of behavior and state, replaceability, and composability (composable architecture).
   - *Level*: System architecture.
   - *Point in time*: Deployment / runtime.
   - *Autonomy*: Low to medium; it usually works only in the context of a higher-level environment and has no complete system infrastructure of its own.
   - *Interfaces*: Communicates exclusively via well-defined interfaces (APIs, RPCs, ports & adapters), which keeps its internals (the implementation) completely hidden.
   - *Example*: A standalone microservice, a CoreDNS plugin, a UI widget, or a logical component in a UML component diagram. A component can consist internally of many individual modules.


3. The **system** (the whole)

   A system is the highest level considered: a set of interconnected components and subsystems that work together to fulfill an overarching purpose (business value or an overall technical task).

   - *Focus*: The overall result, the system boundaries to the outside world (environment), and the interplay of all parts.
   - *Level*: System architecture.
   - *Point in time*: Deployment / runtime.
   - *Autonomy*: Fully autonomous unit.
   - *Interface*: The system is defined by its own self-contained interface to the outside world.
   - *Example*: A complete cloud platform, an ERP system, or an autonomous vehicle.

Since this division is often too coarse, three additional levels are introduced, each of which can be structured freely:

- The **package** below a module (a referenceable unit within a module)

   A package is the smallest grouping unit above individual classes or types.

   - *Focus*: Structuring a module at the code level to encapsulate program elements.
   - *Level*: Software architecture.
   - *Point in time*: Compile time / build time.
   - *Autonomy*: None; directly tied to the module, often a language construct for controlling visibility.


- The **subcomponent** below a component (a structured component)

   Like a component, but as a fine-grained building block within one.

   - *Focus*: Functional decomposition of a component (white-box view).
   - *Level*: Internal structure of a component.
   - *Point in time*: Same as the enclosing component.
   - *Autonomy*: Tied to the enclosing component.


- The **subsystem** between component and overall system (the partial system)

   A subsystem is a well-defined part of a larger system that is itself structured like a standalone system (consisting of several components and modules) but performs a specific, subordinate, yet self-contained overall function for the main system.

   - *Focus*: Functional decomposition and area of responsibility (domain bounding).
   - *Level*: High-level structure within a system.
   - *Point in time*: Deployment / runtime.
   - *Autonomy*: Higher than that of a single component; a subsystem often encapsulates a domain or layer of its own and has its own internal architecture.
   - *Example*: The entire payment subsystem within an e-commerce platform (consisting of components for credit card verification, PayPal integration, and invoicing).


The boundaries between these architectural levels are fairly blurry and are often merely a consequence of technical constraints.
In Go, for example, a module is the only unit that can be versioned and, as such, referenced. It is divided into packages, which reference other packages within the referenced module version. At the system level, whether an element is regarded as a subsystem or as a component of a system is a matter of perspective.

How a given piece of functionality is classified thus depends either on its technical representation or on one's perspective. There are no rigid boundaries between module, subcomponent, component, subsystem, and system. It is a scalable abstraction model, loosely aligned with certain roles:

- Module: The technical code unit (files, directories, namespaces).
- Component: The functional building block (interface + any internal implementation).
- Subsystem: A large component that encapsulates an entire domain or layer as a standalone partial system.
- System: The overarching structure made up of all of these.

The coarser the view, the more likely a complex subsystem becomes a simple component again; the finer the view, the more likely a supposed "component" turns into an entire subsystem with its own internal structure.

Moreover, all levels ultimately reflect the basic meaning of a component. Reserving the term for a single level is therefore a matter of practicality rather than of intrinsic properties.

So what makes something a component? And how is it structured?

## Component and Component Model

### Definition

To approach the concept of a component, we start with the original meaning of the word: part of a whole.
As such, the term takes on a specific meaning within a larger context. In a technical setting, this means a particular piece of functionality. In the physical world, however, a part of a whole usually refers to a concrete object. The term thus runs into the unavoidable dilemma of type (or class) versus instance. It can describe a purely abstract functionality without referring to a particular implementation or instantiation in a concrete system, or a particular implementation used in an overall system. The Go module system illustrates this: modules are versioned structural units, but any use always references a concrete version of a module.

Yet even this interpretation does not cover a common meaning of the technical concept of a component: the concrete object built into a system. For a resistor, three levels can be distinguished: the abstract function (a resistor of 10 kΩ), a specific product of a manufacturer, described by its data sheet and part number, and the individual resistor soldered into a particular device. The version, as a particular technical implementation of the abstract functionality, is used to create any number of identical instances that can be built into concrete systems. We thus find two successive levels of instantiation.

The level of interpretation thus depends implicitly on the context, which may or may not be unambiguous. Hybrid usage is also common, in which the type is used to refer to a particular instance or its role in a system.

Naming the level of interpretation unambiguously becomes even harder when a type is used to characterize or classify a component. UML, for example, distinguishes between «Subsystem» and «Service» for components, or «Executable» and «Library» for the artifacts that manifest them. A generator can then use this information to produce different implementations. This makes it extremely difficult to put the intended meaning precisely into words.

Since this additional meaning, the component type, essentially relates to specific component models and is merely an attribute, we can set it aside when considering components in general, but we must not use the concept to distinguish between the type level and the instance level.

To sum up: we need to distinguish between the type level and the instance level, where the instance level can itself have several stages. To keep the definition as independent of this distinction as possible, we choose one that holds at both levels wherever possible.

> A **component** represents a unit of functionality that is as narrowly defined as possible.

It describes, contains, or implements such functionality. The "as possible" is not part of the definition proper but a yardstick: every part that represents a unit of functionality is a component; how narrowly that functionality is defined determines how good the cut is. As narrow as possible does not mean as narrow as can be, but appropriate to the problem and the level; where this limit lies remains a design decision. At the type level, this always means the general role or abstract functionality that the component takes on, or can take on, in an overall system. We start with the direct level of instantiation: with respect to the component, the interpretation as an instance denotes a version of the component. To distinguish the levels more precisely, we use a term of its own for it:


> A **component version** is a particular implementation of the functionality represented by the component, with its concrete interfaces: both the provided interface and the required interface.

The abstract functionality described by the component (type) allows at most qualitative statements about the interface. Whatever is defined at the level of the component binds all of its versions: the general functionality as well as any guaranteed properties, for example non-functional ones such as timing behavior. A version concretizes this in a specific interface and can guarantee further properties that apply only to it. A concrete interface description is only possible for a particular version, since both the external view and the requirements may differ from version to version. This is the core idea behind *semantic versioning*. It follows that the concrete (or technical) dependencies, too, belong to the version alone, even though the component itself may already imply certain functional dependencies; a payment processing component, for example, functionally presupposes exchange rates, but which component supplies them, and via which interface, is only determined by the version.

A component version is any individual implementation, not merely a link in a temporal sequence. Configuration management accordingly distinguishes between revisions, which follow one another, and variants, which coexist. Variants can in turn differ along several dimensions, for example by platform, which can itself split further (in Go, e.g., by operating system and processor architecture), or by functional properties such as precision or resolution; each of these variants can in turn exist in several revisions, which may themselves be organized as a tree. The version space is thus multidimensional. For the rest of this discussion, however, this distinction is not of central importance: revisions and variants alike are component versions.

For the resistor in the example above, a component version is a specific product of a manufacturer: it implements the function with concrete properties such as power rating and tolerance and defines its interface for mounting through its dimensions, wire diameter, and connection points. How the function is implemented, for example as a carbon film, metal film, or wirewound resistor, remains hidden behind this interface; it affects only properties such as noise or temperature behavior, which the data sheet either guarantees or does not.

A component version is thus a particular instance of a component, in the sense of a concrete implementation of the semantics defined by the component. This allows us to name the different meanings of the term unambiguously:
- *Component type*: The classification of a component in a given classification scheme. This is a type attribute, not the interpretation at the type level; the term is therefore unsuitable for denoting the latter.
- *Component* (type level): An identity that represents a particular piece of abstract functionality. It is a conceptual construct without a representation of its own; it is expressed only by its name, which stands for its semantics, that is, the meaning its versions share; in a component model, this name is part of the identity of its versions. The term can also be used in a hybrid way when the distinction from the component version is not relevant or is clear from the context; it then refers to a version of the component that is either unspecified or clear from the context. This article, too, uses the term in this abbreviated sense. Where the levels themselves are at issue, however, for example in definitions, core statements, and the classification of other concepts, the level is named explicitly. Accounts of other definitions retain the terminology of their authors; only the classification uses the terms introduced here.
- *Component version* (instance level): A particular implementation of the functionality represented by the component, carrying interface and dependency definitions.

This also allows us to place the two successive levels of instantiation from the beginning of this section. The instance level must always be understood relative to the relationship under consideration: with respect to the component, the component version is its instance, just as the manufacturer's product is an implementation of the 10 kΩ resistor. For an execution environment, however, it is itself a type again, one that is only instantiated at deployment (see [Instantiation and State](#instantiation-and-state)), just as any number of identical pieces of the product are soldered into devices. This pattern can also continue across several levels; the two levels of the resistor are only the simplest case. What common usage, for example in architectural views, calls a component instance means, in this sense, such a runtime instance of a component version and corresponds to the soldered-in resistor.

This is to be distinguished from the description of components, for example in UML: it does not bring forth anything real, but merely describes components and their instances (see [Appendix: Description Level and Described World](#appendix-description-level-and-described-world)). Whenever instantiation is mentioned in what follows, instantiation in the described world is meant.

These definitions are independent of the architectural level under consideration. The conventional terms system, component, and module are thus specialized terms for the granularity at which the component is viewed in relation to an overall system. At every level, the definition should be kept in mind: narrowly defined functionality, always with respect to the level under consideration only. This leads to the following principle:

> Components at the same level must be clearly set apart from one another and, compared with their internal cohesion, be less tightly coupled to one another.

The finer the granularity, the narrower the focus: the interface of a component becomes more specific, while its reusability becomes more general. Moving upward, the opposite holds: larger components offer more comprehensive functionality but are more tightly bound to a particular context of use. Much as with type compatibility in programming languages, the interface thus behaves covariantly, becoming finer with the granularity, while reusability behaves contravariantly, becoming more general in the opposite direction. More generally reusable means more broadly applicable, not necessarily more worthwhile: the smaller a component, the more often it can be used, but the less each individual use yields, while the effort for composition increases. At some point, the balance tips. Whether a further decomposition is worthwhile is a different question: it determines when componentization stops, but it is not part of the concept of a component.

This principle is, at the same time, the general rule of componentization (how do I divide something into parts?), and it applies at every level. In every case, this means achieving loose coupling and high cohesion, so that the architecture remains maintainable and testable and goals such as scalability become achievable in the first place. The dedicated focus of the functionality represented by a component allows for high internal cohesion, as well as encapsulation and decoupling from the internal implementation. The requirement that a component's relationship to other components at the same level be weaker than its internal cohesion calls for coupling that is as loose as possible, which leaves room for local changes without affecting the entire web of components. This already covers two principles of a good (software or system) architecture:
*decoupling* and *separation of concerns*. If the identified functionality of a component is then lifted out of its original context of use and generalized, it can be made available to a wider range of application scenarios. This also addresses the third central principle of software development: *abstraction*. These three principles thus follow directly from the definition of a component and its yardstick; abstraction, and with it improved reusability, is made possible but is not mandatory.

The definition also determines what a component shows to the outside. Since it represents functionality, the component defines this functionality in general terms, and its versions concretize it in a specific interface, possibly including guaranteed non-functional properties such as its timing behavior, but not its implementation. Decisions about how the functionality is implemented remain internal. This corresponds to information hiding as described by Parnas, often also called encapsulation: what is hidden can change without affecting the users. The principle that determines where to cut is thus complemented by a rule that determines what becomes visible at the interface. This separation makes it possible to keep the interface of different versions compatible, and thus to replace versions without necessarily having to adapt the users.

### Interface Design

The cut determines which functionality a component represents, and information hiding determines that its implementation does not become visible at the interface. This leaves open what the design of the interface itself should be guided by. The obvious answer is to align it with what the concrete componentization requires of the component, that is, with the partial functionality its current users need. The interface would then be decoupled from the internal implementation, but would still be bound to the context of use.

A more sustainable approach is to align the interface with the encapsulated functional domain, that is, with the model in which the abstract functionality of the component itself is described, and to do so as independently as possible of the partial functionality required within the concrete componentization. Specific needs of a user are handled on the user's side, for example in an adapter. The interface is thus decoupled in two directions: inward from the implementation (information hiding) and outward from the context of use. The two directions correspond to two forms of decoupling that lie at different levels:

- *Decoupling of use*: a component version can be used without knowledge of its implementation and replaced by a compatible version. This concerns the structure of the software and is already achieved by information hiding; an interface tailored to the context of use provides it as well.
- *Decoupling of the development work*: users and the component they use can be developed further independently of one another across versions, without every new use entailing an extension of the component. This concerns the level of development organization, that is, the work packages, and additionally requires decoupling the interface from the context of use.

The second form is easily overlooked. It lies between two perspectives that are usually treated separately: modularity and information hiding are regarded as a matter of software structure, coordination and team assignment as a matter of development organization. That a design decision at the interface determines the coupling of the development work falls between the two. Moreover, its consequences only show up late: not at design time, and not during development either, but with the next use that requires an extension of the component. The coupling then appears as a planning or prioritization problem, and the discussion revolves around who implements the extension and when, rather than around how the interface is cut. This form of coupling is readily observed in practice: de Souza and Redmiles describe developers asking other teams to extend their interfaces with the services they need, and, because of differing schedules, sometimes implementing these extensions themselves. Evans treats the relationship in which the priorities of the users factor into the planning of the supplier as a pattern of its own (*Customer/Supplier*) and contrasts it with *Open-host Service*, a protocol open to all users, in which idiosyncratic needs of individual users are handled in separate adapters.

Two reasons speak for aligning with the domain:

- It is part of abstraction: the functionality is lifted out of its original context of use at the interface as well, and thus becomes available for further uses.
- It is a prerequisite for decoupling the development work. If the interface is tailored to the current users, every further development of a user may require every component it uses to be extended with domain logic so that it can be used in the new context. The work packages are then no longer aligned with the components but cut across them: what is coupled is not the components in their cut, but the work packages of their further development. Even though this form of decoupling is not relevant to the structural cut itself, it is not an insignificant side issue in componentization.

This comes at a cost. Aligning with the domain means additional work on the domain, and the interface becomes broader than the concrete case would require. Broader here means that it covers the functionality more completely, not that it becomes less specific; that the interface becomes more specialized with finer granularity remains unaffected. This is in tension with the agile principle of aligning development work with concrete requirements, as formulated, for example, by YAGNI ("You Aren't Gonna Need It"). Fowler does restrict YAGNI to capabilities for presumed future requirements and exempts effort that makes the software easier to modify. This hardly eases the tension, however: an interface design aligned with the domain rather than with the context of use requires a good understanding of the domain, not just of the concrete problem. It saves later development work, but is itself costly. This tension is critical and must be weighed carefully in the design decision; Parnas already demands that design effort be spent only if it is expected to pay off when changes are made, and that the decision be made consciously rather than left to happen.

The more independently of potential usage scenarios a component is to be developed, the further this decision must shift toward covering the domain. This applies in particular to libraries, whose concrete contexts of use are typically not known at all during development. Focusing on covering the underlying functional domain is essential here.

Ousterhout describes a compromise with modules that are "somewhat general-purpose": the interface is general enough for several uses, while the implementation covers only the current need. The additional work on the domain then falls mainly on the design of the interface; the implementation can follow step by step without requiring incompatible changes to the interface, so that existing users are not affected. The further development of individual users, however, remains coupled to that of the component used, since its implementation still has to be extended for new uses. If, by contrast, the interface design is bound to the concrete uses, a necessary completion of the domain logic often requires incompatible changes to the interface and thus change effort for all users.

The breadth of the interface is not a criterion for the cut. What matters is the focus of the encapsulated functionality; if it requires it, the interface may also become broader. A narrow interface is therefore not a goal in itself, and a broad one is not a sign of a poor cut, as long as it represents a focused functionality completely and does not mix several.

Like abstraction as a whole, alignment with the domain is not a prerequisite for a component, but a design decision that enables its reusability and the independent further development of its users. It does not affect the cut itself.

### Goals vs. Criteria

In practice, the following indicators are commonly cited as criteria for identifying components:
1. Domain criteria (domain-driven design)
   - *Domain boundaries (bounded context)*:
     Ideally, a component should represent a self-contained domain concept or subdomain (e.g., order management or inventory). Changes to a given domain topic then ideally affect only that one component.

   - *Responsibility (single responsibility)*:
     Each component should have exactly one clearly defined purpose or main responsibility ("a module should have only one reason to change").

2. Technical and structural criteria
   - *High cohesion (internal coherence)*:
     Everything that logically belongs together (data, logic, validation for a particular aspect) should be enclosed within the same component.

   - *Low coupling (loose coupling to the outside)*:
     Components should be as independent of one another as possible. Communication may only take place via explicitly defined interfaces (provided and required interfaces). Internal details must remain strictly hidden (black-box principle).

   - *Replaceability and independence*:
     It must be possible to completely rewrite the internal implementation of a component, or to replace a component with another one (with the same interface), without breaking the rest of the system.

3. Life cycle and operations criteria (deployment and scaling)
   - *Independent deployability*:
     Can (and should) the component be built, tested, and rolled out independently of other parts of the system? (A key criterion when moving to microservices or modular monoliths.)

   - *Scalability and state*:
     Can the component be scaled out horizontally on its own under high load? (Stateless components are much easier to handle in this respect than stateful ones.)

   - *Fault tolerance (isolation of failures)*:
     Ideally, the failure of a component should not bring down the entire system (fault isolation, e.g., through circuit breakers).

4. Organizational criteria (Conway's law)
   - *Team responsibility (single-team ownership)*:
     A component should be clearly assignable to one team. Conway's law states that the architecture of a system often mirrors the communication structure of the organization: if a single team is solely responsible for a component, this minimizes interface problems and communication overhead.

Cohesion, coupling, and a clear assignment of responsibility coincide with the principles described above; independent deployability, scalability, fault tolerance, or team assignment, by contrast, describe goals. This list thus contains many criteria, or rather indicators, that correspond more to the goals that separating components is meant to achieve. Such criteria, however, are only of limited use for defining a component, because they do not necessarily lead to a good cut, whereas consistently applying the principles described above always leads to a sensible (possibly context-dependent), though not unique, decomposition, which in turn makes the other criteria achievable. This presupposes, however, that the functionality of a component is itself sensibly defined; this does not follow automatically, but remains a design decision for which the principles provide the yardstick. Achievable here means that the structure enables them and does not contradict them, but that they need not be present in a given context. Components, for example, are a sensible cut point for assigning teams, but they can also be developed by a single team. The same applies to replaceability: whether it is an intended goal or a reality in a given context, and whether replacement in a running system is supported, depends on the circumstances and the concrete implementation; for how components are cut, it plays only a minor role.

How a cut based on goals can fail is illustrated by microservices that are cut primarily according to technical considerations such as scaling or deployment, for example one service per entity or per technical layer. Logic that belongs together functionally is then spread across several services that can only be changed and delivered together, communicate intensively with each other, and share data. The result is often called a distributed monolith: precisely the goal of independent deployability is missed because the cut does not follow the functionality. Conversely, a cut based on narrowly defined functionality enables services that can be changed independently and can therefore also be delivered independently.

Including goals (e.g., dynamic replaceability) in the concept of a component extends its meaning to aspects of how a component is embedded in a (primarily technical) environment, without affecting the component's role as a structuring element. This leads directly to the way components are understood in explicit component models, and thus to how component versions are handled.

### Component Models

Let us now take a closer look at software development.
Besides the abstract concept of a component, there are also purely technical component models at the code level. OSGi is one example. It describes *bundles* as dynamically loadable components (modules) in a Java VM environment. A bundle groups a set of classes and declares dependencies (with version ranges), so it essentially corresponds to a module. As such, it has a name, that is, the name of the component (as a type), and a version (it contains implementations and is thus a component interpreted as an instance). The dependency model operates at the package level, with API versions that are independent of the bundle versions. From this point of view, in the conceptual framework defined here, the bundle thus represents a component version, and the packages take on the role of modules. Depending on the perspective, a bundle can be classified either as a module or as the representation of a component version, which is yet another example of the ambiguity of the term.

What matters here, however, is not an unambiguous classification of terms (based on the original definitions), but a further property of a component version. In OSGi, a bundle has a life cycle managed by the surrounding infrastructure: it can be installed, resolved (bound), started, stopped, and uninstalled again. In other words, the bundle provides a frame with an interface of its own. This interface is the same for all bundles; it is defined by their embedding in an infrastructure and is completely decoupled from the functional role of the content.

This is an essential property of technical component models. Component versions can be handled in ways that have nothing to do with the functionality they implement. This handling is described by an interface that is defined not by the individual component version but by the component model for all component versions, namely through the way it represents component versions (see the following definition). Through this representation, every component version offers the same interface to its management environment. This environment is the infrastructure defined by a specific component model.

For OSGi (as an execution model, also called a runtime model), this is the OSGi runtime, which is able to manage and control the life cycle of a bundle. A component model, however, need not be limited to an execution model. It can also be, for example, a pure artifact model, such as OCM (Open Component Model), which describes and transports software artifacts; what is described there are the artifacts, while the OCM component versions themselves belong to the described world (see [Appendix: Description Level and Described World](#appendix-description-level-and-described-world)). Here, too, the component model represents components and component versions (in principle at any level of granularity, since component versions can contain other component versions; technically, this is aggregation via references, not dependencies), but not with the intention of executing them. Instead, the goal is to describe groups of technical artifacts (e.g., OSGi bundles, to stay with the example, but also container images, executables, installers, or documentation) that are closely related in the sense of the component definition, and to be able to transport them technically between different environments. The contained artifacts are potentially intended for quite different deployment environments, but they are all related to the functionality described by the component: a deployment description goes to a deployment system (as the target environment) in order to install the deployment artifacts, which are also contained, on an execution environment (as the target environment for the actual system).

> A **component model** is a framework that represents components and their versions and governs their handling, at a level outside the functionality represented by the components. To this end, it defines an envelope class: every component version is represented in the component model by an instance of this class, an **envelope** (deliberately not *container*, which commonly denotes either a runtime instance, as with OCI containers, or a management environment, as with EJB containers), through whose interface it is handled.

The component model thus defines how the content of an envelope is to be interpreted, independently of the functionality described by the component, and how versions can be handled.

The term is established in this sense but easily misunderstood: it does not mean a model of the components of a particular system, such as a UML component diagram describes, that is, not a description of the world: the component model itself belongs to the described world (see [Appendix: Description Level and Described World](#appendix-description-level-and-described-world)). Technically, behind it stands an infrastructure for managing component versions, a component version management infrastructure, if one wants an unwieldy name for it: the component model defines it; its implementations provide it as a management environment. Heineman and Councill draw the same distinction between the component model, which defines standards for interaction and composition, and its implementation, the software required to execute components that conform to the model; there, however, the term refers to execution, whereas here it also covers models such as OCM. Crnković, Sentilles, Vulgarakis, and Chaudron give an overview of common component models, including OSGi.

> In the component model, a component serves as the identity of all versions that belong together, through which they are named and selected. The envelope holds the representation of a component version; its interface is defined solely by the component model.

Within a component model, a component version is thus classified in two ways. Functionally, it is a version of its component, that is, the component whose functionality it implements and which is represented in the component model by its identity; in OSGi, for example, a particular version of a logging component. In terms of handling, it is represented by an instance of the envelope class, which the component model defines in the same way for all versions, independently of the identity and functionality of this component; in OSGi, this is the bundle with its life cycle. The two classifications are independent of each other: the component version determines *what* the envelope holds, the envelope class determines *how* it is handled. This handling is itself a functionality of its own, namely that of the component model. The component model can thus itself be regarded as a component, whose versions implement the envelope class together with the management environment that handles its instances; in OSGi, for example, the releases of the specification and their implementations. Finally, for execution, the component version is instantiated in an execution environment and is itself a type for that environment (see [Definition](#definition)).

Within a component model, a component thus stands not only for particular functionality that can be executed after deployment; its versions are also represented by envelopes whose interface describes how a user can manage them. Executing the component's functionality need not be the focus, or even necessary at all. Component models can also address phases in a component's life cycle outside an execution environment, as OCM does with description (including a bill of materials) and transport.

### Representation of Component Versions

The component model, however, reveals a conceptual gap. So far, the term component version has stood for two different things: on the one hand, a particular implementation of the functionality of a component with its interfaces, regardless of whether and how it is handled; on the other hand, the unit that a component model names, selects, delivers, and replaces. The two do not necessarily coincide. The same implementation can be represented in different component models, for example as an OSGi bundle and at the same time as an artifact in an OCM component version. And the packages of a Go module are functionally components of their own, but in the component model of Go they are versioned only as parts of the module version. To distinguish the two meanings, we specialize the term:

> An **abstract component version** is a particular implementation of the functionality represented by the component, with its concrete interfaces, independently of any component model.

> A **concrete component version** is the combination of an envelope and the representation of an abstract component version it holds, in a form, such as a format, determined by the component model.

<p align="center">
  <img src="../media/component-version-forms.png" style="width:70%" /><br/>
  <em>Abstract and concrete component version: representation in an envelope of the component model</em>
  </p>

"Abstract" here means independent of a component model, not the type level: the abstract component version, too, is an instance of its component. An abstract component version can have several concrete ones, in different component models, but also in the same one, for example as compilations for different platforms or with different optimization. Conversely, a concrete component version represents exactly one abstract one. If an envelope holds several functional parts, as a Go module version holds its packages, then, together with its content, it forms the concrete version of a composite component whose parts have no versions of their own in the component model.

Like the component itself, the abstract component version has no representation of its own: it can exist only in the form of concrete component versions. Like the component, which is grasped through the semantics its versions share, it is grasped through what all its concrete forms have in common: the same implementation with the same interfaces and guaranteed properties; it is named by the name and version under which these forms are kept. Together, the component and the abstract component version thus form the functional side: the component determines which functionality is meant, the abstract component version how a particular implementation provides it with concrete interfaces and guaranteed properties. Both hold regardless of the form in which the implementation is represented; this representation, together with its envelope, as a concrete component version, forms the representation side in a component model.

There can be transformations between component models that produce from one concrete component version another one of the same abstract one. In C, for example, the combination of header and source file is already a concrete component version, in a particular format, that is, within a component model; compilation produces an object file from it, and the combination of header and object file is a further concrete component version of the same abstract one, in another component model. The interface is preserved; only the form of the representation changes; this also includes its binary encoding (ABI), which is determined by the calling conventions and memory layout of the platform, that is, by the component model. Such a transformation is not an instantiation: it remains at the same level, whereas instantiation in a target environment changes the level (see [Instantiation and State](#instantiation-and-state)).

What characterizes a transformation is that it does not change the implementation, only the form of its representation. The properties guaranteed by the abstract component version are thus preserved. Properties that are not guaranteed, however, may change: depending on the optimization, a compilation may well produce different machine code with different timing or memory behavior. It nevertheless remains a representation of the same implementation as long as it fulfills what the source defines. The C standard, for example, explicitly describes the semantics of a program for an abstract machine "in which issues of optimization are irrelevant"; the compiler may perform any transformation that does not change the observable behavior (the "as-if" rule). Like the platform, optimization then belongs to the transformation, that is, to the component model.

If, by contrast, a component version guarantees a particular timing behavior, for example in a real-time system, optimization belongs to the implementation as well: differently optimized compilations with different timing behavior are then different abstract component versions, similar to functional variants. If, on the other hand, a step changes the implementation, a new abstract component version arises; even an option of the same compiler can bring this about, for example `-ffast-math` in GCC and Clang, which relaxes the rules of floating-point arithmetic for the sake of speed and can thus change computational results.

A transformation must be distinguished from nesting, in which a concrete component version is taken over unchanged into the envelope of another component model, like the OSGi bundles in an OCM component version; and from composition, in which the version of a composite component arises from several component versions, as when several object files are linked into a library, often in the same step as a transformation. The representations are not equivalent, however: what can be done with a concrete component version is determined by its component model. Further platform variants can be produced from the source form, but no longer from the object file; transformations are therefore typically directed.

This now also allows the variants, described so far only in general terms, to be classified more precisely. Revisions and functional variants differ in their implementation and are therefore different abstract component versions. If, by contrast, the same source is compiled for different platforms, the result is different concrete component versions of the same abstract one; the platform belongs to the component model. If several such concrete component versions exist in the same component model, the model must be able to distinguish them beyond the version, for example by platform or build attributes: Maven uses classifiers for this, Conan a package ID computed from settings such as operating system, architecture, compiler, and build type, and an OCI image index lists a separate image per platform under the same reference.

For further transformations, a strict distinction must be made as to which concrete component version they derive from: a library linked from object files compiled for one platform or with a particular optimization is a different concrete component version from one linked from the others, even though both represent the same abstract one; the distinguishing attributes carry over to the result, and a composition can only combine concrete component versions that match. In handling, different concrete component versions of the same abstract one must therefore be kept separate; functionally, they remain the same. This also holds if the source contains platform-specific parts, as long as the properties guaranteed by the abstract component version hold on all platforms.

The term component version remains a hybrid umbrella term where the distinction is not relevant or is clear from the context. The functional statements, for example about interfaces and dependencies, refer to the abstract component version; everything that concerns handling, that is, delivery, binding, life cycle including instantiation, and replacement, refers to the concrete component version.

<p align="center">
  <img src="../media/component-representation.png" style="width:80%" /><br/>
  <em>Component, abstract and concrete component version: functional side and representation side in the component model</em>
  </p>

### Separating Component and Component Model

The definitions of component model and of abstract and concrete component version now allow a clear separation between the abstract functionality of a component and the handling of its versions. Properties that are often attributed to particular notions of components, such as
- that they can be delivered separately, or
- that they can be replaced separately at runtime,

are properties of the component model rather than of the component itself, which describes functionality. A component version may, however, have to meet certain prerequisites to enable such properties. These are typically already covered by the definition of the version concept, which includes, for example, a specification of the interface. Using semantic versioning at this point makes it possible to at least formally promise compatibility when a version is replaced by another version of the same component. Replaceability in principle thus already follows from the definition of component and component version; what a replacement means in detail, and what role the component model plays in it, is described in the section [Replacing Components](#replacing-components).

Likewise, what using a component (or its functionality) looks like technically depends on the surrounding component model, not on the concept of a component itself.
One example is the description of compile-time dependencies via module locations and versions in Go, which the compiler environment maps onto network or file system addresses and access protocols (e.g., HTTP(S)).

Across the three component models mentioned, how components are used and handled differs considerably:

| Aspect            | Go module system                         | OCM                                                                  | OSGi                                                          |
|-------------------|------------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------|
| Format            | Source files in repositories             | Component descriptor and artifacts (blobs) in repositories           | JAR files (bundles)                                           |
| Dependencies      | Declared in a descriptor (`go.mod`)      | Artifact-specific, as separate artifacts or as part of the artifacts | Declared in a descriptor (`MANIFEST.MF`), at the package level |
| Multiple versions | No, one version per module path (minimal version selection); major versions from v2 on have module paths of their own | Yes, references each name a particular component version | Yes, several versions of a bundle or package in the same runtime |
| Time of use       | Compile time                             | Delivery (transport) and installation                                | Runtime                                                       |
| Context of use    | Composing programs                       | Providing artifacts for installation in target environments          | Loading for execution in a Java VM                            |

The concept of a component as defined here, however, remains untouched by this: in all three component models, a component represents a narrowly defined unit of functionality, and a component version is represented by an envelope that holds its implementation.

Other properties, such as reusability, depend on both. Whether a component is reusable is already rooted in the definition and its yardstick: a narrowly defined functionality, detached from its original context of use, can also be used in other systems. How reuse takes place technically, by contrast, is governed by the component model, for example by including a library at build time, by resolving a dependency from a repository, or by installing a bundle into a running environment. Reusability is not mandatory, however, since a component can be so specific that it can only be used in a particular system context. That does not make it any less of a component.

This article focuses on software. The concepts, however, are not tied to it and can be transferred to hardware: a hardware component, too, represents a unit of functionality, exists in versions, for example in revisions and variants, and must not only be wired via its interfaces but also procured and fitted into a technical environment such as a rack or a particular topology. The role of the component model is then taken on by the rules of this environment: a form factor such as the 19-inch rack-mount unit defines dimensions, mounting, and connections independently of the function of the device and thus corresponds to the envelope class; a product in this form factor is the envelope that represents a particular hardware version.

### Replacing Components

As shown in the section [Separating Component and Component Model](#separating-component-and-component-model), replaceability in principle already follows from the distinction between component and component version; whether and how a replacement actually takes place is governed by the component model. We can now state more precisely what replacing a component means. Technically, a replacement always takes place at the version level: a component version in use is replaced by another one. This can be another version of the same component (version replacement) or a version of another component that represents the same functionality (component replacement); only in the second case does the component also change at the type level. What a replacement means in a running system is described in the section [Specimens](#specimens).

Independently of this, compatibility can be achieved in two ways: either the new version is compatible with the one used so far, that is, it has the same or a compatible technical interface, in which case the using components remain unchanged; or adapted versions of the using components are provided together with it in a particular composition context. In the first case, compatibility is a property of the versions; in the second, it is only established by the composition.

| | 1: compatible | 2: established by the composition |
|---|---|---|
| **A: same component** (version replacement) | e.g., patch or minor version | e.g., major version with adapted users |
| **B: other component** (component replacement) | e.g., another driver for a standardized interface (JDBC) | e.g., migration to an alternative library |

The table describes *whether* a replacement is possible and what has to be adapted for it. *How* it takes place technically, whether at build time, at deployment, or at runtime, is by contrast a property of the component model. The distinction between static and dynamic linking in C already shows this: with static linking, the modules are absorbed into the executable, which no longer knows them as units of their own; a module can only be replaced by relinking the program, that is, at build time. Linked as a shared library, by contrast, the module remains a unit of its own, and the replacement can take place before program start, with the loader binding another version of the library (late binding). In OSGi, replacement is provided for in principle: always before start, via the configuration of which bundles are installed, but in part also at runtime via the life cycle, by updating a bundle and rebinding the bundles that use it.

### Summary of the Component Concept

We summarize the concept of a component developed here in five core aspects; in what follows, they also serve as a yardstick for placing the traditional concepts:

1. **Narrowly defined functionality**: A component is a part of a whole that represents a unit of functionality, at every level. The yardstick for a good cut is a focus that is as narrow as possible, yet appropriate to the problem and the level; the narrower it is, the more broadly the component can be applied.
2. **Component and component version**: The component stands, at the type level, for the abstract functionality. The component version is a particular implementation with provided and required interfaces and thus carries the dependencies. The instance level is relative: for a target environment, the component version is itself a type, which is instantiated there (see [From Component to Runtime](#from-component-to-runtime)).
3. **Principle of componentization**: Components at the same level are clearly set apart from one another and are more weakly coupled to one another than they are internally cohesive. Separation of concerns follows from this. Abstraction, that is, lifting the functionality out of its original context of use, makes reusability more general still and decouples the interface from the concrete context of use ([Interface Design](#interface-design)). This preserves independence for future development as well, but it is not mandatory.
4. **Information hiding**: The component specifies its functionality in general terms, and its versions concretize it in a specific interface; guaranteed properties such as timing behavior can be defined at either level. In neither case is the implementation specified; decisions about it remain internal and can change without affecting the users.
5. **Component model**: The handling of component versions belongs to the component model: format, delivery, transport, binding, life cycle (including instantiation), and replacement. There, the component version is represented by an envelope whose functionality of its own, independent of the contained component version, is defined by the component model; the component model can thus itself be regarded as a component. Envelope and the representation of the abstract component version it holds together form a concrete component version; this abstract component version can exist only in the form of concrete component versions, which arise from one another through transformation, nesting, and composition.

## Placing the Traditional Concepts

The common usage of module and component described at the beginning goes back to a number of classical definitions. The following aims to show that they can be placed within the concept of a component described here, in that each emphasizes a particular aspect or includes properties of a particular component model in its definition. Some statements need to be interpreted in a generalized way; where the article questions a statement in its specific meaning, it gives its reasons.

Against the background of the [core aspects](#summary-of-the-component-concept), we now look at the classical concepts in turn: two concepts of a module, Parnas's as a unit of design and the technical one of programming languages and build systems, and three concepts of a component, those of McIlroy, of Szyperski, and of UML. For each, the key points of its definition are listed first and then related to the core aspects. An [overview](#overview) at the end of this section summarizes which core aspect each property follows from.

### Module According to Parnas (1972)

- A module is a unit of design, not a subprogram, and is thus not tied to any particular language construct; Parnas regards it as a work assignment ("a responsibility assignment rather than a subprogram").
- Each module hides a design decision that is difficult or likely to change (information hiding).
- Its interface reveals as little as possible about its inner workings.
- Decomposition follows design decisions, not processing steps.
- He describes dependencies as a relation of their own ("uses" or "depends upon"), often referring to only part of another module; a hierarchy is desirable but independent of a clean decomposition.
- Benefits: separate development, changeability, and comprehensibility.

Information hiding is included here as a [core aspect](#summary-of-the-component-concept) of its own (4). Parnas justifies it by changeability: if a system is decomposed by design decisions that may change, everything that depends on such a decision lies in one module (high internal cohesion), and its interface commits to as little as possible (low coupling). The module represents a narrowly defined unit of functionality; its secret is the decisions about how this functionality is implemented. Information hiding thus usually leads to the same cut as the narrow functional focus. That Parnas also regards a module as a work assignment deliberately distinguishes it from the subprogram, but thereby connects two levels that must be kept apart for the concept of a component: the structuring of software and the organization of development work. Only the first belongs to the concept of a component. A good cut ensures that changes to a component result in well-isolated work tasks and thus enables assignment to teams, but it is not justified by this. This corresponds to the [distinction between criteria and goals](#goals-vs-criteria).

For the separate development that Parnas associates with work assignment, the information hiding of the 1972 paper is, moreover, necessary but not sufficient. It decouples the users from the implementation of a module, but not the module from its users: if its interface is tailored to the partial functionality the current users need, the further development of a user entails changes to the module, and the work packages again cut across the modules. Only an interface aligned with the functional domain makes the modules independent in this direction as well (see [Interface Design](#interface-design)). Parnas later added this direction himself: building on program families (1976), in 1979 he calls for interfaces that remain valid for all variants and are insensitive to the anticipated changes, because "the interface must be general but the contents should not be"; a module has no reason to "know" how many other programs use it. He explicitly qualifies the additional effort: it pays off only if it is recovered when changes are made, and the decision must be made consciously. He does not, however, draw the connection to work assignment there; his subject is the family of a system, not the separate further development of its users.

### Module as a Language or Build Unit (e.g., Modula-2, Go, Java)

- A module is a technical code unit with a name of its own.
- It separates exported from internal symbols (visibility).
- It declares dependencies on other modules, in Go additionally with versions.
- Depending on the module system, binding takes place at compile time or at composition time, that is, when the executable is created (build time), at program start, or dynamically at runtime (as in OSGi).

Here, a component model is added to the module, defining how modules are referenced, resolved, and bound. Such a module is thus a component at the code level within this component model. A concrete module version, that is, a concrete component version, is always bound. How it is determined is defined by the component model: in Go, it is referenced explicitly; in OSGi, it is resolved via version ranges; in Java or Modula-2, it results from the environment, for example from the class or module path or from the search paths of compiler and linker.

### Component According to McIlroy (1968)

- Software building blocks modeled on industrially manufactured parts ("Mass Produced Software Components")
- offered in catalogs as families of routines
- graded or parameterizable by precision, robustness, generality, and time-space performance
- Goal: reuse instead of new development

The focus is on reuse. In the sense described here, reusability is a possible consequence of the narrow functional focus, the defined interface, and abstraction, but it is not mandatory: a component can also be a special encapsulation for a particular context without contradicting the concept of a component.

Technically, the variants of a family are versions of the same component, namely variants in the sense of configuration management (see [Definition](#definition)). Whether they are regarded as versions of one component or as components of their own, more narrowly defined, is a matter of granularity, as with the architectural levels: from the perspective of the family, they are versions; from the perspective of a particular use, they are components of their own with different guaranteed properties. Szyperski, too, regards a version of a component adapted to another language (a localized version) as a different but related component, and compares their relationship to that between release versions.

### Component According to Szyperski (1998)

- A component is a unit of composition.
- Its interfaces are contractually specified, both inward (provided, for requests to the component) and outward (required, for its dependencies).
- It has explicit context dependencies only.
- It can be delivered (deployed) independently.
- It can be composed by third parties.
- It has no (externally) observable state.

In the wording of the definition developed in 1996 at the Workshop on Component-Oriented Programming (WCOP) at ECOOP, which Szyperski adopts in his book: "A software component is a unit of composition with contractually specified interfaces and explicit context dependencies only. A software component can be deployed independently and is subject to composition by third parties."

The first point, the unit of composition, is the component as a part of a whole, viewed from the direction of composition; that it can be composed as a unit follows from its clear boundaries. The second and third points describe the component version as the carrier of the provided and required interfaces. That the context dependencies are explicit does not fundamentally distinguish a component from a module, since Parnas already describes dependencies as a relation of their own, and module systems declare them as well. Whether a particular other unit is specified, or only an interface that different units can provide, is a matter of binding and thus of the component model: in OSGi, for example, only the required package (as a namespace) is named, not the bundle that provides it.

The fourth and fifth points mainly concern the handling of the component version: independent delivery presupposes clear boundaries; Szyperski even derives encapsulation from it. In the sense described here, it is the other way around: the boundaries are the criterion, and deliverability is a goal that they enable (see [Goals vs. Criteria](#goals-vs-criteria)); delivery itself belongs to the component model. Composition by third parties, too, initially only presupposes that the component can be used solely via its interfaces; only late binding belongs to the component model again. Together, they characterize a class of component models in which the envelope of a component version is delivered separately and bound late.

The last point belongs to the characteristic properties that Szyperski names alongside independent delivery and third-party composition: a component has no (externally) observable state. He thereby distinguishes a component from an object. In the sense used here, however, this is not a feature that distinguishes components from other units such as modules, but a question of level: a component version only defines an initial state for all its variables, whether global or in objects, including the default values of its parameters. Only its instances in a target environment receive a modifiable state of their own (see [Instantiation and State](#instantiation-and-state)).

Szyperski speaks of separating the immutable "plan" from the mutable "instances": in the example of a database server, the server program is the component, and the data it manages is part of an instance. If there is only one such instance, according to Szyperski it is easily confused with the concept; this is the hybrid use described in the section [Definition](#definition). This corresponds to the relative instance level (see [Definition](#definition)). An object is an instance of a class; what is comparable to a component version is thus rather the class, or the implementation of the object, not the object itself.

Szyperski explicitly distinguishes the component from the module: modularity is a prerequisite, but components require additional rules. A module may have observable state through global variables, often depends statically on implementations in other modules, and, beyond what is hardwired as constants in the code, does not come with resources, that is, with data that can be replaced without a new build, for example for localization. None of these rules concerns the cut itself; for Szyperski, too, it is determined by the modularity criteria that he traces back to Parnas, including maximal cohesion and minimal dependencies.

Technically, global variables are part of the provided interface and in this respect do not differ from objects provided by a component; their data only exists in a runtime instance. With modules, loading and instantiation simply coincide; the module is then, as described above, easily confused with its single instance. Modules do come with resources, then, as Szyperski himself concedes: constants, tables, or global variables preset with initial values are predefined data that belong to the immutable plan, no different from the resources of a component. Only their form differs, embedded in the code or delivered as separate files, which can then be replaced separately without a new build.

The rules therefore do not separate component and module, but the component version as an immutable plan from its instances. This involves at least the two successive levels of instantiation introduced in the [Definition](#definition), from the component via the version to the installation or runtime instance; via further instantiations, any number of levels can follow (see [Instantiation Models and Instantiation Chains](#instantiation-models-and-instantiation-chains)). How instantiation takes place, implicitly on loading or explicitly as objects, is determined by the component model, as are binding to contracts instead of implementations and the form in which resources are delivered.

Szyperski relates deployability to the execution environment, that is, to the step toward a running system. The term can, however, also refer to more general target environments. In OCM, for example, deploying a component version means transferring it into a deployment system, from which it is only installed later. The target environment here is a management environment, and deployment takes place at a higher level, before any execution. This does not contradict Szyperski; it generalizes his notion: which target environment is meant is determined by the component model, and the execution environment is only one of them. Deployment thus generally means the transfer into a target environment. It involves instantiation as soon as an instance with a state of its own arises, and this does not happen only in an execution environment: already the transfer into a deployment system can be an instantiation (see [Instantiation and State](#instantiation-and-state)).

Components are also often required to be in binary form. Strictly speaking, Go modules, for example, which are used as source code, would then not be components. This, too, is an assumption about the embedding, however, and "binary" must not be understood too narrowly: generalized, it denotes the form that the target environment of a deployment, in the general sense described above, can process without a further production step. For an execution environment, this is a binary format; for a build with the Go toolchain, it is the source code; and for interpreted languages, source code is even the delivery format for execution. Which format applies is determined by the component model (cf. the row "Format" in the table of component models in the section [Separating Component and Component Model](#separating-component-and-component-model)). A binary format is thus merely a particular representation of an abstract component version in a particular component model, that is, a property of the concrete component version; the same abstract component version can exist as source code and as a binary at the same time (see [Representation of Component Versions](#representation-of-component-versions)). The concept of a component itself remains unaffected. Encapsulation does not depend on a binary format either: information hiding requires that only the interface be used, not that the internals be inaccessible to an observer. A binary format enforces encapsulation technically, but it does not justify it. The same applies to other reasons given for a binary format, such as language independence through standardized binary formats as in COM or .NET, or the protection of intellectual property: the former is a property of particular component models, the latter a business goal; neither belongs to the concept of a component itself.

### Component in UML (UML 2)

- A component is a modular part of a system.
- It encapsulates its contents.
- It offers and requires interfaces (provided and required interfaces).
- Its manifestation, an artifact, is replaceable within its environment.
- It is replaceable by a component with compatible interfaces.

The UML specification states: "A Component represents a modular part of a system that encapsulates its contents and whose manifestation is replaceable within its environment." The more detailed description states: "A Component is a substitutable unit that can be replaced at design time or run-time by a Component that offers equivalent functionality based on compatibility of its Interfaces."

UML is a description language; a UML component is not itself a component or component version, but its description (see [Appendix: Description Level and Described World](#appendix-description-level-and-described-world)). The placement thus concerns what it describes.

UML knows no components at the type level, only at the version level: a UML description captures a particular state of a system, and every component in it has concrete provided and required interfaces. The type level only arises from the identity of a component's name across different states of the system description. The stereotypes «Specification» and «Realization» do allow a specification to be separated from several realizations; but the specification, too, has concrete interfaces and thus lies at the version level, and its realizations are versions with the same interface. UML therefore distinguishes type and instance only with respect to the running system: the component is the type of its instances at runtime. This corresponds to the relative instance level (see [Definition](#definition)). That UML merely describes these instances, too, is discussed in the [Appendix: Description Level and Described World](#appendix-description-level-and-described-world).

Replaceability by a component with compatible interfaces corresponds to case B.1 (see the section [Replacing Components](#replacing-components)), which UML can even express directly via shared interfaces. Replacing a component with one that has incompatible interfaces (B.2), by contrast, is not a replacement in UML terms, but a new state of the system description with adapted using components. UML does not describe the handling of component versions at all, since it takes place in the described world: it models the elements themselves, their relationships, and, in deployment diagrams, the distribution of their artifacts across nodes, but not how these get there or are installed or replaced. The replaceability of the manifestation, that is, of the artifact, is thus named as a property; its technical execution, such as deploying a different JAR file, belongs to the component model, however, and lies outside UML.

### Overview

The properties of the traditional concepts described above can thus each be derived from core aspects 1 to 4 or assigned to the component model (5):

| Property | Concept | Follows from |
|---|---|---|
| Decomposition by design decisions | Module (Parnas) | 1, 3: functionality with high internal cohesion; 4: hidden design decisions |
| Information hiding, interface reveals little | Module (Parnas) | 4 |
| Dependencies as a relation of their own | Module (Parnas), module (language, build system) | 2: required interfaces of the component version |
| Work assignment, separate development | Module (Parnas) | Goal at the level of development organization, enabled by 3 and 4; 4 alone is not sufficient, the decoupling of the interface from the context of use (3) must be added |
| Visibility of exported symbols | Module (language, build system) | 2, 4: provided interface, information hiding; technical enforcement: 5 |
| Versions | Module (language, build system) | 2: component version; how it is determined: 5 |
| Binding at compile time or composition time (build, program start, runtime) | Module (language, build system) | 5 |
| Reuse | McIlroy | 1: narrow functional focus; 3: abstraction; possible but not mandatory |
| Families of graded variants | McIlroy | 2: variants as versions of the same component; regarded as components of their own: a matter of granularity (1) |
| Catalogs | McIlroy | 2: selection solely by the specification of component and version; 5: provision and procurement |
| Unit of composition | Szyperski | 1, 3: part of a whole, clearly bounded |
| Contractually specified interfaces | Szyperski | 2, 4 |
| Explicit context dependencies | Szyperski | 2; the kind of binding: 5 |
| No (externally) observable state | Szyperski | 2: applies to every component version; it only defines the initial state; only its instances have a state of their own |
| Independent deployability | Szyperski | 3, 4: clear boundaries as a prerequisite; delivery itself: 5 |
| Composition by third parties | Szyperski | 2, 4: use solely via the interface; late binding: 5 |
| Modular part of a system | UML | 1 |
| Encapsulation | UML | 4 |
| Provided and required interfaces | UML | 2 |
| Component with concrete interfaces | UML | 2: component version; type level only via name identity across different states of the system description |
| Replaceable manifestation, replaceability by compatible components | UML | 2: component replacement (B.1); actual replacement of the manifestation: 5 |

No contradiction in substance arises. Some statements, however, need to be read in a generalized way, such as Szyperski's deployability, which can be related to more general target environments. Others are questioned in their specific meaning, such as Parnas's work assignment as well as Szyperski's state criterion and his derivation of encapsulation from deliverability; each of these goes back to a mixing of levels. The traditional concepts do not differ from the one described here in their principles of decomposition, but only in three respects: in the granularity they refer to, in their focus on particular properties, and in the assumptions about the embedding that they include in their definition. The granularity corresponds to the level at which a component is viewed, and the assumptions about the embedding correspond to the component model. The focus in each case highlights properties that follow from, or are enabled by, the general definition: changeability for Parnas, visibility for the module as a language or build unit, reuse for McIlroy, composition for Szyperski, and encapsulation and replaceability for UML. In the classical definitions, module and component thus stand, besides granularity, for a perspective rather than for different things: the module emphasizes decomposition and hiding, the component composition. Both describe the same unit: a unit of functionality that is as narrowly defined as possible; where, as with Szyperski, additional requirements are imposed, they concern the level of interpretation or the embedding, not the cut.

## From Component to Runtime

The part [Component and Component Model](#component-and-component-model) clarified what a component and its versions are and how a component model represents them; [Placing the Traditional Concepts](#placing-the-traditional-concepts) showed how the classical definitions fit into this. This part traces how a component version, via its forms in different component models and via instantiations, gives rise to running specimens. So far, instantiation has only been described as a change of level: for an execution environment, a component version is a type that is instantiated on deployment (see [Definition](#definition)). With component models, what happens in the process can now be stated more precisely.

### Instantiation and State

Like a transformation, instantiation transfers a concrete component version into another form, and like it, it preserves the abstract component version: the properties guaranteed by the abstract component version hold for every instance. Instantiation, however, additionally creates independent and distinguishable specimens with a state of their own. The representation is transformed into the form of the target environment and supplemented by this state. What matters is this addition, not whether and how the state is actually changed: already at deployment, for example, the new specimen receives parameters of its own that can be set to concrete configuration values, which then apply only to this specimen; even if none of them deviates from its default value, it is an instantiation.

At each level of instantiation, the state that the origin specimen brings along as a type is thus taken over and enriched, where the added state may also come from other sources, for example from a configuration store. Any number of specimens can arise from the same concrete component version; they are distinguishable because each has its own state, even if it holds the same values. From the instantiation on, this state can develop independently of that of the other specimens, either within the instance itself or because a further instantiation takes it over and extends it again.

The results of a transformation, in contrast, are merely further forms of the same version, and copies of them are indistinguishable. Two reproducible compilations of the same source yield the same object file; two containers from the same image, in contrast, are different instances with processes and data of their own. This is precisely what constitutes the change of level.

### Specimens

When an instance is itself instantiated, the question arises of what is actually instantiated. A running process does not arise from the abstract component version alone, but from an installation that already brings along the assignment determined at deployment, possibly just the default values taken over. The type for the next level is thus the abstract component version together with the state assignment so far. This calls for a refinement of the terms:

> An **abstract specimen** is an abstract component version together with an assignment of its state, independent of a component model.

> A **concrete specimen** is the combination of an envelope and the representation of an abstract specimen it holds, in a form determined by the component model.

Like the abstract component version, the abstract specimen belongs to the functional side; it can exist only as a concrete specimen. Intuitively, this corresponds to a book: the edition determines the content, and every printed copy is a specimen of this edition. The specimens are distinguishable because one can write something into each of them; the annotations are its own state. Even a copy that nobody ever writes into is a specimen of its own. If a specimen is copied together with its annotations, a new specimen arises again: the copy takes over the state of the origin specimen, including its annotations, and from then on can receive further ones independently of it. This is a further instantiation, with the copied specimen as the starting point instead of the edition. In software, this corresponds, for example, to cloning a virtual machine or a database. Unlike copying a file into another repository, which remains the same concrete component version, such a clone receives an identity of its own and an assignable state of its own.

The abstract component version is itself already an abstract specimen: its state assignment consists of the default values of its parameters, and the concrete component version is accordingly a concrete specimen. Instantiation is thus no longer a special case: even the first instantiation starts from a specimen, the initial one. Every instantiation creates from an abstract specimen any number of new ones of the same abstract component version, which take over and supplement its assignment and, unlike the initial one, receive an identity of their own. The starting point of an instantiation can therefore be any concrete specimen, not only the concrete component version. A transformation, in contrast, only changes the form of a specimen; its assignment is preserved. If, however, the default values themselves change, what the abstract component version determines changes, and a new abstract component version arises, not a further specimen.

This also makes Szyperski's state criterion more precise (see [Component According to Szyperski](#component-according-to-szyperski-1998)): the component version is itself the initial specimen with the default values of its parameters, and "mutable" means for its instances that they have an assignable state of their own, regardless of whether it is actually changed.

An abstract specimen is always a specimen of a particular abstract component version, independent of a component model. The initial specimen, the version with the default values of its parameters, exists exactly once for each version; it has no identity of its own but carries that of the version, in every component model that represents the version, possibly supplemented by the distinguishing attributes of its concrete form (see [Representation of Component Versions](#representation-of-component-versions)). Only the specimens arising through instantiation receive an identity of their own, assigned by the target environment, which creates them. Whether a component model also represents the membership in the version depends on the model. An OSGi runtime knows the name and version of its bundles. A process, in contrast, often knows only the executable from which it was created, that is, the specimen from which it was instantiated; the version can then only be inferred indirectly via the chain of these origin specimens.

Strictly speaking, a component model thus does not handle versions but concrete specimens. In component models whose concrete component versions arise not through instantiation but only through transformation, nesting, or composition, such as a build system or OCM, there are only initial specimens, that is, concrete component versions; handling specimens there really is handling versions, and the way of speaking used so far applies unchanged. The version retains its role: it determines implementation, interfaces, and dependencies, and thus what counts for use, compatibility, and replacement, and it is the unit by which things are named and selected. The version determines *what* a specimen is; the specimen carries the state that is handled. In a running system, a replacement therefore means that a new specimen of the other version arises, which may take over the state of the previous one (see [Replacing Components](#replacing-components)).

### Instantiation Models and Instantiation Chains

The target environment in which an instance arises is typically itself the management environment of a further component model. The instance is represented there by an envelope and is thus again a concrete specimen, now in this model. The instance is always created by the target environment, here, that is, by the management environment of the further component model, from the data of the origin specimen; the origin model's side supplies the data and often also initiates the instantiation. This corresponds to deployment as the transfer into a target environment. In this way, two component models are coupled with each other.

> An **instantiation model** consists of two component models, an origin model and a target model, coupled by instantiation: the target environment of the origin model is the management environment of the target model, and an instance there is again a concrete specimen.

<p align="center">
  <img src="../media/instantiation-model.png" style="width:80%" /><br/>
  <em>Instantiation model consisting of origin and target model</em>
  </p>

A typical instantiation model couples an artifact model with an execution model, for example the executable with the process in the operating system, or the image with the container. The target model, however, need not serve execution: the transfer into a deployment system or the installation of a bundle in an OSGi runtime is also an instantiation, without the component being executed. A component model can, moreover, belong to several instantiation models, for example as the target model of one and the origin model of the other. This results in an instantiation chain. The second figure in the section [Representation of Component Versions](#representation-of-component-versions) shows only one component model; its target environment is typically the management environment of the next model in the chain. In principle, the chain can be continued indefinitely; it ends at the lowest component model that is relevant for the question at hand.

### Example: Logging 1.2 Across the Life Cycle

A continuous example shows how the terms work together. Let a logging component exist in version 1.2. This abstract component version exists only in its concrete forms:
- The Java source code with its build description is a concrete component version in the component model of the build system, e.g., Maven.
- Compilation produces a bundle archive from it, a further concrete component version of the same abstract one, now in the exchange format of OSGi (transformation).
- The bundle is taken over unchanged, together with the bundles of an application that uses it, into an OCM component version (nesting). This is the concrete version of a composite component, the application (composition).
- On deployment, a deployment system transfers the OCM component version into its environment. There an instance arises, for example an entry managed by the deployment system for this application in this target environment, comparable to a Helm release, in which parameters can be set to concrete configuration values; it is a concrete specimen in the component model of the deployment system (instantiation).
- The deployment system initiates the installation of the contained bundles in an OSGi runtime. It is the target environment of the deployment system and at the same time the management environment of the OSGi execution model: the installed bundles are envelopes with a life cycle there, that is, again concrete specimens, whose state comprises, for example, the bundle ID and the life-cycle state (another instantiation). Exchange format and execution model form an instantiation model, which OSGi defines in one specification. The bundles do not take over the configuration; the deployment system stores it separately, for example in the Configuration Admin Service. Finally, on start, a runtime instance arises in the Java VM (technically, for example, via the BundleActivator or Declarative Services), which supplements the state of the installed bundle with this configuration and with locally modifiable runtime state (a further instantiation); for the purposes of this discussion, the chain ends here.

In summary:

| Step | Component model | Concrete form | Transition |
|---|---|---|---|
| Source | Build system, e.g., Maven | Java source code with build description | Starting point |
| Compilation | Exchange format of OSGi | Bundle archive (JAR) | Transformation |
| Inclusion in OCM | OCM | OCM component version with the bundles of the application | Nesting, composition |
| Deployment | Deployment system, e.g., Helm | Entry for the application in the target environment | Instantiation |
| Installation | Execution model of OSGi | Installed bundle | Instantiation |
| Start | Java VM | Runtime instance with configuration and runtime state | Instantiation |

Across all steps, it remains the same abstract component version, logging 1.2; the instantiations merely create further specimens of it. Transformation, nesting, and composition remain at the same level; only the instantiations change it. The component models are partly nested, partly coupled into instantiation models.

The path from the component to runtime is thus described throughout: on the same level, transformation, nesting, and composition create further concrete forms of the same abstract component version; each instantiation changes the level and creates specimens with an assignable state of their own, which can themselves be the starting point of further instantiations. The version remains the unit that determines what a specimen is and via which it is named, selected, and replaced.

## Conclusion

The concept of a component is hard to pin down not because it is vague, but because it is so general, while at the same time often being tied to specific technical mechanisms or contexts. "Part of a whole" applies at every level: to the package as well as to the module, the component in the narrower sense, the subsystem, and ultimately even to the system as part of a larger environment. The conventional labels are therefore not fundamentally different concepts, but names for the granularity at which a component is currently being viewed, or for the role it plays in a system. Depending on the granularity chosen, one turns into the other.

What connects all levels is the definition of a component as a part that represents a unit of functionality that is as narrowly defined as possible. It determines where to cut and what becomes visible at the interface; much of what is commonly cited as a criterion, such as independent deployability or team assignment, is by contrast a goal that a good cut enables but does not justify. The interface, too, follows the encapsulated functionality and not the current context of use.

The real difficulty lies in the level of interpretation: without context, it remains open whether "component" refers to a classification, a piece of abstract functionality, a particular implementation, or a concrete piece in the running system. Component, component version, and specimen make these levels nameable, where the instance level is always relative: what is an instance with respect to the component is again a type for a target environment.

Finally, the component model separates the functionality of a component from the handling of its versions. Properties such as separate delivery, replacement at runtime, or transport between environments belong to it and not to the component, in software as well as in hardware. The component determines *what* belongs together, and its versions implement it; the component model governs *how* they are handled. Anyone who shapes a component around what can be delivered or replaced together within a particular component model blurs this distinction.

Together, these distinctions form a consistent conceptual framework across the entire life cycle: a component is implemented by abstract component versions, which exist only in concrete forms in different component models; instantiations create specimens with a state of their own from them, possibly distributed across several levels of instantiation. Common terms such as bundle, image, release, deployment, or instance each denote a particular place in this conceptual framework, usually a concrete component version or a concrete specimen in a particular component model. This also explains why they leave room for interpretation: the same name stands for different things depending on the level and the model, without any of the terms being wrong.

The aim of this discussion is thus not to find a more tangible concept of a component through further specialization. On the contrary, the concept itself is freed from unnecessary baggage; what is specialized instead are the levels at which it is interpreted, and the resulting abstract definition is made concrete in a controlled way by binding it to a context of use, a component model. The same approach underlies the separation of abstract and concrete system architecture (see [System-Architecture vs Software-Architecture Revisited](README.md#splitting-the-concept-of-system-architecture)): there, too, a description that is independent of the execution environment is only concretized by mapping it onto a particular type of execution environment, which thus takes on the role of a component model. Likewise, fundamental architectural patterns are distinguished there from their implementations, which may differ depending on the architectural domain and context, but whose behavior can always be described by the underlying pattern (see [Mapping](README.md#mapping); for the example of the client-server pattern, see [On the Difficulty of Pinning Down Architectural Patterns](clientserver.md#conclusion)). The separation makes the concept of a component generally applicable again without presupposing a particular embedding, and it allows statements that are likewise independent of one. Many statements about components or modules turn out, on closer inspection or with slight generalization, to hold in other contexts as well. In this way, the separation can reveal commonalities that would otherwise remain hidden. Conversely, statements based on a concept of a component that is tied to a particular component model typically cannot simply be transferred.

Thus, the classical definitions of Parnas, McIlroy, Szyperski, or UML also fit in; they do not differ in their principles of decomposition. Some of their statements need to be read in a generalized way, while others, in their specific meaning, do not withstand a separation of levels. UML also shows that a description of components forms a dimension of its own, which does not replace the conceptual framework but describes it (see [Appendix: Description Level and Described World](#appendix-description-level-and-described-world)). The conceptual framework separates the aspects that the classical definitions combine and describes how these aspects relate to the general concept: as consequences of the definition, as goals that a good cut enables, or as properties of a component model.

This does not rule out special names for particular combinations of properties found in particular embeddings, such as bundle or microservice, since embeddings, too, can be classified, with properties defined for such classes. It is precisely the existence of such classes of property combinations that justifies terms of their own; what should be avoided is merely referring to them by the bare term "component". In doing so, one should talk about such classes rather than turning concrete embeddings themselves into the prototype of a general term. Concrete embeddings such as OSGi or OCM then serve as motivation and as examples that illustrate such a class.

Whenever we talk about components, we should therefore always pin down what we mean: at which level, in which interpretation, and within which component model. Only then does an overloaded term become a precise tool.

## Appendix: Description Level and Described World

The terms require a strict distinction between the description level, for example models in UML or other MOF-based languages, and the described world. Besides instantiation in the described world, which this article is about and which brings forth something real, there is a second kind on the description level, which remains within the description.

A blueprint (a description at the type level), for example a circuit diagram, provides for a resistor at a particular position. It can be realized; a device with a soldered-in resistor then arises in the described world. But it can also be instantiated on the description level, to describe a particular device with its identities, states, and possibly locations, for example in an inventory list or a digital twin. Such a description, too, is only a model of the real instance, not the instance itself.

The description level and the described world thus each have a type level and an instance level of their own; every element of the description level describes an element of the described world, either a type or an instance.

In software, however, the described world is information too; the two can therefore be distinguished not by their material but by their role: a description makes a statement about a system, whereas a component version is delivered, managed, or executed. A component version therefore belongs to the described world even if it contains descriptions itself: it is transported and delivered, not merely described.

UML operates entirely on the description level. What common usage calls a component instance is, in the described world, a runtime instance of a component version (see [Definition](#definition)), whereas in a UML model it is its description. The instances that UML shows are merely described, too; with respect to the instances of the described world, they are therefore rather to be understood at the type level. The instances in composite structure, object, or deployment diagrams usually stand for an arbitrary runtime instance, not a concrete one in a particular program run, that is, for a prototype: the model only states that every execution of the modeled system has such an instance, and every real instance that matches it fulfills this description. The specification itself emphasizes this: "InstanceSpecification is a model element and should not be confused with the instance that it is modeling"; since it may determine the properties of an instance only partially, several instances in the modeled system may correspond to it. These are roles in the sense of the hybrid usage from the [Definition](#definition), that is, instances in form but statements about the type. Even where a diagram describes a particular instance, for example a node with its address, this is an instantiation on the description level, not in the described world. For the resistor, this corresponds to the circuit diagram that provides for a resistor at a particular position, or to the parts list of a particular device (a description at the instance level), not to the soldered-in piece.

## References

The current version of this document can be found at [https://github.com/mandelsoft/documents/blob/main/swarch/english/component.md](https://github.com/mandelsoft/documents/blob/main/swarch/english/component.md).

### Traditional Concepts of Module and Component

- D. L. Parnas: *On the Criteria To Be Used in Decomposing Systems into Modules*, Communications of the ACM 15(12), 1972, [DOI 10.1145/361598.361623](https://doi.org/10.1145/361598.361623) (information hiding)
- D. L. Parnas: *On the Design and Development of Program Families*, IEEE Transactions on Software Engineering SE-2(1), 1976, pp. 1–9, [DOI 10.1109/TSE.1976.233797](https://doi.org/10.1109/TSE.1976.233797)
- D. L. Parnas: *Designing Software for Ease of Extension and Contraction*, IEEE Transactions on Software Engineering SE-5(2), 1979, pp. 128–138, [DOI 10.1109/TSE.1979.234169](https://doi.org/10.1109/TSE.1979.234169)
- M. D. McIlroy: [Mass Produced Software Components](https://www.cs.dartmouth.edu/~doug/components.txt), in P. Naur, B. Randell (eds.): [Software Engineering, Report on a Conference Sponsored by the NATO Science Committee](http://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF), Garmisch, 1968
- C. Szyperski: *Component Software: Beyond Object-Oriented Programming*, Addison-Wesley, 1998 (2nd edition with D. Gruntz and S. Murer, 2002), chapter 4, in particular sections 4.1.1 (pp. 36–37) and 4.1.4 (pp. 39–40)
- C. Szyperski, C. Pfister: *Workshop on Component-Oriented Programming, Summary*. In: M. Mühlhäuser (ed.): *Special Issues in Object-Oriented Programming – ECOOP'96 Workshop Reader*, dpunkt, 1997 (origin of the WCOP definition)
- N. Wirth: *Programming in Modula-2*, Springer, 1982
- [Java Platform Module System (JSR 376)](https://openjdk.org/projects/jigsaw/spec/)
- OMG: [Unified Modeling Language, Version 2.5.1](https://www.omg.org/spec/UML/2.5.1/), formal/17-12-05, 2017, section 9.8 (Instances), in particular 9.8.3, and section 11.6 (Components), in particular 11.6.3.1

### Component Models and Specifications

- G. T. Heineman, W. T. Councill (eds.): *Component-Based Software Engineering: Putting the Pieces Together*, Addison-Wesley, 2001 (component model and its implementation)
- I. Crnković, S. Sentilles, A. Vulgarakis, M. R. V. Chaudron: *A Classification Framework for Software Component Models*, IEEE Transactions on Software Engineering 37(5), 2011, pp. 593–615, [DOI 10.1109/TSE.2010.83](https://doi.org/10.1109/TSE.2010.83)
- OSGi Alliance / Eclipse Foundation: [OSGi Specifications](https://docs.osgi.org/specification/) (bundles, life cycle, package dependencies)
- [Open Component Model (OCM)](https://ocm.software/) and [OCM specification](https://github.com/open-component-model/ocm-spec)
- [Go Modules Reference](https://go.dev/ref/mod)
- Apache Maven: [POM Reference](https://maven.apache.org/pom.html) (classifier)
- Conan: [The binary model](https://docs.conan.io/2/reference/binary_model.html) (package ID)
- Open Container Initiative: [Image Index Specification](https://github.com/opencontainers/image-spec/blob/main/image-index.md)
- ISO/IEC 9899:2018 (C17), section 5.1.2.3 (Program execution); freely available as the draft [WG14 N1570](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) (C11), also section 5.1.2.3
- OMG: [Unified Modeling Language (UML)](https://www.omg.org/spec/UML/) (component diagrams, stereotypes)
- T. Preston-Werner: [Semantic Versioning](https://semver.org/)

### Architecture and Type Systems

- A. Cockburn: [Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- B. Liskov, J. Wing: *A Behavioral Notion of Subtyping*, ACM Transactions on Programming Languages and Systems 16(6), 1994, [DOI 10.1145/197320.197383](https://doi.org/10.1145/197320.197383) (covariance and contravariance in type compatibility)
- J. Ousterhout: *A Philosophy of Software Design*, Yaknyam Press, 2018, Chapter 6 ("General-Purpose Modules are Deeper")
- M. Fowler: [Yagni](https://martinfowler.com/bliki/Yagni.html), 2015

### Criteria for Cutting Components

- W. P. Stevens, G. J. Myers, L. L. Constantine: *Structured Design*, IBM Systems Journal 13(2), 1974, [DOI 10.1147/sj.132.0115](https://doi.org/10.1147/sj.132.0115) (cohesion and coupling)
- R. C. Martin: [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html), 2014
- E. Evans: *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003 (bounded context)
- E. Evans: [*Domain-Driven Design Reference*](https://www.domainlanguage.com/ddd/reference/), Domain Language, 2015 (Customer/Supplier Development, Open-host Service)
- C. R. B. de Souza, D. F. Redmiles: *An Empirical Study of Software Developers’ Management of Dependencies and Changes*, ICSE 2008, pp. 241–250, [DOI 10.1145/1368088.1368122](https://doi.org/10.1145/1368088.1368122), Section 4.2.3
- M. E. Conway: [How Do Committees Invent?](https://www.melconway.com/Home/Committees_Paper.html), Datamation 14(4), 1968 (Conway's law)
- M. T. Nygard: [*Release It!*](https://pragprog.com/titles/mnee2/release-it-second-edition/), 2nd edition, Pragmatic Bookshelf, 2018; see also M. Fowler: [Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)

### Technologies Mentioned

- [React](https://react.dev/) and [Angular](https://angular.dev/) (UI components)
- [CoreDNS Plugins](https://coredns.io/plugins/)
