# The Concept of a Component

The original German version can be found [here](../german/component.md). This English version was translated with the help of Anthropic Claude.

## Abstract

In software development, the term component is hopelessly overloaded. It is used for modules, building blocks, subsystems, or entire systems, and in the process it silently shifts between type and instance. This article shows that the common labels do not denote fundamentally different concepts; they merely describe the granularity at which a component is viewed. What all levels have in common is the definition of a component as a narrowly defined unit of functionality.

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

   A component is a self-contained system element with a clear, contractually guaranteed interface (interface/contract) that encapsulates specific responsibilities.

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

Depending on how far you zoom out, a complex subsystem suddenly becomes a simple component again, and when you zoom in, a supposed "component" turns into an entire subsystem with its own internal structure.

Moreover, all levels ultimately reflect the basic meaning of a component. Reserving the term for a single level is therefore a matter of practicality rather than of intrinsic properties.

So what makes something a component? And how is it structured?

## Properties of Components

### General

To approach the concept of a component, we start with the original meaning of the word: part of a whole.
As such, the term takes on a specific meaning within a larger context. In a technical setting, this means a particular piece of functionality. In the physical world, however, a part of a whole usually refers to a concrete object. The term thus runs into the unavoidable dilemma of type (or class) versus instance. It can describe a purely abstract functionality without referring to a particular implementation, or a particular implementation used in an overall system. The Go module system illustrates this: modules are versioned structural units, but any use always references a concrete version of a module. The level of interpretation thus depends implicitly on the context, which may or may not be unambiguous. Hybrid usage is also common, in which the type is used to refer to a particular instance.

Naming the level of interpretation unambiguously becomes even harder when a type is used to characterize or classify a component. UML component diagrams, for example, distinguish between «subsystem», «service», «executable», and «library». A generator can then use this information to produce different implementations. This makes it extremely difficult to put the intended meaning precisely into words.

Since this additional meaning, the component type, essentially relates to specific component models and is merely an attribute, we can set it aside when considering components in general.

To sum up: we need to distinguish between the type level and the instance level. To keep the definition as independent of this distinction as possible, we choose one that holds at both levels wherever possible.

> A **component** represents a unit of functionality that is as narrowly defined as possible.

It describes, contains, or implements such functionality. At the type level, this always means the general role or abstract functionality that the component takes on, or can take on, in an overall system. Interpreted as an instance, it always describes a version of the component.


> A **component version** describes a particular implementation of the functionality represented by the component, together with its external interfaces: both the provided interface and the required interface.

The abstract functionality described by the component (type) allows at most qualitative statements about the interface. A concrete interface description is only possible for a particular version, since both the external view and the requirements may differ from version to version. This is the core idea behind *semantic versioning*. It follows that the concrete (or technical) dependencies, too, belong to the version alone.

A component version thus describes a concrete instance of a component. This allows us to name the different meanings of the term unambiguously:
- *Component type*: The classification of a component in a given classification scheme. This is a type attribute, not the interpretation at the type level; the term is therefore unsuitable for denoting the latter.
- *Component* (type level): An identity that represents a particular piece of abstract functionality.
- *Component version* (instance level): A particular implemented version of the functionality represented by the component, carrying interface and dependency definitions.

The instance level must always be understood relative to the environment under consideration: in the component model, the component version is the instance of a component. For an execution environment, however, it is itself a type again, one that is only instantiated at deployment.

These definitions are independent of the architectural level under consideration. The conventional terms system, component, and module are thus specialized terms for the granularity at which the component is viewed in relation to an overall system. At every level, the definition should be kept in mind: narrowly defined functionality. This always applies only to the level under consideration. Components at the same level should be set apart from one another by a clear focus, reflecting that the functionality they contain is more closely related internally than it is to other components. The finer the granularity, the narrower the focus: the interface of a component becomes more specific, while its reusability becomes more general. Moving upward, the opposite holds: larger components offer more comprehensive functionality but are more tightly bound to a particular context of use. Much as with type compatibility in programming languages, the interface thus behaves covariantly, becoming finer with the granularity, while reusability behaves contravariantly, becoming more general in the opposite direction.

These are, at the same time, the general rules of componentization (how do I divide something into parts?), and they apply at every level.

### The Component as a Container

Let us now take a closer look at software development.
Besides the abstract concept of a component, there are also purely technical component models at the code level. OSGi is one example. It describes *bundles* as dynamically loadable components (modules) in a Java VM environment. A bundle groups a set of classes and declares dependencies (with version ranges), so it essentially corresponds to a module. As such, it has a name, that is, the name of the component (as a type), and a version (it contains implementations and is thus a component interpreted as an instance). The dependency model operates at the package level, with API versions that are independent of the bundle versions. From this point of view, the bundle is more of a component version, and the packages take on the role of modules. Depending on the perspective, a bundle can thus be classified either as a module or as a component version, which is yet another example of the ambiguity of the term.

What matters here, however, is not an unambiguous classification of terms (based on the original definitions), but a further property of a component. In OSGi, a bundle has a life cycle managed by the surrounding infrastructure: it can be installed, resolved, started, stopped, and uninstalled again. In other words, the concept of a component forms a frame with an interface of its own. This interface is the same for all components; it is defined by their embedding in an infrastructure and is completely decoupled from the functional role of the component.

This is an essential property of technical components. Components (or, more precisely, component versions) can be handled in ways that have nothing to do with the functionality they represent or implement. This handling is described by an interface that is defined not by the individual component but by the component model; every component (as a type/class) carries it for all of its versions. This also gives us a name for this shared role: component. Each instance (that is, each component version) offers this interface to its management environment. This environment represents the infrastructure defined by a specific component model.

For OSGi (as a runtime model), this is the OSGi runtime, which is able to manage and control the life cycle of a bundle. A component model, however, need not be limited to a runtime model. It can also be, for example, a pure description model for software artifacts, such as OCM (Open Component Model). Here, too, the model describes components and component versions (in principle at any level of granularity, since component versions can contain other component versions – technically as an aggregation via references, not as dependencies), but not with the intention of executing them. Instead, the goal is to describe groups of technical artifacts (e.g., to stay with the example, OSGi bundles, or container images, executables, installers, documentation) that are closely related in the sense of the component definition, and to be able to exchange (transport) them technically between different environments.

> A **component model** is a framework whose elements are components and component versions. It governs the handling of component versions at a level outside the functionality represented by the components.

The component model thus defines how the content of a component version is to be interpreted, independently of the functionality described by the component, and how versions can be handled.

> A component in a component model serves as the class of all its component versions and describes the ways in which they can be handled. A component version serves as a **container** for an implementation of the functionality described by the component, with an interface of its own that is defined solely by the component model.

A component (within a component model) thus represents not only particular functionality that can be executed after deployment, but also an interface describing how a user can manage component versions. Executing the component's functionality need not be the focus, or even necessary at all.

These definitions now allow a clear separation between functionality and the way it is handled. Properties that are often attributed to particular notions of components, such as
- that they can be delivered separately, or
- that they can be replaced separately at runtime,

are properties of the component model rather than of the component as an element describing functionality. A component version may, however, have to meet certain prerequisites to enable such properties. These are typically already covered by the definition of the version concept, which includes, for example, a specification of the interface. Using semantic versioning at this point makes it possible to at least formally promise compatibility when a version is replaced. Replaceability in principle thus already follows from the definition of component and component version; whether and how a replacement can actually take place, for example at runtime, is governed by the component model.

Likewise, what using a component (or its functionality) looks like technically depends on the surrounding component model, not on the concept of a component itself.
One example is the description of compile-time dependencies via module locations and versions in Go, which the compiler environment maps onto network or file system addresses and access protocols (e.g., HTTP(S)).

Other properties, such as reusability, are already rooted in the definition. They are not mandatory, however, since a component can be so specific that it can only be used in a particular system context. That does not make it any less of a component.

It turns out that this applies not only to software components, but also to hardware components, and thus to the technical side of computer science as well. Modules or subsystems, such as entire computers, must not only be wired up via their interfaces, but also procured through logistics processes and fitted into technical environments such as racks or particular topologies. In a sense, such environments are comparable to the component model described above.

## Conclusion

The concept of a component is hard to pin down not because it is vague, but because it is so general. "Part of a whole" applies at every level: to the package as well as to the module, the component in the narrower sense, the subsystem, and ultimately even to the system as part of a larger environment. The conventional labels are therefore not fundamentally different concepts, but names for the granularity at which a component is currently being viewed. Depending on the zoom level, one turns into the other.

What connects all levels is the definition of a component as a narrowly defined unit of functionality. It also gives rise to the rules of componentization: every component sets itself apart from its neighbors at the same level through a clear focus.

The real difficulty lies in the level of interpretation. Without context, it remains open whether "component" refers to a classification, an abstract functionality, or a concrete implementation. Distinguishing between component and component version makes these levels nameable; the component type, by contrast, merely denotes a classification attribute, not a level of interpretation of its own. The instance level is always relative to the environment under consideration: the component version, an instance in the component model, is again a type for the execution environment, one that is only instantiated at deployment.

Finally, the component model separates the functionality of a component from the way it is handled. The component version becomes a container with an interface of its own, defined by the model. Properties such as separate delivery, replaceability at runtime, or transport between environments thus belong to the component model, not to the component itself. This applies to software bundles and artifact descriptions such as OCM just as much as to hardware that is procured, installed, and fitted into a topology. The two views should therefore not be mixed: the component, as the encapsulation of a focused functionality, determines *what* belongs together; the component model, with its versions as containers, governs *how* it is handled. Anyone who shapes a component solely around what can be delivered or replaced together blurs this distinction.

Whenever we talk about components, we should therefore always say at which level, in which interpretation, and within which component model. Only then does an overloaded term become a precise tool.

## References

### Component Models and Specifications

- OSGi Alliance / Eclipse Foundation: [OSGi Specifications](https://docs.osgi.org/specification/) (bundles, life cycle, package dependencies)
- [Open Component Model (OCM)](https://ocm.software/) and [OCM specification](https://github.com/open-component-model/ocm-spec)
- [Go Modules Reference](https://go.dev/ref/mod)
- OMG: [Unified Modeling Language (UML)](https://www.omg.org/spec/UML/) (component diagrams, stereotypes)
- T. Preston-Werner: [Semantic Versioning](https://semver.org/)

### Architecture and Type Systems

- A. Cockburn: [Hexagonal Architecture (Ports & Adapters)](https://alistair.cockburn.us/hexagonal-architecture/)
- B. Liskov, J. Wing: *A Behavioral Notion of Subtyping*, ACM Transactions on Programming Languages and Systems 16(6), 1994, [DOI 10.1145/197320.197383](https://doi.org/10.1145/197320.197383) (covariance and contravariance in type compatibility)

### Technologies Mentioned

- [React](https://react.dev/) and [Angular](https://angular.dev/) (UI components)
- [CoreDNS Plugins](https://coredns.io/plugins/)
