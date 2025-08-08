

# Slot: initial_treatment_category 



URI: []()
Alias: initial_treatment_category

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseCharacteristics](DiseaseCharacteristics.md) |  |  no  |







## Properties

* Range: [InitialTreatmentCategoryEnum](InitialTreatmentCategoryEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 25013000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:initial_treatment_category |




## LinkML Source

<details>
```yaml
name: initial_treatment_category
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseCharacteristics.initial_treatment_category
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '25013000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: initial_treatment_category
domain_of:
- DiseaseCharacteristics
range: InitialTreatmentCategoryEnum
required: false
multivalued: true

```
</details>