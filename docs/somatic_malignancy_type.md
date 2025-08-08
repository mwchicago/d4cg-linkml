

# Slot: somatic_malignancy_type 



URI: [ncit:C177364](http://purl.obolibrary.org/obo/NCIT_C177364)
Alias: somatic_malignancy_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Diagnosis](Diagnosis.md) |  |  no  |







## Properties

* Range: [SomaticMalignancyTypeEnum](SomaticMalignancyTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 22018000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C177364 |
| native | pcdc:somatic_malignancy_type |




## LinkML Source

<details>
```yaml
name: somatic_malignancy_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Diagnosis.somatic_malignancy_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '22018000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C177364
alias: somatic_malignancy_type
domain_of:
- Diagnosis
range: SomaticMalignancyTypeEnum
required: false
multivalued: true

```
</details>