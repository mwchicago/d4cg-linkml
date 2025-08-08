

# Slot: review_source 



URI: [ncit:C185324](http://purl.obolibrary.org/obo/NCIT_C185324)
Alias: review_source

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |
| [Diagnosis](Diagnosis.md) |  |  no  |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [ReviewSourceEnum](ReviewSourceEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18048000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185324 |
| native | pcdc:review_source |




## LinkML Source

<details>
```yaml
name: review_source
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.review_source
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18048000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185324
alias: review_source
domain_of:
- GeneticAnalysis
- Diagnosis
- DiseaseSiteAssessment
range: ReviewSourceEnum
required: false
multivalued: true

```
</details>