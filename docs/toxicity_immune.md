

# Slot: toxicity_immune 



URI: [ncit:C63814](http://purl.obolibrary.org/obo/NCIT_C63814)
Alias: toxicity_immune

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |







## Properties

* Range: [ToxicityImmuneEnum](ToxicityImmuneEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 28008000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C63814 |
| native | pcdc:toxicity_immune |




## LinkML Source

<details>
```yaml
name: toxicity_immune
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications.toxicity_immune
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '28008000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C63814
alias: toxicity_immune
domain_of:
- ProtocolTreatmentModifications
range: ToxicityImmuneEnum
required: false
multivalued: true

```
</details>