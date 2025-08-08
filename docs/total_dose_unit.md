

# Slot: total_dose_unit 



URI: [ncit:C17395](http://purl.obolibrary.org/obo/NCIT_C17395)
Alias: total_dose_unit

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Medication](Medication.md) |  |  no  |







## Properties

* Range: [TotalDoseUnitEnum](TotalDoseUnitEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 27015000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C17395 |
| native | pcdc:total_dose_unit |




## LinkML Source

<details>
```yaml
name: total_dose_unit
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Medication.total_dose_unit
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '27015000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C17395
alias: total_dose_unit
domain_of:
- Medication
range: TotalDoseUnitEnum
required: false
multivalued: true

```
</details>