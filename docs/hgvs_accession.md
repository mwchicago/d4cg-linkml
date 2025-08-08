

# Slot: hgvs_accession 



URI: []()
Alias: hgvs_accession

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
| sequence_group | 18021000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:hgvs_accession |




## LinkML Source

<details>
```yaml
name: hgvs_accession
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.hgvs_accession
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18021000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: hgvs_accession
domain_of:
- GeneticAnalysis
range: string
required: false
multivalued: true

```
</details>