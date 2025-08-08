

# Slot: gene_fusion_partner 



URI: [ncit:C171253](http://purl.obolibrary.org/obo/NCIT_C171253)
Alias: gene_fusion_partner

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
| sequence_group | 18020000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C171253 |
| native | pcdc:gene_fusion_partner |




## LinkML Source

<details>
```yaml
name: gene_fusion_partner
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.gene_fusion_partner
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18020000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C171253
alias: gene_fusion_partner
domain_of:
- GeneticAnalysis
range: string
required: false
multivalued: true

```
</details>