

# Slot: secondary_aml 



URI: [ncit:C25765](http://purl.obolibrary.org/obo/NCIT_C25765)
Alias: secondary_aml

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Diagnosis](Diagnosis.md) |  |  no  |







## Properties

* Range: [SecondaryAmlEnum](SecondaryAmlEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 22010000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C25765 |
| native | pcdc:secondary_aml |




## LinkML Source

<details>
```yaml
name: secondary_aml
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Diagnosis.secondary_aml
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '22010000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C25765
alias: secondary_aml
domain_of:
- Diagnosis
range: SecondaryAmlEnum
required: false
multivalued: true

```
</details>