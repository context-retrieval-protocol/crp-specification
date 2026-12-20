# Context Retrieval Protocol (CRP) Specification

The Context Retrieval Protocol (CRP) is an open specification for contextual discovery and retrieval between AI agents and Context Authorities.

> **Status:** No normative requirements have been published yet. Normative text is added to [`specification/`](specification/) only after it has been proposed, reviewed and accepted. Until then, the topics below describe the areas the specification is intended to cover; they are not requirements.

## Purpose and objectives

AI agents need more than access to tools and information. They need a consistent way to discover, retrieve, explore and progressively resolve context from authoritative information sources. CRP aims to define that interaction as an open protocol that any agent and any information source can implement, independently of any vendor's products or services.

## Areas the specification covers

- **Context Authorities:** authoritative sources of context that agents interact with.
- **Context Resources and semantic Relationships:** the units of context a Context Authority provides, and the relationships between them.
- **Contextual discovery and retrieval:** how an agent finds relevant context and retrieves it.
- **Progressive contextual resolution:** how an agent explores and resolves context step by step rather than all at once.
- **Contextual weighting and significance:** how the relative importance of context is expressed.
- **Lenses:** lens-related concepts, where applicable.
- **MCP interoperability:** how CRP works with the Model Context Protocol (MCP).
- **Security and conformance:** security considerations, and what an implementation must do to conform.

The companion [Context Authority Registry (CAR) specification](https://github.com/context-retrieval-protocol/car-specification) defines how Context Authorities are registered and discovered.

## Repository layout

| Folder | Contents | Normative |
|---|---|---|
| [`specification/`](specification/) | Specification text | Yes |
| [`schemas/`](schemas/) | Machine-readable schemas | Yes, for released versions |
| [`examples/`](examples/) | Illustrative examples | No |
| [`proposals/`](proposals/) | Proposed changes | No |
| [`decisions/`](decisions/) | Accepted decision records | No |
| [`changelog/`](changelog/) | Versions and normative changes | No |

## Versioning

Released versions carry explicit version numbers, are tagged and published as GitHub releases, and are listed with their normative changes in [`changelog/`](changelog/). Implementations should state which specification version they target. Conformance is claimed only after testing.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions require a DCO sign-off. Participation is governed by the [Code of Conduct](CODE_OF_CONDUCT.md). Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

CRP was initiated by rkito. The specification does not require rkito products or services.

## Licensing

This repository uses two licenses:

| Content | License |
|---|---|
| Human-readable specification documentation (`specification/`, proposals, decisions, changelog, README and other prose) | [Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE-CC-BY-4.0) |
| Machine-readable schemas and software artifacts (`schemas/` and any code) | [Apache License 2.0](LICENSE) |

You may use, share and adapt the documentation with attribution. You may use, modify and distribute the schemas and software, including commercially, under the terms of the Apache License 2.0. See [NOTICE](NOTICE).
