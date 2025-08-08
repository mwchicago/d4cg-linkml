

# Slot: category 



URI: [ncit:C83017](http://purl.obolibrary.org/obo/NCIT_C83017)
Alias: category

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Medication](Medication.md) |  |  no  |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |







## Properties

* Range: [CategoryEnum](CategoryEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C83017 |
| native | pcdc:category |




## LinkML Source

<details>
```yaml
name: category
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.category
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C83017
alias: category
domain_of:
- LaboratoryTest
- Medication
range: CategoryEnum
required: false
multivalued: true

```
</details>