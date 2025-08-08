

# Slot: protocol_sct 



URI: []()
Alias: protocol_sct

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [ProtocolSctEnum](ProtocolSctEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:protocol_sct |




## LinkML Source

<details>
```yaml
name: protocol_sct
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.protocol_sct
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: protocol_sct
domain_of:
- StemCellTransplant
range: ProtocolSctEnum
required: false
multivalued: true

```
</details>