# Schemas

This folder holds the machine-readable JSON schemas of the specification, taken from Appendix A of [Working Draft 0.7](../specification/context-retrieval-protocol.md). The specification text is authoritative; each schema here is a copy of the schema embedded in it, and the specification links to the file.

The schemas belong to a working draft. They become normative for a version only when that version is released, as described in the [changelog](../changelog/).

All schemas use JSON Schema Draft 2020-12. Each schema's `$id` is its stable identifier, and the file path below mirrors the path of the `$id`. Schemas refer to each other by `$id`, so a validator needs each referenced schema loaded alongside the one it validates against.

| Schema | `$id` | Specification section | Example |
|---|---|---|---|
| [Context Authority Reference](ca-reference.schema.json) | `https://contextretrievalprotocol.io/schemas/ca-reference.schema.json` | Appendix A, Context Authority Reference | [ca-reference.example.json](../examples/ca-reference.example.json) |
| [context-object.schema.json](context-object.schema.json) | `https://contextretrievalprotocol.io/schemas/context-object.schema.json` | Appendix A, undefined | [context-object.example.json](../examples/context-object.example.json) |
| [Context Resource](context-resource.schema.json) | `https://contextretrievalprotocol.io/schemas/context-resource.schema.json` | Appendix A, Context Resource | [context-resource.example.json](../examples/context-resource.example.json) |
| [Context Relationship](context-relationship.schema.json) | `https://contextretrievalprotocol.io/schemas/context-relationship.schema.json` | Appendix A, Context Relationship | [context-relationship.example.json](../examples/context-relationship.example.json) |
| [Context Graph](context-graph.schema.json) | `https://contextretrievalprotocol.io/schemas/context-graph.schema.json` | Appendix A, Context Graph | [context-graph.example.json](../examples/context-graph.example.json) |
| [Lens](lens.schema.json) | `https://contextretrievalprotocol.io/schemas/lens.schema.json` | Appendix A, Lens | [lens.example.json](../examples/lens.example.json) |
| [Checklist](checklist.schema.json) | `https://contextretrievalprotocol.io/schemas/checklist.schema.json` | Appendix A, Checklist | [checklist.example.json](../examples/checklist.example.json) |
| [Control](control.schema.json) | `https://contextretrievalprotocol.io/schemas/control.schema.json` | Appendix A, Control | [control.example.json](../examples/control.example.json) |
| [Lens Applicability](lens-applicability.schema.json) | `https://contextretrievalprotocol.io/schemas/lens-applicability.schema.json` | Appendix A, Lens Applicability | [lens-applicability.example.json](../examples/lens-applicability.example.json) |
| [Control Evaluation](control-evaluation.schema.json) | `https://contextretrievalprotocol.io/schemas/control-evaluation.schema.json` | Appendix A, Control Evaluation | [control-evaluation.example.json](../examples/control-evaluation.example.json) |
| [Resource Type Definition](resource-type-definition.schema.json) | `https://contextretrievalprotocol.io/schemas/resource-type-definition.schema.json` | Appendix A, Resource Type Definition | [resource-type-definition.example.json](../examples/resource-type-definition.example.json) |
| [Relationship Type Definition](relationship-type-definition.schema.json) | `https://contextretrievalprotocol.io/schemas/relationship-type-definition.schema.json` | Appendix A, Relationship Type Definition | [relationship-type-definition.example.json](../examples/relationship-type-definition.example.json) |
| [Context Capability Definition](capability-definition.schema.json) | `https://contextretrievalprotocol.io/schemas/capability-definition.schema.json` | Appendix A, Context Capability Definition | [capability-definition.example.json](../examples/capability-definition.example.json) |
| [Context Resolution Request](context-resolution-request.schema.json) | `https://contextretrievalprotocol.io/schemas/context-resolution-request.schema.json` | Appendix A, Context Resolution Request | [context-resolution-request.example.json](../examples/context-resolution-request.example.json) |
| [Context Resolution Result](context-resolution-result.schema.json) | `https://contextretrievalprotocol.io/schemas/context-resolution-result.schema.json` | Appendix A, Context Resolution Result | [context-resolution-result.example.json](../examples/context-resolution-result.example.json) |
| [Lens Discovery Request](lens-discovery-request.schema.json) | `https://contextretrievalprotocol.io/schemas/lens-discovery-request.schema.json` | Appendix A, Lens Discovery Request | [lens-discovery-request.example.json](../examples/lens-discovery-request.example.json) |
| [Lens Discovery Result](lens-discovery-result.schema.json) | `https://contextretrievalprotocol.io/schemas/lens-discovery-result.schema.json` | Appendix A, Lens Discovery Result | [lens-discovery-result.example.json](../examples/lens-discovery-result.example.json) |
| [Intent Evaluation Request](intent-evaluation-request.schema.json) | `https://contextretrievalprotocol.io/schemas/intent-evaluation-request.schema.json` | Appendix A, Intent Evaluation Request | [intent-evaluation-request.example.json](../examples/intent-evaluation-request.example.json) |
| [Intent Evaluation Result](intent-evaluation-result.schema.json) | `https://contextretrievalprotocol.io/schemas/intent-evaluation-result.schema.json` | Appendix A, Intent Evaluation Result | [intent-evaluation-result.example.json](../examples/intent-evaluation-result.example.json) |
| [Context Intent Request](context-intent-request.schema.json) | `https://contextretrievalprotocol.io/schemas/context-intent-request.schema.json` | Appendix A, Context Intent Request | [context-intent-request.example.json](../examples/context-intent-request.example.json) |
| [Context Intent Result](context-intent-result.schema.json) | `https://contextretrievalprotocol.io/schemas/context-intent-result.schema.json` | Appendix A, Context Intent Result | [context-intent-result.example.json](../examples/context-intent-result.example.json) |
| [Context Graph Request](context-graph-request.schema.json) | `https://contextretrievalprotocol.io/schemas/context-graph-request.schema.json` | Appendix A, Context Graph Request | [context-graph-request.example.json](../examples/context-graph-request.example.json) |
| [Context Graph Result](context-graph-result.schema.json) | `https://contextretrievalprotocol.io/schemas/context-graph-result.schema.json` | Appendix A, Context Graph Result | [context-graph-result.example.json](../examples/context-graph-result.example.json) |

Licensed under the [Apache License 2.0](../LICENSE).
