

# Slot: bulky_disease 



URI: [ncit:C38655](http://purl.obolibrary.org/obo/NCIT_C38655)
Alias: bulky_disease

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [BulkyDiseaseEnum](BulkyDiseaseEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24024000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C38655 |
| native | pcdc:bulky_disease |




## LinkML Source

<details>
```yaml
name: bulky_disease
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.bulky_disease
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24024000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C38655
alias: bulky_disease
domain_of:
- DiseaseSiteAssessment
range: BulkyDiseaseEnum
required: false
multivalued: true

```
</details>