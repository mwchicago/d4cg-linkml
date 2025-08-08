

# Slot: sct_type 



URI: [ncit:C168864](http://purl.obolibrary.org/obo/NCIT_C168864)
Alias: sct_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [SctTypeEnum](SctTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168864 |
| native | pcdc:sct_type |




## LinkML Source

<details>
```yaml
name: sct_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.sct_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168864
alias: sct_type
domain_of:
- StemCellTransplant
range: SctTypeEnum
required: false
multivalued: true

```
</details>