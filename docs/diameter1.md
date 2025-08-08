

# Slot: diameter1 



URI: [ncit:C96684](http://purl.obolibrary.org/obo/NCIT_C96684)
Alias: diameter1

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24015000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C96684 |
| native | pcdc:diameter1 |




## LinkML Source

<details>
```yaml
name: diameter1
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.diameter1
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24015000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C96684
alias: diameter1
domain_of:
- DiseaseSiteAssessment
range: decimal
required: false
multivalued: true

```
</details>