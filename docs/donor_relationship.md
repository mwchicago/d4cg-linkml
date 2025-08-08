

# Slot: donor_relationship 



URI: [ncit:C168869](http://purl.obolibrary.org/obo/NCIT_C168869)
Alias: donor_relationship

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [DonorRelationshipEnum](DonorRelationshipEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30008000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168869 |
| native | pcdc:donor_relationship |




## LinkML Source

<details>
```yaml
name: donor_relationship
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.donor_relationship
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30008000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168869
alias: donor_relationship
domain_of:
- StemCellTransplant
range: DonorRelationshipEnum
required: false
multivalued: true

```
</details>