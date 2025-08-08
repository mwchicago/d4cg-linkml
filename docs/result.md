

# Slot: result 



URI: [ncit:C36292](http://purl.obolibrary.org/obo/NCIT_C36292)
Alias: result

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |







## Properties

* Range: [ResultEnum](ResultEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17008000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C36292 |
| native | pcdc:result |




## LinkML Source

<details>
```yaml
name: result
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.result
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17008000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C36292
alias: result
domain_of:
- LaboratoryTest
range: ResultEnum
required: false
multivalued: true

```
</details>