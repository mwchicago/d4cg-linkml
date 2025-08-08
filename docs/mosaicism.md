

# Slot: mosaicism 



URI: [ncit:C92976](http://purl.obolibrary.org/obo/NCIT_C92976)
Alias: mosaicism

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [MosaicismEnum](MosaicismEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18012000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C92976 |
| native | pcdc:mosaicism |




## LinkML Source

<details>
```yaml
name: mosaicism
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.mosaicism
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18012000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C92976
alias: mosaicism
domain_of:
- GeneticAnalysis
range: MosaicismEnum
required: false
multivalued: true

```
</details>