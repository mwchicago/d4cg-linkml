

# Slot: cd34_collect 



URI: [ncit:C175036](http://purl.obolibrary.org/obo/NCIT_C175036)
Alias: cd34_collect

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30020000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C175036 |
| native | pcdc:cd34_collect |




## LinkML Source

<details>
```yaml
name: cd34_collect
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.cd34_collect
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30020000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C175036
alias: cd34_collect
domain_of:
- StemCellTransplant
range: decimal
required: false
multivalued: true

```
</details>