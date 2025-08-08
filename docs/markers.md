

# Slot: markers 



URI: [ncit:C51944](http://purl.obolibrary.org/obo/NCIT_C51944)
Alias: markers

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Immunohistochemistry](Immunohistochemistry.md) |  |  no  |







## Properties

* Range: [MarkersEnum](MarkersEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 21004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C51944 |
| native | pcdc:markers |




## LinkML Source

<details>
```yaml
name: markers
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Immunohistochemistry.markers
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '21004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C51944
alias: markers
domain_of:
- Immunohistochemistry
range: MarkersEnum
required: false
multivalued: true

```
</details>