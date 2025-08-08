

# Slot: histology_grade 



URI: [ncit:C18000](http://purl.obolibrary.org/obo/NCIT_C18000)
Alias: histology_grade

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Diagnosis](Diagnosis.md) |  |  no  |







## Properties

* Range: [HistologyGradeEnum](HistologyGradeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 22019000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C18000 |
| native | pcdc:histology_grade |




## LinkML Source

<details>
```yaml
name: histology_grade
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Diagnosis.histology_grade
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '22019000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C18000
alias: histology_grade
domain_of:
- Diagnosis
range: HistologyGradeEnum
required: false
multivalued: true

```
</details>