

# Slot: threshold_high 



URI: [ncit:C177365](http://purl.obolibrary.org/obo/NCIT_C177365)
Alias: threshold_high

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17014000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C177365 |
| native | pcdc:threshold_high |




## LinkML Source

<details>
```yaml
name: threshold_high
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.threshold_high
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17014000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C177365
alias: threshold_high
domain_of:
- LaboratoryTest
range: decimal
required: false
multivalued: true

```
</details>