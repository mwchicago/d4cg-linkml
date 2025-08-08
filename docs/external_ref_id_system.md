

# Slot: external_ref_id_system 



URI: []()
Alias: external_ref_id_system

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [ExternalRefIdSystemEnum](ExternalRefIdSystemEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18034000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:external_ref_id_system |




## LinkML Source

<details>
```yaml
name: external_ref_id_system
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.external_ref_id_system
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18034000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: external_ref_id_system
domain_of:
- GeneticAnalysis
range: ExternalRefIdSystemEnum
required: false
multivalued: true

```
</details>