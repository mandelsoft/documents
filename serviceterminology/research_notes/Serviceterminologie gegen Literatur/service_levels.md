# Interpretation levels of "service" (category / type / version / instance / request) compared with published sources

Reference: `serviceterminology/README.md`, section "Service" and the Glossary (read-only). The document defines:
- **Service Category**: an open set of service types, defined by a common feature or role. It is not part of the type→version→instance chain, and categories may overlap.
- **Service Type**: the meaning or abstract functionality. It occurs concretely only as service versions.
- **Service Version**: an implementation and blueprint. It is an instance of the type and the type of its instances.
- **Service Instance**: a concrete entity with an access point. It need not be technically active (for example, a DB schema).
- **Service Request**: a single use.
- **"Service"**: deliberately used as a hybrid term whose level is resolved from context.

Rating scale: **ähnlich** (similar) / **teilweise** (partial) / **widersprüchlich** (contradictory).
Unless marked otherwise, every quote was verified in the original source.

## Which sources distinguish service type vs. service instance, and is there a version level between them?

### Takeaway
Technical specifications (OSB API, TOSCA) clearly separate a type/offering level from an instance level. None of them has an explicit "Service Version" level that is both an instance of the type and the type of the instances. OSB moves variants into "plans" and versions into `maintenance_info`. TOSCA versions the *types* and treats the *template* as a blueprint. The three-level chain type → version (blueprint) → instance is therefore not established terminology. It most closely matches TOSCA's node type → node template → node representation, which is structurally the same chain but uses different names.

### Cited Findings

**Open Service Broker API (spec.md, section "Terminology")**
- "Service: A managed software offering that can be used by an Application." This merges the levels: "service" is defined as an *offering*. — [OSB spec](https://raw.githubusercontent.com/openservicebrokerapi/servicebroker/master/spec.md)
- "Service Offering: The advertisement of a Service that a Service Broker supports." — [OSB spec](https://raw.githubusercontent.com/openservicebrokerapi/servicebroker/master/spec.md)
- "Service Plan: The representation of the costs and benefits for a given variant of the Service Offering, potentially as a tier." — [OSB spec](https://raw.githubusercontent.com/openservicebrokerapi/servicebroker/master/spec.md)
- "Service Instance: An instantiation of a Service Offering and Service Plan." The instance is thus instantiated from (offering + plan), not from a version. — [OSB spec](https://raw.githubusercontent.com/openservicebrokerapi/servicebroker/master/spec.md)
- "Service Binding: Represents the request to use a Service Instance." — [OSB spec](https://raw.githubusercontent.com/openservicebrokerapi/servicebroker/master/spec.md)
- Versions appear only indirectly. The plan field reads: "Whether the Plan supports upgrade/downgrade/sidegrade to another version." For `maintenance_info.version`: "The Platform MAY use this field to determine whether a maintenance update is available for a Service Instance." — [OSB spec](https://raw.githubusercontent.com/openservicebrokerapi/servicebroker/master/spec.md)
- The release notes list "Added maintenance info support to Service Plans" and "Service Offering"-specific changes under v2.15. I found no explicit entry stating that "Service" was renamed to "Service Offering". — [OSB release notes](https://raw.githubusercontent.com/openservicebrokerapi/servicebroker/master/release-notes.md)

**TOSCA 2.0 (OASIS, TOSCA-v2.0.html)**
- §3.1: "A node type defines the semantics of such a component". — [TOSCA 2.0](https://docs.oasis-open.org/tosca/TOSCA/v2.0/TOSCA-v2.0.html)
- §1.3.1 Node template: "A template that captures the design of an individual component." §3.1: "A node template specifies the presence of an entity of a specific node type as a component of a service." — [TOSCA 2.0](https://docs.oasis-open.org/tosca/TOSCA/v2.0/TOSCA-v2.0.html)
- §1.3.1: "Representations are created from templates." §3.5: "A deployed service is an instance of a service template." §2.3: TOSCA "includes grammar for creating multiple node representations from the same node template". — [TOSCA 2.0](https://docs.oasis-open.org/tosca/TOSCA/v2.0/TOSCA-v2.0.html)
- §1.3.1 Service: "A system that can be deployed, provisioned, or configured on-demand by an Orchestrator." — [TOSCA 2.0](https://docs.oasis-open.org/tosca/TOSCA/v2.0/TOSCA-v2.0.html)
- Versioning, §5.1.3: "all type definitions include a version keyname the value of which is not inherited from a parent type." The version therefore sits on the *type*, not as its own level between template and representation. In the part of the text I read, I found no versioning of templates beyond the upgrade scenario (§4.4: "The service template has changed and needs to be re-evaluated while the service is running."). — [TOSCA 2.0](https://docs.oasis-open.org/tosca/TOSCA/v2.0/TOSCA-v2.0.html)
- TOSCA 1.3, §1.9: "A deployed service is a running instance of a Service Template." and "the instance is derived by instantiating the Topology Template of its Service Template". — [TOSCA Simple Profile YAML 1.3](https://docs.oasis-open.org/tosca/TOSCA-Simple-Profile-YAML/v1.3/os/TOSCA-Simple-Profile-YAML-v1.3-os.html)

**OASIS SOA-RM 1.0**
- §3.1: "A service is a mechanism to enable access to one or more capabilities, where the access is provided using a prescribed interface". The definition makes no type/instance distinction. — [SOA-RM 1.0](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)
- §3.3.3 (execution context): "Different instances of the same service" are distinguished "by virtue of the fact that their execution contexts are different". This mentions instances implicitly, but there is no formal type or version level, and the document does not discuss versioning. — [SOA-RM 1.0](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)

**W3C Web Services Glossary (WG Note, 11 Feb 2004)**
- "A service is an abstract resource that represents a capability of performing tasks" and "To be used, a service must be realized by a concrete provider agent." This separates an abstract service from a concrete agent, roughly type/instance, but has no version level. — [W3C WS Glossary](https://www.w3.org/TR/ws-gloss/)
- In the same glossary, "Web service" is "a software system designed to support interoperable machine-to-machine interaction over a network". That is a concrete system, i.e. a different level than "service". — [W3C WS Glossary](https://www.w3.org/TR/ws-gloss/)
- "A service interface is the abstract boundary that a service exposes." — [W3C WS Glossary](https://www.w3.org/TR/ws-gloss/)

**Ferrario & Guarino (FIS 2008, "Towards an Ontological Foundation for Services Science")**
- They separate a commitment level ("prescriptive") from an implementation level ("descriptive"): "a service is characterized in a prescriptive way (commitment level), while a service process in a descriptive way (implementation level)". — [Ferrario & Guarino 2008](https://www.loa.istc.cnr.it/wp-content/uploads/2019/10/FerrarioGuarinoFIS08Proceedings.pdf)
- "When we come to the actual service process, the various kinds mentioned at the commitment level need to be instantiated in concrete tokens." — [Ferrario & Guarino 2008](https://www.loa.istc.cnr.it/wp-content/uploads/2019/10/FerrarioGuarinoFIS08Proceedings.pdf)
- "a service has to be distinguished from its actual delivery to a particular customer. Indeed, typically the same service guarantees multiple deliveries." This corresponds to service (instance) vs. service request. — [Ferrario & Guarino 2008](https://www.loa.istc.cnr.it/wp-content/uploads/2019/10/FerrarioGuarinoFIS08Proceedings.pdf)
- "a service may be concretely available even if it is not actually delivered [...] we keep paying the firemen even if no fires occur." The service exists without active use, which parallels the document's "not necessarily technically active". — [Ferrario & Guarino 2008](https://www.loa.istc.cnr.it/wp-content/uploads/2019/10/FerrarioGuarinoFIS08Proceedings.pdf)
- "We shall say that a service process implements a service." — [Ferrario & Guarino 2008](https://www.loa.istc.cnr.it/wp-content/uploads/2019/10/FerrarioGuarinoFIS08Proceedings.pdf)
- They quote O'Sullivan et al.: "a service instance is essentially a promise by one party (the provider) to perform a function on behalf of another party at some time and place, and through some channel". — [Ferrario & Guarino 2008](https://www.loa.istc.cnr.it/wp-content/uploads/2019/10/FerrarioGuarinoFIS08Proceedings.pdf)

**UFO-S (Nardi et al., Information Systems 54, 2015)**
- Lifecycle phases instead of type levels: "(i) service offer, (ii) service negotiation, and (iii) service delivery". — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)
- Type/instance between offering and agreement: "A conformant service agreement is a bundle of pairs of commitments/claims that instantiate types that exists in the service offering." — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)
- Senses named in the paper: "service offering, service offering type, service agreement, service delivery, among others". — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)

**ITIL 4 (secondary sources only, not verified against the AXELOS original)**
- According to study guides, service offering is "a formal description of one or more services, designed to address the needs of a target consumer group", and product is "a configuration of an organization's resources designed to offer value for a consumer". The primary AXELOS glossary was not accessible (O'Reilly 403, glossary PDF unreachable). — [open-exam-prep (secondary)](https://open-exam-prep.com/study-guides/itil-4-foundation/key-concepts-of-service-management/products-services-offerings)
- ITIL 4 "service", quoted (abridged) on a university page: "A means of enabling value co-creation by facilitating outcomes that customers want to achieve". — [Cornell IT Service Management Glossary (secondary)](https://it.cornell.edu/service-management/service-management-glossary)
- Service catalogue (ITIL 4, quoted on the same page): "Structured information about all the services and service offerings of a service provider". — [Cornell glossary (secondary)](https://it.cornell.edu/service-management/service-management-glossary)

### Comparison table

| Document level | Source term | Rating | Note |
|---|---|---|---|
| Service Type | OSB "Service Offering" | **teilweise** | The offering is an *advertised* catalog entry with a broker reference. It merges type and (current) implementation; a separate version level is missing. |
| Service Version | OSB "Service Plan" + `maintenance_info.version` | **teilweise** | The plan is a variant or tier (cost/benefit), not an implementation. The version appears only as a maintenance attribute of the plan. Instance = offering + plan, not a version. |
| Service Instance | OSB "Service Instance" | **ähnlich** | "An instantiation of a Service Offering and Service Plan". It is concrete and long-lived, and it serves many bindings and requests. |
| Service Request | OSB "Service Binding" | **widersprüchlich/teilweise** | A binding "represents the request to use" an instance. It is a lasting usage relationship (credentials), not a single use. The document has no binding level. |
| "Service" (hybrid) | OSB "Service" = "managed software offering" | **widersprüchlich** | OSB fixes "Service" at the offering level, while the document leaves it deliberately open. |
| Service Type | TOSCA node type | **ähnlich** | Defines the semantics, as in the document's "meaning of the service". |
| Service Version | TOSCA node/service template | **ähnlich (strukturell)** | A blueprint from which many representations/instances arise. TOSCA does not call this a "version", and it versions the *types* (`version` keyname), not the templates. |
| Service Instance | TOSCA node representation / deployed service | **ähnlich** | "A deployed service is an instance of a service template". |
| Service Type vs. Instance | W3C "service" (abstract resource) vs. "provider agent" / "Web service" (software system) | **teilweise** | Abstract vs. concrete is separated, but the concrete side is an agent or software system without an access-point concept, and there is no version level. |
| Service Instance | SOA-RM "instances of the same service" (§3.3.3) | **teilweise** | Instances are only mentioned implicitly (through execution context). No type or version terminology. |
| Service Type / Instance / Request | Ferrario & Guarino: commitment level ("kinds") / service present at t, l / service delivery | **teilweise** | Type → token is explicit, and delivery corresponds to request. But the "service" is the *commitment* (social), not a technical entity, and there is no version or blueprint level ("service process implements a service" works in the opposite direction). |
| Service Type / Version / Request | UFO-S: service offering type / service offering / service delivery | **teilweise** | Clear separation of senses, but along lifecycle phases (offer → agreement → delivery), not along type → version → instance. |
| Service Type / Version | ITIL 4: product vs. service offering vs. service | **teilweise (unverifiziert)** | Product = resource configuration (close to version/implementation), offering = description for a target group. No instance level in the document's sense. |

### Inferences
- No source I examined has an explicit level that is both an instance of the type and the type of instances. The document's "Service Version" corresponds structurally to TOSCA's template, OSB's (offering + plan + maintenance_info), and in part ITIL's product, but always under a different name and not as an explicit "version".
- In OSB, "service" collapses onto the offering level. This contradicts the document's hybrid use but confirms the document's warning that plain "service" is ambiguous.
- The document's "Service Request" corresponds best to Ferrario & Guarino's "service delivery" and UFO-S's "service delivery", not to the OSB binding.

### Gaps
- ITIL 4 definitions could not be verified against AXELOS primary sources (paywall / 403). Treat them as secondary only.
- I read TOSCA 2.0 only up to about character 100,000. Sections 6.9, 7 and 14 (service template, nodes, multiple representations) were not read in full, so I could not verify whether templates have their own versioning.
- ISO/IEC 20000-1:2018: I could not retrieve the definition of "service" (OBP returned 403). Its content is unverified.
- ISO/IEC 17789 / ITU-T Y.3502 (reference architecture) was not opened. I found no evidence there of an instance or version term.

## How do OSB, ITIL 4, ISO/IEC 20000-1, ISO/IEC 17788, SOA-RM, W3C and TOSCA define these levels?

### Takeaway
See the table above. In addition, ISO/IEC 17788 (= ITU-T Y.3500) defines only "cloud service" and "cloud service category". It has no type, version or instance levels, and "cloud service" itself is defined capability-centred, as a hybrid.

### Cited Findings
- ITU-T Y.3500 | ISO/IEC 17788, 3.2.8: "cloud service: One or more capabilities offered via cloud computing (3.2.5) invoked using a defined interface." — [ITU-T Y.3500 (08/2014), free PDF](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Y.3500-201408-I!!PDF-E&type=items)
- In Y.3500 the word "instance" does not occur in the definitions or in clause 6.4 (my own full-text search of the PDF). — [ITU-T Y.3500](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Y.3500-201408-I!!PDF-E&type=items)
- ISO/IEC 17788:2014 has been replaced by ISO/IEC 22123-1/-2 according to a national standards body (secondary note, not verified against ISO). — [normoff.gov.sk](https://normy.normoff.gov.sk/norma/138356/nahlad)
- ISO/IEC 20000-1:2018: the summary pages say that "service" in the document refers to the services in the scope of the SMS. The verbatim definition 3.2.x could not be verified. — [ISO 20000-1 page](https://www.iso.org/standard/70636.html) (definition unverified)

### Inferences
- In 17788, "cloud service" ("capabilities offered ... invoked using a defined interface") sits between type and instance: "offered" points to an offering, "invoked" to a concrete instance. This is close to the document's hybrid umbrella term ("provides some functionality ... via a Service Interface").
- The ITSM standards (ITIL, ISO 20000) approach "service" from the value and provider perspective and do not model a technical type/version/instance chain.

### Gaps
- Primary texts for ITIL 4 and ISO/IEC 20000-1 were not accessible.

## Is there an established term for a group of service types (e.g. "cloud service category") and how does it compare to "Service Category"?

### Takeaway
Yes. ITU-T Y.3500 | ISO/IEC 17788 defines "cloud service category" as a group of cloud services with a common set of qualities, explicitly open-ended ("additional cloud service categories" expected) and non-exclusive. This is **ähnlich** to the document's Service Category. The difference: 17788 groups "cloud services" (level unspecified) rather than explicitly service *types*, and separates the category from a second, closed classification, the "cloud capabilities type".

### Cited Findings
- 3.2.10: "cloud service category: Group of cloud services (3.2.8) that possess some common set of qualities." — [ITU-T Y.3500](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Y.3500-201408-I!!PDF-E&type=items)
- 6.4: "A cloud service category can include capabilities from one or more cloud capabilities types." — [ITU-T Y.3500](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Y.3500-201408-I!!PDF-E&type=items)
- 6.4, open set: "It is expected that there will be additional cloud service categories (see Annex A)." It names seven representative categories: CaaS, CompaaS, DSaaS, IaaS, NaaS, PaaS, SaaS. — [ITU-T Y.3500](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Y.3500-201408-I!!PDF-E&type=items)
- 3.2.4: "cloud capabilities type: Classification of the functionality provided by a cloud service (3.2.8) to the cloud service customer (3.2.11), based on resources used." 6.4: "There are only three cloud capabilities types defined [...] These cloud capabilities types should not be confused with other categorizations of cloud services." — [ITU-T Y.3500](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Y.3500-201408-I!!PDF-E&type=items)
- The categories overlap: IaaS is defined by the capabilities type (infrastructure), while DSaaS and CompaaS are defined by specific capabilities (storage, compute) that also fall under the infrastructure capabilities type (clauses 3.2.20, 3.2.22, 3.2.24). — [ITU-T Y.3500](https://www.itu.int/rec/dologin_pub.asp?lang=e&id=T-REC-Y.3500-201408-I!!PDF-E&type=items)

### Comparison
| Aspect | Document "Service Category" | 17788 "cloud service category" | Rating |
|---|---|---|---|
| Defined by | common feature/role, not by its members | "common set of qualities" | ähnlich |
| Open set | yes | yes ("additional ... expected") | ähnlich |
| Overlapping | yes | implicitly yes (IaaS vs. DSaaS/CompaaS) | ähnlich |
| Members | service *types* | "cloud services" (level not specified) | teilweise |
| Name "type" | type = service type (functionality) | "capabilities type" = closed classification above the categories | widersprüchlich (naming) |

### Inferences
- The word "type" is a terminological collision risk. In 17788, "cloud capabilities type" is a classification with exactly three values, so it sits at the category level, not the service type level. A reader familiar with 17788 might read "service type" as a classification.
- The document's examples "multi-tenant service" and "runtime service" are structurally analogous to the 17788 categories (PaaS as "runtime" for customer applications).

### Gaps
- I did not check whether ISO/IEC 22123-1 (successor) changed the definition of "cloud service category".

## Does any source discuss the type/instance ambiguity of "service" explicitly?

### Takeaway
Yes, very explicitly in the ontology literature. Ferrario & Guarino (2008) list the competing senses of "service" and criticise the W3C glossary for this. UFO-S (Nardi et al. 2015) calls "service" a case of "systematic polysemy" and recommends what the document does: replace the polysemous term with precise sub-terms and resolve plain "service" pragmatically from context. This is **ähnlich** to the document's hybrid approach. SOA-RM also notes several meanings combined in the term.

### Cited Findings
- UFO-S, Section 8: "the term "service" is a case of systematic polysemy, in which the same nominal is used to denote different – although related – notions." — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)
- UFO-S, Section 8: "An alternative is to replace the polysemous term with a set of unambiguous terms, each denoting a particular sense of the original term, while maintaining (and possibly explaining) the relation between them." — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)
- UFO-S, Section 8: "when using the term "service", it is important to determine pragmatically (i.e., based on the context) which of these concepts are being referred." This corresponds directly to the document's hybrid use. — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)
- UFO-S, co-predication example: "Dr. Smith's dental service is expensive but unreliable", where "expensive" refers to the offering and "unreliable" to the delivery. — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)
- UFO-S warns that service descriptions confuse levels, "sometimes describing a service offering type (when no one is committed), sometimes describing a service offering". Footnote 5 cites the UPS glossary as an example of confusing "service" and "service type": "Service: The UPS service type for a shipment." — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)
- UFO-S, Section 8, contradicting the document on the core meaning: "the notion of service offering [...] is the core meaning of the commonly used "service concept"". The senses "do not form a flat list" but are ordered by ontological dependence (delivery → negotiation → offering). — [Nardi et al. 2015](https://nemo.inf.ufes.br/wp-content/papercite-data/pdf/a_commitment_based_reference_ontology_for_services_2015.pdf)
- Ferrario & Guarino, Section 2: "Sometimes the term "service" is used to indicate an action (actually performed by somebody), or a generic type of action [...] or perhaps the capability to perform some action; other times it refers to the result of such action [...] moreover, in certain settings [...] the term denotes an organization". — [Ferrario & Guarino 2008](https://www.loa.istc.cnr.it/wp-content/uploads/2019/10/FerrarioGuarinoFIS08Proceedings.pdf)
- Ferrario & Guarino on the W3C glossary: "the definitions in the W3C glossaries, referred to Web services, present evident ambiguities" and "services are sometimes seen as processes, other times they rather resemble agents." — [Ferrario & Guarino 2008](https://www.loa.istc.cnr.it/wp-content/uploads/2019/10/FerrarioGuarinoFIS08Proceedings.pdf)
- SOA-RM §2.1: "service, as the term is generally understood, also combines the following related ideas" (capability, specification of the work, offer to perform it). §3.1 notes that "the service may be talked about in terms of being the capability". — [SOA-RM 1.0](https://docs.oasis-open.org/soa-rm/v1.0/soa-rm.html)

### Inferences
- The document's approach (umbrella term as a hybrid, specialised terms per level, context resolution) has direct backing in UFO-S (systematic polysemy, pragmatic disambiguation) and is **ähnlich**.
- The difference is the axis of the levels. UFO-S and Ferrario & Guarino structure the senses along **lifecycle and social commitment** (offer → agreement → delivery). The document structures them along **type/instance abstraction** (category → type → version → instance → request). The two are orthogonal rather than contradictory. A partial mapping: UFO-S service offering type ≈ Service Type; service offering ≈ provider commitment, which has no direct counterpart in the document; service delivery ≈ Service Request.
- **widersprüchlich** on one point: UFO-S treats the *offering* as the core meaning of "service". The document places its core at the instance (a concrete entity with an access point) and explicitly does not anchor plain "service" to one level.
- The document's analogy of the hairdresser and the salon branches resembles Ferrario & Guarino's public-service examples (fire brigade, car repair). There the "service" also exists without current use, which supports the document's "not necessarily technically active".

### Gaps
- Not checked: other ontologies (WSMO, Oberle et al. "Unified Service Description Language" / Reference Service Ontology, The Open Group SOA Ontology) for a possible version level.
- No source found that names the document's specific double type/instance relation (version as instance of the type and type of the instance) for services. In general modelling theory this corresponds to "powertypes" or multi-level modelling (deep instantiation), but I did not research that for this report.
