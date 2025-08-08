

# Slot: molecular_markers 



URI: [ncit:C168895](http://purl.obolibrary.org/obo/NCIT_C168895)
Alias: molecular_markers

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [MinimalResidualDisease](MinimalResidualDisease.md) |  |  no  |







## Properties

* Range: [MolecularMarkersEnum](MolecularMarkersEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 34010000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168895 |
| native | pcdc:molecular_markers |




## LinkML Source

<details>
```yaml
name: molecular_markers
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.MinimalResidualDisease.molecular_markers
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '34010000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168895
alias: molecular_markers
domain_of:
- MinimalResidualDisease
range: MolecularMarkersEnum
required: false
multivalued: true

```
</details>