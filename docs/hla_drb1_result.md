

# Slot: hla_drb1_result 



URI: [ncit:C168926](http://purl.obolibrary.org/obo/NCIT_C168926)
Alias: hla_drb1_result

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [HlaDrb1ResultEnum](HlaDrb1ResultEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30015000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168926 |
| native | pcdc:hla_drb1_result |




## LinkML Source

<details>
```yaml
name: hla_drb1_result
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.hla_drb1_result
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30015000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168926
alias: hla_drb1_result
domain_of:
- StemCellTransplant
range: HlaDrb1ResultEnum
required: false
multivalued: true

```
</details>