# Service Interface: Levels (Type / Version / Instance), Access Point and "service = interface" in Standards and Literature

Scope: comparison of README.md, sections "Service", "Service Interface" and Glossary (Service Interface Type, Service Interface Version, Service Interface Instance, Access Point, remark that "service" is often identified with its interface, e.g. "web service") with W3C WS-Arch / WS-Glossary, WSDL 2.0, OASIS SOA-RM 1.0, OpenAPI 3.1, Google AIP-9/AIP-185, UML (Port/Interface), Microsoft COM, Szyperski.

Note on quoting: the fetch tool limits verbatim quotes to short fragments. Where a quote is marked "(truncated)" the source sentence continues; the gist of the continuation is paraphrased and marked as such.

## Q1: How do the standards distinguish interface type / version / instance and endpoint?

### Takeaway
No source has exactly the three-level interface model. WSDL 2.0 and the W3C glossary come closest: abstract interface, then concrete binding, then endpoint (binding + network address), and the endpoint is used to talk to an *instance of a service*. That matches Version → Instance quite closely (teilweise to ähnlich). An explicit interface *type* level above the versions does not exist anywhere. Where versioning is addressed (COM, Google AIP), each version is either its own interface (COM) or a version of "the API" (Google). The API as a whole then plays the role of the document's Interface Type, but only implicitly.

### Cited Findings

**W3C Web Services Architecture (WS-Arch, W3C Note 2004)**
- Agent vs. service, §1.4.1: "The agent is the concrete piece of software or hardware that sends and receives messages", while "the service is the resource characterized by the abstract set of functionality that is provided". If the implementation changes: "Although the agent may have changed, the Web service remains the same." — [W3C WS-Arch §1.4.1](https://www.w3.org/TR/ws-arch/)
- Service description, §1.4.3: "The WSD is a machine-processable specification of the Web service's interface, written in WSDL." It "specifies one or more network locations at which a provider agent can be invoked." — [W3C WS-Arch §1.4.3](https://www.w3.org/TR/ws-arch/)
- Service interface, §2.3.2.12.1: "A service interface is the abstract boundary that a service exposes." — [W3C WS-Arch §2.3.2.12.1](https://www.w3.org/TR/ws-arch/)
- Service description, §2.3.2.11.1: "A service description is a set of documents that describe the interface to and semantics of a service." — [W3C WS-Arch §2.3.2.11.1](https://www.w3.org/TR/ws-arch/)
- Service semantics, §2.3.2.15.1: "The semantics of a service is the behavior expected when interacting with the service." — [W3C WS-Arch §2.3.2.15.1](https://www.w3.org/TR/ws-arch/)
- WS-Arch has no definition of "endpoint" of its own in the part I read (characters 0–100000). The definition is in the glossary (see next item). — [W3C WS-Arch](https://www.w3.org/TR/ws-arch/) (second half of the page not read)

**W3C Web Services Glossary**
- "service" (1st meaning): "A service is an abstract resource that represents a capability of performing tasks that form a coherent functionality." Paraphrase of the continuation: to be used, it must be realized by a concrete provider agent. 2nd meaning (WSDL usage): a collection of end points. — [W3C WS-Glossary](https://www.w3.org/TR/ws-gloss/)
- "end point": "An association between a binding and a network address, specified by a URI, that may be used to communicate" (truncated). Paraphrase of the continuation: … with an *instance of a service*. It specifies a location for access using a particular protocol and data format. — [W3C WS-Glossary](https://www.w3.org/TR/ws-gloss/)
- "service interface": "A service interface is the abstract boundary that a service exposes." — [W3C WS-Glossary](https://www.w3.org/TR/ws-gloss/)
- "agent": "An agent is a program acting on behalf of a person or organization." — [W3C WS-Glossary](https://www.w3.org/TR/ws-gloss/)

**WSDL 2.0 (Part 1 Core, W3C Rec. 2007, and Primer)**
- §1.1: "WSDL 2.0 describes a Web service in two fundamental stages: one abstract and one concrete." "At a concrete level, a binding specifies transport and wire format details for one or more interfaces." — [WSDL 2.0 Core §1.1](https://www.w3.org/TR/wsdl20/)
- §1.1: "An endpoint associates a network address with a binding." "A service groups together endpoints that implement a common interface." — [WSDL 2.0 Core §1.1](https://www.w3.org/TR/wsdl20/)
- §2.2.1: "An Interface component describes sequences of messages that a service sends and/or receives." — [WSDL 2.0 Core §2.2.1](https://www.w3.org/TR/wsdl20/)
- §2.7.1: "A Binding component describes a concrete message format and transmission protocol which may be used to define an endpoint" — [WSDL 2.0 Core §2.7.1](https://www.w3.org/TR/wsdl20/)
- §2.12.1: "A Service component describes a set of endpoints (see 2.13 Endpoint) at which a particular deployed implementation" (truncated; continues: … of the service is provided). — [WSDL 2.0 Core §2.12.1](https://www.w3.org/TR/wsdl20/)
- §2.13.1: "An Endpoint component defines the particulars of a specific endpoint at which a given service is available." — [WSDL 2.0 Core §2.13.1](https://www.w3.org/TR/wsdl20/)
- Primer §2.1.4: lets one "separate the description of a Web service's abstract functionality from the concrete details of how and where" (truncated). §2.1.6: "A service is only permitted to have one interface." §2.1.6.1: the endpoint `address` "specifies the physical address at which this service can be accessed using the binding". — [WSDL 2.0 Primer](https://www.w3.org/TR/wsdl20-primer/)
- Primer §2.1.7: "a WSDL 2.0 document is inherently only a partial description of a service" — [WSDL 2.0 Primer §2.1.7](https://www.w3.org/TR/wsdl20-primer/)

**OASIS SOA-RM 1.0 (2006)**
- §3.1: "A service is a mechanism to enable access to one or more capabilities", "A service is accessed by means of a service interface", "its implementation is typically hidden from the service consumer". — [OASIS SOA-RM §3.1](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)
- Service interface (§3.3.1.4, glossary): "The means by which the underlying capabilities of a service are accessed." §3.3.1.4: "The service interface is the means for interacting with a service." It also says "it is not specified how the consumer accesses the interface definition nor how the service itself is accessed." — [OASIS SOA-RM §3.3.1.4](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)
- Service description (§3.3.1): "The service description represents the information needed in order to use a service." Per §3.3.1.1 it "MAY include metadata such as the location of the service." — [OASIS SOA-RM §3.3.1](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)
- Execution context (glossary, §3.3.3): "The set of technical and business elements that form a path between those with needs and those with capabilities". Reachability: "The ability of a service consumer and service provider to interact." — [OASIS SOA-RM](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)
- SOA-RM never uses "endpoint". The closest thing is "location of the service" in the service description. — [OASIS SOA-RM](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)

**OpenAPI 3.1**
- §2: "The OpenAPI Specification (OAS) defines a standard, language-agnostic interface to HTTP APIs" — [OpenAPI 3.1.0](https://spec.openapis.org/oas/v3.1.0.html)
- Info Object, `version`: "The version of the OpenAPI document (which is distinct from the OpenAPI Specification version" (truncated; per the spec, the continuation also separates it from the "API implementation version"; the continuation was not shown verbatim by the tool and is not verified word for word). — [OpenAPI 3.1.0 §4.8.2.1](https://spec.openapis.org/oas/v3.1.0.html)
- Server Object: "An object representing a Server.", `url`: "A URL to the target host." — [OpenAPI 3.1.0 §4.8.5](https://spec.openapis.org/oas/v3.1.0.html)

**Google API Improvement Proposals (AIP-9 Glossary, AIP-185 Versioning)**
- API Interface: "The element of an API specification IDL that groups API methods, such as a Protocol Buffers `service` definition." — [AIP-9](https://google.aip.dev/9)
- API Service: "A deployed implementation of one or more APIs, exposed on one or more network addresses" — [AIP-9](https://google.aip.dev/9)
- API Service Endpoint: "Refers to a network address that an API service uses to handle incoming API requests." API Service Name: "Refers to the logical identifier of an API service." API Request: "A single invocation of an API method." — [AIP-9](https://google.aip.dev/9)
- API Version: "API version is used colloquially in reference to any of the following:" (followed by channel- and interface-based variants). — [AIP-9](https://google.aip.dev/9)
- AIP-185: "All Google API interfaces must provide a major version number, which is encoded at the end of the protobuf package". The version is also "included as the first part of the URI path for REST APIs." "Different versions of the same API must be able to work at the same time within a single client application." — [AIP-185](https://google.aip.dev/185)

**UML (superstructure, mirror of the OMG spec; version not stated on the mirror page, presumably UML 2.0/2.1)**
- Port: "A port is a property of a classifier that specifies a distinct interaction point between that classifier and its environment" — [UML Port, mirror Uni Ottawa §9.3.11](https://www.site.uottawa.ca/~tcl/gradtheses/mnojoumian/ThesisFiles/FinalSpec/UML/9.3.11.html)
- "The provided interfaces of a port characterize requests to the classifier that its environment may make through this port." "The required interfaces characterize services that the owning classifier expects from its environment" — [same](https://www.site.uottawa.ca/~tcl/gradtheses/mnojoumian/ThesisFiles/FinalSpec/UML/9.3.11.html)
- Interface (per search result, mirror page not opened): "An interface is a kind of classifier that represents a declaration of a set of coherent public features and obligations. An interface specifies a contract" — [Uni Ottawa mirror 7.3.24 (search snippet only, not opened)](https://site.uottawa.ca/~tcl/gradtheses/mnojoumian/ThesisFiles/FinalSpec/UML/7.3.24.html). Sparx EA cites the port definition for UML 2.5.1 p. 230 — [Sparx EA guide (secondary)](https://smtp.sparxsystems.com/enterprise_architect_user_guide/17.2/modeling_languages/port.html). **Not verified against the original UML 2.5.1 PDF.**

**Microsoft COM**
- "Each interface is an immutable contract of a functional group of methods." "COM interfaces are immutable. You cannot define a new version of an old interface and give it the same identifier. Adding or removing methods of an interface or changing semantics creates a new interface, not a new version of an old interface." Objects "can expose interfaces that are successive revisions of an interface, with different identifiers." — [Microsoft Learn: Interface Pointers and Interfaces](https://learn.microsoft.com/en-us/windows/win32/com/interface-pointers-and-interfaces)
- "An instance of an object that implements an interface must be created for the interface actually to exist." "An instance of an interface implementation is actually a pointer to an array of pointers to methods". — [same](https://learn.microsoft.com/en-us/windows/win32/com/interface-pointers-and-interfaces)

### Inferences
Classification relative to the document:

| Document term | Closest source term | Classification | Reason |
|---|---|---|---|
| Service Interface Type | WS-Arch "service interface … abstract boundary"; SOA-RM "service interface"; WSDL `interface` | **teilweise** | Abstract in the sources, but each WSDL interface is already a concrete specification (= Version). None of the sources has an abstract meaning level above the specifications. |
| Service Interface Version | WSDL interface + binding; OpenAPI document with `info.version`; Google "API version" / major version; COM interface (IID) | **ähnlich** (WSDL/OpenAPI/Google); **widersprüchlich in nuance** (COM) | WSDL/OpenAPI are specifications that are not yet accessible, and the address only enters through endpoint/server. That matches the document. COM explicitly calls every revision a *new interface*, not a new version. A type spanning versions is denied there. |
| Service Interface Instance | WSDL/WS-Gloss "end point" (binding + address, used to communicate with "an instance of a service"); Google "API Service Endpoint"; UML Port (on the instance level of the classifier) | **ähnlich** / **teilweise** | The WS glossary ties the endpoint explicitly to the service *instance*, which matches. In the sources, however, the endpoint *is* the address-bound interface. Instance-specific settings such as credentials or enabled extensions appear in none of the definitions. |
| Access Point | WSDL endpoint `address` / WS-Gloss "network address, specified by a URI"; Google "API Service Endpoint" = network address; SOA-RM "location of the service"; UML "interaction point" | **ähnlich** | Network address/URI. The document's extension to "a whole network range" has no counterpart. |
| Separating version (specification) from instance (endpoint) | WSDL abstract/concrete + endpoint; OpenAPI paths vs. `servers`; Google API definition vs. API service endpoint | **ähnlich** | All three separate the specification from the network address. One difference: WSDL puts the endpoints *inside* the description document (`service` element), so specification and concrete access points are mixed in one artifact. |

- The WSDL "binding" (concrete protocol/format, but still without an address) has no level of its own in the document. In the document's terms it belongs to the Service Interface Version: "describes how an access point will be provided".
- WS-Arch's agent/service split is a parallel to the document's Service Version / Service Instance vs. Service Type, not an interface split: the service is abstract and the agent is the concrete implementation. "Agent changes, service remains" matches "service type only occurs concretely as versions". But WS-Arch uses "service" for the abstract level, while the document uses the hybrid term.

### Gaps
- UML 2.5.1 original text (formal/17-12-05) not opened. Interface/Port quotes come only from a mirror of an older UML version and from tool documentation.
- Szyperski "Component Software" (2nd ed. 2002): the primary text was not available. The well-known definition "unit of composition with contractually specified interfaces and explicit context dependencies only" is confirmed only by secondary sources (e.g. [arXiv 0906.1667](https://arxiv.org/pdf/0906.1667)). Szyperski's statements on interface versioning (immutable interfaces, as in COM) are not verified.
- CORBA/CCM (facets/receptacles as ports, IDL interface vs. object reference/IOR as the instance) was not researched in primary sources. **Unverified**: IOR/object reference ≈ Service Interface Instance + Access Point.
- Lauret "The Design of Web APIs" was not opened (book, not freely available).
- Fielding's REST dissertation was not consulted. REST hardly separates interface versions, and "resource identifier" would be the analogue of an access point (unverified).

## Q2: Is "web service" defined as an interface or as the providing entity?

### Takeaway
In W3C, "Web service" is defined as the **providing software system** that *has* an interface, not as the interface itself. But WS-Arch splits it into the abstract "service" (functionality) and the concrete "agent". In WSDL usage, and in the second meaning in the W3C glossary, "service" is effectively reduced to "a collection of end points" with one interface. That is exactly the identification of service with interface that the document describes (ähnlich: the document's observation is confirmed for WSDL; teilweise: WS-Arch itself defines it otherwise).

### Cited Findings
- WS-Arch §1.4: "A Web service is a software system designed to support interoperable machine-to-machine interaction over a network." Per the glossary (paraphrase), it has a machine-processable interface (WSDL), and other systems interact with it via SOAP messages. — [W3C WS-Arch §1.4](https://www.w3.org/TR/ws-arch/), [W3C WS-Glossary](https://www.w3.org/TR/ws-gloss/)
- WS-Arch §1.4.1: the service is "the resource characterized by the abstract set of functionality that is provided", while the agent is "the concrete piece of software or hardware". — [W3C WS-Arch §1.4.1](https://www.w3.org/TR/ws-arch/)
- WS-Glossary "service", 2nd meaning (WSDL usage): a collection of end points (paraphrase). — [W3C WS-Glossary](https://www.w3.org/TR/ws-gloss/)
- WSDL 2.0: "A service groups together endpoints that implement a common interface." — [WSDL 2.0 §1.1](https://www.w3.org/TR/wsdl20/); "A service is only permitted to have one interface." — [WSDL 2.0 Primer §2.1.6](https://www.w3.org/TR/wsdl20-primer/)
- SOA-RM: service = "mechanism to enable access to one or more capabilities", accessed "by means of a service interface". Service and interface are kept separate, and the service is the access mechanism, not the capability itself. — [OASIS SOA-RM §3.1](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)
- Google AIP-9: "API Service: A deployed implementation of one or more APIs, exposed on one or more network addresses". The term service is used for the deployed, providing entity, separate from "API" (interface). — [AIP-9](https://google.aip.dev/9)
- In Protocol Buffers, a `service` definition is an *interface* ("API Interface … such as a Protocol Buffers `service` definition"). There, "service" refers directly to the interface specification. — [AIP-9](https://google.aip.dev/9)

### Inferences
- The document's statement "in practice, service is often identified with its interface" is backed by two standards: WSDL 2.0 (service = set of endpoints of one interface) and Protocol Buffers (`service` = interface definition, per AIP-9). Classification: **ähnlich** (the observation is confirmed).
- W3C WS-Arch and Google AIP-9 define "(Web/API) service" as the providing entity (software system / deployed implementation). That matches the document's own usage (Service = providing entity). Classification: **ähnlich**.
- Conflict within W3C: WS-Arch (software system / abstract resource) vs. WSDL (collection of endpoints). The document's warning about the multiple meanings of "service" is borne out by the contradictory W3C definitions themselves.
- SOA-RM, "service = mechanism to enable access", sits between the two: it is neither interface nor implementation but the access mechanism. Relative to the document it is **teilweise**, because the document keeps functionality (Type) and access (Interface + Access Point) apart, while SOA-RM puts the access mechanism into the term service itself.

### Gaps
- No primary source found that explicitly says "the term service is often used for the interface alone" as a meta-observation. The confirmation is only indirect, through the definitions themselves.

## Q3: Do sources separate the interface specification (version) from the concrete endpoint (instance)? Is "access point"/"endpoint" defined comparably?

### Takeaway
Yes. WSDL 2.0 (interface/binding vs. endpoint), OpenAPI (API description vs. `servers`) and Google AIP (API definition vs. API Service Endpoint) all separate the specification from the network address. The endpoint is defined as a binding/interface *plus network address* and, in the W3C glossary, explicitly as access to an *instance* of a service. That largely matches Service Interface Instance + Access Point (ähnlich). The document's split into two terms (interface instance = accessible interface, access point = point/address) has a counterpart in WSDL (endpoint vs. `address` attribute), not in Google AIP.

### Cited Findings
- WS-Gloss "end point": an association between a binding and a network address (URI) that may be used to communicate with an instance of a service (verbatim start: "An association between a binding and a network address, specified by a URI, that may be used to communicate"). — [W3C WS-Glossary](https://www.w3.org/TR/ws-gloss/)
- WSDL 2.0 Primer §2.1.6.1: `address` "specifies the physical address at which this service can be accessed using the binding". — [WSDL 2.0 Primer](https://www.w3.org/TR/wsdl20-primer/)
- WSDL 2.0 §2.12.1: Service = "a set of endpoints … at which a particular deployed implementation" (truncated). — [WSDL 2.0 Core](https://www.w3.org/TR/wsdl20/)
- OpenAPI: Server Object `url` "A URL to the target host." — [OpenAPI 3.1.0 §4.8.5](https://spec.openapis.org/oas/v3.1.0.html)
- Google: "API Service Endpoint: Refers to a network address that an API service uses to handle incoming API requests." — [AIP-9](https://google.aip.dev/9)
- UML Port: "distinct interaction point between that classifier and its environment". Provided interfaces describe requests "that its environment may make through this port." — [UML mirror §9.3.11](https://www.site.uottawa.ca/~tcl/gradtheses/mnojoumian/ThesisFiles/FinalSpec/UML/9.3.11.html)
- COM: "An instance of an object that implements an interface must be created for the interface actually to exist." — [Microsoft Learn COM](https://learn.microsoft.com/en-us/windows/win32/com/interface-pointers-and-interfaces)

### Inferences
- The COM sentence is a close parallel to the document's Service Interface Instance: the interface only "exists" concretely as an implementing object instance (interface pointer). Classification **ähnlich**.
- UML Port: an interaction point with provided/required interfaces on the classifier level. The port is modelled on the *type* (classifier), and its instances exist only in the instances of the classifier. That is **teilweise** comparable to Access Point + Service Interface Instance, because UML is not about network addresses and the document has no notion of a "required interface".
- **Gap in the document compared with the sources**: the required interface (UML, Szyperski's "explicit context dependencies") is missing from the document. The document models the interface only from the provider's side, so this is a possible extension point.
- **WSDL embeds endpoints in the description**. This is a structural difference: in WSDL, a description document can contain Version (interface + binding) and Instance (endpoint with address) together. The document separates these strictly (a version "is not yet accessible"). Classification **teilweise**.
- Instance-specific settings (credentials, enabled extensions) are not part of any endpoint definition found. In the sources they belong rather to policies (WS-Policy, not researched) or to the service configuration (Google: "API Service Definition … API service configurations (`.yaml` files)" — [AIP-9](https://google.aip.dev/9)).

### Gaps
- WS-Policy / WS-Addressing (EndpointReference with reference parameters as instance-specific settings) not researched. They could support the document's "instance-specific settings" (unverified).

## Q4: Does any source state that an abstract interface only exists concretely in versions/specifications?

### Takeaway
None of the sources states this explicitly for interfaces. Two sources point in the same direction: WS-Arch for the *service* ("agent changes, service remains") and the Google AIP versioning concept (one "API" with several coexisting major versions, so the API is identifiable only through its versions). COM explicitly contradicts it: every revision is a *new interface*, and there is no interface spanning versions (widersprüchlich).

### Cited Findings
- WS-Arch §1.4.1: "Although the agent may have changed, the Web service remains the same." The service as the abstract functionality persists across concrete realizations. — [W3C WS-Arch §1.4.1](https://www.w3.org/TR/ws-arch/)
- WS-Glossary "service": "an abstract resource …". Per the glossary it must be realized by a concrete provider agent to be used (paraphrase). — [W3C WS-Glossary](https://www.w3.org/TR/ws-gloss/)
- Google AIP-185: "Different versions of the same API must be able to work at the same time within a single client application." It speaks of "all published versions of their APIs". — [AIP-185](https://google.aip.dev/185)
- Google AIP-9: "API version is used colloquially in reference to any of the following" (several meanings). — [AIP-9](https://google.aip.dev/9)
- COM: "Adding or removing methods of an interface or changing semantics creates a new interface, not a new version of an old interface." "each interface is a separate contract". — [Microsoft Learn COM](https://learn.microsoft.com/en-us/windows/win32/com/interface-pointers-and-interfaces)

### Inferences
- The document's claim "the service interface type … only occurs concretely in the form of service interface versions" is an **independent conceptual contribution** of the document that has no direct basis in the literature reviewed. The closest analogue is WS-Arch's concept of a service (for the service, not the interface). Classification: **teilweise**.
- Google: "the same API" in several versions implies an identity spanning versions (≈ Service Interface Type), but it is not defined as a level of its own. AIP-9 itself calls "API version" a colloquial term with several meanings, which parallels the document's hybrid-term diagnosis. Classification: **ähnlich**.
- COM: the interface identity (IID) is bound to the immutable specification, and there are only "successive revisions … with different identifiers". In COM terms, the document's Interface Version *is* the interface, and the document's Interface Type has no technical counterpart (at most informally, as a "revision family"). Classification: **widersprüchlich** (in terminology; not necessarily in substance, since COM also knows "successive revisions of an interface").
- Recommendation for the document (inference): mentioning that technology standards (WSDL, OpenAPI, COM, protobuf) only ever capture the version level and call it "interface" would support its thesis "any concrete interface specification … is always a service interface version".

### Gaps
- No source found (Szyperski, OMG, ISO/IEC 18384 SOA RA) that formulates an abstract interface concept spanning versions. ISO/IEC 18384 and The Open Group SOA Ontology were not researched.
