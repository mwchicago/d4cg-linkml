

# Slot: dose_unit 



URI: [ncit:C18068](http://purl.obolibrary.org/obo/NCIT_C18068)
Alias: dose_unit

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [RadiationTherapy](RadiationTherapy.md) |  |  no  |







## Properties

* Range: [DoseUnitEnum](DoseUnitEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 29012000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C18068 |
| native | pcdc:dose_unit |




## LinkML Source

<details>
```yaml
name: dose_unit
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.RadiationTherapy.dose_unit
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '29012000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C18068
alias: dose_unit
domain_of:
- RadiationTherapy
range: DoseUnitEnum
required: false
multivalued: true

```
</details>