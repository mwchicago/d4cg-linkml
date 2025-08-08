

# Slot: disease_phase 



URI: [ncit:C168878](http://purl.obolibrary.org/obo/NCIT_C168878)
Alias: disease_phase

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Timing](Timing.md) |  |  no  |







## Properties

* Range: [DiseasePhaseEnum](DiseasePhaseEnum.md)

* Multivalued: True





## Comments

* D4CGNote: <mandatory_if>'TIME_PERIOD_TYPE' == 'Disease Phase'</mandatory_if>

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 12005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168878 |
| native | pcdc:disease_phase |




## LinkML Source

<details>
```yaml
name: disease_phase
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Timing.disease_phase
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '12005000'
comments:
- 'D4CGNote: <mandatory_if>''TIME_PERIOD_TYPE'' == ''Disease Phase''</mandatory_if>'
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168878
alias: disease_phase
domain_of:
- Timing
range: DiseasePhaseEnum
required: false
multivalued: true

```
</details>