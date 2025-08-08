

# Slot: bulk_nodal_aggregate 



URI: [ncit:C185476](http://purl.obolibrary.org/obo/NCIT_C185476)
Alias: bulk_nodal_aggregate

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [BulkNodalAggregateEnum](BulkNodalAggregateEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24027000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185476 |
| native | pcdc:bulk_nodal_aggregate |




## LinkML Source

<details>
```yaml
name: bulk_nodal_aggregate
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.bulk_nodal_aggregate
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24027000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185476
alias: bulk_nodal_aggregate
domain_of:
- DiseaseSiteAssessment
range: BulkNodalAggregateEnum
required: false
multivalued: true

```
</details>