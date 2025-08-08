

# Slot: toxicity_infusion 



URI: [ncit:C185649](http://purl.obolibrary.org/obo/NCIT_C185649)
Alias: toxicity_infusion

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |







## Properties

* Range: [ToxicityInfusionEnum](ToxicityInfusionEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 28009000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185649 |
| native | pcdc:toxicity_infusion |




## LinkML Source

<details>
```yaml
name: toxicity_infusion
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications.toxicity_infusion
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '28009000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185649
alias: toxicity_infusion
domain_of:
- ProtocolTreatmentModifications
range: ToxicityInfusionEnum
required: false
multivalued: true

```
</details>