

# Slot: result_numeric 



URI: [ncit:C173268](http://purl.obolibrary.org/obo/NCIT_C173268)
Alias: result_numeric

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

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 16006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C173268 |
| native | pcdc:result_numeric |




## LinkML Source

<details>
```yaml
name: result_numeric
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.VitalsAndAnthropometrics.result_numeric
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '16006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C173268
alias: result_numeric
domain_of:
- VitalsAndAnthropometrics
- LaboratoryTest
- FunctionTest
- Immunohistochemistry
- Diagnosis
- MinimalResidualDisease
range: decimal
required: false
multivalued: true

```
</details>