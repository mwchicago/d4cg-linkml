

# Slot: laterality 



URI: [ncit:C119931](http://purl.obolibrary.org/obo/NCIT_C119931)
Alias: laterality

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [LateralityEnum](LateralityEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24013000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C119931 |
| native | pcdc:laterality |




## LinkML Source

<details>
```yaml
name: laterality
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.laterality
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24013000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C119931
alias: laterality
domain_of:
- DiseaseSiteAssessment
- BiopsyAndSurgicalProcedures
- RadiationTherapy
range: LateralityEnum
required: false
multivalued: true

```
</details>