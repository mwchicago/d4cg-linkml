

# Slot: tnm_finding 



URI: []()
Alias: tnm_finding

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Staging](Staging.md) |  |  no  |







## Properties

* Range: [TnmFindingEnum](TnmFindingEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 23008000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:tnm_finding |




## LinkML Source

<details>
```yaml
name: tnm_finding
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Staging.tnm_finding
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '23008000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: tnm_finding
domain_of:
- Staging
range: TnmFindingEnum
required: false
multivalued: true

```
</details>