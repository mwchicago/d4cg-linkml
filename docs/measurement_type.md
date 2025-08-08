

# Slot: measurement_type 



URI: [ncit:C49672](http://purl.obolibrary.org/obo/NCIT_C49672)
Alias: measurement_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [VitalsAndAnthropometrics](VitalsAndAnthropometrics.md) |  |  no  |
| [FunctionTest](FunctionTest.md) |  |  no  |







## Properties

* Range: [MeasurementTypeEnum](MeasurementTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 16004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C49672 |
| native | pcdc:measurement_type |




## LinkML Source

<details>
```yaml
name: measurement_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.VitalsAndAnthropometrics.measurement_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '16004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C49672
alias: measurement_type
domain_of:
- VitalsAndAnthropometrics
- FunctionTest
range: MeasurementTypeEnum
required: false
multivalued: true

```
</details>