

# Slot: night_sweats 



URI: [ncit:C3279](http://purl.obolibrary.org/obo/NCIT_C3279)
Alias: night_sweats

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseCharacteristics](DiseaseCharacteristics.md) |  |  no  |







## Properties

* Range: [NightSweatsEnum](NightSweatsEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 25011000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C3279 |
| native | pcdc:night_sweats |




## LinkML Source

<details>
```yaml
name: night_sweats
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseCharacteristics.night_sweats
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '25011000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C3279
alias: night_sweats
domain_of:
- DiseaseCharacteristics
range: NightSweatsEnum
required: false
multivalued: true

```
</details>