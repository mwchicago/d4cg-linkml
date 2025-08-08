

# Slot: grade 



URI: [ncit:C18000](http://purl.obolibrary.org/obo/NCIT_C18000)
Alias: grade

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Diagnosis](Diagnosis.md) |  |  no  |







## Properties

* Range: [GradeEnum](GradeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 22016000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C18000 |
| native | pcdc:grade |




## LinkML Source

<details>
```yaml
name: grade
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Diagnosis.grade
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '22016000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C18000
alias: grade
domain_of:
- Diagnosis
range: GradeEnum
required: false
multivalued: true

```
</details>