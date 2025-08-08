

# Slot: number_nodes 



URI: [ncit:C185516](http://purl.obolibrary.org/obo/NCIT_C185516)
Alias: number_nodes

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [NumberNodesEnum](NumberNodesEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 26013000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185516 |
| native | pcdc:number_nodes |




## LinkML Source

<details>
```yaml
name: number_nodes
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures.number_nodes
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '26013000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185516
alias: number_nodes
domain_of:
- BiopsyAndSurgicalProcedures
range: NumberNodesEnum
required: false
multivalued: true

```
</details>