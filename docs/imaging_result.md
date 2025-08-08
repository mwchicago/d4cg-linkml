

# Slot: imaging_result 



URI: [ncit:C176708](http://purl.obolibrary.org/obo/NCIT_C176708)
Alias: imaging_result

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [DiseaseCharacteristics](DiseaseCharacteristics.md) |  |  no  |







## Properties

* Range: [ImagingResultEnum](ImagingResultEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 25006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C176708 |
| native | pcdc:imaging_result |




## LinkML Source

<details>
```yaml
name: imaging_result
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.DiseaseCharacteristics.imaging_result
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '25006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C176708
alias: imaging_result
domain_of:
- DiseaseCharacteristics
range: ImagingResultEnum
required: false
multivalued: true

```
</details>