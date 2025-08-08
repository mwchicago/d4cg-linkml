

# Slot: modification 



URI: [ncit:C185632](http://purl.obolibrary.org/obo/NCIT_C185632)
Alias: modification

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |







## Properties

* Range: [ModificationEnum](ModificationEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 28004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185632 |
| native | pcdc:modification |




## LinkML Source

<details>
```yaml
name: modification
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications.modification
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '28004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185632
alias: modification
domain_of:
- ProtocolTreatmentModifications
range: ModificationEnum
required: false
multivalued: true

```
</details>