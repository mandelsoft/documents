# The Concept of a Component

The original German version can be found [here](../german/component.md). This English version was translated with the help of Anthropic Claude.

## Abstract

In software development, the term component is hopelessly overloaded. It is used for modules, building blocks, subsystems, or entire systems, and in the process it silently shifts between type and instance. This article shows that the common labels do not denote fundamentally different concepts; they merely describe the granularity at which a component is viewed, how it is embedded in a system, or which of its properties they focus on. What all levels have in common is the definition of a component as a narrowly defined unit of functionality. This definition yields a principle for cutting components (clear boundaries, and coupling weaker than internal cohesion) that differs from common, rather goal-oriented criteria such as independent deployability or team assignment. The classical definitions of module and component, such as those of Parnas or Szyperski, can also be placed within this understanding without contradiction.

To name the level of interpretation unambiguously, the article distinguishes between component (type level) and component version (instance level), with the instance level always relative to the environment under consideration. Finally, the component model separates the functionality of a component from the way it is handled: the component version becomes a container with an interface of its own, and properties such as separate delivery or the technical process of replacement belong to the model, not to the component itself.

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

It is certainly no exaggeration to say that the term component is hopelessly overloaded even within this single field. It is used in system and software architecture, at very different levels, from different perspectives, or as part of specific technical models (e.g., OSGi). This is rooted in the general nature of the term itself.

In system and software architecture, the term is commonly used to describe a particular structural level. Three basic levels are distinguished:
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
   - *Autonomy*: None; directly tied to the module.


- The **subcomponent** below a component (a structured component)

   Like a component, but as a fine-grained building block within one.

   - *Focus*: Functional decomposition of a component (white-box view).
   - *Level*: Internal structure of a component.
   - *Point in time*: Same as the enclosing component.
   - *Autonomy*: Tied to the enclosing component.


- The **subsystem** between component and overall system (the partial system)

   A subsystem is a well-defined part of a larger system that is itself structured like a standalone system (consisting of several components and modules) but performs a specific, subordinate overall function for the main system.

   - *Focus*: Functional decomposition and area of responsibility (domain bounding).
   - *Level*: High-level structure within a system.
   - *Point in time*: Deployment / runtime.
   - *Autonomy*: Higher than that of a single component; a subsystem often encapsulates a domain or layer of its own and has its own internal architecture.
   - *Example*: The entire payment subsystem within an e-commerce platform (consisting of components for credit card verification, PayPal integration, and invoicing).


The boundaries between these architectural levels are fairly blurry and are often merely a consequence of technical constraints.
In Go, for example, a module is the only unit that can be versioned and, as such, referenced. It is divided into packages, which reference other packages within the referenced module version. At the system level, whether an element is regarded as a subsystem or as a component of a system is a matter of perspective.

How a given piece of functionality is classified thus depends either on its technical representation or on one's perspective. There are no rigid walls between module, subcomponent, component, subsystem, and system. It is a scalable abstraction model, loosely aligned with certain roles:

- Module: The technical code unit (files, directories, namespaces).
- Component: The functional building block (interface + any internal implementation).
- Subsystem: A large component that encapsulates an entire domain or layer as a standalone partial system.
- System: The overarching structure made up of all of these.

The coarser the view, the more likely a complex subsystem becomes a simple component again; the finer the view, the more likely a supposed "component" turns into an entire subsystem with its own internal structure.

Moreover, all levels ultimately reflect the basic meaning of a component. Reserving the term for a single level is therefore a matter of practicality rather than of intrinsic properties.

So what makes something a component? And how is it structured?

## Properties of Components

### Core Aspects

To approach the concept of a component, we start with the original meaning of the word: part of a whole.
As such, the term takes on a specific meaning within a larger context. In a technical setting, this means a particular piece of functionality. In the physical world, however, a part of a whole usually refers to a concrete object. The term thus runs into the unavoidable dilemma of type (or class) versus instance. It can describe a purely abstract functionality without referring to a particular implementation, or a particular implementation used in an overall system. The Go module system illustrates this: modules are versioned structural units, but any use always references a concrete version of a module. The level of interpretation thus depends implicitly on the context, which may or may not be unambiguous. Hybrid usage is also common, in which the type is used to refer to a particular instance.

Naming the level of interpretation unambiguously becomes even harder when a type is used to characterize or classify a component. UML component diagrams, for example, distinguish between «subsystem», «service», «executable», and «library». A generator can then use this information to produce different implementations. This makes it extremely difficult to put the intended meaning precisely into words.

Since this additional meaning, the component type, essentially relates to specific component models and is merely an attribute, we can set it aside when considering components in general.

To sum up: we need to distinguish between the type level and the instance level. To keep the definition as independent of this distinction as possible, we choose one that holds at both levels wherever possible.

> A **component** represents a unit of functionality that is as narrowly defined as possible.

It describes, contains, or implements such functionality. At the type level, this always means the general role or abstract functionality that the component takes on, or can take on, in an overall system. Interpreted as an instance, it always describes a version of the component.


> A **component version** describes a particular implementation of the functionality represented by the component, together with its interfaces: both the provided interface and the required interface.

The abstract functionality described by the component (type) allows at most qualitative statements about the interface. A concrete interface description is only possible for a particular version, since both the external view and the requirements may differ from version to version. This is the core idea behind *semantic versioning*. It follows that the concrete (or technical) dependencies, too, belong to the version alone.

A component version thus describes a concrete instance of a component. This allows us to name the different meanings of the term unambiguously:
- *Component type*: The classification of a component in a given classification scheme. This is a type attribute, not the interpretation at the type level; the term is therefore unsuitable for denoting the latter.
- *Component* (type level): An identity that represents a particular piece of abstract functionality.
- *Component version* (instance level): A particular implemented version of the functionality represented by the component, carrying interface and dependency definitions.

The instance level must always be understood relative to the environment under consideration: in the component model, the component version is the instance of a component. For an execution environment, however, it is itself a type again, one that is only instantiated at deployment.

These definitions are independent of the architectural level under consideration. The conventional terms system, component, and module are thus specialized terms for the granularity at which the component is viewed in relation to an overall system. At every level, the definition should be kept in mind: narrowly defined functionality, always with respect to the level under consideration only. This leads to the following principle:

> Components at the same level must be clearly set apart from one another and, compared with their internal cohesion, be less tightly coupled to one another.

The finer the granularity, the narrower the focus: the interface of a component becomes more specific, while its reusability becomes more general. Moving upward, the opposite holds: larger components offer more comprehensive functionality but are more tightly bound to a particular context of use. Much as with type compatibility in programming languages, the interface thus behaves covariantly, becoming finer with the granularity, while reusability behaves contravariantly, becoming more general in the opposite direction.

This principle is, at the same time, the general rule of componentization (how do I divide something into parts?), and it applies at every level. In every case, this means achieving loose coupling and high cohesion, so that the architecture remains maintainable and testable and goals such as scalability become achievable in the first place. The dedicated focus of the functionality represented by a component allows for high internal cohesion. The requirement that a component's relationship to other components at the same level be weaker than its internal cohesion calls for coupling that is as loose as possible, which leaves room for local changes without affecting the entire web of components. This already covers two principles of a good (software or system) architecture:
*decoupling* and *separation of concerns*. If the identified functionality of a component is then lifted out of its original context of use and generalized, it can be made available to a wider range of application scenarios. This also addresses the third central principle of software development: *abstraction*. These three principles thus follow directly from the definition of a component; abstraction, and with it reusability, is made possible but is not mandatory.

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

Cohesion, coupling, and a clear assignment of responsibility coincide with the principles described above; independent deployability, scalability, fault tolerance, or team assignment, by contrast, describe goals. This list thus contains many criteria, or rather indicators, that correspond more to the goals that separating components is meant to achieve. Such criteria, however, are only of limited use for defining a component, because they do not necessarily lead to a good cut, whereas the principles described above always lead to a sensible decomposition, which in turn makes the other criteria achievable. Achievable here means that the structure enables them and does not contradict them, but that they need not be present in a given context. Components, for example, are a sensible cut point for assigning teams, but they can also be developed by a single team. The same applies to replaceability: whether it is an intended goal or a reality in a given context, and whether replacement in a running system is supported, depends on the circumstances and the concrete implementation; for how components are cut, it plays only a minor role.

Including goals (e.g., dynamic replaceability) in the concept of a component extends its meaning to aspects of how a component is embedded in a (primarily technical) environment, without affecting the component's role as a structuring element. This leads directly to the way components are understood in explicit component models, and thus to how they are handled.

### The Component as a Container

Let us now take a closer look at software development.
Besides the abstract concept of a component, there are also purely technical component models at the code level. OSGi is one example. It describes *bundles* as dynamically loadable components (modules) in a Java VM environment. A bundle groups a set of classes and declares dependencies (with version ranges), so it essentially corresponds to a module. As such, it has a name, that is, the name of the component (as a type), and a version (it contains implementations and is thus a component interpreted as an instance). The dependency model operates at the package level, with API versions that are independent of the bundle versions. From this point of view, the bundle is more of a component version, and the packages take on the role of modules. Depending on the perspective, a bundle can thus be classified either as a module or as a component version, which is yet another example of the ambiguity of the term.

What matters here, however, is not an unambiguous classification of terms (based on the original definitions), but a further property of a component. In OSGi, a bundle has a life cycle managed by the surrounding infrastructure: it can be installed, resolved, started, stopped, and uninstalled again. In other words, the concept of a component provides a frame with an interface of its own. This interface is the same for all components; it is defined by their embedding in an infrastructure and is completely decoupled from the functional role of the component.

This is an essential property of technical components. Components (or, more precisely, component versions) can be handled in ways that have nothing to do with the functionality they represent or implement. This handling is described by an interface that is defined not by the individual component but by the component model; every component (as a type/class) carries it for all of its versions. This also gives us a name for this shared role: component. Each instance (that is, each component version) offers this interface to its management environment. This environment represents the infrastructure defined by a specific component model.

For OSGi (as a runtime model), this is the OSGi runtime, which is able to manage and control the life cycle of a bundle. A component model, however, need not be limited to a runtime model. It can also be, for example, a pure description model for software artifacts, such as OCM (Open Component Model). Here, too, the model describes components and component versions (in principle at any level of granularity, since component versions can contain other component versions; technically, this is aggregation via references, not dependencies), but not with the intention of executing them. Instead, the goal is to describe groups of technical artifacts (e.g., OSGi bundles, to stay with the example, but also container images, executables, installers, or documentation) that are closely related in the sense of the component definition, and to be able to transport them technically between different environments.

> A **component model** is a framework whose elements are components and component versions. It governs the handling of component versions at a level outside the functionality represented by the components.

The component model thus defines how the content of a component version is to be interpreted, independently of the functionality described by the component, and how versions can be handled.

> A component in a component model serves as the class of all its component versions and describes the ways in which they can be handled. A component version serves as a **container** for an implementation of the functionality described by the component, with an interface of its own that is defined solely by the component model.

A component (within a component model) thus represents not only particular functionality that can be executed after deployment, but also an interface describing how a user can manage component versions. Executing the component's functionality need not be the focus, or even necessary at all. Component models can also address stages in a component's life cycle outside an execution environment, as OCM does with description (including a bill of materials) and transport.

These definitions now allow a clear separation between functionality and the way it is handled. Properties that are often attributed to particular notions of components, such as
- that they can be delivered separately, or
- that they can be replaced separately at runtime,

are properties of the component model rather than of the component itself, which describes functionality. A component version may, however, have to meet certain prerequisites to enable such properties. These are typically already covered by the definition of the version concept, which includes, for example, a specification of the interface. Using semantic versioning at this point makes it possible to at least formally promise compatibility when a version is replaced. Replaceability in principle thus already follows from the definition of component and component version; whether and how a replacement can actually take place, for example at runtime, is governed by the component model.

Likewise, what using a component (or its functionality) looks like technically depends on the surrounding component model, not on the concept of a component itself.
One example is the description of compile-time dependencies via module locations and versions in Go, which the compiler environment maps onto network or file system addresses and access protocols (e.g., HTTP(S)).

Across the three component models mentioned, how components are used and handled differs considerably:

| Aspect          | Go module system                         | OCM                                                                  | OSGi                                                          |
|-----------------|------------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------|
| Format          | Source files in repositories             | Component descriptor and artifacts (blobs) in repositories           | JAR files (bundles)                                           |
| Dependencies    | Declared in a descriptor (`go.mod`)      | Artifact-specific, as separate artifacts or as part of the artifacts | Declared in a descriptor (`MANIFEST.MF`), at the package level |
| Time of use     | Compile time                             | Delivery (transport) and installation                                | Runtime                                                       |
| Context of use  | Composing programs                       | Providing artifacts for installation in target environments          | Loading for execution in a Java VM                            |

The concept of a component as defined here, however, remains untouched by this: in all three models, a component represents a narrowly defined unit of functionality, and a component version serves as a container for its implementation.

Other properties, such as reusability, are already rooted in the definition. They are not mandatory, however, since a component can be so specific that it can only be used in a particular system context. That does not make it any less of a component.

It turns out that this applies not only to software components, but also to hardware components, and thus to the technical side of computer science as well. Modules or subsystems, such as entire computers, must not only be wired up via their interfaces, but also procured through logistics processes and fitted into technical environments such as racks or particular topologies. In a sense, such environments are comparable to the component model described above.

## Placing the Traditional Concepts

The common usage of module and component described at the beginning goes back to a number of classical definitions. The following aims to show that they do not contradict the concept of a component described here; instead, each emphasizes a particular aspect or includes properties of a particular component model in its definition.

### Summary of the Component Concept

As a yardstick, we summarize the concept of a component developed here in four core aspects:

1. **Narrowly defined functionality**: A component is a part of a whole that represents a unit of functionality that is as narrowly defined as possible, at every level. The narrower the focus, the more general its reusability.
2. **Component and component version**: The component stands, at the type level, for the abstract functionality. The component version is a concrete implementation with provided and required interfaces and thus carries the dependencies.
3. **Principle of componentization**: Components at the same level are clearly set apart from one another and are more weakly coupled to one another than they are internally cohesive. Encapsulation and separation of concerns follow from this. Abstraction, that is, lifting the functionality out of its original context of use, makes reusability more general still, but it is not mandatory.
4. **Component model**: The handling of component versions belongs to the component model: format, delivery, transport, binding, and replacement. There, the component version is a container.

Against this background, we now look at the classical concepts in turn: two concepts of a module, Parnas's as a unit of design and the technical one of programming languages and build systems, and three concepts of a component, those of McIlroy, of Szyperski, and of UML. For each, the key points of its definition are listed first and then related to the core aspects. An overview at the end of this section summarizes which core aspect each property follows from.

### Module According to Parnas (1972)

- A module is a responsibility ("a responsibility assignment rather than a subprogram") and is thus not tied to any particular language construct.
- Each module hides a design decision that is difficult or likely to change (information hiding).
- Its interface reveals as little as possible about its inner workings.
- Decomposition follows design decisions, not processing steps.
- He describes dependencies as a relation of their own ("uses" or "depends upon"), often referring to only part of another module; a hierarchy is desirable but independent of a clean decomposition.
- Benefits: separate development, changeability, and comprehensibility.

Information hiding is the principle formulated above, seen from the point of view of changeability: what changes together belongs together (high internal cohesion), and what is visible from the outside commits to as little as possible (low coupling). The hidden design decision corresponds to the narrowly defined functionality that the module represents. That Parnas also understands a module as a work assignment fits the distinction between criteria and goals: assignment to a team follows from the cut but does not justify it.

### Module as a Language or Build Unit (e.g., Modula-2, Go, Java)

- A module is a technical code unit with a name of its own.
- It separates exported from internal symbols (visibility).
- It declares dependencies on other modules, in Go additionally with versions.
- Binding takes place at compile or build time.

Here, a component model is added to the module, defining how modules are referenced, resolved, and bound. Such a module is thus a component at the code level within this model; the referenced module version is the component version.

### Component According to McIlroy (1968)

- Software building blocks modeled on industrially manufactured parts ("Mass Produced Software Components")
- offered in catalogs as families of routines
- graded or parameterizable by precision, robustness, generality, and time-space performance
- Goal: reuse instead of new development

The focus is on reuse. In the sense described here, reusability is a possible consequence of the narrow functional focus and of abstraction, but it is not mandatory: a component can also be a special encapsulation for a particular context without contradicting the concept of a component.

### Component According to Szyperski (1998)

- A component is a unit of composition.
- Its interfaces are contractually specified, both toward its inside (provided) and toward the outside (required).
- It has explicit context dependencies only.
- It can be delivered (deployed) independently.
- It can be composed by third parties.

In his own words: "A software component is a unit of composition with contractually specified interfaces and explicit context dependencies only. A software component can be deployed independently and is subject to composition by third parties." The first point, the unit of composition, is the component as a part of a whole, viewed from the direction of composition; that it can be composed as a unit follows from its clear boundaries. The second and third points describe the component version as the carrier of the provided and required interfaces. That the context dependencies are explicit does not fundamentally distinguish a component from a module, since Parnas already describes dependencies as a relation of their own, and module systems declare them as well. Whether a particular other unit is specified, or only an interface that different units can provide, is a matter of binding and thus of the component model: in OSGi, for example, only the required package is named, not the bundle that provides it. The last two points mainly concern the handling of the component: independent delivery belongs entirely to the component model, whereas composition by third parties initially only presupposes that the component can be used solely via its interfaces; only late binding belongs to the model again. Together, they characterize a class of component models in which the component version, as a container, is delivered separately and bound late.

Szyperski relates deployability to the execution environment, that is, to the step toward a running system. The term can, however, also refer to more general target environments. In OCM, for example, deploying a component version means transferring it into a target repository, from which it is only installed later. The target environment here is a management environment, and deployment takes place at a higher level, before any execution. This does not contradict Szyperski; it generalizes his notion: which target environment is meant is determined by the component model, and the execution environment is only one of them. Deployment thus generally means the transfer into a target environment; only in an execution environment does it involve instantiation.

Elsewhere, Szyperski also describes components as binary units. Strictly speaking, Go modules, for example, which are used as source code, would then not be components. This, too, is an assumption about the embedding, however, and "binary" must not be understood too narrowly: what is meant is the form that the respective target environment can process without a further production step. For an execution environment, this is a binary format; for a build with the Go toolchain, it is the source code; and for interpreted languages, source code is even the delivery format for execution. Which format applies is determined by the component model (cf. the row "Format" in the table of component models in the section "The Component as a Container"). Encapsulation does not depend on a binary format either: information hiding requires that only the interface be used, not that the internals be inaccessible. A binary format enforces encapsulation technically, but it does not justify it.

### Component in UML (UML 2)

- A component is a modular part of a system.
- It encapsulates its contents.
- It offers and requires interfaces (provided and required interfaces).
- Its manifestation, an artifact, is replaceable within its environment.

The UML specification states: "A Component represents a modular part of a system that encapsulates its contents and whose manifestation is replaceable within its environment." UML thus also distinguishes between the component as a type and its concrete implementation, which corresponds to the component version as a container, and it attributes replaceability to this implementation within its environment, not to the component itself.

### Overview

The properties of the traditional concepts described above can thus each be derived from core aspects 1 to 3 or assigned to the component model (4):

| Property | Concept | Follows from |
|---|---|---|
| Decomposition by design decisions | Module (Parnas) | 1, 3: functionality with high internal cohesion |
| Information hiding, interface reveals little | Module (Parnas) | 3: low coupling, encapsulation |
| Dependencies as a relation of their own | Module (Parnas), module (language, build system) | 2: required interfaces of the component version |
| Work assignment, separate development | Module (Parnas) | Goal, enabled by 3 |
| Visibility of exported symbols | Module (language, build system) | 2, 3: provided interface, encapsulation |
| Versions | Module (language, build system), e.g., Go | 2: component version |
| Binding at compile or build time | Module (language, build system) | 4 |
| Reuse | McIlroy | 1: narrow functional focus; 3: abstraction; possible but not mandatory |
| Families of graded variants | McIlroy | 2: different implementations of the same abstract functionality |
| Catalogs | McIlroy | 2: selection solely by the specification of the component version; 4: provision and procurement |
| Unit of composition | Szyperski | 1, 3: part of a whole, clearly bounded |
| Contractually specified interfaces | Szyperski | 2 |
| Explicit context dependencies | Szyperski | 2; the kind of binding: 4 |
| Independent deployability, binary form | Szyperski | 4 |
| Composition by third parties | Szyperski | 2, 3: use solely via the interface; late binding: 4 |
| Modular part of a system | UML | 1 |
| Encapsulation | UML | 3 |
| Provided and required interfaces | UML | 2 |
| Replaceable manifestation | UML | 2: replaceability in principle; actual replacement: 4 |

No contradiction arises. The traditional concepts do not differ from the one described here in their principles of decomposition, but only in three respects: in the granularity they refer to, in their focus on particular properties, and in the assumptions about the embedding that they include in their definition. The granularity corresponds to the level at which a component is viewed, and the assumptions about the embedding correspond to the component model. The focus in each case highlights properties that follow from, or are enabled by, the general definition: changeability for Parnas, visibility for the module as a language or build unit, reuse for McIlroy, composition for Szyperski, and encapsulation and replaceability for UML. In the classical definitions, module and component thus stand, besides granularity, for a direction of view rather than for different things: the module emphasizes decomposition and hiding, the component composition. Both describe the same unit: a unit of functionality that is as narrowly defined as possible.

## Conclusion

The concept of a component is hard to pin down not because it is vague, but because it is so general, while at the same time often being tied to specific technical mechanisms or contexts. "Part of a whole" applies at every level: to the package as well as to the module, the component in the narrower sense, the subsystem, and ultimately even to the system as part of a larger environment. The conventional labels are therefore not fundamentally different concepts, but names for the granularity at which a component is currently being viewed, or for the role it plays in a system. Depending on the granularity chosen, one turns into the other.

What connects all levels is the definition of a component as a narrowly defined unit of functionality. It also gives rise to the rules of componentization: every component sets itself apart from its neighbors at the same level through a clear focus and is more weakly coupled to them than it is internally cohesive. By contrast, many common criteria, such as independent deployability, scalability, or team assignment, describe goals that a good cut enables but does not justify.

The real difficulty lies in the level of interpretation. Without context, it remains open whether "component" refers to a classification, a piece of abstract functionality, or a concrete implementation. Distinguishing between component and component version makes these levels nameable; the component type, by contrast, merely denotes a classification attribute, not a level of interpretation of its own. The instance level is always relative to the environment under consideration: the component version, an instance in the component model, is again a type for the execution environment, one that is only instantiated at deployment.

Finally, the component model separates the functionality of a component from the way it is handled. The component version becomes a container with an interface of its own, defined by the model. Properties such as separate delivery, replaceability at runtime, or transport between environments thus belong to the component model, not to the component itself. This applies to software bundles and artifact descriptions such as OCM just as much as to hardware that is procured, installed, and fitted into a topology. The two views should therefore not be mixed: the component, as the encapsulation of focused functionality, determines *what* belongs together; the component model, with its versions as containers, governs *how* it is handled. Anyone who shapes a component solely around what can be delivered or replaced together blurs this distinction.

The aim of this discussion is to reduce the concept of a component to generally valid properties and to separate it cleanly from the special properties that are only added by a (typically technical) embedding, i.e., a component model. The separation makes the concept of a component generally applicable again without presupposing a particular embedding, and it allows statements that are likewise independent of one. Many statements about components or modules turn out, on closer inspection or with slight generalization, to hold in other contexts as well. In this way, the separation can reveal commonalities that would otherwise remain hidden.

Thus, the classical definitions of Parnas, McIlroy, Szyperski, or UML also fit in without contradiction; they do not differ in their principles of decomposition. The conceptual framework separates the aspects that they combine and describes how these aspects relate to the general concept: as consequences of the definition, as goals that a good cut enables, or as properties of a component model.

This does not rule out special names for particular combinations of properties found in particular embeddings, such as bundle or microservice, since embeddings, too, can be classified, with properties defined for such classes. It is precisely the existence of such classes of property combinations that justifies terms of their own; what should be avoided is merely referring to them by the bare term "component". In doing so, one should talk about such classes rather than turning concrete embeddings themselves into the prototype of a term. Concrete embeddings such as OSGi or OCM then serve as motivation and as examples that illustrate such a class.

Whenever we talk about components, we should therefore always say at which level, in which interpretation, and within which component model. Only then does an overloaded term become a precise tool.

## References

The current version of this document can be found at [https://github.com/mandelsoft/documents/blob/main/swarch/english/component.md](https://github.com/mandelsoft/documents/blob/main/swarch/english/component.md).

### Traditional Concepts of Module and Component

- D. L. Parnas: *On the Criteria To Be Used in Decomposing Systems into Modules*, Communications of the ACM 15(12), 1972, [DOI 10.1145/361598.361623](https://doi.org/10.1145/361598.361623) (information hiding)
- M. D. McIlroy: [Mass Produced Software Components](https://www.cs.dartmouth.edu/~doug/components.txt), in P. Naur, B. Randell (eds.): [Software Engineering, Report on a Conference Sponsored by the NATO Science Committee](http://homepages.cs.ncl.ac.uk/brian.randell/NATO/nato1968.PDF), Garmisch, 1968
- C. Szyperski: *Component Software: Beyond Object-Oriented Programming*, Addison-Wesley, 1998 (2nd edition with D. Gruntz and S. Murer, 2002)
- N. Wirth: *Programming in Modula-2*, Springer, 1982
- [Java Platform Module System (JSR 376)](https://openjdk.org/projects/jigsaw/spec/)
- OMG: [Unified Modeling Language, Version 2.5.1](https://www.omg.org/spec/UML/2.5.1/), formal/17-12-05, 2017, section 11.6 (Components)

### Component Models and Specifications

- OSGi Alliance / Eclipse Foundation: [OSGi Specifications](https://docs.osgi.org/specification/) (bundles, life cycle, package dependencies)
- [Open Component Model (OCM)](https://ocm.software/) and [OCM specification](https://github.com/open-component-model/ocm-spec)
- [Go Modules Reference](https://go.dev/ref/mod)
- OMG: [Unified Modeling Language (UML)](https://www.omg.org/spec/UML/) (component diagrams, stereotypes)
- T. Preston-Werner: [Semantic Versioning](https://semver.org/)

### Architecture and Type Systems

- A. Cockburn: [Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- B. Liskov, J. Wing: *A Behavioral Notion of Subtyping*, ACM Transactions on Programming Languages and Systems 16(6), 1994, [DOI 10.1145/197320.197383](https://doi.org/10.1145/197320.197383) (covariance and contravariance in type compatibility)

### Criteria for Cutting Components

- W. P. Stevens, G. J. Myers, L. L. Constantine: *Structured Design*, IBM Systems Journal 13(2), 1974, [DOI 10.1147/sj.132.0115](https://doi.org/10.1147/sj.132.0115) (cohesion and coupling)
- R. C. Martin: [The Single Responsibility Principle](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html), 2014
- E. Evans: *Domain-Driven Design: Tackling Complexity in the Heart of Software*, Addison-Wesley, 2003 (bounded context)
- M. E. Conway: [How Do Committees Invent?](https://www.melconway.com/Home/Committees_Paper.html), Datamation 14(4), 1968 (Conway's law)
- M. T. Nygard: [*Release It!*](https://pragprog.com/titles/mnee2/release-it-second-edition/), 2nd edition, Pragmatic Bookshelf, 2018; see also M. Fowler: [Circuit Breaker](https://martinfowler.com/bliki/CircuitBreaker.html)

### Technologies Mentioned

- [React](https://react.dev/) and [Angular](https://angular.dev/) (UI components)
- [CoreDNS Plugins](https://coredns.io/plugins/)
