

# Slot: alteration_type 



URI: [ncit:C13202](http://purl.obolibrary.org/obo/NCIT_C13202)
Alias: alteration_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [AlterationTypeEnum](AlterationTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18025000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C13202 |
| native | pcdc:alteration_type |




## LinkML Source

<details>
```yaml
name: alteration_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.alteration_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18025000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C13202
alias: alteration_type
domain_of:
- GeneticAnalysis
range: AlterationTypeEnum
required: false
multivalued: true

```
</details>