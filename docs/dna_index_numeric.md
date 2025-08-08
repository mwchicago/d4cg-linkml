

# Slot: dna_index_numeric 



URI: [ncit:C86972](http://purl.obolibrary.org/obo/NCIT_C86972)
Alias: dna_index_numeric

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
| sequence_group | 18040000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C86972 |
| native | pcdc:dna_index_numeric |




## LinkML Source

<details>
```yaml
name: dna_index_numeric
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.dna_index_numeric
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18040000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C86972
alias: dna_index_numeric
domain_of:
- GeneticAnalysis
range: decimal
required: false
multivalued: true

```
</details>