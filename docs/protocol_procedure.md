

# Slot: protocol_procedure 



URI: []()
Alias: protocol_procedure

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [ProtocolProcedureEnum](ProtocolProcedureEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 26004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:protocol_procedure |




## LinkML Source

<details>
```yaml
name: protocol_procedure
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures.protocol_procedure
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '26004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: protocol_procedure
domain_of:
- BiopsyAndSurgicalProcedures
range: ProtocolProcedureEnum
required: false
multivalued: true

```
</details>