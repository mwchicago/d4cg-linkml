

# Slot: mitotic_rate 



URI: [ncit:C138982](http://purl.obolibrary.org/obo/NCIT_C138982)
Alias: mitotic_rate

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [MitoticRateEnum](MitoticRateEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18056000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C138982 |
| native | pcdc:mitotic_rate |




## LinkML Source

<details>
```yaml
name: mitotic_rate
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.mitotic_rate
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18056000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C138982
alias: mitotic_rate
domain_of:
- GeneticAnalysis
range: MitoticRateEnum
required: false
multivalued: true

```
</details>