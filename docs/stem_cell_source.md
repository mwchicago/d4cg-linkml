

# Slot: stem_cell_source 



URI: [ncit:C168870](http://purl.obolibrary.org/obo/NCIT_C168870)
Alias: stem_cell_source

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [StemCellSourceEnum](StemCellSourceEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30007000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168870 |
| native | pcdc:stem_cell_source |




## LinkML Source

<details>
```yaml
name: stem_cell_source
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.stem_cell_source
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30007000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168870
alias: stem_cell_source
domain_of:
- StemCellTransplant
range: StemCellSourceEnum
required: false
multivalued: true

```
</details>