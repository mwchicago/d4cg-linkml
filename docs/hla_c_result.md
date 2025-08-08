

# Slot: hla_c_result 



URI: [ncit:C168925](http://purl.obolibrary.org/obo/NCIT_C168925)
Alias: hla_c_result

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [HlaCResultEnum](HlaCResultEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30014000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168925 |
| native | pcdc:hla_c_result |




## LinkML Source

<details>
```yaml
name: hla_c_result
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.hla_c_result
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30014000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168925
alias: hla_c_result
domain_of:
- StemCellTransplant
range: HlaCResultEnum
required: false
multivalued: true

```
</details>