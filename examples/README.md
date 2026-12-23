# Examples

This folder holds examples that illustrate the specification. Examples are not normative.

Each example conforms to the schema of the same name in [`schemas/`](../schemas/): `<name>.example.json` is an instance of `<name>.schema.json`. The examples describe one scenario: an enterprise architecture Context Authority whose decision ADR-0042 governs a Payments Service. `context-object.schema.json` defines shared `$defs` only; its example is an instance of `#/$defs/common`.

| Example | Schema |
|---|---|
| [ca-reference.example.json](ca-reference.example.json) | [ca-reference.schema.json](../schemas/ca-reference.schema.json) |
| [context-object.example.json](context-object.example.json) | [context-object.schema.json](../schemas/context-object.schema.json) |
| [context-resource.example.json](context-resource.example.json) | [context-resource.schema.json](../schemas/context-resource.schema.json) |
| [context-relationship.example.json](context-relationship.example.json) | [context-relationship.schema.json](../schemas/context-relationship.schema.json) |
| [context-graph.example.json](context-graph.example.json) | [context-graph.schema.json](../schemas/context-graph.schema.json) |
| [lens.example.json](lens.example.json) | [lens.schema.json](../schemas/lens.schema.json) |
| [checklist.example.json](checklist.example.json) | [checklist.schema.json](../schemas/checklist.schema.json) |
| [control.example.json](control.example.json) | [control.schema.json](../schemas/control.schema.json) |
| [lens-applicability.example.json](lens-applicability.example.json) | [lens-applicability.schema.json](../schemas/lens-applicability.schema.json) |
| [control-evaluation.example.json](control-evaluation.example.json) | [control-evaluation.schema.json](../schemas/control-evaluation.schema.json) |
| [resource-type-definition.example.json](resource-type-definition.example.json) | [resource-type-definition.schema.json](../schemas/resource-type-definition.schema.json) |
| [relationship-type-definition.example.json](relationship-type-definition.example.json) | [relationship-type-definition.schema.json](../schemas/relationship-type-definition.schema.json) |
| [capability-definition.example.json](capability-definition.example.json) | [capability-definition.schema.json](../schemas/capability-definition.schema.json) |
| [context-resolution-request.example.json](context-resolution-request.example.json) | [context-resolution-request.schema.json](../schemas/context-resolution-request.schema.json) |
| [context-resolution-result.example.json](context-resolution-result.example.json) | [context-resolution-result.schema.json](../schemas/context-resolution-result.schema.json) |
| [lens-discovery-request.example.json](lens-discovery-request.example.json) | [lens-discovery-request.schema.json](../schemas/lens-discovery-request.schema.json) |
| [lens-discovery-result.example.json](lens-discovery-result.example.json) | [lens-discovery-result.schema.json](../schemas/lens-discovery-result.schema.json) |
| [intent-evaluation-request.example.json](intent-evaluation-request.example.json) | [intent-evaluation-request.schema.json](../schemas/intent-evaluation-request.schema.json) |
| [intent-evaluation-result.example.json](intent-evaluation-result.example.json) | [intent-evaluation-result.schema.json](../schemas/intent-evaluation-result.schema.json) |
| [context-intent-request.example.json](context-intent-request.example.json) | [context-intent-request.schema.json](../schemas/context-intent-request.schema.json) |
| [context-intent-result.example.json](context-intent-result.example.json) | [context-intent-result.schema.json](../schemas/context-intent-result.schema.json) |
| [context-graph-request.example.json](context-graph-request.example.json) | [context-graph-request.schema.json](../schemas/context-graph-request.schema.json) |
| [context-graph-result.example.json](context-graph-result.example.json) | [context-graph-result.schema.json](../schemas/context-graph-result.schema.json) |

## Validating the examples

Any JSON Schema Draft 2020-12 validator can check the examples. With [Ajv](https://ajv.js.org/), name the schema to validate against with `-s` and each schema it refers to with `-r`. For example:

```sh
npx -p ajv-cli -p ajv-formats ajv validate --spec=draft2020 -c ajv-formats \
  -s schemas/context-graph.schema.json \
  -r schemas/context-object.schema.json \
  -r schemas/context-resource.schema.json \
  -r schemas/context-relationship.schema.json \
  -d examples/context-graph.example.json
```
