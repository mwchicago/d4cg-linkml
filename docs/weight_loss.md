

# Slot: weight_loss 



URI: [ncit:C55339](http://purl.obolibrary.org/obo/NCIT_C55339)
Alias: weight_loss

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseCharacteristics](DiseaseCharacteristics.md) |  |  no  |







## Properties

* Range: [WeightLossEnum](WeightLossEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 25012000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C55339 |
| native | pcdc:weight_loss |




## LinkML Source

<details>
```yaml
name: weight_loss
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseCharacteristics.weight_loss
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '25012000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C55339
alias: weight_loss
domain_of:
- DiseaseCharacteristics
range: WeightLossEnum
required: false
multivalued: true

```
</details>