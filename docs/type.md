

# Slot: type 



URI: [ncit:C173057](http://purl.obolibrary.org/obo/NCIT_C173057)
Alias: type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [TransfusionMedicineProcedure](TransfusionMedicineProcedure.md) |  |  no  |
| [CellularImmunotherapy](CellularImmunotherapy.md) |  |  no  |







## Properties

* Range: [TypeEnum](TypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 31004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C173057 |
| native | pcdc:type |




## LinkML Source

<details>
```yaml
name: type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.TransfusionMedicineProcedure.type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '31004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C173057
alias: type
domain_of:
- TransfusionMedicineProcedure
- CellularImmunotherapy
range: TypeEnum
required: false
multivalued: true

```
</details>