

# Slot: hla_match 



URI: [ncit:C169009](http://purl.obolibrary.org/obo/NCIT_C169009)
Alias: hla_match

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [HlaMatchEnum](HlaMatchEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30009000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C169009 |
| native | pcdc:hla_match |




## LinkML Source

<details>
```yaml
name: hla_match
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.hla_match
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30009000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C169009
alias: hla_match
domain_of:
- StemCellTransplant
range: HlaMatchEnum
required: false
multivalued: true

```
</details>