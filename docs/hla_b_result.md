

# Slot: hla_b_result 



URI: [ncit:C168924](http://purl.obolibrary.org/obo/NCIT_C168924)
Alias: hla_b_result

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [HlaBResultEnum](HlaBResultEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30013000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168924 |
| native | pcdc:hla_b_result |




## LinkML Source

<details>
```yaml
name: hla_b_result
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.hla_b_result
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30013000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168924
alias: hla_b_result
domain_of:
- StemCellTransplant
range: HlaBResultEnum
required: false
multivalued: true

```
</details>