

# Slot: hla_a_result 



URI: [ncit:C168923](http://purl.obolibrary.org/obo/NCIT_C168923)
Alias: hla_a_result

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [HlaAResultEnum](HlaAResultEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30012000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168923 |
| native | pcdc:hla_a_result |




## LinkML Source

<details>
```yaml
name: hla_a_result
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.hla_a_result
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30012000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168923
alias: hla_a_result
domain_of:
- StemCellTransplant
range: HlaAResultEnum
required: false
multivalued: true

```
</details>