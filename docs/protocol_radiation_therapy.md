

# Slot: protocol_radiation_therapy 



URI: []()
Alias: protocol_radiation_therapy

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |







## Properties

* Range: [ProtocolRadiationTherapyEnum](ProtocolRadiationTherapyEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 29005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:protocol_radiation_therapy |




## LinkML Source

<details>
```yaml
name: protocol_radiation_therapy
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.RadiationTherapy.protocol_radiation_therapy
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '29005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: protocol_radiation_therapy
domain_of:
- RadiationTherapy
range: ProtocolRadiationTherapyEnum
required: false
multivalued: true

```
</details>