

# Slot: age_at_diag_assessment 



URI: [ncit:C175004](http://purl.obolibrary.org/obo/NCIT_C175004)
Alias: age_at_diag_assessment

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Diagnosis](Diagnosis.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 22002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C175004 |
| native | pcdc:age_at_diag_assessment |




## LinkML Source

<details>
```yaml
name: age_at_diag_assessment
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Diagnosis.age_at_diag_assessment
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '22002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C175004
alias: age_at_diag_assessment
domain_of:
- Diagnosis
range: integer
required: false
multivalued: true

```
</details>