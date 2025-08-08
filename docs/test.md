

# Slot: test 



URI: [ncit:C117142](http://purl.obolibrary.org/obo/NCIT_C117142)
Alias: test

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [FunctionTest](FunctionTest.md) |  |  no  |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |







## Properties

* Range: [TestEnum](TestEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C117142 |
| native | pcdc:test |




## LinkML Source

<details>
```yaml
name: test
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.test
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C117142
alias: test
domain_of:
- LaboratoryTest
- FunctionTest
range: TestEnum
required: false
multivalued: true

```
</details>