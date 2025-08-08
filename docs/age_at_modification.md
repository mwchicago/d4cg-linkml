

# Slot: age_at_modification 



URI: []()
Alias: age_at_modification

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 28002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:age_at_modification |




## LinkML Source

<details>
```yaml
name: age_at_modification
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications.age_at_modification
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '28002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: age_at_modification
domain_of:
- ProtocolTreatmentModifications
range: integer
required: false
multivalued: true

```
</details>