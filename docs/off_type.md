

# Slot: off_type 



URI: [ncit:C173256](http://purl.obolibrary.org/obo/NCIT_C173256)
Alias: off_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [OffProtocolTherapyOrStudy](OffProtocolTherapyOrStudy.md) |  |  no  |







## Properties

* Range: [OffTypeEnum](OffTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 13004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C173256 |
| native | pcdc:off_type |




## LinkML Source

<details>
```yaml
name: off_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.OffProtocolTherapyOrStudy.off_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '13004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C173256
alias: off_type
domain_of:
- OffProtocolTherapyOrStudy
range: OffTypeEnum
required: false
multivalued: true

```
</details>