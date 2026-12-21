# Context Retrieval Protocol (CRP)

**Working Draft 0.1**

**Date:** December 21, 2026

**Status:** Working Draft

## Abstract

The Context Retrieval Protocol (CRP) defines a protocol-level model for contextual interaction between agents and Context Authorities (CAs).

CRP enables agents to discover, retrieve and progressively resolve contextual information across independently governed information domains. It defines a common information model for Context Resources and Context Relationships, including their identity, types, provenance, authority, validity, status, temporal applicability and contextual weighting.

CRP also defines mechanisms for discovering and applying Lenses, Checklists and Controls, and for communicating intended contextual changes to authorities that support such interactions.

CRP operates over the Model Context Protocol (MCP), reusing its native communication, resource, tool and extension mechanisms. It does not introduce a separate transport or session model.

A Context Authority declares the information within its scope and the CRP capabilities it supports. A Context Authority may also be a Design Authority responsible for governing decisions within a domain, but these roles are distinct. CRP does not assume that every Context Authority has design decision-making authority or supports contextual change.

CRP standardizes the semantics necessary for interoperability while leaving domain-specific governance, evaluation and decision-making to the relevant authorities.

## 1. Introduction

### 1.1 Background

AI agents increasingly interact with information distributed across enterprise systems, repositories, applications and organizational domains.

The ability to retrieve information is not sufficient to establish whether that information is authoritative, applicable, current, related to other information or relevant to a particular intent.

Meaningful contextual interaction requires an understanding of the information itself, the relationships between information resources, the authorities governing them, and the circumstances under which the information applies.

MCP provides a standardized mechanism through which AI applications can discover and interact with external resources and capabilities. However, MCP does not prescribe a comprehensive contextual information model or the semantics required to progressively resolve and interpret governed context.

CRP builds upon MCP to address this gap.

### 1.2 Purpose

CRP establishes a common model for contextual interaction between agents and Context Authorities.

It defines:

- How Context Authorities identify themselves and declare their scope.
- How Context Resources and Context Relationships are identified and represented.
- How authority, provenance, validity, status and temporal applicability are communicated.
- How contextual significance is represented through weighting.
- How Lenses, Checklists and Controls are discovered and applied.
- How agents progressively resolve contextual information.
- How agents communicate intended changes and receive proposed contextual states from supporting authorities.
- How implementations declare and extend their contextual interaction capabilities.

### 1.3 Architectural Approach

CRP separates the responsibilities of contextual information governance, contextual interaction and agent reasoning.

A Context Authority controls underlying information within its declared scope and exposes contextual interaction capabilities.

An agent uses those capabilities to discover and resolve information relevant to its intent. The agent remains responsible for its own reasoning and actions within its permissions and operating constraints.

Where a Context Authority also has an appropriate decision-making mandate, it may evaluate intended changes and provide proposed alternatives within its domain.

CRP does not prescribe how a Context Authority implements its underlying information infrastructure, inference mechanisms, governance workflows or decision-making processes.

## 2. Glossary and Terminology

The following definitions establish the vocabulary used throughout this specification.

### 2.1 Information Resource

An identifiable unit of information that may be governed, maintained, referenced or made available through a Context Authority.

### 2.2 Context Authority (CA)

An entity that possesses the necessary means and authority to exercise control over the underlying Information Resources within its declared scope.

A Context Authority may support one or more CRP capabilities. It is not required to support every capability defined by CRP.

### 2.3 Design Authority (DA)

An entity, function or formally designated body vested with the mandate to establish, approve and govern decisions, standards, principles and constraints within a defined domain.

A Design Authority is the authoritative decision-making source for matters within its mandate.

A Design Authority may also operate as, or designate, a Context Authority where the necessary means and authority to control the underlying information are present.

A Context Authority does not necessarily exercise design decision-making authority. A Design Authority does not automatically qualify as a Context Authority.

### 2.4 Source System of Record (SSoR)

The system designated as the authoritative recordkeeping system for a particular Information Resource or information domain.

The SSoR maintains the authoritative recorded state of the underlying information. It does not, by itself, establish who has the authority to make or approve the decisions represented by that information.

### 2.5 Context Resource

An independently identifiable Information Resource made available for contextual discovery and resolution through a Context Authority.

### 2.6 Context Relationship

An independently identifiable semantic relationship connecting Context Resources.

### 2.7 Context Graph

A contextual representation comprising Context Resources and Context Relationships within a defined scope.

A Context Graph may represent an existing authoritative contextual state or a proposed contextual state.

### 2.8 Contextual Discovery

The process through which a consumer requests contextual information to understand an intent, activity, decision or circumstance.

### 2.9 Context Resolution

The progressive discovery, retrieval and interpretation of contextual information relevant to an intent, activity, decision or circumstance.

Context Resolution is non-mutating.

### 2.10 Change Intention

An established context within which an intended change is evaluated, proposed and accumulated.

A Change Intention may reference a baseline contextual state, an intended outcome, constraints, resolved context and accumulated proposed changes.

### 2.11 Contextual Change

An interaction through which a consumer communicates an intended change to a Context Authority and requests support for evaluating or formulating proposed changes.

### 2.12 Baseline Context Graph

The contextual state used as the reference point for evaluating a Change Intention and its proposed changes.

### 2.13 Proposed Context Graph

A Context Graph representing the intended resulting contextual state associated with a Change Intention.

It includes the proposed states of affected Context Resources and Context Relationships, together with unchanged resources and relationships necessary to represent the resulting context.

### 2.14 Change Set

A representation of the differences between a baseline contextual state and a proposed contextual state, identifying additions, modifications and removals of Context Resources and Context Relationships.

### 2.15 Context Capability

A declared functional capability supported by a Context Authority through its CRP implementation.

A capability describes the contextual interaction functionality available to consumers. It does not establish the Context Authority's scope or decision-making mandate.

### 2.16 Lens

A contextual governance construct containing one or more Checklists applicable to Context Resources or Context Relationships.

### 2.17 Checklist

A collection of Controls grouped within a Lens.

### 2.18 Control

A focused prompt expressing a question, criterion, requirement or consideration to be evaluated in relation to a Context Resource, Context Relationship or proposed contextual state.

A Control defines what is to be evaluated. It does not prescribe the inference mechanism or evaluation algorithm.

### 2.19 Contextual Weight

A value expressing the contextual significance of a Context Resource or Context Relationship within a declared weighting scheme.

Contextual weight is distinct from factual correctness, authority, confidence and MCP resource priority.

## 3. Objectives

CRP has the following objectives:

1. Establish a vendor-neutral contextual information model.
2. Enable agents to interact with independently governed Context Authorities.
3. Provide consistent identification and representation of Context Resources and Context Relationships.
4. Preserve authority, provenance, validity, status and temporal applicability when contextual information is exchanged.
5. Enable progressive contextual discovery and resolution rather than requiring all relevant information to be retrieved in a single interaction.
6. Communicate the contextual significance of resources and relationships through declared weighting semantics.
7. Provide a common model for discovering and interpreting Lenses, Checklists and Controls.
8. Support contextual change interactions where a Context Authority has the appropriate capability and authority.
9. Support multiple Context Authorities and cross-authority contextual relationships.
10. Enable community extensions without compromising interoperability or the semantics of the core protocol.
11. Reuse MCP as the underlying interaction protocol.

## 4. Scope and Non-goals

### 4.1 Scope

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
- Contextual change interaction semantics.
- Capability declarations and extensibility.
- The binding between CRP and MCP.

### 4.2 Non-goals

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
- A requirement that all Context Authorities support contextual change.
- A requirement that every Context Authority be a Design Authority.

### 4.3 Authority and Domain-Specific Decision-Making

CRP distinguishes between authority over contextual information and authority to make decisions concerning that information.

A Context Authority MUST declare the Information Resources over which it exercises control. It MAY also operate as, or represent, a Design Authority with decision-making responsibilities in a particular domain.

CRP does not establish organizational decision-making mandates, delegate approval authority or determine which entity is entitled to approve a particular change.

Those responsibilities remain with the relevant organization and its designated authorities.

### 4.4 Contextual Change

CRP distinguishes contextual discovery and resolution from contextual change.

A contextual query is non-mutating. It does not imply a Change Intention or authorize a change to underlying information.

A Context Authority MAY support contextual change interactions. Support for such interactions does not, by itself, imply that the authority can approve or commit changes to the underlying information.

## 5. Relationship with the Model Context Protocol (MCP)

### 5.1 Design Principles

CRP operates as an extension of MCP. MCP provides the underlying communication, resource access, capability discovery and tool invocation mechanisms. CRP defines the contextual information model and the semantics governing contextual resolution and change interactions.

CRP MUST NOT introduce a separate transport protocol, connection model or message exchange mechanism.

A CRP implementation MUST follow these principles:

1. **Reuse native MCP capabilities.** Where MCP provides a field, annotation, capability or mechanism with semantics sufficient for a CRP requirement, the implementation MUST use that native mechanism.
2. **Extend rather than redefine.** CRP-specific properties MUST use applicable MCP extension mechanisms and MUST NOT redefine or conflict with native MCP semantics.
3. **Preserve interoperability.** A consumer that does not support CRP-specific extensions SHOULD still be able to interpret standard MCP fields and access resources through native MCP mechanisms, to the extent permitted by the resource representation.
4. **Separate transport from semantics.** MCP governs communication and invocation. CRP governs the meaning and interpretation of Context Resources, Context Relationships, contextual weighting, Lenses and contextual interactions.

### 5.2 Use of Native MCP Fields and Annotations

CRP implementations MUST use native MCP fields and annotations wherever their defined semantics are appropriate.

For MCP Resources, applicable native fields include:

| MCP field | CRP usage |
| --- | --- |
| `uri` | Identifies and addresses a Context Resource or an addressable representation of a Context Relationship. |
| `name` | Provides the resource name. |
| `title` | Provides a human-readable title. |
| `description` | Provides a human-readable description. |
| `mimeType` | Identifies the representation format. |
| `annotations` | Carries applicable MCP-defined resource annotations. |

MCP annotations MUST retain their defined MCP semantics.

For example, MCP's `annotations.priority` communicates resource priority as defined by MCP. It MUST NOT automatically be interpreted as CRP contextual weight.

CRP contextual weight has a distinct semantic purpose. It communicates the contextual significance of Context Resources and Context Relationships within a declared weighting scheme.

An implementation MUST NOT duplicate an MCP-native property in CRP extension metadata merely to provide an alternative representation of the same information.

### 5.3 CRP Extension Metadata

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

### 5.4 Capability and Version Discovery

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

### 5.5 Resource and Tool Mapping

CRP uses MCP's existing Resource and Tool mechanisms to expose contextual information and invoke contextual operations.

**Resources**

MCP Resources provide the mechanism for exposing addressable information. CRP defines the additional semantics necessary to interpret information as Context Resources and Context Relationships.

**Tools**

MCP Tools provide the invocation mechanism for CRP operations. CRP defines their contextual semantics, inputs, outputs and expected behaviour.

**Prompts**

MCP Prompts MAY be used to expose reusable prompt templates relevant to contextual interaction. They do not replace CRP's contextual resolution model or define the semantic meaning of contextual queries.

### 5.6 Compatibility and Optional Capabilities

A Context Authority MAY support additional MCP capabilities and CRP extensions beyond those required for baseline CRP conformance.

A consumer MUST distinguish between:

- Capabilities required for baseline CRP conformance.
- Optional core CRP capabilities.
- Community-defined CRP extensions.
- Private or vendor-specific capabilities.

An implementation MUST NOT assume that an optional capability is available unless the Context Authority explicitly advertises support for it.

## 6. Context Authority

### 6.1 Definition

A Context Authority (CA) is an entity that possesses the necessary means and authority to exercise control over the underlying Information Resources within its declared scope.

Control MUST exist whether the underlying information is held in the Context Authority's own systems or in external systems. Physical storage, ownership or direct authorship is not a prerequisite, provided the Context Authority retains the necessary means and authority to control the underlying information.

Merely accessing, reading, referencing, aggregating, indexing, curating or interpreting information without the ability and authority to control the underlying information does not establish Context Authority.

A Context Authority MAY exercise control through intermediary systems, proxies or integrations, provided the ability and authority to control the underlying resources is retained.

### 6.2 Context Authority and Design Authority

A Design Authority (DA) is an entity, function or formally designated body vested with the mandate to establish, approve and govern decisions, standards, principles and constraints within a defined domain.

A Design Authority is the authoritative decision-making source for the design matters within its mandate.

A Context Authority and a Design Authority are distinct concepts:

- A Context Authority exercises control over underlying Information Resources within its declared scope.
- A Design Authority exercises decision-making authority within its defined domain.
- A Context Authority MAY also be a Design Authority.
- A Design Authority does not automatically qualify as a Context Authority merely because it provides guidance or evaluates proposals.
- A Context Authority does not necessarily possess design decision-making authority.

For example, an enterprise architecture Design Authority may govern architectural decisions and operate a Context Authority that controls the corresponding architecture information. It may support `context.change` by evaluating architectural intent and returning alternative proposed designs.

A Context Authority in another domain may support `context.change` with different domain-specific semantics, or may not support that capability at all.

CRP does not require all Context Authorities to be Design Authorities.

### 6.3 Context Authority Scope

A Context Authority MUST explicitly declare its scope.

The declared scope MUST identify, at a minimum:

- The Information Domains within which it exercises control.
- The Information Resource Types it controls.
- Relevant scope boundaries and limitations.
- The CRP capabilities it supports.

Broad labels such as "enterprise", "architecture" or "policy" are insufficient where they do not adequately describe the actual authority exercised.

A Context Authority MAY declare multiple scopes or domains.

### 6.4 Context Authority Identity

A Context Authority MUST have a persistent identity independent of its vendor, product, service or MCP endpoint.

One product or service MAY expose multiple logical Context Authorities. A Context Authority MAY be implemented across multiple systems and endpoints. Multiple Context Authorities MAY share an MCP server or endpoint.

### 6.5 Context Authority Capabilities

A Context Authority MUST declare the CRP capabilities it supports.

CRP defines the semantics of core capabilities while providing an extensible mechanism for community-defined capabilities.

A Context Authority MUST NOT advertise a capability unless it supports the corresponding functionality within its declared scope.

A capability declaration does not establish that the authority supports the capability for every resource or situation within its scope. The authority MUST communicate relevant limitations.

### 6.6 Context Authority Description

A machine-readable Context Authority Description MUST provide sufficient information for consumers to identify the authority, understand its declared scope and determine how to interact with it.

The description SHOULD include:

- `authorityId`: persistent unique identifier.
- `name`: human-readable name.
- `description`: description of the authority and its responsibilities.
- `domains`: declared Information Domains.
- `resourceTypes`: Information Resource Types under its control.
- `scope`: explicit scope and limitations.
- `capabilities`: supported CRP capabilities.
- `semanticModels`: supported type systems, vocabularies and relationship semantics.
- `endpoints`: MCP endpoints through which the authority can be reached.
- `versions`: supported CRP versions.
- `status`: registration or operational status.
- `publisher`: responsible organization or operator.
- `documentation`: relevant documentation references.

The Context Authority Description MUST distinguish the identity of the Context Authority from the identity of the MCP server and its endpoints.

## 7. Contextual Information Model

![Lenses link the contextual information model to the compliance model](images/contextual-information-model.svg)

### 7.1 Context Resource

A Context Resource is an independently identifiable Information Resource made available for contextual discovery and resolution through a Context Authority.

A Context Resource MUST have a stable identity, URI and declared type.

It MAY represent information maintained in the Context Authority's own systems or information controlled through an external System of Record.

A Context Resource has applicable properties including authority, provenance, validity, status, temporal applicability and contextual weight.

### 7.2 Context Relationship

A Context Relationship is an independently identifiable semantic relationship connecting Context Resources.

A Context Relationship MUST have its own stable identity, URI and declared type.

A relationship MUST identify at least one participating Context Resource and the other participating resource or resources necessary to establish its meaning. A self-referential relationship MAY be represented.

Relationships are first-class contextual constructs. They MUST NOT be treated as embedded children of Context Resources.

Relationship direction is established through its declared semantic type and, where applicable, its inverse relationship type. Symmetric relationships do not require directional interpretation.

A Context Relationship MAY connect resources controlled by different Context Authorities, provided the authority establishing or governing the relationship has the necessary authority to do so.

### 7.3 Context Graph

A Context Graph is a contextual representation comprising Context Resources and Context Relationships within a defined scope.

A Context Graph MAY represent an existing authoritative contextual state or a proposed contextual state.

The Context Graph is not limited to a list of resources directly returned by a query. It represents the contextual relationships necessary to understand the resources within the relevant scope.

### 7.4 Common Properties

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

### 7.5 Identity and URI

Every Context Resource and Context Relationship MUST have a stable identity.

The identity MUST be globally unique within the CRP identity space. An identifier scheme MAY be selected by the issuing Context Authority, provided collision avoidance is addressed.

Every Context Resource and Context Relationship MUST have a URI through which it can be referenced.

The URI identifies the resource's addressable representation. The stable identity distinguishes the contextual construct independently of changes to its URI.

A URI MUST NOT be assumed to encode the complete semantics, authority or provenance of the resource.

### 7.6 Relationship Representation

A Context Relationship is independently identifiable and is not a nested child of either participating Context Resource.

A relationship representation MUST identify the participating resources and its declared semantic type.

The representation MUST support directional and symmetric relationships according to the semantics of the declared type.

Where a relationship involves resources controlled by different Context Authorities, the references MUST identify the owning authorities sufficiently for the participating resources to be resolved.

## 8. Provenance and Source System of Record

### 8.1 Provenance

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

### 8.2 Source System of Record

A Source System of Record (SSoR) is the system designated as the authoritative recordkeeping system for a particular Information Resource or information domain.

The SSoR maintains the authoritative recorded state of the underlying information. It provides the reference against which versions, revisions and changes to that information may be established.

A Context Authority MAY operate the SSoR, integrate with an external SSoR, or exercise control over information distributed across multiple systems.

The SSoR does not, by itself, establish who has the authority to make or approve the decisions represented by the information.

### 8.3 Design Authority and Source System of Record

A Design Authority is the authoritative decision-making source for decisions within its mandate. The SSoR maintains the authoritative record of those decisions.

For example, an enterprise architecture board may be the Design Authority for architectural decisions, while an architecture repository maintains the approved decision records.

Where a Context Authority operates the repository and has the necessary authority to control the underlying records, it may fulfil both the Context Authority and SSoR roles.

Where the Design Authority and SSoR are separate, CRP representations MUST preserve that distinction.

The relationship between a Design Authority, Context Authority and SSoR MUST NOT be inferred solely from a product name, endpoint or resource URI.

### 8.4 Source References

A source reference MUST identify the source system and the relevant resource URI. Where available, it SHOULD identify the source version or revision.

A source reference MUST distinguish the source system URI from the URI of the CRP Context Resource.

## 9. Authority, Validity, Status and Temporal Applicability

These properties describe distinct aspects of contextual information and MUST NOT be conflated.

### 9.1 Authority

Authority identifies the Context Authority exercising control over the underlying information.

The authority reference MUST identify the relevant Context Authority.

Where a separate Design Authority governs decisions represented by the resource, that relationship SHOULD be identified separately.

### 9.2 Validity

Validity describes whether information is considered valid under its governing rules or declared conditions.

Validity is distinct from whether the information is current, approved or applicable at a particular time.

### 9.3 Status

Status describes the lifecycle or governance state of a Context Resource or Context Relationship.

The meaning and vocabulary of status values MUST be defined by the relevant Context Authority or semantic model.

A consumer MUST NOT assume that status values have universal meanings across Context Authorities unless those meanings are explicitly standardized.

### 9.4 Temporal Applicability

Temporal applicability describes the time period during which a Context Resource or Context Relationship applies.

Where temporal applicability is declared, its representation MUST distinguish the period of applicability from the time the information was recorded or last modified.

### 9.5 Independence of Properties

A resource may be valid but no longer current, approved but not yet applicable, or historically applicable but superseded.

Implementations MUST preserve the distinction between authority, validity, status and temporal applicability.

## 10. Contextual Weighting

### 10.1 Purpose

Contextual weighting communicates the relative contextual significance of Context Resources and Context Relationships.

The purpose of contextual weighting is to help an agent determine which contextual information deserves greater attention when resolving and interpreting context.

Contextual weight is distinct from factual correctness, authority, confidence, validity, status and MCP resource priority.

### 10.2 Resource and Relationship Weight

Context Resources and Context Relationships MAY each carry contextual weights.

A weighting representation MUST identify the value and the weighting scheme necessary to interpret it.

A weighting scheme SHOULD define:

- The scale and range.
- The meaning of higher and lower values.
- The basis or criteria for assigning weights.
- The scope within which weights are comparable.
- Any relevant version or semantic model.

### 10.3 Context Weight

A resulting Context Graph MAY have an aggregate or derived contextual weight.

CRP does not prescribe how such a value is calculated. An implementation MUST communicate the weighting scheme and relevant interpretation when providing an aggregate contextual weight.

Consumers MUST NOT assume that contextual weights can be summed, averaged or compared across different weighting schemes without an explicit basis for doing so.

### 10.4 Weight and MCP Priority

MCP resource annotations, including `priority`, MUST retain their MCP-defined semantics.

CRP contextual weight MUST NOT be substituted for MCP priority or treated as equivalent merely because both may influence how information is presented or attended to.

## 11. Lenses, Checklists and Controls

### 11.1 Overview

CRP defines Lenses, Checklists and Controls as contextual governance constructs that may be associated with Context Resources and Context Relationships.

They provide a structured means of communicating the considerations, requirements and constraints relevant to a particular context.

CRP standardizes their conceptual representation and interaction semantics. It does not prescribe how a Context Authority authors, derives, maintains, evaluates or enforces them.

### 11.2 Lens

A Lens is a contextual governance construct containing one or more Checklists.

One or more Lenses MAY be applicable to a Context Resource or Context Relationship.

A Lens provides a defined perspective through which contextual information or a proposed contextual state may be considered.

A Lens SHOULD have a stable identity, type, description, version and provenance.

### 11.3 Checklist

A Checklist is a collection of Controls grouped within a Lens.

A Lens MUST contain one or more Checklists.

A Checklist MUST contain one or more Controls.

A Checklist provides a coherent grouping of related evaluation prompts and requirements.

### 11.4 Control

A Control is a focused prompt expressing a question, criterion, requirement or consideration to be evaluated in relation to a Context Resource, Context Relationship or proposed contextual state.

A Control defines what is to be evaluated. It does not prescribe the inference mechanism or evaluation algorithm.

A Control MAY be expressed as a predicate question, including a question that can be answered with a Boolean value. This is not a mandatory restriction.

Controls SHOULD be sufficiently focused to allow an inference provider or other evaluation mechanism to assess them within a defined contextual scope.

### 11.5 Control Enforcement Levels

A Control MAY declare an enforcement level.

The initial core enforcement levels are:

- **Advisory:** communicates guidance or a recommendation. A deviation MAY be reported but is not automatically a violation of a mandatory constraint.
- **Enforcing:** communicates a mandatory constraint. A known violation MUST be surfaced and MUST NOT be silently disregarded by an agent claiming conformance with the applicable Lens.

Enforcement level describes the normative force of a Control. It does not prescribe whether an implementation can technically block or prevent an action.

Monitoring and observation are separate operational behaviours and are not enforcement levels.

### 11.6 Applicability and Association

Lenses MAY apply to Context Resources and Context Relationships.

A Context Resource or Context Relationship MAY have one or more applicable Lenses.

Applicability MUST be discoverable independently of the Context Resource or Context Relationship representation. A Context Resource is not required to embed its applicable Lenses or Controls.

### 11.7 Inherited Applicability

Applicability MAY be direct or inherited through Context Relationships.

Where applicability is inherited, the Context Authority SHOULD provide the basis or relationship path supporting that applicability.

The consumer MUST be able to distinguish direct applicability from inherited applicability where that distinction is available.

### 11.8 Discovery and Resolution

Lenses, Checklists and Controls are independently discoverable contextual governance constructs.

A consumer MAY first resolve a Context Graph and subsequently request the Lenses, Checklists and Controls applicable to the resources and relationships within that graph.

Discovery MAY be scoped by:

- Context Resources.
- Context Relationships.
- A Context Graph.
- An activity, intent or decision context.

Discovery of applicable Lenses and Controls MAY be performed as part of a broader contextual resolution interaction or through a distinct operation.

### 11.9 Relationship to Context Change

Where a Context Authority supports `context.change`, applicable Lenses, Checklists and Controls MAY be used to evaluate proposed contextual states.

The Control defines what is to be evaluated. The evaluation mechanism and the resulting assessment are separate.

CRP does not prescribe the inference provider, evaluation algorithm or implementation mechanism.

### 11.10 Evaluation Results

Evaluation results are distinct from the Controls being evaluated.

An evaluation result SHOULD identify:

- The Control evaluated.
- The applicable Context Resource, Context Relationship or proposed state.
- The outcome.
- Supporting evidence or references.
- Any relevant limitations or uncertainty.
- The evaluation time and applicable version.

CRP does not prescribe a universal evaluation-result vocabulary beyond the semantics necessary to distinguish findings, violations and unresolved evaluations.

## 12. Resource Types and Semantic Vocabularies

### 12.1 Authority-Declared Types

Context Authorities MUST declare the Context Resource Types and Context Relationship Types they support within their scope.

The type vocabulary is not a globally fixed taxonomy prescribed by CRP.

A Context Authority MUST make the semantics and applicable properties of its supported types discoverable through its CRP interface.

A consumer MUST NOT assume that a type identifier has the same meaning across different Context Authorities unless the relevant semantic model establishes that equivalence.

### 12.2 Type Identity

A type MUST have an identifiable reference and defined semantics.

Type identifiers SHOULD be globally distinguishable. A Context Authority MAY use its own vocabulary or adopt an established external semantic model.

Where a type is defined by an external vocabulary, the reference SHOULD identify that vocabulary and its applicable version.

### 12.3 Relationship Types

Context Relationship Types define the semantic meaning of relationships between Context Resources.

The type definition MUST establish whether a relationship is directional or symmetric and SHOULD identify its inverse semantics where applicable.

A Context Authority MUST make the semantics of supported relationship types discoverable.

### 12.4 Capability and Type Discovery

Capability discovery and type discovery serve different purposes.

Capability discovery establishes what contextual interaction functionality a Context Authority supports.

Type discovery establishes what kinds of Context Resources and Context Relationships the authority controls and how those types are defined.

Neither declaration establishes the other. A Context Authority may support a capability without supporting every resource type, and may control resource types without supporting every CRP capability.

### 12.5 Cross-Authority References

Context Resources and Context Relationships MAY reference resources controlled by other Context Authorities.

Such references MUST identify the owning authority sufficiently for the referenced information to be resolved.

A consumer MUST NOT assume that a Context Authority has authority over a referenced resource merely because it exposes a relationship to that resource.

## 13. Contextual Discovery and Change Model

### 13.1 Contextual Discovery

Contextual discovery is the process through which a consumer requests information to understand a particular intent, activity, decision or circumstance.

A contextual query is non-mutating. Its purpose is discovery and resolution of contextual information.

A query MAY retrieve Context Resources, Context Relationships, applicable Lenses, Checklists and Controls. It MAY also progressively resolve additional contextual information through multiple interactions.

A query does not imply a Change Intention and MUST NOT, by itself, mutate the underlying authoritative information.

### 13.2 Context Resolution

Context Resolution is the progressive discovery, retrieval and interpretation of contextual information relevant to a consumer's intent.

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

### 13.3 Context Resolution within a Change Intention

Context Resolution MAY take place within an established Change Intention.

In this case, the resolved information is associated with the Change Intention and may be used to understand the baseline, constraints, affected resources and relationships, and possible implications of the intended change.

The existence of a Change Intention does not make contextual queries mutating operations.

A Change Intention may involve multiple contextual resolution interactions, but a contextual query does not imply a Change Intention.

### 13.4 Contextual Change

Contextual Change is a distinct interaction in which a consumer communicates an intended change to a Context Authority and requests support for evaluating or formulating proposed changes.

A Context Authority MAY support contextual change if it has the appropriate capability and authority within its declared scope.

The Context Authority's response MAY include:

- A determination that the intent is outside its scope or cannot be satisfied.
- One or more proposed alternatives.
- A proposed Context Graph for an alternative.
- A Change Set describing the differences from the baseline.
- Relevant constraints, implications and dependencies.
- Validation findings and unresolved questions.

The Context Authority's domain-specific evaluation and proposal-generation behaviour are not prescribed by CRP. CRP defines the interaction semantics and representation necessary for consumers to interpret the response.

### 13.5 Change Intention

A Change Intention is an established context within which an intended change is evaluated, proposed and accumulated.

A Change Intention MAY include:

- A reference to the baseline contextual state.
- The intended outcome.
- Explicit constraints and requirements.
- Contextual information resolved during the change process.
- Proposed changes and accumulated Change Sets.
- One or more proposed Context Graphs.
- The resulting state, once established through the applicable approval and commitment process.

Change Intention is a conceptual protocol construct. CRP does not require every Context Authority to implement a specific Change Intention workflow or data structure.

### 13.6 Baseline and Proposed Contextual State

The Baseline Context Graph represents the contextual state used as the reference point for evaluating a Change Intention.

The Proposed Context Graph represents the intended resulting contextual state associated with that Change Intention.

The Proposed Context Graph includes the proposed states of affected Context Resources and Context Relationships, together with unchanged resources and relationships necessary to represent the resulting contextual state.

It is not merely a list of modifications.

A Proposed Context Graph MUST be distinguishable from the authoritative baseline. Generating or returning a proposed graph MUST NOT be interpreted as approval or commitment of that state.

### 13.7 Change Set

A Change Set represents the differences between a baseline contextual state and a proposed contextual state.

It identifies additions, modifications and removals of Context Resources and Context Relationships.

A Change Set MAY be accumulated with other Change Sets within a Change Intention.

The resulting Proposed Context Graph represents the contextual state after applying the accumulated proposed changes to the baseline.

### 13.8 Separation of Proposal, Approval and Commitment

CRP distinguishes between:

1. Requesting and evaluating an intended change.
2. Generating or refining a proposed contextual state.
3. Selecting a proposal.
4. Approving the proposal through the applicable governance process.
5. Committing the approved state to the authoritative information.

These activities MAY be supported by different systems or authorities.

A Context Authority supporting `context.change` MUST NOT imply that a proposal is approved or committed unless it has the necessary authority and has performed the applicable operation.

## 14. Contextual Interaction Capabilities and Operations

### 14.1 Overview

CRP defines contextual interaction capabilities and their associated operation semantics. Implementations expose these operations through MCP Tools.

The following capability identifiers are proposed as the initial core vocabulary:

| Capability | Description |
| --- | --- |
| `context.resolution` | Progressively discover, retrieve and resolve contextual information, including resources, relationships and applicable governance constructs. |
| `context.lenses` | Discover applicable Lenses, Checklists and Controls. |
| `context.validation` | Request evaluation of contextual information or proposed contextual states against applicable constraints and Controls. |
| `context.change` | Communicate an intended change and request support for evaluating or formulating proposed contextual changes. |

The capability vocabulary is extensible. Additional capabilities MAY be defined through community extensions or private extensions.

The identifiers and semantics above are proposed core definitions and remain subject to finalization.

### 14.2 Capability Declaration

A Context Authority MUST explicitly declare the CRP capabilities it supports.

Capability declarations MUST identify the supported capability and SHOULD identify relevant versions, limitations and dependencies.

A consumer MUST NOT infer capability support from the presence of a similarly named MCP Tool.

### 14.3 Context Resolution Operations

A Context Authority supporting `context.resolution` MUST provide the means to progressively discover and resolve contextual information.

The exact operation decomposition is implementation-dependent, provided the required CRP semantics are preserved.

A resolution interaction SHOULD support:

- An intent or query.
- An initial resource or scope reference, where available.
- Relationship traversal or other means of progressive discovery.
- Depth or other bounded-resolution controls.
- Context references from previous interactions.
- Result limits and continuation mechanisms.
- Identification of gaps and unresolved references.

A consumer MAY perform multiple resolution interactions to progressively assemble a Context Graph.

### 14.4 Lens Discovery Operations

A Context Authority supporting `context.lenses` MUST provide a means to discover Lenses, Checklists and Controls applicable to specified Context Resources, Context Relationships or a Context Graph.

The interaction SHOULD support an activity or decision context where applicability depends on the nature of the work being performed.

The authority SHOULD communicate whether applicability is direct or inherited and provide the basis for inherited applicability where available.

### 14.5 Context Validation Operations

A Context Authority supporting `context.validation` MUST provide a means to request evaluation of contextual information or a proposed contextual state against applicable governance constructs.

The response MUST distinguish between the evaluation result and the Controls or requirements being evaluated.

The response SHOULD identify:

- The scope evaluated.
- Applicable Lenses, Checklists and Controls.
- Findings and violations.
- Unresolved or unevaluated requirements.
- Relevant evidence and provenance.
- Evaluation limitations.

Validation does not itself approve or commit a proposed state.

### 14.6 Context Change Operations

A Context Authority supporting `context.change` MUST provide a means for a consumer to submit an intended change for evaluation or proposal generation.

The operation MUST allow the consumer to communicate the intent and MAY reference an existing Change Intention, baseline, resolved context or other relevant constraints.

The Context Authority MAY return one or more alternatives representing possible ways to realize the intent.

Each returned alternative SHOULD be identifiable and SHOULD provide sufficient information to understand its proposed contextual state and its differences from the baseline.

A Context Authority MAY return no viable proposal and explain the constraints, conflicts or limitations preventing a proposal.

The operation MUST NOT imply approval or commitment unless those actions are explicitly supported and authorized.

### 14.7 Capability Extensibility

CRP defines the semantics and identification rules for core capabilities.

The community MAY define additional capabilities through published extensions. Private implementations MAY define private capabilities.

An extension capability MUST have a unique identifier and a published definition of its semantics, inputs, outputs and compatibility requirements.

A Context Authority MUST explicitly advertise the capabilities it supports. Consumers MUST NOT infer support from operation names alone.

## 15. Result Envelope

### 15.1 General Requirements

CRP operations MUST return sufficient information for a consumer to interpret the result, its scope and its relationship to the underlying authoritative information.

A result SHOULD identify the Context Authority that produced it and the time at which the underlying information was evaluated or read.

Results MAY be partial. A partial result MUST communicate relevant limitations, unresolved references or continuation information.

The absence of a resource or relationship from a result MUST NOT be interpreted as proof that it does not exist or has been removed.

### 15.2 Context Resolution Result

A Context Resolution result SHOULD provide the following conceptual fields:

| Field | Purpose |
| --- | --- |
| `contextId` | Identifies the contextual resolution result. |
| `scopeUris` | Identifies the scope actually resolved. |
| `appliedDepth` | Indicates the resolution depth applied. |
| `resources` | Context Resources returned. |
| `relationships` | Context Relationships returned. |
| `contextWeight` | Represents the contextual weight of the resulting context under a declared weighting scheme. |
| `weightingScheme` | Identifies the semantics used to interpret contextual weights. |
| `lenses` | Applicable Lenses, when requested or returned. |
| `applicability` | Describes the basis of applicability, including inherited applicability where available. |
| `gaps` | Identifies missing, inaccessible or unresolved context. |
| `nextCursor` | Continuation reference where the result is incomplete. |
| `asOf` | Identifies when the underlying information was evaluated or read. |

### 15.3 Context Change Result

A Context Change result MAY contain:

| Field | Purpose |
| --- | --- |
| `changeIntentionId` | Identifies the Change Intention, where applicable. |
| `baselineReference` | Identifies the baseline contextual state. |
| `proposals` | Contains one or more proposed alternatives. |
| `changeSet` | Describes proposed additions, modifications and removals. |
| `proposedContextGraph` | Identifies the proposed resulting contextual state. |
| `validation` | Contains validation findings and status. |
| `approvalStatus` | Communicates approval state where known and applicable. |
| `commitStatus` | Communicates whether the proposal has been committed. |

### 15.4 Result Semantics

The exact schemas for Context Resolution and Context Change results MUST be defined by the applicable CRP version.

A result MUST distinguish between:

- Successful resolution or evaluation.
- A valid request for which no matching context was found.
- An incomplete result.
- An operation that cannot be performed within the authority's scope or capabilities.
- A request that requires further clarification.
- An error that prevents the operation from being completed.

A Context Change result MUST distinguish proposed state from approved or committed state.

## 16. Elicitation and Clarification

### 16.1 Purpose

CRP MAY use MCP elicitation to request additional information when a consumer's intent or query is ambiguous or insufficiently specified.

Elicitation SHOULD be used only when clarification materially affects the ability to resolve context or evaluate an intended change.

### 16.2 Clarification During Context Resolution

A Context Authority MAY request clarification where multiple interpretations of a query are plausible and materially different contextual results may follow.

The authority SHOULD communicate the ambiguity and provide sufficient information for the consumer to clarify the request.

### 16.3 Clarification During Context Change

A Context Authority MAY request clarification where an intended change is incomplete, ambiguous or dependent on a decision that must be made by the consumer or another authorized party.

The authority MUST distinguish between information required to evaluate the intent and decisions that require approval by an authorized decision-maker.

### 16.4 Human Decisions

CRP does not grant an agent authority to make decisions reserved for a human or designated Design Authority.

Where a decision requires human or designated authority approval, the Context Authority MUST communicate that requirement rather than representing the proposal as approved.

## 17. Integrity, Trust and Caching

### 17.1 Integrity

Implementations SHOULD provide mechanisms to establish the integrity of contextual information and results.

Such mechanisms MAY include:

- Resource digests.
- Result digests.
- Digital signatures.
- Version references.
- Integrity verification metadata.

Where integrity mechanisms are provided, their algorithms, canonicalization rules and verification procedures MUST be documented.

### 17.2 Provenance and Verification

Consumers SHOULD be able to establish the provenance and authority associated with contextual information.

A cryptographic signature can establish the integrity and origin of a signed representation when the signing identity is trusted. It does not, by itself, prove that the signer has authority over the underlying information.

### 17.3 Versioning

Context Resources and Context Relationships SHOULD expose version or revision information where available.

The version of a CRP representation MUST be distinguishable from the version of its Source System of Record.

### 17.4 Caching

Implementations MAY support caching of contextual results.

Caching behaviour MUST respect authorization and access-control boundaries.

Where results are access-filtered or caller-specific, implementations MUST prevent those results from being exposed to unauthorized consumers through shared caches.

Implementations SHOULD communicate freshness and cache invalidation information where supported by MCP or an applicable extension.

### 17.5 Proposed Contextual State

Proposed Context Graphs and Change Sets MUST be distinguishable from authoritative contextual records.

A consumer MUST NOT treat cached proposed information as an authoritative baseline unless the applicable authority has established that state as authoritative.

## 18. Security Considerations

### 18.1 Authentication and Authorization

CRP relies on the applicable MCP authentication and authorization mechanisms.

A Context Authority MUST enforce access controls over its underlying information and exposed capabilities.

The fact that a resource or capability is discoverable does not imply that a consumer is authorized to access or invoke it.

### 18.2 Scope Enforcement

A Context Authority MUST enforce its declared authority and access boundaries.

It MUST NOT represent information as controlled by the authority where the necessary authority and means of control do not exist.

### 18.3 Cross-Authority References

Cross-authority references MAY reveal the existence of information outside the consumer's authorization scope.

Implementations MUST ensure that references, relationship descriptions and metadata do not disclose protected information to unauthorized consumers.

### 18.4 Contextual Integrity

Consumers SHOULD verify resource identity, provenance and integrity information where available.

Contextual information MUST NOT be treated as trusted instructions merely because it is returned by a Context Authority.

### 18.5 Change Authorization

Contextual change interactions MUST respect the authorization and decision-making boundaries of the relevant Context Authority and Design Authority.

An agent's ability to request or formulate a proposed change does not imply authority to approve or commit it.

### 18.6 Conflicting Authorities

Where multiple Context Authorities provide conflicting information or claims, consumers MUST preserve the identity and provenance of the respective sources.

CRP does not establish a universal hierarchy among Context Authorities. Resolution of conflicting authority claims is governed by the relevant organizational and domain-specific arrangements.

## 19. Illustrative Interaction Model

This section illustrates the conceptual relationship between contextual resolution and contextual change. It does not establish a normative operation schema.

Consider an agent tasked with introducing a new payment processing capability.

The agent does not initially know all the relevant architectural decisions, policies, constraints, dependencies and relationships.

### 19.1 Context Resolution

The agent submits an initial contextual query to an appropriate Context Authority.

The authority progressively resolves relevant information, including:

- Existing payment services.
- Relevant architectural decisions.
- Applicable policies and constraints.
- Dependencies and relationships.
- Applicable Lenses, Checklists and Controls.

The agent uses the returned information to refine its understanding and may request further resolution.

These interactions are non-mutating.

### 19.2 Establishing a Change Intention

The agent communicates the intended outcome to a Design Authority that also operates as, or exposes, a Context Authority.

A Change Intention is established within the applicable implementation.

The Change Intention references the baseline contextual state and the intended outcome.

### 19.3 Context Change

The agent requests a contextual change interaction.

The Design Authority evaluates the intent within its architectural mandate and may return alternatives such as:

- Extending an existing payment orchestration service.
- Introducing a separate orchestration service with defined integration boundaries.
- Introducing a provider abstraction within the existing payment architecture.

Each alternative represents a proposed contextual state.

### 19.4 Proposed Context Graph

The selected alternative may be represented as a Proposed Context Graph.

The graph includes the proposed states of affected Context Resources and Relationships, as well as unchanged resources and relationships necessary to understand the resulting architecture.

A Change Set identifies the differences from the baseline.

### 19.5 Further Resolution and Validation

The agent may request further contextual resolution against the proposed state.

It may also request validation against applicable Lenses, Checklists and Controls.

The authority returns findings, implications, conflicts and unresolved requirements.

### 19.6 Approval and Commitment

The agent may select an alternative for consideration by the appropriate decision-maker.

Approval and commitment occur through the applicable governance process.

Only after the relevant authority establishes the approved state does the resulting information become part of the authoritative contextual baseline.

The example illustrates that contextual resolution, proposal generation, validation, approval and commitment are distinct activities.

## 20. Conformance

### 20.1 General Conformance

An implementation claiming CRP conformance MUST:

1. Implement the applicable CRP version.
2. Operate over the applicable MCP mechanisms.
3. Preserve MCP-native field and annotation semantics.
4. Use applicable MCP extension mechanisms for CRP-specific metadata.
5. Declare its Context Authority identity and scope.
6. Declare supported Context Resource and Context Relationship Types.
7. Declare supported CRP capabilities.
8. Preserve the distinctions between authority, provenance, validity, status and temporal applicability.
9. Distinguish contextual discovery and resolution from contextual change.

### 20.2 Context Authority Capability Conformance

A Context Authority claiming CRP conformance:

1. MUST declare its identity and scope.
2. MUST declare the Context Resource Types and Context Relationship Types it supports.
3. MUST declare the CRP capabilities it supports.
4. MUST implement the semantics of every capability it advertises.
5. MUST distinguish capability support from authority scope.
6. MUST NOT imply support for a capability that it has not declared.
7. MUST preserve the distinction between contextual discovery, contextual resolution and contextual change.
8. MUST NOT treat a contextual query as an implicit change operation.
9. MUST distinguish proposed contextual states from authoritative contextual states.
10. MUST NOT represent a proposed change as approved or committed unless the relevant authority has performed the applicable approval or commitment operation.

A Context Authority is not required to support every CRP capability.

A Context Authority supporting `context.change` MUST conform to the applicable contextual change semantics and MUST communicate the limits of its authority to approve or commit proposed changes.

### 20.3 Extension Capability Conformance

An implementation defining an extension capability MUST:

- Use a unique capability identifier.
- Publish the capability's semantics and interaction requirements.
- Identify applicable version and compatibility requirements.
- Avoid redefining the semantics of an existing CRP core capability.
- Advertise the extension capability through the applicable MCP extension discovery mechanism.

### 20.4 Consumer Conformance

A consumer claiming CRP conformance MUST:

- Respect the declared scope and capabilities of Context Authorities.
- Interpret Context Resources and Context Relationships according to their declared types and semantics.
- Preserve provenance and authority information.
- Distinguish MCP annotations from CRP contextual weighting.
- Treat contextual resolution as non-mutating.
- Distinguish proposed contextual states from authoritative states.
- Avoid assuming that a Context Authority has approval or commitment authority merely because it supports `context.change`.

## 21. Open Design Questions

The following questions remain open for subsequent specification work.

### 21.1 Capability Model

- Which capabilities belong in the initial CRP core vocabulary?
- Should `context.lenses` remain independently discoverable, or be a sub-capability of `context.resolution`?
- What registration and governance process should apply to community-defined capability extensions?
- How should capability dependencies and version compatibility be expressed?

### 21.2 Context Authority and Design Authority

- How should the relationship between a Context Authority and a Design Authority be represented where they are separate entities?
- Should a Context Authority Description explicitly identify associated Design Authorities?
- How should a Context Authority declare that it can propose changes but cannot approve or commit them?
- How should authority over information distributed across multiple Systems of Record be represented?

### 21.3 Context Change

- What is the normative request schema for `context.change`?
- How should a consumer express an intent: free text, structured requirements, references, or a combination?
- How should the operation reference an existing Change Intention and its baseline?
- How should a Context Authority communicate that it requires further contextual resolution before evaluating an intent?
- How should multiple proposed alternatives be represented and compared?
- What is the normative representation of a Change Set?
- What is the normative representation of a Proposed Context Graph?
- How should accumulated Change Sets be reconciled when proposals are refined or combined?
- How should conflicting proposals or changes from multiple Context Authorities be handled?
- Should approval and commitment be separate standardized capabilities, or remain outside the initial CRP core?

### 21.4 Context Graph

- How should a Context Graph be identified and versioned?
- How should the protocol represent unchanged resources and relationships included in a Proposed Context Graph?
- How should cross-authority relationships be validated?
- How should graph completeness and unresolved references be communicated?

### 21.5 Semantic Model

- What is the final representation of relationship participation and directionality?
- How should relationship types and inverse semantics be registered and discovered?
- How should contextual weighting of the resulting Context Graph be represented without prescribing an aggregation algorithm?
- How should inherited Lens and Control applicability be communicated?

### 21.6 MCP Binding

- Which MCP specification revision should be the normative baseline for the first CRP release?
- What exact MCP extension identifier and namespace should CRP adopt?
- What exact MCP capability discovery and version compatibility representation should be used?
- What are the final CRP-specific schemas for Resource and Relationship representations and tool results?

## 22. Architectural Principles

CRP is founded on the following principles:

1. **Authority precedes context.** Contextual information must retain its authority and provenance.
2. **Context is relational.** Meaning is established not only by individual resources but also by the relationships connecting them.
3. **Context is progressively resolved.** An agent should be able to discover and refine context through successive interactions rather than requiring a complete context representation in one request.
4. **Contextual significance matters.** Resources and relationships may carry contextual weights that communicate the attention they warrant.
5. **Governance constructs are discoverable.** Lenses, Checklists and Controls provide structured means of communicating applicable governance requirements.
6. **Discovery is non-mutating.** A contextual query does not imply a Change Intention or modify authoritative information.
7. **Change is authority-dependent.** A Context Authority supports contextual change only where it has declared the capability and possesses the necessary authority within its scope.
8. **Proposed state is distinct from authoritative state.** A Proposed Context Graph does not become authoritative merely because it has been generated, returned or selected.
9. **Decision authority and information authority are distinct.** A Design Authority governs decisions; a Context Authority controls underlying information; a Source System of Record maintains authoritative records. One entity may fulfil multiple roles, but the roles remain conceptually distinct.
10. **Interoperability requires shared semantics.** CRP standardizes contextual interaction semantics while allowing domain-specific vocabularies, governance and implementation approaches.
11. **Extensibility must preserve the core.** Community-defined capabilities and semantic extensions must not redefine established CRP semantics.
12. **MCP remains the interaction foundation.** CRP extends contextual meaning and behaviour without duplicating MCP's underlying protocol mechanisms.
