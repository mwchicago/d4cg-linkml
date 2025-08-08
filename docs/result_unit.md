

# Slot: result_unit 



URI: [ncit:C49675](http://purl.obolibrary.org/obo/NCIT_C49675)
Alias: result_unit

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [FunctionTest](FunctionTest.md) |  |  no  |
| [MinimalResidualDisease](MinimalResidualDisease.md) |  |  no  |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |
| [VitalsAndAnthropometrics](VitalsAndAnthropometrics.md) |  |  no  |
| [Immunohistochemistry](Immunohistochemistry.md) |  |  no  |
| [Diagnosis](Diagnosis.md) |  |  no  |







## Properties

* Range: [ResultUnitEnum](ResultUnitEnum.md)

* Multivalued: True





## Comments

* D4CGNote: <mandatory_if>'RESULT_NUMERIC' not null</mandatory_if>

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 16007000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C49675 |
| native | pcdc:result_unit |




## LinkML Source

<details>
```yaml
name: result_unit
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.VitalsAndAnthropometrics.result_unit
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '16007000'
comments:
- 'D4CGNote: <mandatory_if>''RESULT_NUMERIC'' not null</mandatory_if>'
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C49675
alias: result_unit
domain_of:
- VitalsAndAnthropometrics
- LaboratoryTest
- FunctionTest
- Immunohistochemistry
- Diagnosis
- MinimalResidualDisease
range: ResultUnitEnum
required: false
multivalued: true

```
</details>