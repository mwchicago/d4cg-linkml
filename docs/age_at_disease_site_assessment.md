

# Slot: age_at_disease_site_assessment 



URI: [ncit:C174997](http://purl.obolibrary.org/obo/NCIT_C174997)
Alias: age_at_disease_site_assessment

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C174997 |
| native | pcdc:age_at_disease_site_assessment |




## LinkML Source

<details>
```yaml
name: age_at_disease_site_assessment
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.age_at_disease_site_assessment
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C174997
alias: age_at_disease_site_assessment
domain_of:
- DiseaseSiteAssessment
range: integer
required: false
multivalued: true

```
</details>