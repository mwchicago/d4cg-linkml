

# Slot: age_at_mrd_assessment 



URI: [ncit:C168855](http://purl.obolibrary.org/obo/NCIT_C168855)
Alias: age_at_mrd_assessment

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [MinimalResidualDisease](MinimalResidualDisease.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 34002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168855 |
| native | pcdc:age_at_mrd_assessment |




## LinkML Source

<details>
```yaml
name: age_at_mrd_assessment
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.MinimalResidualDisease.age_at_mrd_assessment
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '34002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168855
alias: age_at_mrd_assessment
domain_of:
- MinimalResidualDisease
range: integer
required: false
multivalued: true

```
</details>