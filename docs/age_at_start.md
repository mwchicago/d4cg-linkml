

# Slot: age_at_start 



URI: []()
Alias: age_at_start

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Timing](Timing.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 12009000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:age_at_start |




## LinkML Source

<details>
```yaml
name: age_at_start
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Timing.age_at_start
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '12009000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: age_at_start
domain_of:
- Timing
range: integer
required: false
multivalued: true

```
</details>