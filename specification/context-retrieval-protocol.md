# **Context Retrieval Protocol (CRP)**

**Working Draft 0.7**

**Date:** December 23, 2026

**Status:** Working Draft

## **Abstract**

The Context Retrieval Protocol (CRP) defines a protocol-level model for contextual interaction between agents and Context Authorities (CAs).

CRP enables agents to discover, retrieve and progressively resolve contextual information across independently governed information domains. It defines a common information model for Context Resources and Context Relationships, including their identity, types, provenance, authority, validity, status, temporal applicability and contextual weighting.

CRP also defines mechanisms for discovering and applying Lenses, Checklists and Controls, and for communicating a Change Intention to authorities that support intent interactions. An intent interaction retrieves and resolves context in relation to that intention and may return Control evaluations and proposed outcomes. CRP does not modify Context Resources or the underlying information held by a Source System of Record.

CRP operates over the Model Context Protocol (MCP), reusing its native communication, resource, tool and extension mechanisms. It does not introduce a separate transport or session model.

A Context Authority declares the information within its scope and the CRP capabilities it supports. A Context Authority may also be a Design Authority responsible for governing decisions within a domain, but these roles are distinct. CRP does not assume that every Context Authority has design decision-making authority, supports Context Graph construction, or supports intent interactions.

CRP standardizes the semantics necessary for interoperability while leaving domain-specific governance, evaluation and decision-making to the relevant authorities.

## **1. Introduction**

### **1.1 Background**

AI agents increasingly interact with information distributed across enterprise systems, repositories, applications and organizational domains.

The ability to retrieve information is not sufficient to establish whether that information is authoritative, applicable, current, related to other information or relevant to a particular intent.

Meaningful contextual interaction requires an understanding of the information itself, the relationships between information resources, the authorities governing them, and the circumstances under which the information applies.

MCP provides a standardized mechanism through which AI applications can discover and interact with external resources and capabilities. However, MCP does not prescribe a comprehensive contextual information model or the semantics required to progressively resolve and interpret governed context.

CRP builds upon MCP to address this gap.

### **1.2 Purpose**

CRP establishes a common model for contextual interaction between agents and Context Authorities.

It defines:

- How Context Authorities identify themselves and declare their scope.
- How Context Resources and Context Relationships are identified and represented.
- How authority, provenance, validity, status and temporal applicability are communicated.
- How contextual significance is represented through weighting.
- How Lenses, Checklists and Controls are discovered and applied.
- How agents progressively resolve contextual information.
- How agents communicate a Change Intention, retrieve context in relation to it, and receive Control evaluations and other assessment results from supporting authorities.
- How implementations declare and extend their contextual interaction capabilities.

### **1.3 Architectural Approach**

CRP separates the responsibilities of contextual information governance, contextual interaction and agent reasoning.

A Context Authority controls underlying information within its declared scope and exposes contextual interaction capabilities.

An agent uses those capabilities to discover and resolve information relevant to its intent. The agent remains responsible for its own reasoning and actions within its permissions and operating constraints.

Where a Context Authority also has an appropriate decision-making mandate, it may evaluate a Change Intention and provide assessments or proposed alternatives within its domain. Any eventual modification to authoritative information is performed through the relevant Source System of Record and its authorized processes, not by CRP.

CRP does not prescribe how a Context Authority implements its underlying information infrastructure, inference mechanisms, governance workflows or decision-making processes.

## **2. Glossary and Terminology**

The following definitions establish the vocabulary used throughout this specification.

### **2.1 Information Resource**

An identifiable unit of information that may be governed, maintained, referenced or made available through a Context Authority.

### **2.2 Context Authority (CA)**

An entity that possesses the necessary means and authority to exercise control over the underlying Information Resources within its declared scope.

A Context Authority may support one or more CRP capabilities. It is not required to support every capability defined by CRP.

### **2.3 Design Authority (DA)**

An entity, function or formally designated body vested with the mandate to establish, approve and govern decisions, standards, principles and constraints within a defined domain.

A Design Authority is the authoritative decision-making source for matters within its mandate.

A Design Authority may also operate as, or designate, a Context Authority where the necessary means and authority to control the underlying information are present.

A Context Authority does not necessarily exercise design decision-making authority. A Design Authority does not automatically qualify as a Context Authority.

### **2.4 Source System of Record (SSoR)**

The system designated as the authoritative recordkeeping system for a particular Information Resource or information domain.

The SSoR maintains the authoritative recorded state of the underlying information. It does not, by itself, establish who has the authority to make or approve the decisions represented by that information.

### **2.5 Context Resource**

An independently identifiable Information Resource made available for contextual discovery and resolution through a Context Authority.

### **2.6 Context Relationship**

An independently identifiable semantic relationship connecting Context Resources.

### **2.7 Context Graph**

A contextual representation comprising Context Resources and Context Relationships within a defined scope. A Context Graph is derived from the underlying information and its semantic relationships. It is a representation of context, not an independently maintained source record.

A Context Graph returned during an intent interaction MAY represent a projected contextual view of an intended outcome. Such a projection does not modify the underlying information or make the projected view authoritative.

### **2.8 Query Interaction**

A non-mutating contextual interaction in which a consumer requests discovery, retrieval or progressive resolution of contextual information. A query does not request evaluation of an intended outcome.

### **2.9 Intent Interaction**

A non-mutating contextual interaction in which a consumer communicates a Change Intention and requests retrieval and resolution of context in relation to that intention. An intent interaction MAY additionally request or receive evaluation of applicable Lenses, Checklists, Controls and other declared constraints.

An intent interaction does not request that the Context Authority modify context or underlying source records. It does not itself authorize, approve or commit any change to a Source System of Record.

### **2.10 Context Resolution**

The progressive discovery, retrieval and interpretation of contextual information relevant to a consumer's query or Change Intention. Context resolution is non-mutating and may occur within either interaction mode.

### **2.11 Change Intention**

A statement of an intended outcome or change to be considered in relation to relevant organizational context. A Change Intention MAY identify a subject, desired outcome, constraints, affected resources, baseline references and other relevant information. It is an input to an intent interaction, not an instruction to CRP to modify context or source records.

### **2.12 Projected Context**

A derived contextual representation showing how context may appear if a stated Change Intention were realized in the relevant underlying information. Projected Context is hypothetical until the relevant authoritative source records are changed through their own authorized processes and the Context Authority subsequently reflects those records.

### **2.13 Baseline Context Graph**

A Context Graph representing the contextual information used as a reference point when considering a Change Intention.

### **2.14 Projected Context Graph**

A Context Graph representing a possible contextual view associated with the realization of a Change Intention. It is derived or calculated for assessment and comparison. It MUST NOT be represented as an authoritative state or as evidence that underlying source records have been modified.

### **2.15 Context Capability**

A declared functional capability supported by a Context Authority through its CRP implementation.

A capability describes the contextual interaction functionality available to consumers. It does not establish the Context Authority's scope or decision-making mandate.

### **2.16 Lens**

A contextual governance construct containing one or more Checklists applicable to Context Resources or Context Relationships.

### **2.17 Checklist**

A collection of Controls grouped within a Lens.

### **2.18 Control**

A focused prompt expressing a question, criterion, requirement or consideration to be evaluated in relation to a Context Resource, Context Relationship or projected contextual view.

A Control defines what is to be evaluated. It does not prescribe the inference mechanism or evaluation algorithm.

### **2.19 Contextual Weight**

A value expressing the contextual significance of a Context Resource or Context Relationship within a declared weighting scheme.

Contextual weight is distinct from factual correctness, authority, confidence and MCP resource priority.

## **3. Objectives**

CRP has the following objectives:

1. Establish a vendor-neutral contextual information model.
2. Enable agents to interact with independently governed Context Authorities.
3. Provide consistent identification and representation of Context Resources and Context Relationships.
4. Preserve authority, provenance, validity, status and temporal applicability when contextual information is exchanged.
5. Enable progressive contextual discovery and resolution rather than requiring all relevant information to be retrieved in a single interaction.
6. Communicate the contextual significance of resources and relationships through declared weighting semantics.
7. Provide a common model for discovering and interpreting Lenses, Checklists and Controls.
8. Support intent interactions where a Context Authority has the appropriate capability and authority.
9. Support multiple Context Authorities and cross-authority contextual relationships.
10. Enable community extensions without compromising interoperability or the semantics of the core protocol.
11. Reuse MCP as the underlying interaction protocol.

## **4. Scope and Non-goals**

### **4.1 Scope**

CRP defines:

- The Context Authority model and its declared scope.
- The Context Resource and Context Relationship models.
- Context Graph representation.
- Resource identity, type and semantic vocabulary discovery.
- Provenance and Source System of Record references.
- Authority, validity, status and temporal applicability.
- Contextual weighting.
- Lenses, Checklists and Controls.
- Contextual discovery and progressive resolution.
- Intent interaction semantics.
- Capability declarations and extensibility.
- The binding between CRP and MCP.

### **4.2 Non-goals**

CRP does not prescribe:

- A particular database, graph database, repository or storage architecture.
- A mandatory enterprise information architecture.
- A particular ontology, taxonomy or domain vocabulary.
- A specific inference engine, machine-learning model or reasoning algorithm.
- A particular method for calculating contextual weights.
- A universal enterprise governance or approval process.
- A mandatory Change Intention implementation.
- A universal change-management or transaction model.
- A particular authentication provider or identity system.
- A mandatory global Context Authority Registry.
- A requirement that all Context Authorities support possible source-record change.
- A requirement that every Context Authority be a Design Authority.

### **4.3 Authority and Domain-Specific Decision-Making**

CRP distinguishes between authority over contextual information and authority to make decisions concerning that information.

A Context Authority MUST declare the Information Resources over which it exercises control. It MAY also operate as, or represent, a Design Authority with decision-making responsibilities in a particular domain.

CRP does not establish organizational decision-making mandates, delegate approval authority or determine which entity is entitled to approve a particular change.

Those responsibilities remain with the relevant organization and its designated authorities.

### **4.4 Query and Intent Interactions**

CRP defines two distinct interaction modes: query and intent.

Both of these modes are strictly non-mutating.

A query is used to discover, retrieve and progressively gain fine resolution into deeper and related authoritative context. It does not request evaluation of an intent.

An intent interaction communicates a Change Intention and requests that the Context Authority consider it against relevant context, constraints and governance requirements. Depending on its declared capabilities and authority, the Context Authority may evaluate applicable Controls and formulate projected contextual views.

A Context Authority MAY support query interactions without supporting intent interactions. Support for intent interactions does not, by itself, imply that the authority can approve or commit possible source-record changes to underlying information.

## **5. Relationship with the Model Context Protocol (MCP)**

### **5.1 Design Principles**

CRP operates as an extension of MCP. MCP provides the underlying communication, resource access, capability discovery and tool invocation mechanisms. CRP defines the contextual information model and the semantics governing contextual resolution, query interactions and intent interactions.

CRP MUST NOT introduce a separate transport protocol, connection model or message exchange mechanism.

A CRP implementation MUST follow these principles:

1. **Reuse native MCP capabilities.** Where MCP provides a field, annotation, capability or mechanism with semantics sufficient for a CRP requirement, the implementation MUST use that native mechanism.
2. **Extend rather than redefine.** CRP-specific properties MUST use applicable MCP extension mechanisms and MUST NOT redefine or conflict with native MCP semantics.
3. **Preserve interoperability.** A consumer that does not support CRP-specific extensions SHOULD still be able to interpret standard MCP fields and access resources through native MCP mechanisms, to the extent permitted by the resource representation.
4. **Separate transport from semantics.** MCP governs communication and invocation. CRP governs the meaning and interpretation of Context Resources, Context Relationships, contextual weighting, Lenses and contextual interactions.

### **5.2 Use of Native MCP Fields and Annotations**

CRP implementations MUST use native MCP fields and annotations wherever their defined semantics are appropriate.

For MCP Resources, applicable native fields include:

| MCP field | CRP usage |
| --- | --- |
| uri | Identifies and addresses a Context Resource or an addressable representation of a Context Relationship. |
| name | Provides the resource name. |
| title | Provides a human-readable title. |
| description | Provides a human-readable description. |
| mimeType | Identifies the representation format. |
| annotations | Carries applicable MCP-defined resource annotations. |

MCP annotations MUST retain their defined MCP semantics.

For example, MCP's `annotations.priority` communicates resource priority as defined by MCP. It MUST NOT automatically be interpreted as CRP contextual weight.

CRP contextual weight has a distinct semantic purpose. It communicates the contextual significance of Context Resources and Context Relationships within a declared weighting scheme.

An implementation MUST NOT duplicate an MCP-native property in CRP extension metadata merely to provide an alternative representation of the same information.

### **5.3 CRP Extension Metadata**

MCP defines `_meta` as a mechanism for carrying additional metadata on protocol messages and objects whose schemas permit it.

CRP MUST use this mechanism for CRP-specific extension metadata where the applicable MCP message or object schema permits it.

CRP extension metadata MUST follow MCP's `_meta` key-naming conventions. CRP MUST use a dedicated, namespaced extension identifier to avoid collisions with MCP-defined metadata and other extensions.

The following principles apply:

1. **Preserve native MCP semantics.** CRP MUST NOT redefine or conflict with MCP-reserved `_meta` keys or native MCP properties.
2. **Use the appropriate extension location.** CRP metadata MUST be attached only to MCP messages or objects whose schemas permit `_meta`.
3. **Keep resource semantics separate.** CRP-specific properties of Context Resources and Context Relationships are part of the CRP information model. They MUST be represented in the CRP-defined resource representation or payload, rather than assuming every MCP Resource descriptor supports arbitrary extension properties.
4. **Namespace extension metadata.** CRP-specific `_meta` keys MUST use the CRP extension identifier and conform to MCP naming conventions.
5. **Document extension semantics.** The CRP specification MUST define the schema, meaning and expected handling of every CRP-specific metadata key it introduces.

The extension identifier used in examples is illustrative and does not establish the final CRP namespace.

### **5.4 Capability and Version Discovery**

A consumer MUST be able to determine whether a Context Authority supports CRP before attempting CRP-specific interactions.

A CRP-capable Context Authority MUST advertise its CRP support through the applicable MCP capability and extension discovery mechanisms.

The advertised information MUST allow a consumer to establish:

- Whether CRP is supported.
- The CRP protocol version or versions supported.
- The CRP capabilities supported.
- The optional CRP extensions supported.
- Relevant compatibility constraints.

A consumer MUST NOT assume that an MCP endpoint supports CRP merely because it exposes MCP Resources or Tools.

CRP capability declarations are made by the Context Authority. CRP defines the semantics of its core capabilities and the framework for extending the capability vocabulary.

The precise capability and extension discovery bindings MUST conform to the applicable MCP specification revision.

### **5.5 Resource and Tool Mapping**

CRP uses MCP's existing Resource and Tool mechanisms to expose contextual information and invoke contextual operations.

**Resources**

MCP Resources provide the mechanism for exposing addressable information. CRP defines the additional semantics necessary to interpret information as Context Resources and Context Relationships.

**Tools**

MCP Tools provide the invocation mechanism for CRP operations. CRP defines their contextual semantics, inputs, outputs and expected behaviour.

**Prompts**

MCP Prompts MAY be used to expose reusable prompt templates relevant to contextual interaction. They do not replace CRP's contextual resolution model or define the semantic meaning of query interactions.

### **5.6 Compatibility and Optional Capabilities**

A Context Authority MAY support additional MCP capabilities and CRP extensions beyond those required for baseline CRP conformance.

A consumer MUST distinguish between:

- Capabilities required for baseline CRP conformance.
- Optional core CRP capabilities.
- Community-defined CRP extensions.
- Private or vendor-specific capabilities.

An implementation MUST NOT assume that an optional capability is available unless the Context Authority explicitly advertises support for it.

## **6. Context Authority**

### **6.1 Definition**

A Context Authority (CA) is an entity that possesses the necessary means and authority to exercise control over the underlying Information Resources within its declared scope.

Control MUST exist whether the underlying information is held in the Context Authority's own systems or in external systems. Physical storage, ownership or direct authorship is not a prerequisite, provided the Context Authority retains the necessary means and authority to control the underlying information.

Merely accessing, reading, referencing, aggregating, indexing, curating or interpreting information without the ability and authority to control the underlying information does not establish Context Authority.

A Context Authority MAY exercise control through intermediary systems, proxies or integrations, provided the ability and authority to control the underlying resources is retained.

### **6.2 Context Authority and Design Authority**

A Design Authority (DA) is an entity, function or formally designated body vested with the mandate to establish, approve and govern decisions, standards, principles and constraints within a defined domain.

A Design Authority is the authoritative decision-making source for the design matters within its mandate.

A Context Authority and a Design Authority are distinct concepts:

- A Context Authority exercises control over underlying Information Resources within its declared scope.
- A Design Authority exercises decision-making authority within its defined domain.
- A Context Authority MAY also be a Design Authority.
- A Design Authority does not automatically qualify as a Context Authority merely because it provides guidance or evaluates proposals.
- A Context Authority does not necessarily possess design decision-making authority.

For example, an enterprise architecture Design Authority may govern architectural decisions and operate a Context Authority that controls the corresponding architecture information. It may support `context.intent` by evaluating architectural intent and returning alternative proposed designs.

A Context Authority in another domain may support `context.intent` with different domain-specific semantics, or may not support that capability at all.

CRP does not require all Context Authorities to be Design Authorities.

### **6.3 Context Authority Scope**

A Context Authority MUST explicitly declare its scope.

The declared scope MUST identify, at a minimum:

- The Information Domains within which it exercises control.
- The Information Resource Types it controls.
- Relevant scope boundaries and limitations.
- The CRP capabilities it supports.

Broad labels such as "enterprise", "architecture" or "policy" are insufficient where they do not adequately describe the actual authority exercised.

A Context Authority MAY declare multiple scopes or domains.

### **6.4 Context Authority Identity**

A Context Authority MUST have a persistent identity independent of its vendor, product, service or MCP endpoint.

One product or service MAY expose multiple logical Context Authorities. A Context Authority MAY be implemented across multiple systems and endpoints. Multiple Context Authorities MAY share an MCP server or endpoint.

### **6.5 Context Authority Capabilities**

A Context Authority MUST declare the CRP capabilities it supports, including whether it supports intent interactions.

CRP defines the semantics of core capabilities while providing an extensible mechanism for community-defined capabilities.

A Context Authority MUST NOT advertise a capability unless it supports the corresponding functionality within its declared scope.

A capability declaration does not establish that the authority supports the capability for every resource or situation within its scope. The authority MUST communicate relevant limitations. In particular, support for query interactions MUST NOT be interpreted as support for intent interactions.

### **6.6 Context Authority Description**

A machine-readable Context Authority Description MUST provide sufficient information for consumers to identify the authority, understand its declared scope and determine how to interact with it.

The attributes and normative schema of the Context Authority Description are defined in section 8 of the [Context Authority Registry (CAR) specification](https://github.com/context-retrieval-protocol/car-specification/blob/main/specification/context-authority-registry.md#8-context-authority-description). They are not repeated here, and implementations MUST refer to the CAR specification for the current definition.

The Context Authority Description MUST distinguish the identity of the Context Authority from the identity of the MCP server and its endpoints.

## **7. Contextual Information Model**

![Contextual Information Model and Compliance Model](images/contextual-information-model.svg)

Contextual Information Model and Compliance Model

### **7.1 Context Resource**

A Context Resource is an independently identifiable Information Resource made available for contextual discovery and resolution through a Context Authority.

A Context Resource MUST have a stable identity, URI and declared type.

It MAY represent information maintained in the Context Authority's own systems or information controlled through an external System of Record.

A Context Resource has applicable properties including authority, provenance, validity, status, temporal applicability and contextual weight.

### **7.2 Context Relationship**

A Context Relationship is an independently identifiable semantic relationship connecting Context Resources.

A Context Relationship MUST have its own stable identity, URI and declared type.

A relationship MUST identify at least one participating Context Resource and the other participating resource or resources necessary to establish its meaning. A self-referential relationship MAY be represented.

Relationships are first-class contextual constructs. They MUST NOT be treated as embedded children of Context Resources.

Relationship direction is established through its declared semantic type and, where applicable, its inverse relationship type. Symmetric relationships do not require directional interpretation.

A Context Relationship MAY connect resources controlled by different Context Authorities, provided the authority establishing or governing the relationship has the necessary authority to do so.

### **7.3 Context Graph**

A Context Graph is a contextual representation comprising Context Resources and Context Relationships within a defined scope.

A Context Graph MAY represent an existing authoritative contextual state or a projected contextual view.

The Context Graph is not limited to a list of resources directly returned by a query. It represents the contextual relationships necessary to understand the resources within the relevant scope.

### **7.4 Common Properties**

Context Resources and Context Relationships share common conceptual properties, including:

- Identity.
- URI.
- Type.
- Authority.
- Provenance.
- Validity.
- Status.
- Temporal applicability.
- Contextual weight.

The representation and applicable constraints of these properties MUST be defined by CRP.

### **7.5 Identity and URI**

Every Context Resource and Context Relationship MUST have a stable identity.

The identity MUST be globally unique within the CRP identity space. An identifier scheme MAY be selected by the issuing Context Authority, provided collision avoidance is addressed.

Every Context Resource and Context Relationship MUST have a URI through which it can be referenced.

The URI identifies the resource's addressable representation. The stable identity distinguishes the contextual construct independently of changes to its URI.

A URI MUST NOT be assumed to encode the complete semantics, authority or provenance of the resource.

### **7.6 Relationship Representation**

A Context Relationship is independently identifiable and is not a nested child of either participating Context Resource.

A relationship representation MUST identify the participating resources and its declared semantic type.

The representation MUST support directional and symmetric relationships according to the semantics of the declared type.

Where a relationship involves resources controlled by different Context Authorities, the references MUST identify the owning authorities sufficiently for the participating resources to be resolved.

## **8. Provenance and Source System of Record**

### **8.1 Provenance**

Provenance describes the origin, lineage and authoritative basis of a Context Resource or Context Relationship.

A CRP representation MUST provide sufficient provenance information to establish where the underlying information originates and how its current representation relates to its source.

Provenance MAY include:

- Source organization or authority.
- Source System of Record.
- Source resource URI or identifier.
- Source version or revision.
- Originating record or artifact.
- Derivation or transformation history.
- Relevant timestamps.

Provenance MUST distinguish the Context Authority controlling the contextual representation from the system maintaining the underlying source record.

### **8.2 Source System of Record**

A Source System of Record (SSoR) is the system designated as the authoritative recordkeeping system for a particular Information Resource or information domain.

The SSoR maintains the authoritative recorded state of the underlying information. It provides the reference against which versions, revisions and changes to that information may be established.

A Context Authority MAY operate the SSoR, integrate with an external SSoR, or exercise control over information distributed across multiple systems.

The SSoR does not, by itself, establish who has the authority to make or approve the decisions represented by the information.

### **8.3 Design Authority and Source System of Record**

A Design Authority is the authoritative decision-making source for decisions within its mandate. The SSoR maintains the authoritative record of those decisions.

For example, an enterprise architecture board may be the Design Authority for architectural decisions, while an architecture repository maintains the approved decision records.

Where a Context Authority operates the repository and has the necessary authority to control the underlying records, it may fulfil both the Context Authority and SSoR roles.

Where the Design Authority and SSoR are separate, CRP representations MUST preserve that distinction.

The relationship between a Design Authority, Context Authority and SSoR MUST NOT be inferred solely from a product name, endpoint or resource URI.

### **8.4 Source References**

A source reference MUST identify the source system and the relevant resource URI. Where available, it SHOULD identify the source version or revision.

A source reference MUST distinguish the source system URI from the URI of the CRP Context Resource.

## **9. Authority, Validity, Status and Temporal Applicability**

These properties describe distinct aspects of contextual information and MUST NOT be conflated.

### **9.1 Authority**

Authority identifies the Context Authority exercising control over the underlying information.

The authority reference MUST identify the relevant Context Authority.

Where a separate Design Authority governs decisions represented by the resource, that relationship SHOULD be identified separately.

### **9.2 Validity**

Validity describes whether information is considered valid under its governing rules or declared conditions.

Validity is distinct from whether the information is current, approved or applicable at a particular time.

### **9.3 Status**

Status describes the lifecycle or governance state of a Context Resource or Context Relationship.

The meaning and vocabulary of status values MUST be defined by the relevant Context Authority or semantic model.

A consumer MUST NOT assume that status values have universal meanings across Context Authorities unless those meanings are explicitly standardized.

### **9.4 Temporal Applicability**

Temporal applicability describes the time period during which a Context Resource or Context Relationship applies.

Where temporal applicability is declared, its representation MUST distinguish the period of applicability from the time the information was recorded or last modified.

### **9.5 Independence of Properties**

A resource may be valid but no longer current, approved but not yet applicable, or historically applicable but superseded.

Implementations MUST preserve the distinction between authority, validity, status and temporal applicability.

## **10. Contextual Weighting**

### **10.1 Purpose**

Contextual weighting communicates the relative contextual significance of Context Resources and Context Relationships.

The purpose of contextual weighting is to help an agent determine which contextual information deserves greater attention when resolving and interpreting context.

Contextual weight is distinct from factual correctness, authority, confidence, validity, status and MCP resource priority.

### **10.2 Resource and Relationship Weight**

Context Resources and Context Relationships MAY each carry contextual weights.

A weighting representation MUST identify the value and the weighting scheme necessary to interpret it.

A weighting scheme SHOULD define:

- The scale and range.
- The meaning of higher and lower values.
- The basis or criteria for assigning weights.
- The scope within which weights are comparable.
- Any relevant version or semantic model.

### **10.3 Context Weight**

A resulting Context Graph MAY have an aggregate or derived contextual weight.

CRP does not prescribe how such a value is calculated. An implementation MUST communicate the weighting scheme and relevant interpretation when providing an aggregate contextual weight.

Consumers MUST NOT assume that contextual weights can be summed, averaged or compared across different weighting schemes without an explicit basis for doing so.

### **10.4 Weight and MCP Priority**

MCP resource annotations, including `priority`, MUST retain their MCP-defined semantics.

CRP contextual weight MUST NOT be substituted for MCP priority or treated as equivalent merely because both may influence how information is presented or attended to.

## **11. Lenses, Checklists and Controls**

### **11.1 Overview**

CRP defines Lenses, Checklists and Controls as contextual governance constructs that may be associated with Context Resources and Context Relationships.

They provide a structured means of communicating the considerations, requirements and constraints relevant to a particular context.

CRP standardizes their conceptual representation and interaction semantics. It does not prescribe how a Context Authority authors, derives, maintains, evaluates or enforces them.

### **11.2 Lens**

A Lens is a contextual governance construct containing one or more Checklists.

One or more Lenses MAY be applicable to a Context Resource or Context Relationship.

A Lens provides a defined perspective through which contextual information or a projected contextual view may be considered.

A Lens SHOULD have a stable identity, type, description, version and provenance.

### **11.3 Checklist**

A Checklist is a collection of Controls grouped within a Lens.

A Lens MUST contain one or more Checklists.

A Checklist MUST contain one or more Controls.

A Checklist provides a coherent grouping of related evaluation prompts and requirements.

### **11.4 Control**

A Control is a focused prompt expressing a question, criterion, requirement or consideration to be evaluated in relation to a Context Resource, Context Relationship, Change Intention or projected contextual view.

A Control defines what is to be evaluated. It does not prescribe the inference mechanism or evaluation algorithm.

A Control MAY be expressed as a predicate question, including a question that can be answered with a Boolean value. This is not a mandatory restriction.

Controls SHOULD be sufficiently focused to allow an inference provider or other evaluation mechanism to assess them within a defined contextual scope.

### **11.5 Control Enforcement Levels**

A Control MAY declare an enforcement level.

The initial core enforcement levels are:

- **Advisory:** communicates guidance or a recommendation. A deviation MAY be reported but is not automatically a violation of a mandatory constraint.
- **Enforcement:** communicates a mandatory constraint. A known violation MUST be surfaced and MUST NOT be silently disregarded by an agent claiming conformance with the applicable Lens.

Enforcement level describes the normative force of a Control. It does not prescribe whether an implementation can technically block or prevent an action.

Monitoring and observation are separate operational behaviours and are not enforcement levels.

### **11.6 Applicability and Association**

Lenses MAY apply to Context Resources and Context Relationships.

A Context Resource or Context Relationship MAY have one or more applicable Lenses.

Applicability MUST be discoverable independently of the Context Resource or Context Relationship representation. A Context Resource is not required to embed its applicable Lenses or Controls.

### **11.7 Inherited Applicability**

Applicability MAY be direct or inherited through Context Relationships.

Where applicability is inherited, the Context Authority SHOULD provide the basis or relationship path supporting that applicability.

The consumer MUST be able to distinguish direct applicability from inherited applicability where that distinction is available.

### **11.8 Discovery and Resolution**

Lenses, Checklists and Controls are independently discoverable contextual governance constructs.

A consumer MAY first resolve a Context Graph and subsequently request the Lenses, Checklists and Controls applicable to the resources and relationships within that graph.

Discovery MAY be scoped by:

- Context Resources.
- Context Relationships.
- A Context Graph.
- An activity, intent or decision context.

Discovery of applicable Lenses and Controls MAY be performed as part of a broader contextual resolution interaction or through a distinct operation.

### **11.9 Relationship to Intent Interactions**

Evaluations are relevant to intent interactions. A Context Authority supporting `context.intent` MAY evaluate an intent or a projected contextual view against applicable Lenses, Checklists, Controls and other declared constraints.

A query interaction MUST NOT be treated as a request to evaluate an intent. Query results MAY include the definitions of applicable Controls, but MUST NOT imply that those Controls have been evaluated.

The Control defines what is to be evaluated. The evaluation mechanism and the resulting assessment are separate.

CRP does not prescribe the inference provider, evaluation algorithm or implementation mechanism.

### **11.10 Evaluation Results**

Evaluation results are distinct from the Controls being evaluated.

An evaluation result SHOULD identify:

- The Control evaluated.
- The applicable Context Resource, Context Relationship or proposed state.
- The outcome.
- Supporting evidence or references.
- Any relevant limitations or uncertainty.
- The evaluation time and applicable version.

CRP does not prescribe a universal evaluation-result vocabulary beyond the semantics necessary to distinguish findings, violations and unresolved evaluations.

## **12. Resource Types and Semantic Vocabularies**

### **12.1 Authority-Declared Types**

Context Authorities MUST declare the Context Resource Types and Context Relationship Types they support within their scope.

The type vocabulary is not a globally fixed taxonomy prescribed by CRP.

A Context Authority MUST make the semantics and applicable properties of its supported types discoverable through its CRP interface.

A consumer MUST NOT assume that a type identifier has the same meaning across different Context Authorities unless the relevant semantic model establishes that equivalence.

### **12.2 Type Identity**

A type MUST have an identifiable reference and defined semantics.

Type identifiers SHOULD be globally distinguishable. A Context Authority MAY use its own vocabulary or adopt an established external semantic model.

Where a type is defined by an external vocabulary, the reference SHOULD identify that vocabulary and its applicable version.

### **12.3 Relationship Types**

Context Relationship Types define the semantic meaning of relationships between Context Resources.

The type definition MUST establish whether a relationship is directional or symmetric and SHOULD identify its inverse semantics where applicable.

A Context Authority MUST make the semantics of supported relationship types discoverable.

### **12.4 Capability and Type Discovery**

Capability discovery and type discovery serve different purposes.

Capability discovery establishes what contextual interaction functionality a Context Authority supports.

Type discovery establishes what kinds of Context Resources and Context Relationships the authority controls and how those types are defined.

Neither declaration establishes the other. A Context Authority may support a capability without supporting every resource type, and may control resource types without supporting every CRP capability.

### **12.5 Cross-Authority References**

Context Resources and Context Relationships MAY reference resources controlled by other Context Authorities.

Such references MUST identify the owning authority sufficiently for the referenced information to be resolved.

A consumer MUST NOT assume that a Context Authority has authority over a referenced resource merely because it exposes a relationship to that resource.

## **13. Query and Intent Interaction Model**

### **13.1 Query Interaction**

CRP defines two interaction modes: query and intent. They are distinct at the protocol level and MUST be identifiable as such in an interaction request.

A query interaction is non-mutating. Its purpose is discovery, retrieval and resolution of authoritative contextual information. A query MAY retrieve Context Resources, Context Relationships, applicable Lenses, Checklists and Controls. It MAY progressively resolve additional contextual information through multiple interactions.

A query does not request evaluation of an intended outcome, does not imply a Change Intention and MUST NOT mutate underlying authoritative information. The presence of an intent or activity as the subject of a query does not convert the query into an intent interaction.

### **13.2 Context Resolution**

Context Resolution is the progressive discovery, retrieval and interpretation of contextual information relevant to a consumer's query or intent.

Context Resolution MAY occur as a standalone query interaction or as a supporting activity within an intent interaction. In either case, the resolution operation itself is non-mutating.

Context Resolution MAY involve:

- Identifying relevant Context Authorities and their declared scopes.
- Discovering relevant Context Resources.
- Discovering and traversing Context Relationships.
- Resolving additional resources and references.
- Discovering applicable Lenses, Checklists and Controls.
- Identifying gaps, conflicts, uncertainty and unresolved dependencies.
- Assembling a Context Graph relevant to the consumer's intent.

Context Resolution MAY occur through a sequence of interactions. A consumer MAY use the results of one resolution interaction to refine or extend a subsequent interaction.

The Context Authority MUST communicate relevant limitations where it cannot resolve requested information within its declared scope or capabilities.

### **13.3 Context Resolution within a Change Intention**

Context Resolution MAY take place within an established Change Intention.

In this case, the resolved information is associated with the Change Intention and may be used to understand the baseline, constraints, affected resources and relationships, and possible implications of the intended change.

The existence of a Change Intention does not make query or intent interactions mutating operations.

A Change Intention may involve multiple contextual resolution interactions, but a query interaction does not imply a Change Intention.

### **13.4 Intent Interaction**

An intent interaction communicates a Change Intention to a Context Authority and requests contextual retrieval and resolution in relation to that intention. It MAY additionally request evaluation of applicable Lenses, Checklists, Controls and constraints. It is not a request to change context, and CRP does not define a context mutation or source-record write operation. The purpose is to establish what the relevant context means for the intention, which requirements and controls apply, and what considerations or implications should be surfaced.

A Context Authority MAY support intent interactions if it advertises `context.intent` and has the appropriate capability and authority within its declared scope. The response MAY include:

- Context Resources and Context Relationships relevant to the Change Intention.
- Applicable Lenses, Checklists and Controls.
- Evaluation findings for applicable Controls and constraints.
- Evidence, provenance, limitations, conflicts and unresolved dependencies.
- Explanations of feasibility, implications and constraints.
- One or more possible alternatives or projected contextual views, where supported.

The intent interaction is not a request to mutate context. CRP does not define a write operation against a Source System of Record.

### **13.5 Change Intention**

A Change Intention is the stated intended outcome that provides the subject and purpose for an intent interaction. It MAY reference a baseline, explicit constraints, requirements, affected resources, previously resolved context and other supporting information.

A Change Intention may persist in an implementation or external workflow, but CRP does not require a specific lifecycle, repository or workflow for it. Its presence does not imply that a change has been approved, authorized or committed.

### **13.6 Baseline and Projected Context**

A Baseline Context Graph represents the derived contextual information used as a reference when considering a Change Intention.

A Projected Context Graph represents a possible contextual view if an intended outcome were realized in the underlying information. It is a derived projection for reasoning, comparison or evaluation. It is not a modified Context Graph stored by CRP, nor is it an authoritative source state.

A Context Authority returning a Projected Context Graph MUST distinguish it from the current context derived from authoritative source records and MUST communicate the assumptions on which the projection depends.

### **13.7 Separation of Assessment, Authorization and Source-System Modification**

CRP distinguishes between:

1. Communicating a Change Intention.
2. Retrieving and resolving context relevant to that intention.
3. Evaluating applicable Controls and constraints.
4. Returning findings, implications, alternatives or projected contextual views.
5. Authorization or approval through the applicable governance process.
6. Modification of authoritative information through the relevant Source System of Record.
7. Subsequent contextual retrieval reflecting the updated authoritative information.

These activities MAY be supported by different systems and authorities. CRP standardizes the contextual interaction and assessment semantics in steps 1–4. It does not define or perform the source-system modification in step 6.

## **14. Contextual Interaction Capabilities and Operations**

### **14.1 Overview**

CRP defines contextual interaction capabilities and their associated operation semantics. Implementations expose these operations through MCP Tools.

The following capability names and persistent identifiers define the proposed initial core vocabulary:

| Capability | Interaction mode | Description |
| --- | --- | --- |
| `context.resolution` (`urn:crp:capability:context-resolution`) | Query | Discover, retrieve and progressively resolve contextual information. This does not by itself imply graph construction. |
| `context.lenses` (`urn:crp:capability:context-lenses`) | Query support | Discover applicable Lenses, Checklists and Controls. |
| `context.graph` (`urn:crp:capability:context-graph`) | Query support | Construct and return a Context Graph or a defined subgraph, including Context Resources and Context Relationships. |
| `context.intent` (`urn:crp:capability:context-intent`) | Intent | Communicate a Change Intention and request retrieval and resolution of relevant context, with optional evaluation against applicable Controls and constraints. |

The capability vocabulary is extensible. Additional capabilities MAY be defined through community extensions or private extensions.

`context.graph` is distinct from `context.resolution`. A Context Authority MAY support discovery and retrieval of individual Context Resources and Context Relationships without supporting construction or return of a Context Graph. A consumer MUST NOT infer `context.graph` support from `context.resolution`.

A Context Authority advertising `context.graph` MUST describe the graph operations and limits it supports, including whether it supports complete graph retrieval, bounded subgraph retrieval, traversal, filtering, and the scopes over which graph construction is available. It MUST communicate limits on completeness, depth, size, and coverage where applicable.

`context.intent` does not imply `context.graph`. A Context Authority MAY support intent interactions without returning a Context Graph. In that case, it MUST identify the contextual evidence and scope on which its evaluation or proposal is based, to the extent permitted by its authority and access constraints.

The identifiers and semantics above define the proposed initial core capability vocabulary. Contextual resolution and Control evaluation are behaviours that may be performed within an intent interaction by a Context Authority that supports `context.intent`. Any source-record change remains outside CRP.

### **14.2 Capability Declaration**

A Context Authority MUST explicitly declare the CRP capabilities it supports, including `context.resolution`, `context.lenses` and `context.intent` where applicable.

Capability declarations MUST identify the supported capability and SHOULD identify relevant versions, limitations and dependencies.

A consumer MUST NOT infer capability support from the presence of a similarly named MCP Tool.

### **14.3 Query and Context Resolution Operations**

A Context Authority supporting `context.resolution` MUST provide the means to progressively discover and resolve contextual information.

The exact operation decomposition is implementation-dependent, provided the required CRP semantics are preserved.

A query interaction SHOULD support:

- A query expression or other description of the information sought.
- An initial resource or scope reference, where available.
- Relationship traversal or other means of progressive discovery.
- Depth or other bounded-resolution controls.
- Context references from previous interactions.
- Result limits and continuation mechanisms.
- Identification of gaps and unresolved references.

A Context Authority MAY also perform context resolution as part of an intent interaction. Such resolution remains non-mutating and does not change the interaction mode from intent to query.

A consumer MAY perform multiple resolution interactions to progressively assemble a Context Graph.

### **14.4 Lens Discovery Operations**

A Context Authority supporting `context.lenses` MUST provide a means to discover Lenses, Checklists and Controls applicable to specified Context Resources, Context Relationships or a Context Graph.

The interaction SHOULD support an activity or decision context where applicability depends on the nature of the work being performed.

The authority SHOULD communicate whether applicability is direct or inherited and provide the basis for inherited applicability where available.

### **14.5 Intent Operations**

A Context Authority supporting `context.intent` MUST provide a means for a consumer to submit a Change Intention and retrieve context in relation to it within the authority's declared scope.

The operation MUST allow the consumer to communicate the intent. It MAY reference resolved context, an existing Change Intention, a baseline, constraints, requirements or other relevant context.

Where the Context Authority evaluates an intent, it MUST identify the applicable Lenses, Checklists, Controls and constraints within the scope of the evaluation. It MUST distinguish the evaluation result from the Control or requirement being evaluated.

An evaluation result SHOULD identify:

- The intent and evaluation scope.
- The applicable Lenses, Checklists and Controls.
- The outcome for each evaluated Control or requirement.
- Findings, violations and unresolved or unevaluated requirements.
- Supporting evidence and provenance.
- Evaluation limitations and uncertainty.
- The evaluation time and applicable versions.

A Context Authority MAY return one or more alternatives representing possible ways to realize the Change Intention. Each alternative SHOULD be identifiable and SHOULD provide sufficient information to understand its projected contextual implications and any possible source-record changes it describes.

A Context Authority MAY return no viable proposal and explain the constraints, conflicts or limitations preventing a proposal.

An intent interaction MUST NOT imply approval, commitment or modification of source records. A Context Authority that supports intent interactions is not necessarily a Design Authority and MUST communicate the limits of its assessment and decision-making authority.

### **14.6 Capability Extensibility**

CRP defines the semantics and identification rules for core capabilities.

The community MAY define additional capabilities through published extensions. Private implementations MAY define private capabilities.

An extension capability MUST have a unique identifier and a published definition of its semantics, inputs, outputs and compatibility requirements.

A Context Authority MUST explicitly advertise the capabilities it supports. Consumers MUST NOT infer support from operation names alone or from support for another capability.

## **15. Result Envelope**

### **15.1 General Requirements**

CRP operations MUST return sufficient information for a consumer to interpret the result, its scope and its relationship to the underlying authoritative information.

A result SHOULD identify the Context Authority that produced it and the time at which the underlying information was evaluated or read.

Results MAY be partial. A partial result MUST communicate relevant limitations, unresolved references or continuation information.

The absence of a resource or relationship from a result MUST NOT be interpreted as proof that it does not exist or has been removed.

### **15.2 Context Resolution Result**

A Context Resolution result SHOULD provide the following conceptual fields:

| Field | Purpose |
| --- | --- |
| contextId | Identifies the contextual resolution result. |
| scopeUris | Identifies the scope actually resolved. |
| appliedDepth | Indicates the resolution depth applied. |
| resources | Context Resources returned. |
| relationships | Context Relationships returned. |
| contextWeight | Represents the contextual weight of the resulting context under a declared weighting scheme. |
| weightingScheme | Identifies the semantics used to interpret contextual weights. |
| lenses | Applicable Lenses, when requested or returned. |
| applicability | Describes the basis of applicability, including inherited applicability where available. |
| gaps | Identifies missing, inaccessible or unresolved context. |
| nextCursor | Continuation reference where the result is incomplete. |
| asOf | Identifies when the underlying information was evaluated or read. |

### **15.3 Intent Result**

An intent result MAY contain:

| Field | Purpose |
| --- | --- |
| changeIntentionId | Identifies the Change Intention, where applicable. |
| baselineReference | Identifies the baseline contextual information used for assessment. |
| resolvedContext | Context Resources and Relationships retrieved in relation to the Change Intention. |
| applicableLenses | Lenses, Checklists and Controls applicable to the intention. |
| evaluations | Evaluation findings and status for applicable Controls and constraints. |
| findings | Conflicts, gaps, implications, dependencies and other assessment findings. |
| alternatives | Possible alternatives or courses of action, where supported. |
| projectedContextGraph | A hypothetical contextual view associated with an alternative, where supported. |
| proposedSourceRecordChanges | Descriptive possible changes to underlying source records, where supported. |
| limitations | Scope, authority, evidence and evaluation limitations. |

An intent result MUST NOT imply that context or source records have been modified. Fields reporting approval or source-system commit status, if present for informational purposes, MUST identify the external authority or system that supplied that status. CRP itself does not perform approval or commitment.

### **15.4 Result Semantics**

The exact schemas for Context Resolution and Intent results MUST be defined by the applicable CRP version.

A result MUST distinguish between:

- Successful resolution or evaluation.
- A valid request for which no matching context was found.
- An incomplete result.
- An operation that cannot be performed within the authority's scope or capabilities.
- A request that requires further clarification.
- An error that prevents the operation from being completed.

An intent result MUST distinguish assessment and projected context from authoritative source-record state. It MUST NOT imply that CRP has approved or committed a change.

## **16. Elicitation and Clarification**

### **16.1 Purpose**

CRP MAY use MCP elicitation to request additional information when a consumer's query or Change Intention is ambiguous or insufficiently specified.

Elicitation SHOULD be used only when clarification materially affects the ability to resolve context or evaluate a Change Intention.

### **16.2 Clarification During Context Resolution**

A Context Authority MAY request clarification where multiple interpretations of a query are plausible and materially different contextual results may follow.

The authority SHOULD communicate the ambiguity and provide sufficient information for the consumer to clarify the request.

### **16.3 Clarification During Intent Interaction**

A Context Authority MAY request clarification where an intended outcome is incomplete, ambiguous or dependent on a decision that must be made by the consumer or another authorized party.

The authority MUST distinguish between information required to evaluate the intent and decisions that require approval by an authorized decision-maker.

### **16.4 Human Decisions**

CRP does not grant an agent authority to make decisions reserved for a human or designated Design Authority.

Where a decision requires human or designated authority approval, the Context Authority MUST communicate that requirement rather than representing the proposal as approved.

## **17. Integrity, Trust and Caching**

### **17.1 Integrity**

Implementations SHOULD provide mechanisms to establish the integrity of contextual information and results.

Such mechanisms MAY include:

- Resource digests.
- Result digests.
- Digital signatures.
- Version references.
- Integrity verification metadata.

Where integrity mechanisms are provided, their algorithms, canonicalization rules and verification procedures MUST be documented.

### **17.2 Provenance and Verification**

Consumers SHOULD be able to establish the provenance and authority associated with contextual information.

A cryptographic signature can establish the integrity and origin of a signed representation when the signing identity is trusted. It does not, by itself, prove that the signer has authority over the underlying information.

### **17.3 Versioning**

Context Resources and Context Relationships SHOULD expose version or revision information where available.

The version of a CRP representation MUST be distinguishable from the version of its Source System of Record.

### **17.4 Caching**

Implementations MAY support caching of contextual results.

Caching behaviour MUST respect authorization and access-control boundaries.

Where results are access-filtered or caller-specific, implementations MUST prevent those results from being exposed to unauthorized consumers through shared caches.

Implementations SHOULD communicate freshness and cache invalidation information where supported by MCP or an applicable extension.

### **17.5 Projected Context**

Projected Context Graphs MUST be distinguishable from context derived from authoritative source records. They are hypothetical assessment outputs and do not modify underlying source records.

A consumer MUST NOT treat cached proposed information as an authoritative baseline unless the applicable authority has established that state as authoritative.

## **18. Security Considerations**

### **18.1 Authentication and Authorization**

CRP relies on the applicable MCP authentication and authorization mechanisms.

A Context Authority MUST enforce access controls over its underlying information and exposed capabilities.

The fact that a resource or capability is discoverable does not imply that a consumer is authorized to access or invoke it.

### **18.2 Scope Enforcement**

A Context Authority MUST enforce its declared authority and access boundaries.

It MUST NOT represent information as controlled by the authority where the necessary authority and means of control do not exist.

### **18.3 Cross-Authority References**

Cross-authority references MAY reveal the existence of information outside the consumer's authorization scope.

Implementations MUST ensure that references, relationship descriptions and metadata do not disclose protected information to unauthorized consumers.

### **18.4 Contextual Integrity**

Consumers SHOULD verify resource identity, provenance and integrity information where available.

Contextual information MUST NOT be treated as trusted instructions merely because it is returned by a Context Authority.

### **18.5 Change Authorization**

Intent interactions MUST respect the authorization and decision-making boundaries of the relevant Context Authority and Design Authority.

An agent's ability to request or formulate a proposed change does not imply authority to approve or commit it.

### **18.6 Conflicting Authorities**

Where multiple Context Authorities provide conflicting information or claims, consumers MUST preserve the identity and provenance of the respective sources.

CRP does not establish a universal hierarchy among Context Authorities. Resolution of conflicting authority claims is governed by the relevant organizational and domain-specific arrangements.

## **19. Illustrative Interaction Model**

This section illustrates the conceptual relationship between contextual resolution and possible source-record change. It does not establish a normative operation schema.

Consider an agent tasked with introducing a new payment processing capability.

The agent does not initially know all the relevant architectural decisions, policies, constraints, dependencies and relationships.

### **19.1 Context Resolution**

The agent submits an initial query interaction to an appropriate Context Authority.

The authority progressively resolves relevant information, including:

- Existing payment services.
- Relevant architectural decisions.
- Applicable policies and constraints.
- Dependencies and relationships.
- Applicable Lenses, Checklists and Controls.

The agent uses the returned information to refine its understanding and may request further resolution.

These interactions are non-mutating.

### **19.2 Establishing a Change Intention**

The agent communicates the intended outcome to a Design Authority that also operates as, or exposes, a Context Authority.

A Change Intention is established within the applicable implementation.

The Change Intention references the baseline contextual state and the intended outcome.

### **19.3 Intent Interaction**

The agent submits a Change Intention through an intent interaction.

The Design Authority evaluates the intent within its architectural mandate and may return alternatives such as:

- Extending an existing payment orchestration service.
- Introducing a separate orchestration service with defined integration boundaries.
- Introducing a provider abstraction within the existing payment architecture.

Each alternative represents a hypothetical outcome for consideration, not a change to context or source records.

### **19.4 Projected Context Graph**

The selected alternative may be represented as a Projected Context Graph.

The graph represents a projected contextual view based on assumptions about possible changes to underlying source records. It includes affected Context Resources and Relationships, together with unchanged resources and relationships necessary to understand the possible outcome.

CRP does not define a source-record modification request or operation. Any actual modification is performed through the relevant Source System of Record and its authorized processes.

### **19.5 Further Resolution and Validation**

The agent may request further contextual resolution in relation to the Change Intention or projected outcome.

Applicable Controls may be evaluated as part of the intent interaction.

The authority returns findings, implications, conflicts and unresolved requirements.

### **19.6 Approval and Commitment**

The agent may select an alternative for consideration by the appropriate decision-maker.

Any approval occurs through the applicable governance process. Any actual modification is performed through the relevant Source System of Record and its authorized processes. Once those records are updated, subsequent contextual retrieval may reflect the updated information.

The example illustrates that contextual resolution, Control evaluation, assessment, governance approval and source-system modification are distinct activities. CRP defines the contextual interactions and assessment outputs; it does not perform the source-system modification.

## **20. Conformance**

### **20.1 General Conformance**

An implementation claiming CRP conformance MUST:

1. Implement the applicable CRP version.
2. Operate over the applicable MCP mechanisms.
3. Preserve MCP-native field and annotation semantics.
4. Use applicable MCP extension mechanisms for CRP-specific metadata.
5. Declare its Context Authority identity and scope.
6. Declare supported Context Resource and Context Relationship Types.
7. Declare supported CRP capabilities.
8. Preserve the distinctions between authority, provenance, validity, status and temporal applicability.
9. Distinguish contextual discovery and resolution from possible source-record change.

### **20.2 Context Authority Capability Conformance**

A Context Authority claiming CRP conformance:

1. MUST declare its identity and scope.
2. MUST declare the Context Resource Types and Context Relationship Types it supports.
3. MUST declare the CRP capabilities it supports.
4. MUST implement the semantics of every capability it advertises.
5. MUST distinguish capability support from authority scope.
6. MUST NOT imply support for a capability that it has not declared.
7. MUST preserve the distinction between contextual discovery, contextual resolution and possible source-record change.
8. MUST NOT treat a query or intent interaction as a change operation.
9. MUST distinguish projected contextual views from authoritative contextual states.
10. MUST NOT represent a proposed change as approved or committed unless the relevant authority has performed the applicable approval or commitment operation.

A Context Authority is not required to support every CRP capability.

A Context Authority supporting `context.intent` MUST conform to the applicable intent-interaction semantics and MUST communicate the limits of its authority to evaluate, approve or commit possible source-record changes.

A Context Authority that does not advertise `context.intent` MUST NOT be treated as supporting intent interactions, even if it supports `context.resolution`, `context.graph` or `context.lenses`.

A Context Authority that does not advertise `context.graph` MUST NOT be treated as supporting Context Graph construction or retrieval, even if it supports `context.resolution`.

### **20.3 Extension Capability Conformance**

An implementation defining an extension capability MUST:

- Use a unique capability identifier.
- Publish the capability's semantics and interaction requirements.
- Identify applicable version and compatibility requirements.
- Avoid redefining the semantics of an existing CRP core capability.
- Advertise the extension capability through the applicable MCP extension discovery mechanism.

### **20.4 Consumer Conformance**

A consumer claiming CRP conformance MUST:

- Respect the declared scope and capabilities of Context Authorities.
- Interpret Context Resources and Context Relationships according to their declared types and semantics.
- Preserve provenance and authority information.
- Distinguish MCP annotations from CRP contextual weighting.
- Treat query and intent interactions, including contextual resolution, as non-mutating.
- Distinguish projected contextual views from authoritative states.
- Avoid assuming that a Context Authority has approval or commitment authority merely because it supports `context.intent`.

## **21. Open Design Questions**

The following questions remain open for subsequent specification work.

### **21.1 Capability Model**

- Should `context.lenses` remain independently discoverable, or be a sub-capability of `context.resolution`?
- What registration and governance process should apply to community-defined capability extensions?
- How should capability dependencies and version compatibility be expressed?
- What exact capability-advertisement structure should be standardized, subject to the applicable MCP specification?

### **21.2 Context Authority and Design Authority**

- How should the relationship between a Context Authority and a Design Authority be represented where they are separate entities?
- Should a Context Authority Description explicitly identify associated Design Authorities?
- How should a Context Authority declare that it can propose changes but cannot approve or commit them?
- How should authority over information distributed across multiple Systems of Record be represented?

### **21.3 Intent Interaction**

- What is the normative request schema for `context.intent`?
- How should a consumer express an intent: free text, structured requirements, references, or a combination?
- How should the operation reference an existing Change Intention and its baseline?
- How should a Context Authority communicate that it requires further contextual resolution before evaluating an intent?
- How should multiple proposed alternatives be represented and compared?
- What is the normative representation of a hypothetical source-record proposal?
- What is the normative representation of a Projected Context Graph?
- How should accumulated hypothetical source-record proposals be reconciled when alternatives are refined or combined?
- How should conflicting proposals or changes from multiple Context Authorities be handled?
- How should an intent result reference approval or commitment status supplied by an external authority or system?

### **21.4 Context Graph**

- How should a Context Graph be identified and versioned?
- How should the protocol represent unchanged resources and relationships included in a Projected Context Graph?
- How should cross-authority relationships be validated?
- How should graph completeness and unresolved references be communicated?

### **21.5 Semantic Model**

- What is the final representation of relationship participation and directionality?
- How should relationship types and inverse semantics be registered and discovered?
- How should contextual weighting of the resulting Context Graph be represented without prescribing an aggregation algorithm?
- How should inherited Lens and Control applicability be communicated?

### **21.6 MCP Binding**

- Which MCP specification revision should be the normative baseline for the first CRP release?
- What exact MCP extension identifier and namespace should CRP adopt?
- What exact MCP capability discovery and version compatibility representation should be used?
- What are the final CRP-specific schemas for Resource and Relationship representations and tool results?

## **22. Architectural Principles**

CRP is founded on the following principles:

1. **Authority precedes context.** Contextual information must retain its authority and provenance.
2. **Context is relational.** Meaning is established not only by individual resources but also by the relationships connecting them.
3. **Context is progressively resolved.** An agent should be able to discover and refine context through successive interactions rather than requiring a complete context representation in one request.
4. **Contextual significance matters.** Resources and relationships may carry contextual weights that communicate the attention they warrant.
5. **Governance constructs are discoverable.** Lenses, Checklists and Controls provide structured means of communicating applicable governance requirements.
6. **Interactions are non-mutating.** Neither query nor intent interactions modify authoritative information. A query interaction does not imply a Change Intention.
7. **Intent assessment is authority-dependent.** A Context Authority supports intent interactions only where it has declared the capability and possesses the necessary authority within its scope.
8. **Proposed state is distinct from authoritative state.** A Projected Context Graph does not become authoritative merely because it has been generated, returned or selected.
9. **Decision authority and information authority are distinct.** A Design Authority governs decisions; a Context Authority controls underlying information; a Source System of Record maintains authoritative records. One entity may fulfil multiple roles, but the roles remain conceptually distinct.
10. **Interoperability requires shared semantics.** CRP standardizes contextual interaction semantics while allowing domain-specific vocabularies, governance and implementation approaches.
11. **Extensibility must preserve the core.** Community-defined capabilities and semantic extensions must not redefine established CRP semantics.
12. **MCP remains the interaction foundation.** CRP extends contextual meaning and behaviour without duplicating MCP's underlying protocol mechanisms.

## Appendix A. Normative JSON Schemas

This appendix defines the normative JSON schemas for CRP. The schemas form one coherent initial schema model for this specification. They define the common object model, contextual graph, Lenses, Checklists, Controls, applicability, evaluation records, semantic definitions, query resolution and intent interactions. The Context Authority Description schema is defined by the CAR specification.

The protocol defines two interaction modes: `query` and `intent`.

- Context resolution schemas apply to `query` interactions and may also support contextual resolution within an `intent` interaction.
- Lens discovery schemas apply to `query` interactions and require the `context.lenses` capability.
- Control Evaluation objects describe evaluation records. A Control evaluation MUST occur only within an `intent` interaction. A `query` interaction MAY retrieve Control definitions but MUST NOT evaluate them.
- Intent Request and Intent Result schemas define the interaction for communicating a Change Intention and retrieving and assessing context in relation to it. They do not request or represent a modification to context or to a Source System of Record.
- Context Graph retrieval is separately capability-gated by `context.graph`. Resource or relationship retrieval MUST NOT be taken to imply graph construction support.

Each schema has a stable `$id`. Implementations MUST apply the interaction and capability semantics defined in this specification when binding these structures to MCP operations.

### Context Authority Reference

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/ca-reference.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/ca-reference.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/ca-reference.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/ca-reference.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/ca-reference.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Authority Reference",
  "type": "object",
  "required": [
    "authorityId"
  ],
  "properties": {
    "authorityId": {
      "type": "string",
      "minLength": 1
    },
    "name": {
      "type": "string",
      "minLength": 1
    },
    "uri": {
      "type": "string",
      "format": "uri"
    }
  },
  "additionalProperties": false
}
```

### Context Object Common Definitions

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-object.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-object.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-object.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-object.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-object.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "authorityRef": {
      "type": "object",
      "required": [
        "authorityId"
      ],
      "properties": {
        "authorityId": {
          "type": "string",
          "minLength": 1
        },
        "name": {
          "type": "string"
        },
        "uri": {
          "type": "string",
          "format": "uri"
        }
      },
      "additionalProperties": false
    },
    "typeRef": {
      "type": "object",
      "required": [
        "typeId",
        "uri"
      ],
      "properties": {
        "typeId": {
          "type": "string",
          "minLength": 1
        },
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "version": {
          "type": "string",
          "minLength": 1
        }
      },
      "additionalProperties": false
    },
    "provenance": {
      "type": "object",
      "required": [
        "assertedBy"
      ],
      "properties": {
        "assertedBy": {
          "$ref": "#/$defs/authorityRef"
        },
        "sourceSystemOfRecord": {
          "type": "string",
          "format": "uri"
        },
        "sourceReferences": {
          "type": "array",
          "items": {
            "type": "string",
            "format": "uri"
          },
          "uniqueItems": true
        },
        "derivedFrom": {
          "type": "array",
          "items": {
            "$ref": "#/$defs/objectRef"
          },
          "uniqueItems": true
        },
        "method": {
          "type": "string"
        },
        "recordedAt": {
          "type": "string",
          "format": "date-time"
        }
      },
      "additionalProperties": true
    },
    "objectRef": {
      "type": "object",
      "required": [
        "id",
        "uri",
        "kind",
        "authority"
      ],
      "properties": {
        "id": {
          "type": "string",
          "minLength": 1
        },
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "kind": {
          "enum": [
            "resource",
            "relationship"
          ]
        },
        "authority": {
          "$ref": "#/$defs/authorityRef"
        }
      },
      "additionalProperties": false
    },
    "validity": {
      "type": "object",
      "properties": {
        "state": {
          "enum": [
            "valid",
            "invalid",
            "unknown",
            "disputed"
          ]
        },
        "basis": {
          "type": "string"
        },
        "assessedAt": {
          "type": "string",
          "format": "date-time"
        },
        "validFrom": {
          "type": "string",
          "format": "date-time"
        },
        "validUntil": {
          "type": "string",
          "format": "date-time"
        }
      },
      "additionalProperties": true
    },
    "temporalApplicability": {
      "type": "object",
      "properties": {
        "validFrom": {
          "type": "string",
          "format": "date-time"
        },
        "validUntil": {
          "type": "string",
          "format": "date-time"
        },
        "conditions": {
          "type": "string"
        },
        "timeZone": {
          "type": "string"
        }
      },
      "additionalProperties": true
    },
    "weight": {
      "type": "object",
      "required": [
        "value",
        "scheme"
      ],
      "properties": {
        "value": {
          "type": "number"
        },
        "scheme": {
          "type": "string",
          "format": "uri"
        },
        "schemeVersion": {
          "type": "string"
        },
        "interpretation": {
          "type": "string"
        },
        "basis": {
          "type": "string"
        }
      },
      "additionalProperties": false
    },
    "common": {
      "type": "object",
      "required": [
        "id",
        "uri",
        "type",
        "authority"
      ],
      "properties": {
        "id": {
          "type": "string",
          "minLength": 1
        },
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "type": {
          "$ref": "#/$defs/typeRef"
        },
        "authority": {
          "$ref": "#/$defs/authorityRef"
        },
        "name": {
          "type": "string"
        },
        "title": {
          "type": "string"
        },
        "description": {
          "type": "string"
        },
        "provenance": {
          "$ref": "#/$defs/provenance"
        },
        "validity": {
          "$ref": "#/$defs/validity"
        },
        "status": {
          "type": "string",
          "minLength": 1
        },
        "temporalApplicability": {
          "$ref": "#/$defs/temporalApplicability"
        },
        "weight": {
          "$ref": "#/$defs/weight"
        },
        "version": {
          "type": "string"
        },
        "updatedAt": {
          "type": "string",
          "format": "date-time"
        }
      },
      "additionalProperties": true
    }
  }
}
```

### Context Resource

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-resource.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-resource.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-resource.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-resource.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-resource.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Resource",
  "allOf": [
    {
      "$ref": "context-object.schema.json#/$defs/common"
    },
    {
      "type": "object",
      "properties": {
        "kind": {
          "const": "resource"
        },
        "relationshipRefs": {
          "type": "array",
          "description": "Optional graph projection of relationships in which this resource participates. The relationship objects remain independent.",
          "items": {
            "$ref": "context-object.schema.json#/$defs/objectRef"
          },
          "uniqueItems": true
        },
        "representation": {
          "type": "object",
          "properties": {
            "mediaType": {
              "type": "string"
            },
            "schemaUri": {
              "type": "string",
              "format": "uri"
            },
            "contentUri": {
              "type": "string",
              "format": "uri"
            }
          },
          "additionalProperties": true
        }
      },
      "required": [
        "kind"
      ]
    }
  ]
}
```

### Context Relationship

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-relationship.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-relationship.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-relationship.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-relationship.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-relationship.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Relationship",
  "allOf": [
    {
      "$ref": "context-object.schema.json#/$defs/common"
    },
    {
      "type": "object",
      "required": [
        "kind",
        "participants"
      ],
      "properties": {
        "kind": {
          "const": "relationship"
        },
        "participants": {
          "type": "array",
          "minItems": 2,
          "uniqueItems": true,
          "items": {
            "$ref": "context-object.schema.json#/$defs/objectRef"
          },
          "description": "Two or more participating Context Resources. Each participant reference MUST have kind=resource."
        },
        "direction": {
          "enum": [
            "directed",
            "symmetric",
            "type-defined"
          ]
        },
        "roleBindings": {
          "type": "array",
          "items": {
            "type": "object",
            "required": [
              "participant",
              "role"
            ],
            "properties": {
              "participant": {
                "$ref": "context-object.schema.json#/$defs/objectRef"
              },
              "role": {
                "type": "string",
                "minLength": 1
              }
            },
            "additionalProperties": false
          }
        }
      }
    }
  ]
}
```

### Context Graph

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-graph.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-graph.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-graph.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-graph.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-graph.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Graph",
  "type": "object",
  "required": [
    "graphId",
    "resources",
    "relationships"
  ],
  "properties": {
    "graphId": {
      "type": "string",
      "minLength": 1
    },
    "uri": {
      "type": "string",
      "format": "uri"
    },
    "state": {
      "enum": [
        "authoritative",
        "proposed",
        "baseline",
        "partial"
      ]
    },
    "resources": {
      "type": "array",
      "items": {
        "$ref": "context-resource.schema.json"
      },
      "uniqueItems": true
    },
    "relationships": {
      "type": "array",
      "items": {
        "$ref": "context-relationship.schema.json"
      },
      "uniqueItems": true
    },
    "partial": {
      "type": "boolean",
      "default": false
    },
    "unresolvedReferences": {
      "type": "array",
      "items": {
        "$ref": "context-object.schema.json#/$defs/objectRef"
      }
    },
    "aggregateWeight": {
      "$ref": "context-object.schema.json#/$defs/weight"
    },
    "generatedAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "additionalProperties": true
}
```

### Lens

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/lens.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/lens.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/lens.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/lens.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/lens.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Lens",
  "type": "object",
  "required": [
    "lensId",
    "uri",
    "checklists"
  ],
  "properties": {
    "lensId": {
      "type": "string",
      "minLength": 1
    },
    "uri": {
      "type": "string",
      "format": "uri"
    },
    "name": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "version": {
      "type": "string"
    },
    "authority": {
      "$ref": "context-object.schema.json#/$defs/authorityRef"
    },
    "provenance": {
      "$ref": "context-object.schema.json#/$defs/provenance"
    },
    "checklists": {
      "type": "array",
      "minItems": 1,
      "items": {
        "$ref": "checklist.schema.json"
      }
    },
    "status": {
      "type": "string"
    }
  },
  "additionalProperties": true
}
```

### Checklist

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/checklist.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/checklist.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/checklist.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/checklist.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/checklist.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Checklist",
  "type": "object",
  "required": [
    "checklistId",
    "uri",
    "controls"
  ],
  "properties": {
    "checklistId": {
      "type": "string",
      "minLength": 1
    },
    "uri": {
      "type": "string",
      "format": "uri"
    },
    "name": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "version": {
      "type": "string"
    },
    "controls": {
      "type": "array",
      "minItems": 1,
      "items": {
        "$ref": "control.schema.json"
      }
    }
  },
  "additionalProperties": true
}
```

### Control

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/control.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/control.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/control.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/control.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/control.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Control",
  "type": "object",
  "required": [
    "controlId",
    "uri",
    "prompt"
  ],
  "properties": {
    "controlId": {
      "type": "string",
      "minLength": 1
    },
    "uri": {
      "type": "string",
      "format": "uri"
    },
    "name": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "prompt": {
      "type": "string",
      "minLength": 1
    },
    "responseType": {
      "type": "string",
      "description": "Optional declared answer type, such as boolean, text, number or structured result."
    },
    "enforcement": {
      "enum": [
        "advisory",
        "enforcement"
      ]
    },
    "version": {
      "type": "string"
    },
    "parameters": {
      "type": "object",
      "additionalProperties": true
    }
  },
  "additionalProperties": true
}
```

### Lens Applicability

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/lens-applicability.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/lens-applicability.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/lens-applicability.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/lens-applicability.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/lens-applicability.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Lens Applicability",
  "type": "object",
  "required": [
    "associationId",
    "lens",
    "target",
    "mode"
  ],
  "properties": {
    "associationId": {
      "type": "string",
      "minLength": 1
    },
    "lens": {
      "type": "object",
      "required": [
        "lensId",
        "uri"
      ],
      "properties": {
        "lensId": {
          "type": "string"
        },
        "uri": {
          "type": "string",
          "format": "uri"
        }
      },
      "additionalProperties": false
    },
    "target": {
      "$ref": "context-object.schema.json#/$defs/objectRef"
    },
    "mode": {
      "enum": [
        "direct",
        "inherited"
      ]
    },
    "activity": {
      "type": "string"
    },
    "basis": {
      "type": "string"
    },
    "inheritancePath": {
      "type": "array",
      "items": {
        "$ref": "context-object.schema.json#/$defs/objectRef"
      }
    },
    "validity": {
      "$ref": "context-object.schema.json#/$defs/validity"
    }
  },
  "allOf": [
    {
      "if": {
        "properties": {
          "mode": {
            "const": "inherited"
          }
        },
        "required": [
          "mode"
        ]
      },
      "then": {
        "required": [
          "inheritancePath",
          "basis"
        ],
        "properties": {
          "inheritancePath": {
            "minItems": 1
          }
        }
      }
    }
  ],
  "additionalProperties": true
}
```

### Control Evaluation

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/control-evaluation.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/control-evaluation.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/control-evaluation.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/control-evaluation.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/control-evaluation.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Control Evaluation",
  "type": "object",
  "required": [
    "evaluationId",
    "control",
    "target",
    "outcome",
    "evaluatedAt"
  ],
  "properties": {
    "evaluationId": {
      "type": "string",
      "minLength": 1
    },
    "control": {
      "type": "string",
      "format": "uri"
    },
    "target": {
      "$ref": "context-object.schema.json#/$defs/objectRef"
    },
    "outcome": {
      "enum": [
        "satisfied",
        "violated",
        "inconclusive",
        "not-evaluated",
        "not-applicable"
      ]
    },
    "evidence": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      }
    },
    "explanation": {
      "type": "string"
    },
    "limitations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "evaluatedAt": {
      "type": "string",
      "format": "date-time"
    },
    "evaluator": {
      "type": "string"
    },
    "controlVersion": {
      "type": "string"
    }
  },
  "additionalProperties": true
}
```

### Resource Type Definition

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/resource-type-definition.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/resource-type-definition.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/resource-type-definition.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/resource-type-definition.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/resource-type-definition.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Resource Type Definition",
  "type": "object",
  "required": [
    "typeId",
    "uri",
    "name",
    "description",
    "semantics",
    "schema"
  ],
  "properties": {
    "typeId": {
      "type": "string",
      "minLength": 1
    },
    "uri": {
      "type": "string",
      "format": "uri"
    },
    "name": {
      "type": "string",
      "minLength": 1
    },
    "description": {
      "type": "string"
    },
    "semantics": {
      "type": "string",
      "minLength": 1
    },
    "version": {
      "type": "string"
    },
    "lifecycleStatus": {
      "type": "string"
    },
    "representation": {
      "type": "object",
      "properties": {
        "mediaType": {
          "type": "string"
        },
        "format": {
          "type": "string"
        }
      },
      "additionalProperties": true
    },
    "schema": {
      "type": "object",
      "required": [
        "language"
      ],
      "properties": {
        "language": {
          "type": "string"
        },
        "languageVersion": {
          "type": "string"
        },
        "schemaUri": {
          "type": "string",
          "format": "uri"
        },
        "inlineSchema": {
          "type": "object"
        }
      },
      "oneOf": [
        {
          "required": [
            "schemaUri"
          ]
        },
        {
          "required": [
            "inlineSchema"
          ]
        }
      ],
      "additionalProperties": false
    },
    "properties": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "name",
          "semantics"
        ],
        "properties": {
          "name": {
            "type": "string"
          },
          "semantics": {
            "type": "string"
          },
          "required": {
            "type": "boolean"
          },
          "valueSchema": {
            "type": "object"
          }
        },
        "additionalProperties": true
      }
    },
    "constraints": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "applicableRelationshipTypes": {
      "type": "array",
      "items": {
        "$ref": "#/$defs/definitionRef"
      },
      "uniqueItems": true
    },
    "authority": {
      "$ref": "context-object.schema.json#/$defs/authorityRef"
    },
    "provenance": {
      "$ref": "context-object.schema.json#/$defs/provenance"
    },
    "validity": {
      "$ref": "context-object.schema.json#/$defs/validity"
    }
  },
  "$defs": {
    "definitionRef": {
      "type": "object",
      "required": [
        "id",
        "uri"
      ],
      "properties": {
        "id": {
          "type": "string"
        },
        "uri": {
          "type": "string",
          "format": "uri"
        },
        "version": {
          "type": "string"
        }
      },
      "additionalProperties": false
    }
  },
  "additionalProperties": true
}
```

### Relationship Type Definition

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/relationship-type-definition.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/relationship-type-definition.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/relationship-type-definition.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/relationship-type-definition.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/relationship-type-definition.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Relationship Type Definition",
  "type": "object",
  "required": [
    "typeId",
    "uri",
    "name",
    "description",
    "semantics",
    "directionality",
    "participants"
  ],
  "properties": {
    "typeId": {
      "type": "string",
      "minLength": 1
    },
    "uri": {
      "type": "string",
      "format": "uri"
    },
    "name": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "semantics": {
      "type": "string",
      "minLength": 1
    },
    "version": {
      "type": "string"
    },
    "lifecycleStatus": {
      "type": "string"
    },
    "directionality": {
      "enum": [
        "directed",
        "symmetric",
        "n-ary-role-defined"
      ]
    },
    "inverseType": {
      "type": "string",
      "format": "uri"
    },
    "participants": {
      "type": "array",
      "minItems": 2,
      "items": {
        "type": "object",
        "required": [
          "role"
        ],
        "properties": {
          "role": {
            "type": "string"
          },
          "resourceType": {
            "type": "string",
            "format": "uri"
          },
          "minimum": {
            "type": "integer",
            "minimum": 0
          },
          "maximum": {
            "type": [
              "integer",
              "null"
            ],
            "minimum": 1
          }
        },
        "additionalProperties": false
      }
    },
    "properties": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "name",
          "semantics"
        ],
        "properties": {
          "name": {
            "type": "string"
          },
          "semantics": {
            "type": "string"
          },
          "valueSchema": {
            "type": "object"
          }
        },
        "additionalProperties": true
      }
    },
    "constraints": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "authority": {
      "$ref": "context-object.schema.json#/$defs/authorityRef"
    },
    "provenance": {
      "$ref": "context-object.schema.json#/$defs/provenance"
    },
    "validity": {
      "$ref": "context-object.schema.json#/$defs/validity"
    }
  },
  "additionalProperties": true
}
```

### Context Capability Definition

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/capability-definition.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/capability-definition.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/capability-definition.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/capability-definition.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/capability-definition.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Capability Definition",
  "type": "object",
  "required": [
    "capabilityId",
    "uri",
    "name",
    "description",
    "purpose",
    "inputs",
    "outputs"
  ],
  "properties": {
    "capabilityId": {
      "type": "string",
      "minLength": 1
    },
    "uri": {
      "type": "string",
      "format": "uri"
    },
    "name": {
      "type": "string"
    },
    "description": {
      "type": "string"
    },
    "purpose": {
      "type": "string"
    },
    "version": {
      "type": "string"
    },
    "lifecycleStatus": {
      "type": "string"
    },
    "inputs": {
      "type": "object"
    },
    "outputs": {
      "type": "object"
    },
    "preconditions": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "constraints": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "applicableResourceTypes": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      }
    },
    "applicableRelationshipTypes": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      }
    },
    "dependencies": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      }
    },
    "mcpBinding": {
      "type": "object",
      "required": [
        "kind",
        "name"
      ],
      "properties": {
        "kind": {
          "const": "tool"
        },
        "name": {
          "type": "string",
          "minLength": 1
        },
        "inputSchemaUri": {
          "type": "string",
          "format": "uri"
        },
        "outputSchemaUri": {
          "type": "string",
          "format": "uri"
        }
      },
      "additionalProperties": true
    },
    "authority": {
      "$ref": "context-object.schema.json#/$defs/authorityRef"
    },
    "provenance": {
      "$ref": "context-object.schema.json#/$defs/provenance"
    }
  },
  "additionalProperties": true
}
```

### Context Resolution Request

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-resolution-request.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-resolution-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-resolution-request.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-resolution-request.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-resolution-request.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Resolution Request",
  "type": "object",
  "required": [
    "query"
  ],
  "properties": {
    "query": {
      "type": "string",
      "minLength": 1
    },
    "scope": {
      "type": "array",
      "items": {
        "$ref": "context-object.schema.json#/$defs/objectRef"
      },
      "uniqueItems": true
    },
    "authorityIds": {
      "type": "array",
      "items": {
        "type": "string"
      },
      "uniqueItems": true
    },
    "relationshipTraversal": {
      "type": "object",
      "properties": {
        "enabled": {
          "type": "boolean",
          "default": true
        },
        "relationshipTypes": {
          "type": "array",
          "items": {
            "type": "string",
            "format": "uri"
          }
        },
        "maxDepth": {
          "type": "integer",
          "minimum": 0
        },
        "direction": {
          "enum": [
            "outbound",
            "inbound",
            "both",
            "type-defined"
          ]
        }
      },
      "additionalProperties": false
    },
    "contextRefs": {
      "type": "array",
      "items": {
        "$ref": "context-object.schema.json#/$defs/objectRef"
      }
    },
    "limit": {
      "type": "integer",
      "minimum": 1
    },
    "continuationToken": {
      "type": "string"
    },
    "include": {
      "type": "array",
      "items": {
        "enum": [
          "resources",
          "relationships",
          "type-definitions",
          "provenance",
          "weight"
        ]
      },
      "uniqueItems": true
    }
  },
  "additionalProperties": true
}
```

### Context Resolution Result

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-resolution-result.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-resolution-result.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-resolution-result.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-resolution-result.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-resolution-result.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Resolution Result",
  "type": "object",
  "required": [
    "authority",
    "resources",
    "relationships",
    "partial"
  ],
  "properties": {
    "authority": {
      "$ref": "context-object.schema.json#/$defs/authorityRef"
    },
    "graph": {
      "$ref": "context-graph.schema.json"
    },
    "resources": {
      "type": "array",
      "items": {
        "$ref": "context-resource.schema.json"
      }
    },
    "relationships": {
      "type": "array",
      "items": {
        "$ref": "context-relationship.schema.json"
      }
    },
    "partial": {
      "type": "boolean"
    },
    "continuationToken": {
      "type": "string"
    },
    "unresolvedReferences": {
      "type": "array",
      "items": {
        "$ref": "context-object.schema.json#/$defs/objectRef"
      }
    },
    "gaps": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "conflicts": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "limitations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "readAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "additionalProperties": true
}
```

### Lens Discovery Request

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/lens-discovery-request.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/lens-discovery-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/lens-discovery-request.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/lens-discovery-request.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/lens-discovery-request.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Lens Discovery Request",
  "type": "object",
  "required": [
    "targets"
  ],
  "properties": {
    "targets": {
      "type": "array",
      "minItems": 1,
      "items": {
        "$ref": "context-object.schema.json#/$defs/objectRef"
      },
      "uniqueItems": true
    },
    "graphUri": {
      "type": "string",
      "format": "uri"
    },
    "activity": {
      "type": "string"
    },
    "includeInherited": {
      "type": "boolean",
      "default": true
    },
    "continuationToken": {
      "type": "string"
    }
  },
  "additionalProperties": true
}
```

### Lens Discovery Result

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/lens-discovery-result.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/lens-discovery-result.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/lens-discovery-result.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/lens-discovery-result.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/lens-discovery-result.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Lens Discovery Result",
  "type": "object",
  "required": [
    "lenses",
    "applicability"
  ],
  "properties": {
    "lenses": {
      "type": "array",
      "items": {
        "$ref": "lens.schema.json"
      }
    },
    "applicability": {
      "type": "array",
      "items": {
        "$ref": "lens-applicability.schema.json"
      }
    },
    "partial": {
      "type": "boolean",
      "default": false
    },
    "continuationToken": {
      "type": "string"
    },
    "limitations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "additionalProperties": true
}
```

### Intent Evaluation Request

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/intent-evaluation-request.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/intent-evaluation-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/intent-evaluation-request.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/intent-evaluation-request.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/intent-evaluation-request.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Intent Evaluation Request",
  "type": "object",
  "required": [
    "interactionMode",
    "intentRef",
    "scope"
  ],
  "properties": {
    "interactionMode": {
      "const": "intent"
    },
    "intentRef": {
      "type": "string",
      "format": "uri"
    },
    "scope": {
      "oneOf": [
        {
          "$ref": "context-object.schema.json#/$defs/objectRef"
        },
        {
          "$ref": "context-graph.schema.json"
        }
      ]
    },
    "lensRefs": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      }
    },
    "controlRefs": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      }
    },
    "activity": {
      "type": "string"
    },
    "evidenceRefs": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      }
    }
  },
  "additionalProperties": true
}
```

### Intent Evaluation Result

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/intent-evaluation-result.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/intent-evaluation-result.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/intent-evaluation-result.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/intent-evaluation-result.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/intent-evaluation-result.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Intent Evaluation Result",
  "type": "object",
  "required": [
    "evaluations",
    "completedAt"
  ],
  "properties": {
    "evaluations": {
      "type": "array",
      "items": {
        "$ref": "control-evaluation.schema.json"
      }
    },
    "findings": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "violations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "unevaluatedControls": {
      "type": "array",
      "items": {
        "type": "string",
        "format": "uri"
      }
    },
    "limitations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "completedAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "additionalProperties": true
}
```

### Context Authority Description

The normative schema for the Context Authority Description is defined in section 8.5 of the [Context Authority Registry (CAR) specification](https://github.com/context-retrieval-protocol/car-specification/blob/main/specification/context-authority-registry.md#85-normative-cad-json-schema). CRP does not define a separate schema for it.

### Context Intent Request

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-intent-request.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-intent-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-intent-request.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-intent-request.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-intent-request.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Intent Request",
  "type": "object",
  "required": [
    "interactionMode",
    "intent"
  ],
  "properties": {
    "interactionMode": {
      "const": "intent"
    },
    "intent": {
      "type": "object",
      "description": "The intended outcome communicated to the Context Authority."
    },
    "scope": {
      "type": "object",
      "description": "Optional resource, relationship, graph or domain scope."
    },
    "constraints": {
      "type": "array",
      "items": {
        "type": "object"
      }
    },
    "baseline": {
      "type": "object"
    },
    "contextReferences": {
      "type": "array",
      "items": {
        "type": "object"
      }
    },
    "requestedEvaluations": {
      "type": "boolean",
      "default": true
    },
    "metadata": {
      "type": "object"
    }
  },
  "additionalProperties": true
}
```

#### Context Intent Result

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-intent-result.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-intent-result.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-intent-result.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-intent-result.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-intent-result.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Intent Result",
  "type": "object",
  "required": [
    "interactionMode",
    "status",
    "authority"
  ],
  "properties": {
    "interactionMode": {
      "const": "intent"
    },
    "status": {
      "type": "string",
      "enum": [
        "resolved",
        "evaluated",
        "requires-clarification",
        "rejected",
        "partially-processed"
      ]
    },
    "authority": {
      "$ref": "ca-reference.schema.json"
    },
    "resolvedContext": {
      "type": "object"
    },
    "evaluations": {
      "type": "array",
      "items": {
        "$ref": "control-evaluation.schema.json"
      }
    },
    "projectedContext": {
      "type": "object",
      "description": "Optional hypothetical contextual projection used to explain implications of the Change Intention. It is not an authoritative state and does not modify underlying source records."
    },
    "clarifications": {
      "type": "array",
      "items": {
        "type": "object"
      }
    },
    "limitations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "completedAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "additionalProperties": true
}
```

#### Context Graph Request

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-graph-request.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-graph-request.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-graph-request.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-graph-request.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-graph-request.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Graph Request",
  "type": "object",
  "required": [
    "scope"
  ],
  "properties": {
    "scope": {
      "type": "object"
    },
    "rootResources": {
      "type": "array",
      "items": {
        "type": "object"
      }
    },
    "depth": {
      "type": "integer",
      "minimum": 0
    },
    "direction": {
      "type": "string",
      "enum": [
        "outbound",
        "inbound",
        "both"
      ]
    },
    "relationshipTypes": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "resourceTypes": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "limits": {
      "type": "object"
    },
    "includeProvenance": {
      "type": "boolean"
    }
  },
  "additionalProperties": true
}
```

#### Context Graph Result

Schema identifier: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-graph-result.schema.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/schemas/context-graph-result.schema.json) · Example: [`https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-graph-result.example.json`](https://github.com/context-retrieval-protocol/crp-specification/blob/main/examples/context-graph-result.example.json)

```json
{
  "$id": "https://contextretrievalprotocol.io/schemas/context-graph-result.schema.json",
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Context Graph Result",
  "type": "object",
  "required": [
    "authority",
    "graph"
  ],
  "properties": {
    "authority": {
      "$ref": "ca-reference.schema.json"
    },
    "graph": {
      "$ref": "context-graph.schema.json"
    },
    "completeness": {
      "type": "object"
    },
    "traversal": {
      "type": "object"
    },
    "truncation": {
      "type": "object"
    },
    "limitations": {
      "type": "array",
      "items": {
        "type": "string"
      }
    }
  },
  "additionalProperties": true
}
```

## Appendix B. Relationship cardinality summary

A Context Resource MAY participate in zero or more Context Relationships. A Context Relationship MUST connect two or more Context Resources. A Context Relationship is an independently identifiable first-class object and is not a child of any participating Context Resource. A resource may participate in multiple relationships, and a relationship may connect multiple resources. Directionality is defined by the Relationship Type; symmetric relationships need not designate a source and target. Self-referential participation is permitted only where explicitly supported by the Relationship Type definition.
