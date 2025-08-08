

# Slot: gts_treatment 



URI: [ncit:C177376](http://purl.obolibrary.org/obo/NCIT_C177376)
Alias: gts_treatment

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseCharacteristics](DiseaseCharacteristics.md) |  |  no  |







## Properties

* Range: [GtsTreatmentEnum](GtsTreatmentEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 25005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C177376 |
| native | pcdc:gts_treatment |




## LinkML Source

<details>
```yaml
name: gts_treatment
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseCharacteristics.gts_treatment
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '25005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C177376
alias: gts_treatment
domain_of:
- DiseaseCharacteristics
range: GtsTreatmentEnum
required: false
multivalued: true

```
</details>