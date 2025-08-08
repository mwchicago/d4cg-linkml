

# Slot: classification 



URI: [ncit:C174459](http://purl.obolibrary.org/obo/NCIT_C174459)
Alias: classification

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [ClassificationEnum](ClassificationEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18049000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C174459 |
| native | pcdc:classification |




## LinkML Source

<details>
```yaml
name: classification
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.classification
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18049000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C174459
alias: classification
domain_of:
- GeneticAnalysis
- DiseaseSiteAssessment
- BiopsyAndSurgicalProcedures
- RadiationTherapy
range: ClassificationEnum
required: false
multivalued: true

```
</details>