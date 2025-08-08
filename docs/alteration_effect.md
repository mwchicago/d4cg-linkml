

# Slot: alteration_effect 



URI: [ncit:C204195](http://purl.obolibrary.org/obo/NCIT_C204195)
Alias: alteration_effect

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [AlterationEffectEnum](AlterationEffectEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18028000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C204195 |
| native | pcdc:alteration_effect |




## LinkML Source

<details>
```yaml
name: alteration_effect
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.alteration_effect
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18028000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C204195
alias: alteration_effect
domain_of:
- GeneticAnalysis
range: AlterationEffectEnum
required: false
multivalued: true

```
</details>