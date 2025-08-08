

# Slot: conditioning_type 



URI: [ncit:C169014](http://purl.obolibrary.org/obo/NCIT_C169014)
Alias: conditioning_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [ConditioningTypeEnum](ConditioningTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30017000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C169014 |
| native | pcdc:conditioning_type |




## LinkML Source

<details>
```yaml
name: conditioning_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.conditioning_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30017000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C169014
alias: conditioning_type
domain_of:
- StemCellTransplant
range: ConditioningTypeEnum
required: false
multivalued: true

```
</details>