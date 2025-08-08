

# Slot: karyotype_status 



URI: [ncit:C168871](http://purl.obolibrary.org/obo/NCIT_C168871)
Alias: karyotype_status

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [GeneticAnalysis](GeneticAnalysis.md) |  |  no  |







## Properties

* Range: [KaryotypeStatusEnum](KaryotypeStatusEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 18041000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168871 |
| native | pcdc:karyotype_status |




## LinkML Source

<details>
```yaml
name: karyotype_status
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.GeneticAnalysis.karyotype_status
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '18041000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168871
alias: karyotype_status
domain_of:
- GeneticAnalysis
range: KaryotypeStatusEnum
required: false
multivalued: true

```
</details>