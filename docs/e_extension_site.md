

# Slot: e_extension_site 



URI: [ncit:C185478](http://purl.obolibrary.org/obo/NCIT_C185478)
Alias: e_extension_site

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |







## Properties

* Range: [EExtensionSiteEnum](EExtensionSiteEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24014000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185478 |
| native | pcdc:e_extension_site |




## LinkML Source

<details>
```yaml
name: e_extension_site
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.e_extension_site
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24014000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185478
alias: e_extension_site
domain_of:
- DiseaseSiteAssessment
range: EExtensionSiteEnum
required: false
multivalued: true

```
</details>