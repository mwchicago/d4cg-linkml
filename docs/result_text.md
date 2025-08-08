

# Slot: result_text 



URI: [ncit:C173522](http://purl.obolibrary.org/obo/NCIT_C173522)
Alias: result_text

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

* Range: [String](String.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 16005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C173522 |
| native | pcdc:result_text |




## LinkML Source

<details>
```yaml
name: result_text
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.VitalsAndAnthropometrics.result_text
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '16005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C173522
alias: result_text
domain_of:
- VitalsAndAnthropometrics
- LaboratoryTest
- FunctionTest
- Immunohistochemistry
- Diagnosis
- MinimalResidualDisease
range: string
required: false
multivalued: true

```
</details>