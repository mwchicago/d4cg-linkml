

# Slot: inheritance_pattern 



URI: [ncit:C45827](http://purl.obolibrary.org/obo/NCIT_C45827)
Alias: inheritance_pattern

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [InheritancePatternEnum](InheritancePatternEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18046000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C45827 |
| native | pcdc:inheritance_pattern |




## LinkML Source

<details>
```yaml
name: inheritance_pattern
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.inheritance_pattern
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18046000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C45827
alias: inheritance_pattern
domain_of:
- GeneticAnalysis
range: InheritancePatternEnum
required: false
multivalued: true

```
</details>