

# Slot: status 



URI: [ncit:C25688](http://purl.obolibrary.org/obo/NCIT_C25688)
Alias: status

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [StatusEnum](StatusEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18014000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C25688 |
| native | pcdc:status |




## LinkML Source

<details>
```yaml
name: status
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.status
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18014000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C25688
alias: status
domain_of:
- GeneticAnalysis
- DiseaseSiteAssessment
range: StatusEnum
required: false
multivalued: true

```
</details>