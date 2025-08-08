

# Slot: site_other 



URI: []()
Alias: site_other

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [String](String.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24012000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:site_other |




## LinkML Source

<details>
```yaml
name: site_other
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.site_other
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24012000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: site_other
domain_of:
- DiseaseSiteAssessment
range: string
required: false
multivalued: true

```
</details>