

# Slot: hgvs_protein 



URI: [ncit:C97928](http://purl.obolibrary.org/obo/NCIT_C97928)
Alias: hgvs_protein

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [String](String.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18024000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C97928 |
| native | pcdc:hgvs_protein |




## LinkML Source

<details>
```yaml
name: hgvs_protein
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.hgvs_protein
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18024000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C97928
alias: hgvs_protein
domain_of:
- GeneticAnalysis
range: string
required: false
multivalued: true

```
</details>