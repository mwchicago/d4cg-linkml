

# Slot: deauville_score 



URI: [ncit:C99723](http://purl.obolibrary.org/obo/NCIT_C99723)
Alias: deauville_score

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseCharacteristics](DiseaseCharacteristics.md) |  |  no  |







## Properties

* Range: [DeauvilleScoreEnum](DeauvilleScoreEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 25007000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C99723 |
| native | pcdc:deauville_score |




## LinkML Source

<details>
```yaml
name: deauville_score
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseCharacteristics.deauville_score
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '25007000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C99723
alias: deauville_score
domain_of:
- DiseaseCharacteristics
range: DeauvilleScoreEnum
required: false
multivalued: true

```
</details>