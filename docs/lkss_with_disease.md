

# Slot: lkss_with_disease 



URI: [ncit:C178074](http://purl.obolibrary.org/obo/NCIT_C178074)
Alias: lkss_with_disease

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [SurvivalCharacteristics](SurvivalCharacteristics.md) |  |  no  |







## Properties

* Range: [LkssWithDiseaseEnum](LkssWithDiseaseEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 14011000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C178074 |
| native | pcdc:lkss_with_disease |




## LinkML Source

<details>
```yaml
name: lkss_with_disease
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.SurvivalCharacteristics.lkss_with_disease
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '14011000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C178074
alias: lkss_with_disease
domain_of:
- SurvivalCharacteristics
range: LkssWithDiseaseEnum
required: false
multivalued: true

```
</details>