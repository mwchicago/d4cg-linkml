

# Slot: energy_type 



URI: [ncit:C15213](http://purl.obolibrary.org/obo/NCIT_C15213)
Alias: energy_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |







## Properties

* Range: [EnergyTypeEnum](EnergyTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 29010000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C15213 |
| native | pcdc:energy_type |




## LinkML Source

<details>
```yaml
name: energy_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.RadiationTherapy.energy_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '29010000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C15213
alias: energy_type
domain_of:
- RadiationTherapy
range: EnergyTypeEnum
required: false
multivalued: true

```
</details>