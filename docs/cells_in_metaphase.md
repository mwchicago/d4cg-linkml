

# Slot: cells_in_metaphase 



URI: [ncit:C168918](http://purl.obolibrary.org/obo/NCIT_C168918)
Alias: cells_in_metaphase

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18044000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168918 |
| native | pcdc:cells_in_metaphase |




## LinkML Source

<details>
```yaml
name: cells_in_metaphase
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.cells_in_metaphase
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18044000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168918
alias: cells_in_metaphase
domain_of:
- GeneticAnalysis
range: decimal
required: false
multivalued: true

```
</details>