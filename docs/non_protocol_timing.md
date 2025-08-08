

# Slot: non_protocol_timing 



URI: [ncit:C175038](http://purl.obolibrary.org/obo/NCIT_C175038)
Alias: non_protocol_timing

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |
| [Medication](Medication.md) |  |  no  |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [NonProtocolTimingEnum](NonProtocolTimingEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 26005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C175038 |
| native | pcdc:non_protocol_timing |




## LinkML Source

<details>
```yaml
name: non_protocol_timing
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures.non_protocol_timing
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '26005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C175038
alias: non_protocol_timing
domain_of:
- BiopsyAndSurgicalProcedures
- Medication
- RadiationTherapy
- StemCellTransplant
range: NonProtocolTimingEnum
required: false
multivalued: true

```
</details>