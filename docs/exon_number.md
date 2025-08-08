

# Slot: exon_number 



URI: []()
Alias: exon_number

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18030000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:exon_number |




## LinkML Source

<details>
```yaml
name: exon_number
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.exon_number
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18030000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: exon_number
domain_of:
- GeneticAnalysis
range: integer
required: false
multivalued: true

```
</details>