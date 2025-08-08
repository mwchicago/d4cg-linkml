

# Slot: prior_tbi 



URI: [ncit:C15350](http://purl.obolibrary.org/obo/NCIT_C15350)
Alias: prior_tbi

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [PriorTbiEnum](PriorTbiEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30018000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C15350 |
| native | pcdc:prior_tbi |




## LinkML Source

<details>
```yaml
name: prior_tbi
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.prior_tbi
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30018000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C15350
alias: prior_tbi
domain_of:
- StemCellTransplant
range: PriorTbiEnum
required: false
multivalued: true

```
</details>