

# Slot: traumatic_tap 



URI: [ncit:C168879](http://purl.obolibrary.org/obo/NCIT_C168879)
Alias: traumatic_tap

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |







## Properties

* Range: [TraumaticTapEnum](TraumaticTapEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17012000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168879 |
| native | pcdc:traumatic_tap |




## LinkML Source

<details>
```yaml
name: traumatic_tap
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.traumatic_tap
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17012000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168879
alias: traumatic_tap
domain_of:
- LaboratoryTest
range: TraumaticTapEnum
required: false
multivalued: true

```
</details>