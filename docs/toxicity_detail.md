

# Slot: toxicity_detail 



URI: [ncit:C185693](http://purl.obolibrary.org/obo/NCIT_C185693)
Alias: toxicity_detail

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |







## Properties

* Range: [ToxicityDetailEnum](ToxicityDetailEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 28007000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185693 |
| native | pcdc:toxicity_detail |




## LinkML Source

<details>
```yaml
name: toxicity_detail
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications.toxicity_detail
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '28007000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185693
alias: toxicity_detail
domain_of:
- ProtocolTreatmentModifications
range: ToxicityDetailEnum
required: false
multivalued: true

```
</details>