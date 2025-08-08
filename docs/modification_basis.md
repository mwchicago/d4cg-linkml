

# Slot: modification_basis 



URI: [ncit:C93529](http://purl.obolibrary.org/obo/NCIT_C93529)
Alias: modification_basis

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |







## Properties

* Range: [ModificationBasisEnum](ModificationBasisEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 28005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C93529 |
| native | pcdc:modification_basis |




## LinkML Source

<details>
```yaml
name: modification_basis
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications.modification_basis
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '28005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C93529
alias: modification_basis
domain_of:
- ProtocolTreatmentModifications
range: ModificationBasisEnum
required: false
multivalued: true

```
</details>