

# Slot: age_at_genetic_analysis 



URI: [ncit:C168848](http://purl.obolibrary.org/obo/NCIT_C168848)
Alias: age_at_genetic_analysis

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
| sequence_group | 18002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168848 |
| native | pcdc:age_at_genetic_analysis |




## LinkML Source

<details>
```yaml
name: age_at_genetic_analysis
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.age_at_genetic_analysis
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168848
alias: age_at_genetic_analysis
domain_of:
- GeneticAnalysis
range: integer
required: false
multivalued: true

```
</details>