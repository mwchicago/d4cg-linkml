

# Slot: age_at_lab 



URI: [ncit:C172691](http://purl.obolibrary.org/obo/NCIT_C172691)
Alias: age_at_lab

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C172691 |
| native | pcdc:age_at_lab |




## LinkML Source

<details>
```yaml
name: age_at_lab
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.age_at_lab
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C172691
alias: age_at_lab
domain_of:
- LaboratoryTest
range: integer
required: false
multivalued: true

```
</details>