

# Slot: seq_method 



URI: [ncit:C49142](http://purl.obolibrary.org/obo/NCIT_C49142)
Alias: seq_method

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [LaboratoryTest](LaboratoryTest.md) |  |  no  |







## Properties

* Range: [SeqMethodEnum](SeqMethodEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 17013000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C49142 |
| native | pcdc:seq_method |




## LinkML Source

<details>
```yaml
name: seq_method
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.LaboratoryTest.seq_method
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '17013000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C49142
alias: seq_method
domain_of:
- LaboratoryTest
range: SeqMethodEnum
required: false
multivalued: true

```
</details>