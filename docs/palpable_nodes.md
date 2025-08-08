

# Slot: palpable_nodes 



URI: [ncit:C185660](http://purl.obolibrary.org/obo/NCIT_C185660)
Alias: palpable_nodes

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SubjectResponse](SubjectResponse.md) |  |  no  |







## Properties

* Range: [PalpableNodesEnum](PalpableNodesEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 33018000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185660 |
| native | pcdc:palpable_nodes |




## LinkML Source

<details>
```yaml
name: palpable_nodes
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SubjectResponse.palpable_nodes
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '33018000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185660
alias: palpable_nodes
domain_of:
- SubjectResponse
range: PalpableNodesEnum
required: false
multivalued: true

```
</details>