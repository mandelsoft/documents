# Service Terminology

A central element in any kind of service consumption and provisioning scenario is the _Service_,
which is typically composed of further entities with specialized
responsibilities. This requires a careful and precise differentiation of
all involved entities and of the terms used to denote them. A common terminology
is imperative to describe concepts, features, and processes and to
derive higher-level concepts and abstractions in a consistent manner.

All participants must agree on such a common terminology so that they understand
the same unambiguous intent in this area, and they must strictly avoid using
the same terms for other systems and different concepts.

Although the notion of a service is more general, this document focuses on the software domain.

## Service

The umbrella term _Service_ is used in a generic way to denote the overarching
entity that provides some functionality for a consumer. This entity is not necessarily active in a technical sense; it can also be a structural or organizational unit with its own users, state, and access point, such as a database schema on a database. It implements a
service API, or _Service Interface_, as a contract with its consumers and is accessible via an _Access Point_.
The kind of service interface is determined by the type of workload, for example:
* the SQL protocol as the point of entry into a database
* the web endpoint of a website or the API endpoint of an API service

An access point is the address identifying a service instance for its consumers, not necessarily a technical endpoint of its own. It typically combines shared technical parts with instance-specific ones: for a REST API, host and port plus a path context; for a database schema, the endpoint of the database plus the schema name; for a Kubernetes namespace, the API server of the cluster plus the namespace. It may also describe a whole network range.

<p align="center">
<img src="media/service.png" alt="Service" width="14%" />
</p>

The *Consumer* of a service might be any dedicated entity using this service, or the usage or consumption realm in which the service is used.

In this sense, service is a very generic term, and it should be avoided
in technical documents if the intended meaning is not determined by the context in which the term is used.
Its interpretation suffers from the ubiquitous type/instance dilemma, but in this case even further interpretations are possible:

- as a category grouping several types of services by a common feature (like personal care services)
- as a dedicated type or class of service on the type level (like the hairdresser as a kind of business)
- as a dedicated instance capable of serving particular requests (like a specific hair salon)
- as a particular usage (like a haircut)

To be able to distinguish explicitly between these interpretations, dedicated terms are required.

A *Service Request* is a single use of a service by one of its consumers. A typical service can satisfy many service requests. So a service does not describe a single request, but an entity capable of executing multiple requests, potentially keeping state.

An abstract _Service Type_ represents the meaning of the service. It describes the abstract functionality and acts as the type level. Additionally, it defines that a service interface and an access point will be required to finally consume a service (by issuing service requests).

A _Service Instance_ is a particular entity able to serve service requests for a specific service.

This uncovers another level required to talk about the service domain. The instance level is de facto part of two overlapping type/instance relations: every service instance is based on a dedicated implementation. Therefore, there is a further level in between:

A _Service Version_ is a particular implementation of a service type. As such, it can be seen as an instance of the service type (first type/instance relation). But it is not yet a usable service. It just acts as a blueprint that can be used to instantiate any number of final service instances. So, in a second type/instance relation, the version acts as the type, and the service instance is an instantiation of the version
(in software environments, on a concrete service runtime, for example a Kubernetes cluster).

The service type itself has no concrete form: it represents the meaning of the service and only occurs concretely in the form of its service versions.

In the above example, there may be a hairdresser chain with multiple branches. The management defines a dedicated salon layout and uniforms for the employees, used as a blueprint for the various branches. This is represented by the service version. Changing the uniform design means a new version, which is rolled out to the salons (the service instances) to reflect the new blueprint.

Service types can be grouped into service categories.

A _Service Category_ is an open set of service types: it is not described by its members, but by the common feature or role that determines its grouping, such as storing and querying data (database services). Like the service request, it is not part of the chain of type/instance relations: a service version implements exactly one service type, but a service type may belong to several categories.

These specialized terms should always be preferred to express a dedicated meaning
if the reading context does not make clear what is meant.

What does the initial general definition, used as a hybrid term, mean on these five levels?

| Level | Meaning of the general definition | Example |
|---|---|---|
| **Service Category** | Not a functionality itself, but a grouping of functionalities by a common feature or role. It does not define a service interface or access point, only the grouping property (for example, database services). | Personal care services, comprising hairdressers, beauty salons, and nail studios. |
| **Service Type** | The functionality as such, without anyone providing it yet. It only defines *that* there is a service interface and an access point, and can make at most qualitative statements about them (for example, a relational database accessed via SQL). | The hairdresser as a kind of business: what a haircut comprises and that customers come to a salon to order it. |
| **Service Version** | A concrete implementation of the functionality, implementing a particular service interface version (for example, a particular API or protocol version). It describes how an access point will be provided (for example, an https endpoint), but has none itself, because it is not yet instantiated. | The salon concept of the chain. |
| **Service Instance** | The concrete entity in the narrow sense. It is reachable via its own access point and serves the requests of its consumers, potentially keeping state. | A particular branch at a particular address. |
| **Service Request** | Not an entity providing the functionality, but a single use of it. A consumer invokes the functionality via the service interface at the access point of a service instance. | A particular haircut. |

The term service request does not play a major role in the rest of the document, and the plain term service is never used to denote a service request.
In many cases, the meaning of the term service is implied by the context in which it is used. Otherwise, the specialized terms are always used to denote the intended meaning explicitly.

Several service categories are introduced later in this document, such as multi-tenant services and runtime services. Service categories are not necessarily disjoint: a service type may belong to several of them; for example, a multi-tenant service is also a runtime service. The classification may even depend on the perspective (see [Runtime Services](#runtime-services)).

The levels apply to the members of a service category in the same way. They are not defined separately: terms such as *runtime service instance* or *multi-tenant service version* are to be read according to the general definitions above, and the plain category term (for example, *runtime service*) is again used as a hybrid term.

But these definitions reveal another type/instance dilemma: the usage of the term interface. Again, it is necessary to distinguish formally between interpretation levels:

## Service Interface

The term _Service Interface_ is again used either on the type level, to denote the fact that there will be an interface, or in a hybrid way. In the latter case, it denotes any possible interface type and version, or a particular interface determined by the context in which the term is used.

A _Service Interface Type_ is the abstract definition of an interface reflecting the meaning of the service type. It represents the type level.

A _Service Interface Instance_ is a concrete accessible interface of a service instance.

And again, there is the level overlap already found for the term service:

A _Service Interface Version_ is a particular specification of a service interface type. It acts as the instance level for the service interface type and as the type level for a service interface instance.

As for the service type, the service interface type itself has no concrete form: it represents the meaning of the interface and only occurs concretely in the form of service interface versions. Any concrete interface specification, such as an API definition, is therefore always a service interface version.

Correspondingly, the service interface can be interpreted on the four levels:

| Level | Meaning for the service interface | Example |
|---|---|---|
| **Service Interface Type** | The abstract definition of the interface reflecting the meaning of the service type. It only determines what can be requested, without a concrete specification (for example, SQL access to a relational database). | Customers have to enter a salon to request a haircut and describe the desired result. |
| **Service Interface Version** | A particular specification of the interface type, implemented by a service version (for example, a particular protocol or API version). It is not yet accessible. | The ordering procedure and price list defined by the salon concept. |
| **Service Interface Instance** | The concrete accessible interface of a service instance, reachable via its access point and possibly with instance-specific settings (for example, credentials or enabled extensions). | The reception desk of a particular branch with its opening hours. |
| **Service Request** | A single use of a service interface instance: the invocation of an operation with concrete parameters (for example, a particular SQL statement). | The order "short, washed and dried" at the reception desk of a particular salon. |

In practice, the plain term service is often also used to denote the service interface alone, for example in *web service* or *calling a service*. Here, the term does not refer to the service as a whole, but only to a part of it: the service is identified with its interface. Accordingly, it has to be read on the levels of the service interface, so it may denote, for example, an API specification (service interface version) or a concrete endpoint (service interface instance). In this document, the plain term service is never used in this sense; the service interface is always named explicitly.

## Service Runtime

To run a service instance, an appropriate service runtime (instance) is required.
The hair salon is operated in a building with different rooms for different purposes: a main entrance and customer room, a storage room, and an office and staff rooms.

A service instance runs on a _Service Runtime Instance_, or
_Service Runtime_ for short (for example, Kubernetes in the software realm, or the premises rented within a building for the hair salon).

<p align="center">
<img src="media/service-runtime.png" alt="Service Runtime" width="17%" />
</p>

In the software realm, a service instance is typically deployed on a service runtime such as Kubernetes. In this case, a service version is typically not implemented by a single component, but by several autonomous, deployable software components, for example an application and a database. In terms of [System-Architecture vs Software-Architecture Revisited](../swarch/english/README.md#splitting-the-concept-of-system-architecture), a service version corresponds to such a software system described by an abstract system architecture, and a service instance to an instance of this system on the service runtime, as described by its deployment model.

Service runtimes can also be more specific, as shown in the section [Multi-Tenant Service](#multi-tenant-service).

## Managed and Unmanaged Services

Depending on how a service instance is operated for its consumer, it is possible to distinguish a _Managed Service_ from an _Unmanaged
Service_.

The term _Unmanaged Service Instance_ describes a service instance managed and operated directly by its consumer. The short term _Unmanaged Service_ can be used instead, because its interpretation is always fixed.

In the running example, this could mean that a large company wants to offer a hairdresser service for its employees. Therefore, it runs a local salon in its office building with hairdressers it employs itself.

The alternative to an unmanaged service is a managed service. A _Managed Service Instance_ is not operated directly by its consumer, but by an operating entity in between, which manages the service instance on behalf of the consumer. Typically, this is a foreign, external entity, so that the responsibility lies outside the domain of the consumer. But this is not essential: what makes a service instance managed is the operating entity in between, not who runs it.

In the hairdresser example, this could be a salon located in the office building but operated by an external company. Or it could be a special contract enabling the employees to get haircuts in an external salon, which is shared with other customers, but under special conditions, granted by a company customer card that acts as the employees' own access to the salon. This is a typical scenario for a _Multi-Tenant Service_.

A salon run for the employees by the company's own facility management department would also be a managed service, although it is operated within the company.

## Multi-Tenant Service

A multi-tenant service is typically seen as a special case of a service with an additional tenant isolation. Accordingly, it is implemented by service instances with tenants.

<p align="center">
<img src="media/multi-tenant-traditional.png" alt="Multi-Tenant Service (traditional view)" width="69%" />
</p>

This interpretation is quite difficult because it does not really distinguish between the service instance implementing the tenant isolation and the tenants themselves. 

The terminology introduced here allows a more appropriate modeling of tenancy that does not require a special case. The picture above can be interpreted differently by simply cascading the basic service pattern introduced here. This distinguishes between two service types:
- the service offering the tenants and their lifecycle (as its functionality), and
- the functionality of a tenant as a separate service instance of the originally intended (payload) service.

A _Multi-Tenant Service_ is a service able to offer tenants as its service functionality. Its service instances act as service runtimes for the instances of the payload service and run on their own service runtimes. In common usage, the term tenant denotes both the renting party (a group of users or an organization) and its counterpart in the system. In this document, it always denotes the latter, as a service instance of the payload service; the renting party is its consumer.

In contrast to a service runtime such as Kubernetes, such a service instance is specific to the payload service. This formally binds the service version of the payload service to the version of the multi-tenant service, which must be capable of supporting it. A multi-tenant service might be capable of supporting multiple versions of the payload service, but it always features its own versioning.

<p align="center">
<img src="media/multi-tenant.png" alt="Multi-Tenant Service as cascaded service runtime" width="69%" />
</p>

The distinction between both service types will be extremely relevant later. In practical implementations of multi-tenant services, this is often hidden behind a single shared technical endpoint with separate operations for both tasks. That is why the term service is often, or even mostly, used for the combination of both effective services. This further complicates the typical interpretation of the term service and makes it nearly impossible to talk precisely about the involved elements.

## Runtime Services

A service runtime (instance) can again be seen as an instance of another service type. This allows generalizing the multi-tenant case and cascading the complete service model.

A _Runtime Service_ is a service whose instances are used as service runtimes for instances of other services. The service instances of a multi-tenant service are therefore runtime service instances for the payload service.

> [!NOTE]
> The definitions of multi-tenant service and runtime service above illustrate how difficult it is to interpret the hybrid usage of the term service correctly. A first version read:
> - "A _Multi-Tenant Service_ … acts as service runtime for the actual service and runs on its own service runtime."
> - "A _Runtime Service_ is a service used as runtime for other kinds of service instances."
>
> Read as hybrid usage, this is not wrong: the context suggests the instance level, because only a service instance can act as a runtime. Nevertheless, the reader has to resolve the level, and the second definition even mixes the service and its instances in a single sentence. In running text, this is acceptable. A definition, however, is exactly the context from which later hybrid usages are resolved, so it should name the level explicitly.

A runtime service instance plays a double role: it is a service instance on its own service runtime and, at the same time, the service runtime of the service instances it hosts (in the multi-tenant case, as tenants).
In terms of the basic model, a hosted service instance is a consumer of its runtime service instance, which offers the service interface used to run it.

Not every runtime service instance is as specific to the service instances it hosts as in the multi-tenant case. A Kubernetes cluster, for example, is a runtime service instance on an IaaS layer, but it can host instances of arbitrary services. Therefore, two flavors of service runtimes have to be distinguished:
- A _Bound Service Runtime_ is a service runtime whose versions are bound to the versions of the hosted service instances. It may be capable of hosting a single service version, but also multiple service versions or even versions of a determined set of different services. Examples are the instances of a multi-tenant service as service runtimes for the payload service, or a database as service runtime for database schemas seen as service instances.
- An _Unbound Service Runtime_ is a general-purpose service runtime, able to run arbitrary code and therefore usable as service runtime for instances of any service type (provided that their service versions are deployable on it). Examples are IaaS environments, a Kubernetes cluster, or even a Java VM.

The service runtime of the basic model (see [Service Runtime](#service-runtime)) is typically an unbound service runtime; the correspondence to software systems described there applies to this case.

The classification depends on the perspective and use case. A Kubernetes cluster is an unbound service runtime for arbitrary workloads. But a Kubernetes namespace can also be seen as a service runtime of its own. Then the namespace is an unbound service runtime, and the cluster is a bound service runtime for namespaces, whose versions are tied to its own.

Service runtimes are themselves regular service instances (of runtime services). As such, they may again be composed of multiple
components, potentially distributed over multiple lower-level runtimes. 

<p align="center">
<img src="media/runtime.png" alt="Service runtime composed of components on lower-level runtimes" width="84%" />
</p>

This finally leads to an arbitrary nesting. The service runtime might be some IaaS environment, a Kubernetes cluster, a host, or even a distributed set of processes. In practice, only those levels are modeled that are relevant for the considered use case.

<p align="center">
<img src="media/cascaded-runtimes.png" alt="Cascaded service runtimes" width="52%" />
</p>

The nesting works in both directions. A bound service runtime on an unbound one, for example a particular multi-tenant runtime running on a Java VM, can be seen as a single bound service runtime. Conversely, an unbound service runtime on a bound one, for example a namespace in a Kubernetes cluster, can be seen as a single unbound service runtime. In both cases, the combination takes on the flavor of the upper service runtime, the one directly hosting the service instances. Whether such a combination is treated as a single service runtime or as a cascade of two is again a matter of perspective.

Following the path via a multi-tenant service for service provisioning paves the way to a more general view of service provisioning.

## Managed Service Providers

The traditional way of using services in a local IT scenario was to host the required service instances on one's own local hardware (like the company-run hairdresser salon).

This way, for example, a database was deployed and operated locally to serve a web shop that was also deployed and operated locally.

The complete responsibility then lies with the consumer. The provider of the required software only provides the software artifacts and installation and update tools, which are used by every customer separately. This is the well-known on-premise scenario, which is still widely adopted.

But with the advent of cloud scenarios, this changed completely. First, infrastructure providers offered virtual hardware maintained by the cloud provider, which was then rented by customers to deploy their own software in the traditional on-premise manner: by buying software from software providers and installing it on this external hardware.

But the development did not stop there. Specialized providers, and even the infrastructure providers themselves, offered higher-level software for rent. Applications or even complete scenarios are operated by these providers and can be ordered on demand by customers.

Although a typical multi-tenant service can be seen as a step in this direction, it is not enough, because it offers only limited scaling. And this makes the distinction between the ordering interface and the intended service interface more obvious and relevant. Even if multiple multi-tenant service (runtime) instances are used, this must be hidden from the customers. They should be able to use a uniform ordering interface, independently of the internal implementation of the offered service instances. This clearly requires a strict separation of the management interface from the payload instances.

This can be reflected by an additional set of terms.

A managed service (instance) is provided by a _Managed Service Provider_
(MSP), or _Service Provider_ for short, on behalf of a consumer, to be consumed by
this consumer. It takes the role of the operating entity in between, which manages the service instance on behalf of the consumer (see [Managed and Unmanaged Services](#managed-and-unmanaged-services)). Here, a service provider denotes the (typically automated) entity that fulfills this task, wherever it is located organizationally, and not a company in the market sense of an external IT outsourcing provider.
An unmanaged service (instance) is managed directly by its consumer without a service provider. The pair unmanaged/managed therefore refers to the property
of a service of being managed directly or via a service provider, regardless of who runs the service provider. This also explains the prefix *unmanaged* introduced earlier: it must be understood in this context as not managed by a service provider, i.e., self-managed from the consumer's point of view (not, as often in vendor terminology, merely not managed by a particular vendor).

<p align="center">
<img src="media/managed.png" alt="Managed and Unmanaged Services" width="72%" />
</p>

The management of a service might have different *Management Qualities*;
for example, a service provider may support the runtime lifecycle of a service,
but no backup or recovery.

To provide a service for a consumer, a service provider uses a _Service
Management_ (application). It is responsible for offering an interface to manage the
lifecycle of a managed service (creation, update, deletion, backup, recovery)
and for managing the service instances provided for consumers.

Each of these service instances implements the consumption API or contract (as its service interface instance)
and represents the service provided for a dedicated consumer, with its own configuration and access point.

<p align="center">
<img src="media/provider.png" alt="Managed Service Provider" width="53%" />
</p>

In terms of the generic term service, the service management is again a service, which offers an interface to manage the services provided by the service provider.
This interface is also the interface of the service provider. Because of this recursive nature of the terminology, it is important to stay on the same level when combining these terms.

There might be multiple service providers providing managed services that implement the same interface. In this case, instances provided by any of these providers may be used to meet contract constraints for service orchestration.

The service instances are managed by the service management. It therefore decomposes into two functional parts to clearly support multiple service runtime instances:

- The _Service Provisioner_ is responsible for the lifecycle of service instances on a dedicated set of service runtimes (instances), typically for a single one. If the service runtime is unbound, the provisioner can also run on it.
  It _provisions_ service instances into service runtimes.
- The _Service Coordinator_ is responsible for maintaining one or more service provisioners (and potentially their service runtimes) and their lifecycle, for deciding on the distribution of service instances over service runtimes based on requirements provided by the consumer when requesting a service instance (for example, privacy scenario or region).

<p align="center">
<img src="media/coordinator.png" alt="Decomposing the Service Management" width="96%" />
</p>

If the managed service is capable of hosting multiple tenants,
it should be seen as a runtime service for the payload service according to the [multi-tenancy modeling](#multi-tenant-service) and the provider pattern is cascaded accordingly.

A service runtime instance provider manages those multi-tenant-capable runtime instances, again as service instances, on their service runtimes (for example a Kubernetes cluster) with its own coordinator and provisioners.
A second level uses these runtime instances (as managed services) to schedule and operate the finally intended (payload) service instances, with its own coordinator and one provisioner per runtime instance.

The pattern can be applied further down in the same way. If the service runtime instance provider has to scale, it can use a Kubernetes cluster provider to request more Kubernetes clusters, managed by their own provisioners, to provide more runtime instances, which are then available to the upper service provisioner for the consumer-facing service instances.

<p align="center">
<img src="media/cascading.png" alt="Cascading Service Providers" width="90%" />
</p>

## Publishing and Provisioning of Services

As has been shown, multiple service providers typically work together to provide higher-level services or even complete service orchestrations.
Basically, this can again be seen as a service provider: a service provider capable of providing more than one service type by aggregating the features of multiple lower-level service providers. This leads to the idea of a marketplace.

The _Service Marketplace_ is basically a generic service provider, capable of managing and orchestrating service instances of any service type by delegating the lifecycle to specialized, connected managed service providers.

For this purpose, it maintains _Business Contexts_ as realms of interconnected data
distributed over multiple services, which form a common scope for security, privacy, and data integrity. In contrast to a bounded context in domain-driven design, which delimits the validity of a model, a business context delimits a realm of data and its protection. A
business context may offer services to other business contexts by explicitly
exposing the service interfaces of dedicated service instances for inter-context orchestration. This kind of
orchestration is managed by dedicated marketplace services according to the
respective use cases.

To fulfill its task, a marketplace needs access to managed service providers.
Announcing a service provider to a marketplace is called _publishing_ the service
provider into the marketplace. Publishing may be _public_, if any consumer
may request service instances from the service provider. It is _private_ if it is valid only for a dedicated account.
In this case, only consumers authorized by this account are allowed to request service instances from such a service provider.
Here, public and private refer to the visibility of a service provider in the marketplace, not to the public and private cloud deployment models.

The cascading relation among managed service providers might be a direct wiring, or it can be handled via the marketplace.
Dedicated service runtime instances might also be _published_ to the
marketplace (as existing service instances not managed by the marketplace, for example operated by their publisher itself or by another service provider),
or they are requested via the marketplace. Once published, an instance can be used for service (instance) orchestration, like managed services requested by the marketplace.

## General

According to this terminology, a service provider is a service published to the marketplace and used to request managed service instances of a dedicated type on behalf of a marketplace principal, to be used as orchestration elements. The lifecycle of the service provider itself is typically handled outside the marketplace, for example by an external lifecycle management tool, which makes it an unmanaged service. But it might also be managed by a meta service provider, which may itself be offered via the marketplace (see [Remarks on Lifecycle Management](#remarks-on-lifecycle-management)).

A _Business Application_ is basically a service, potentially offering only an
interactive user interface. It can be handled like any other service with respect
to lifecycle management and orchestration.

A _Business Scenario_ is a dedicated orchestration of service instances inside a
business context (internal) or of exposed services of different business
contexts (external).

A marketplace can therefore be used to compose services from any connected service provider to offer complete business scenarios, by specialized service providers that fall back on other service providers to implement their own (logical) service instances (the scenarios).

## Remarks on Lifecycle Management

The tasks of the components of a service provider described by the terminology
above have significant consequences for their lifecycle management.

The task of the service management is to control the complete lifecycle of the
service provisioners, and the provisioners' task is to handle the lifecycle of
the service instances on their service runtimes. Even for a fixed set of provisioners, the
number of service instances is by definition dynamic. Therefore, we have to
distinguish between service-external and service-internal lifecycle management.
_Internal Lifecycle Management_ is done completely by the service management
(or the provisioners). The lifecycle of the provisioners may be coupled to the
lifecycle of the service coordinator. But in a dynamic, self-managed cloud
environment, it seems highly recommended to handle this lifecycle dynamically
by the service management itself, too. Internal lifecycle management
might be highly specific to the particular service provider. Therefore,
it is typically implemented by the service provider itself, possibly using
standardized tools or **dynamically** managed continuous deployment pipelines.

<p align="center">
<img src="media/external-internal-ALM.png" alt="External and Internal Lifecycle Management" width="100%" />
</p>

Service provisioners and coordinators are typically applications again. The
lifecycle of the coordinator is always handled _externally_ in relation to the
service provider. Therefore, it is called _External Lifecycle Management_. At
least for initial services, this is done by an external lifecycle management
tool. Alternatively, there may be _Meta Service Providers_ capable of
handling the lifecycle of service providers.

> [!NOTE]
> According to the terminology described here, such initial service
> providers are unmanaged services (or, more precisely, _Unmanaged Service
> Providers_). Therefore, they must be managed explicitly.

For the initial external lifecycle management, a tool or application outside the
marketplace is required. External lifecycle management is NOT service-specific
and can therefore be standardized.

It must be capable of handling the initial installation and the update of
(unmanaged) service providers. But it must also be capable of instrumenting the
deployed applications with the information necessary to handle the internal
lifecycle management. For container-based applications, this explicitly means
that it must pass all image references to the installed applications, adapted to the
actual installation environment.

The whole purpose of the marketplace is to manage service orchestration.
Service instances of various service types might be involved here. Therefore, managing
the update of services in such an orchestration might in general require obeying
various constraints, like versions and agreed maintenance windows. If these
constraints are formalized and the involved service instances are uniformly
described and managed by uniformly accessible *Digital Twins*, these tasks can be fulfilled by a standardized _Mesh
Lifecycle Management_ that coordinates the time and order of service update
requests. The term mesh refers to the network of orchestrated service instances, not to a service mesh handling the traffic among them.

Here, the *Digital Twin* is a declarative representation of a service instance. Its core is the intended target state, which is used by the service provisioner
to decide which management actions should be executed for the service instance on an assigned service runtime. Like a Kubernetes resource with its status, it may additionally reflect the observed actual state.

<p align="center">
<img src="media/mesh-LM.png" alt="Mesh Lifecycle Management" width="100%" />
</p>

Last but not least, there is a fourth kind of lifecycle management. There can be
similar service orchestrations in multiple business contexts that are used to
describe various maturity stages of a customer landscape, for example **dev**,
**qual**, and **prod**. This could mean that dynamic content in the form of
development objects is deployed into components of such a network, or that the complete orchestration is the object of development.
Therefore, a *Business Context Lifecycle Management* is required that handles
the transport of content or orchestration changes among similar business
contexts.

This could again be very specific to the involved services. Therefore, dedicated implementations are required, but the coordination should be done centrally in the marketplace.

## Relation to Existing Work

Each aspect of this terminology has counterparts in existing standards and literature, but only within models that stop at their own boundaries:

- [TOSCA](https://docs.oasis-open.org/tosca/TOSCA-Simple-Profile-YAML/v1.3/os/TOSCA-Simple-Profile-YAML-v1.3-os.html) distinguishes node types, templates, and instances and models hosting chains (`HostedOn`), but has no notion of managed services, service providers, or marketplaces.
- The [Open Service Broker API](https://github.com/openservicebrokerapi/servicebroker/blob/master/spec.md) covers service offerings and plans, service instances, and bindings together with brokers and a platform marketplace, but does not model service runtimes, their cascading, or interface levels.
- The service ontology UFO-S ([Nardi et al., 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)) treats the term service as a systematic polysemy to be resolved from the context, but along the phases offer, agreement, and delivery rather than the technical levels used here.
- [ITU-T Y.3500 | ISO/IEC 17788](https://www.itu.int/rec/T-REC-Y.3500-201408-I/en) and the [NIST Cloud Computing Reference Architecture](https://www.nist.gov/publications/nist-cloud-computing-reference-architecture) define roles such as provider, customer, and broker, and service categories, but no type, version, and instance levels and no hosting relation.
- [WSDL 2.0](https://www.w3.org/TR/wsdl20/) and the [W3C Web Services Architecture](https://www.w3.org/TR/ws-arch/) separate interface, binding, and endpoint, but do not go beyond the interface.

None of these combines the levels of the term service, the service runtime as a service instance with arbitrary cascading, multi-tenancy as a special case of it, managed and unmanaged services defined by an operating entity in between, and the recursive provider and marketplace structure up to lifecycle management into one consistent model. The transitions between these aspects, for example that the instance of a multi-tenant service is at the same time a service runtime, a service instance, and a managed service, are the actual contribution of this terminology.

## Glossary

The terms are listed in alphabetical order. The interpretation levels (type, version, instance) apply to the service types of all service categories as well (see [Service](#service)).

| Term | Meaning | Section |
|---|---|---|
| Access Point | The address identifying a service instance for its consumers, possibly combining a shared technical endpoint with instance-specific parts (for example, a path context or schema name); it may also describe a whole network range. | [Service](#service) |
| Bound Service Runtime | A service runtime whose versions are bound to the versions of the service instances it hosts, for example the instance of a multi-tenant service for its payload service, or a database for database schemas. | [Runtime Services](#runtime-services) |
| Business Application | A service, potentially offering only an interactive user interface, handled like any other service with respect to lifecycle management and orchestration. | [General](#general) |
| Business Context | A realm of interconnected data distributed over multiple services, maintained by a service marketplace, forming a common scope for security, privacy, and data integrity. | [Publishing and Provisioning of Services](#publishing-and-provisioning-of-services) |
| Business Context Lifecycle Management | The transport of content or orchestration changes among similar business contexts, for example among dev, qual, and prod landscapes. | [Remarks on Lifecycle Management](#remarks-on-lifecycle-management) |
| Business Scenario | A dedicated orchestration of service instances inside a business context, or of exposed services of different business contexts. | [General](#general) |
| Consumer | Any entity using a service, or the usage or consumption realm in which it is used. | [Service](#service) |
| Digital Twin | A declarative representation of a service instance, essentially its intended target state used by the service provisioner to decide on management actions, possibly complemented by its observed actual state. | [Remarks on Lifecycle Management](#remarks-on-lifecycle-management) |
| External Lifecycle Management | The lifecycle management of a service provider (its coordinator) from outside the provider; not service-specific and therefore standardizable. | [Remarks on Lifecycle Management](#remarks-on-lifecycle-management) |
| Internal Lifecycle Management | The lifecycle management of service instances (and provisioners) performed by the service management itself; typically specific to the service provider. | [Remarks on Lifecycle Management](#remarks-on-lifecycle-management) |
| Managed Service (Instance) | A service instance that is not operated directly by its consumer, but by a managed service provider on behalf of the consumer, regardless of who runs the provider. | [Managed and Unmanaged Services](#managed-and-unmanaged-services) |
| Managed Service Provider (MSP), Service Provider | The (typically automated) entity providing and managing managed service instances on behalf of consumers, wherever it is located organizationally; not a company in the market sense of an IT outsourcing provider. | [Managed Service Providers](#managed-service-providers) |
| Management Qualities | The extent to which a service provider manages a service, for example runtime lifecycle, backup, or recovery. | [Managed Service Providers](#managed-service-providers) |
| Mesh Lifecycle Management | A standardized coordination of the time and order of update requests for the service instances of an orchestration, based on formalized constraints and digital twins. | [Remarks on Lifecycle Management](#remarks-on-lifecycle-management) |
| Meta Service Provider | A service provider capable of handling the lifecycle of service providers. | [Remarks on Lifecycle Management](#remarks-on-lifecycle-management) |
| Multi-Tenant Service | A category of services offering tenants as their functionality. Its service instances act as (bound) service runtimes for the instances of the payload service. | [Multi-Tenant Service](#multi-tenant-service) |
| Payload Service | The originally intended service whose instances are hosted by a runtime service instance, in the multi-tenant case as tenants. | [Multi-Tenant Service](#multi-tenant-service) |
| Publishing (public, private) | Announcing a service provider, or a service runtime instance, to a service marketplace; public if any consumer may request service instances, private if only consumers authorized by a dedicated account may. | [Publishing and Provisioning of Services](#publishing-and-provisioning-of-services) |
| Runtime Service | A category of services whose instances are used as service runtimes for instances of other services. | [Runtime Services](#runtime-services) |
| Service | Umbrella term for the entity providing some functionality for a consumer; used as a hybrid term whose level (category, type, version, instance) has to be resolved from the context. | [Service](#service) |
| Service Category | An open set of service types defined by a common feature or role, such as database services, multi-tenant services, or runtime services; above the service type, but not part of the chain of type, version, and instance. Categories may overlap, and the classification may depend on the perspective. | [Service](#service) |
| Service Coordinator | The part of a service management that maintains the service provisioners and decides on the distribution of service instances over service runtimes. | [Managed Service Providers](#managed-service-providers) |
| Service Instance | A particular entity, reachable via its own access point, serving the requests of its consumers; an instantiation of a service version on a service runtime. | [Service](#service) |
| Service Interface (Type, Version, Instance) | The contract between a service and its consumers: the abstract interface definition (type), which only occurs concretely as a particular specification implemented by a service version (version), and the concrete accessible interface of a service instance (instance). | [Service Interface](#service-interface) |
| Service Management | The application of a service provider offering the interface to manage the lifecycle of managed service instances; itself a service, decomposed into service coordinator and service provisioners. | [Managed Service Providers](#managed-service-providers) |
| Service Marketplace | A generic service provider managing and orchestrating service instances of any service type by delegating their lifecycle to connected managed service providers. | [Publishing and Provisioning of Services](#publishing-and-provisioning-of-services) |
| Service Provisioner | The part of a service management that provisions service instances into a dedicated set of service runtime instances, typically a single one. | [Managed Service Providers](#managed-service-providers) |
| Service Request | A single use of a service instance by one of its consumers. | [Service](#service) |
| Service Runtime (Instance) | The entity a service instance runs on, for example a Kubernetes cluster; itself a service instance of a runtime service. | [Service Runtime](#service-runtime) |
| Service Type | The abstract functionality of a service (type level); it only occurs concretely in the form of its service versions. | [Service](#service) |
| Service Version | A particular implementation of a service type, acting as a blueprint for any number of service instances. | [Service](#service) |
| Tenant | A service instance of a payload service hosted by an instance of a multi-tenant service; not the renting party itself, which is its consumer. | [Multi-Tenant Service](#multi-tenant-service) |
| Unbound Service Runtime | A general-purpose service runtime able to run arbitrary code, for example an IaaS environment, a Kubernetes cluster, or a Java VM. | [Runtime Services](#runtime-services) |
| Unmanaged Service (Instance) | A service instance managed and operated directly by its consumer, without a service provider (self-managed). | [Managed and Unmanaged Services](#managed-and-unmanaged-services) |
| Unmanaged Service Provider | A service provider that is itself an unmanaged service, for example an initial service provider, and must therefore be managed explicitly by external lifecycle management. | [Remarks on Lifecycle Management](#remarks-on-lifecycle-management) |
