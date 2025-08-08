

# Slot: source_pct_numeric 



URI: []()
Alias: source_pct_numeric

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
| sequence_group | 18053000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:source_pct_numeric |




## LinkML Source

<details>
```yaml
name: source_pct_numeric
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.source_pct_numeric
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18053000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: source_pct_numeric
domain_of:
- GeneticAnalysis
range: decimal
required: false
multivalued: true

```
</details>