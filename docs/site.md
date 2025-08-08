

# Slot: site 



URI: [ncit:C173263](http://purl.obolibrary.org/obo/NCIT_C173263)
Alias: site

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseSiteAssessment](DiseaseSiteAssessment.md) |  |  no  |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [SiteEnum](SiteEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 24011000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C173263 |
| native | pcdc:site |




## LinkML Source

<details>
```yaml
name: site
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseSiteAssessment.site
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '24011000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C173263
alias: site
domain_of:
- DiseaseSiteAssessment
- BiopsyAndSurgicalProcedures
- RadiationTherapy
range: SiteEnum
required: false
multivalued: true

```
</details>