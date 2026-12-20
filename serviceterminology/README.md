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
active entity that provides some functionality for a consumer. It implements a
service API, or _Service Interface_, as a contract with its consumers and is accessible via an _Access Point_.
The kind of service interface is determined by the type of workload, for example:
* the SQL protocol as the point of entry into a database
* the web service endpoint of a website or an API service

An access point may also describe a whole network range.

<p align="center">
<img src="media/service.png" alt="Service" width="15%" />
</p>

The *Consumer* of a service might be any dedicated entity using this service, or the usage or consumption realm in which the service is used.

In this sense, service is a very generic term, and it should be avoided
in technical documents if the intended meaning is not determined by the context in which the term is used.
Its interpretation suffers from the ubiquitous type/instance dilemma, but in this case even a third interpretation is possible:

- as a dedicated type or class of service on the type level (like the hairdresser as a kind of business)
- as a dedicated instance capable of serving particular requests (like a specific hair salon)
- as a particular usage (like a haircut)

To be able to distinguish explicitly between these interpretations, dedicated terms are required.

A *Service Request* is a single use of a service by one of its consumers. A typical service can satisfy many service requests. So a service does not describe a single request, but an entity capable of executing multiple requests, potentially keeping state.

An abstract _Service Type_ represents the meaning of the service. It describes the abstract functionality and acts as the type level. Additionally, it defines that a service interface and an access point will be required to finally consume a service (by issuing service requests).

A _Service Instance_ is a particular entity able to serve service requests for a specific service.

This uncovers another level required to talk about the service domain. The instance level is de facto part of two overlapping type/instance relations: every service instance is based on a dedicated implementation. Therefore, there is a fourth level in between:

A _Service Version_ is a particular implementation of a service type. As such, it can be seen as an instance of the service type (first type/instance relation). But it is not yet a usable service. It just acts as a blueprint that can be used to instantiate any number of final service instances. So, in a second type/instance relation, the version acts as the type, and the service instance is an instantiation of the version
(in software environments, on a concrete execution environment).

In the above example, there may be a hairdresser chain with multiple branches. The management defines a dedicated salon layout and uniforms for the employees, used as a blueprint for the various branches. This is represented by the service version. Changing the uniform design means a new version, which is rolled out to the salons (the service instances) to reflect the new blueprint.

These specialized terms should always be preferred to express a dedicated meaning
if the reading context does not make clear what is meant.

What does the initial general definition, used as a hybrid term, mean on these four levels?

| Level | Meaning of the general definition | Example |
|---|---|---|
| **Service Type** | The functionality as such, without anyone providing it yet. It only defines *that* there is a service interface and an access point, and can make at most qualitative statements about them (for example, a relational database accessed via SQL). | The hairdresser as a kind of business: what a haircut comprises and that customers come to a salon to order it. |
| **Service Version** | A concrete implementation of the functionality with a concrete service interface (for example, a particular API or protocol version). It describes how an access point will be provided (for example, an https endpoint), but has none itself, because it is not yet active. | The salon concept of the chain. |
| **Service Instance** | The active entity in the narrow sense. It is reachable via its own access point and serves the requests of its consumers, potentially keeping state. | A particular branch at a particular address. |
| **Service Request** | Not an entity providing the functionality, but a single use of it. A consumer invokes the functionality via the service interface at the access point of a service instance. | A particular haircut. |

The term service request does not play a major role in the rest of the document, and the plain term service is never used to denote a service request.
In many cases, the meaning of the term service is implied by the context in which it is used. Otherwise, the specialized terms are always used to denote the intended meaning explicitly.

But these definitions reveal another type/instance dilemma: the usage of the term interface. Again, it is necessary to distinguish formally between interpretation levels:

## Service Interface

The term _Service Interface_ is again used either on the type level, to denote the fact that there will be an interface, or in a hybrid way. In the latter case, it denotes any possible kind and version of an interface, or a particular interface determined by the context in which the term is used.

A _Service Interface Type_ is the abstract definition of an interface reflecting the meaning of the service type. It represents the type level.

A _Service Interface Instance_ is a concrete accessible interface of a service instance.

And again, there is the level overlap already found for the term service:

A _Service Interface Version_ is a particular specification of a service interface type. It acts as the instance level for the service interface type and as the type level for a service interface instance.

Correspondingly, the service interface can be interpreted on the four levels:

| Level | Meaning for the service interface | Example |
|---|---|---|
| **Service Interface Type** | The abstract definition of the interface reflecting the meaning of the service type. It only determines what can be requested, without a concrete specification (for example, SQL access to a relational database). | Customers have to enter a salon to request a haircut. |
| **Service Interface Version** | A particular specification of the interface type, implemented by a service version (for example, a particular protocol or API version). It is not yet accessible. | The ordering procedure and price list defined by the salon concept. |
| **Service Interface Instance** | The concrete accessible interface of a service instance, reachable via its access point and possibly with instance-specific settings (for example, credentials or enabled extensions). | The reception desk of a particular branch with its opening hours. |
| **Service Request** | A single use of a service interface instance: the invocation of an operation with concrete parameters (for example, a particular SQL statement). | The order "short, washed and dried" at the reception desk of a particular salon. |

## Service Runtime

To run a service instance, an appropriate execution environment is required.
The hair salon is operated in a building with different rooms for different purposes: a main entrance and customer room, a storage room, and an office and staff rooms.

A service instance is implemented by a _Service Runtime Instance_, or
_Runtime Instance_ for short, that lives on a _(Service) Runtime Environment_ (for example, Kubernetes in the software realm, or the premises rented within a building for the hair salon).

<p align="center">
<img src="media/service-runtime.png" alt="Service Runtime" width="20%" />
</p>

This terminology distinguishes between the service instance as a logical, consumer-facing view and the runtime instance as its implementation on some environment. For the hair salon, the building can be seen as the runtime environment, the furnishing of the rooms as the runtime instance, and the work of the employees as the service instance.

In typical simple scenarios, the runtime instance can be seen as identical to the service instance, but there are more complex scenarios (shown later) in which this differentiation becomes evident.

## Managed and Unmanaged Services

Relative to its consumption realm, it is possible to distinguish a _Managed Service_ from an _Unmanaged
Service_.

The term _Unmanaged Service Instance_ describes a service instance managed and operated by its consumer. The short term _Unmanaged Service_ can be used instead, because its interpretation is always fixed.

In the running example, this could mean that a large company wants to offer a hairdresser service for its employees. Therefore, it runs a local salon in its office building with hairdressers it employs itself.

The alternative to an unmanaged service is a managed service. A _Managed Service Instance_ is not operated by its consumer, but by a foreign, external entity. The responsibility lies outside the domain of the consumer.

In the hairdresser example, this could be a salon located in the office building but operated by an external company. Or it could be a special contract enabling the employees to get haircuts in an external salon, which is shared with other customers, but under special conditions. This is a typical scenario for a _Multi-Tenant Service_.

## Multi-Tenant Service

A _Multi-Tenant Service_ is a particular kind of service instance offering an interface to create separate tenants with their own service interface instances. Such tenants act as logical service instances with their own access point.

De facto, this means two different kinds of services: one offering the lifecycle interface for managing the second one, the payload service finally offered to regular consumers. The distinction between runtime instance and service instance now becomes relevant, because the runtime instance implements multiple service instances and offers a separate interface for their lifecycle management.

The distinction between both kinds of services will be extremely relevant later. In practical implementations of multi-tenant services, this is often hidden behind a single shared technical endpoint with separate operations for both tasks. That is why the term service is often, or even mostly, used for the combination of both kinds of effective services. This further complicates the typical interpretation of the term service and makes it nearly impossible to talk precisely about the involved elements.

A runtime instance might be capable of providing multiple service
instances (Multi-Tenant Service Runtime Instance), or it exclusively implements a single service instance (Single-Tenant Service Runtime Instance).

<p align="center">
<img src="media/multi-tenant.png" alt="Runtime Instances and Service Instances" width="30%" />
</p>

The runtime instance might be a dedicated runtime entity, for example a process or pod, or it might be distributed over multiple technical execution environments, for example multiple nodes or Kubernetes clusters in multiple regions, which together form the runtime environment.

<p align="center">
<img src="media/runtime.png" alt="Runtime Instance and Runtime Environment" width="50%" />
</p>

Following the path via a multi-tenant service for service provisioning paves the way to a more general view of service provisioning.

## Managed Service Providers

The traditional way of using services in a local IT scenario was to host the required service instances on one's own local hardware (like the company-run hairdresser salon).

This way, for example, a database was deployed and operated locally to serve a web shop that was also deployed and operated locally.

The complete responsibility then lies with the consumer. The provider of the required software only provides the software artifacts and installation and update tools, which are used by every customer separately. This is the well-known on-premise scenario, which is still widely adopted.

But with the advent of cloud scenarios, this changed completely. First, infrastructure providers offered virtual hardware maintained by the cloud provider, which was then rented by customers to deploy their own software in the traditional on-premise manner: by buying software from software providers and installing it on this external hardware.

But the development did not stop there. Specialized providers, and even the infrastructure providers, offered higher-level software for rent. Applications or even complete scenarios are operated by these providers and can be ordered on demand by customers.

Although a typical multi-tenant service can be seen as a step in this direction, it is not enough, because it offers only limited scaling. And it makes the distinction between the ordering interface and the intended service interface more obvious and relevant. Even if multiple (multi-tenant) runtime instances are used, this must be hidden from the customers. They should be able to use a uniform ordering interface, independently of the internal implementation of the offered service instances. This clearly requires a strict separation of the management interface from the payload instances.

This can be reflected by an additional set of terms.

A managed service (instance) is provided by a _Managed Service Provider_
(MSP), or _Service Provider_ for short, on behalf of a consumer, to be consumed by
this consumer. An unmanaged service (instance) is managed directly by its consumption realm without
an external service provider. The pair unmanaged/managed therefore refers to the property
of a service of being managed inside or outside its consumption realm. This also explains the prefix *unmanaged* introduced earlier: it must be understood in this context as not managed by an external provider, i.e., self-managed.

<p align="center">
<img src="media/managed.png" alt="Managed and Unmanaged Services" width="40%" />
</p>

The management of a service might have different *Management Qualities*;
for example, a service provider may support the runtime lifecycle of a service,
but no backup or recovery.

To provide a service for a consumer, a service provider uses a _Service
Management_ (application). It is responsible for offering an interface to manage the
lifecycle of a managed service (creation, update, deletion, backup, recovery)
and for managing the active instances provided for consumers.

These instances are denoted by the term _Service Instance_. They represent the
consumption API or contract, the configuration, and the access point of the service provided
for a dedicated consumer.

<p align="center">
<img src="media/provider.png" alt="Managed Service Provider" width="30%" />
</p>

In terms of the generic term service, the service management is again a service, which offers an interface to manage the services provided by the service provider.
This interface is also the interface of the service provider. Because of this recursive nature of the terminology, it is important to stay on the same level when combining these terms.

A service instance, as a concrete incarnation of a service, implements a dedicated service interface (instance) offered to its consumers. There might be multiple service providers providing managed services that implement the same interface. In this case, instances provided by any of these providers may be used to meet contract constraints for service orchestration.

The service instances and runtime instances are managed by the service management. It therefore decomposes into two functional parts:

- The _Service Provisioner_ is responsible for the lifecycle of service runtime instances on runtime environments and/or of the tenants on such a (multi-tenant) runtime instance used to implement a service instance.
  It _provisions_ service instances into runtimes.
- The _Service Coordinator_ is responsible for maintaining one or more service
  provisioners (and potentially their runtime environments) and their lifecycle, for deciding on the distribution of service instances over provisioners based on requirements provided by the consumer when requesting a service instance (for example, privacy scenario or region), and for assigning service instances to runtime instances.

<p align="center">
<img src="media/coordinator.png" alt="Decomposing the Service Management" width="60%" />
</p>

If a runtime instance is capable of hosting multiple service instances, the function of these elements can be simplified by a cascading approach.

A runtime instance provider manages runtime instances, again as service instances, on runtime environments with its own coordinator and provisioners.
A second level uses these runtime instances (as managed services) to schedule and operate the finally intended (payload) service instances, with its own coordinator and one provisioner per runtime instance.

The pattern can be applied further down in the same way. If the runtime instance provider has to scale, it can use a runtime environment provider to request more runtime environments, managed by their own provisioners, to provide more runtime instances, which are then available to the upper service provisioner for the consumer-facing service instances.

<p align="center">
<img src="media/cascading.png" alt="Cascading Service Providers" width="90%" />
</p>

## Publishing and Provisioning of Services

As has been shown, multiple service providers typically work together to provide higher-level services or even complete service orchestrations.
Basically, this can again be seen as a kind of service provider: a service provider capable of providing more than one service type by aggregating the features of multiple lower-level service providers. This leads to the idea of a marketplace.

The _Service Marketplace_ is basically a generic service provider, capable of managing and orchestrating service instances of any kind by delegating the lifecycle to specialized, connected managed service providers.

For this purpose, it maintains _Business Contexts_ as realms of interconnected data
distributed over multiple services, which form a common scope for security, privacy, and data integrity. A
business context may offer services to other business contexts by explicitly
exposing dedicated services for inter-context orchestration. This kind of
orchestration is managed by dedicated marketplace services according to the
respective use cases.

To fulfill its task, a marketplace needs access to managed service providers.
Announcing a service provider to a marketplace is called _publishing_ the service
provider into the marketplace. Publishing may be _public_, if any consumer
may request service instances from the service provider. It is _private_ if it is valid only for a dedicated account.
In this case, only consumers authorized by this account are allowed to request service instances from such a service provider.

The cascading relation among managed service providers might be a direct wiring, or it can be handled via the marketplace.
Dedicated service runtime instances might also be _published_ to the
marketplace (as unmanaged services from the marketplace's point of view),
or they are requested via the marketplace. Once published, an instance can be used for service (instance) orchestration, like managed services requested by the marketplace.

## General

According to this terminology, a service provider is a kind of (unmanaged) service published to the marketplace and used to request managed service instances of a dedicated type on behalf of a marketplace principal, to be used as orchestration elements.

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
the service instances on their runtimes. Even for a fixed set of provisioners, the
number of service instances is by definition dynamic. Therefore, we have to
distinguish between service-external and service-internal lifecycle management.
_Internal Lifecycle Management_ is done completely by the service management
(or the provisioners). The lifecycle of the provisioners may be coupled to the
lifecycle of the service coordinator. But in a dynamic, self-managed cloud
environment, it seems highly recommended to handle this lifecycle dynamically
by the service management itself, too. Internal lifecycle management
might be highly specific to the dedicated kind of service provider. Therefore,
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

Remark: According to the terminology described here, such initial service
providers are unmanaged services (or, more precisely, _Unmanaged Service
Providers_). Therefore, they must be managed explicitly.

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
Service instances of various kinds might be involved here. Therefore, managing
the update of services in such an orchestration might in general require obeying
various constraints, like versions and agreed maintenance windows. If these
constraints are formalized and the involved service instances are uniformly
described and managed by uniformly accessible *Digital Twins*, these tasks can be fulfilled by a standardized _Mesh
Lifecycle Management_ that coordinates the time and order of service update
requests.

Here, the *Digital Twin* is a declarative representation of the intended
target state of a service (instance), which is used by the service provisioner
to decide which management actions should be executed for a service and/or
runtime instance.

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
