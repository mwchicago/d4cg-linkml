# Enum: NumberNodesEnum 



URI: [NumberNodesEnum](NumberNodesEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Single Lymph Node | ncit:C185518 | One lymph node affected |
| Multiple Lymph Nodes | ncit:C185519 | More than one lymph node affected |




## Slots

| Name | Description |
| ---  | --- |
| [number_nodes](number_nodes.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: NumberNodesEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Single Lymph Node:
    text: Single Lymph Node
    description: One lymph node affected.
    meaning: ncit:C185518
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.number_nodes.Single Lymph Node
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26013001'
    comments:
    - ''
  Multiple Lymph Nodes:
    text: Multiple Lymph Nodes
    description: More than one lymph node affected.
    meaning: ncit:C185519
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.BiopsyAndSurgicalProcedures.number_nodes.Multiple Lymph Nodes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '26013002'
    comments:
    - ''

```
</details>
