

# Slot: reason_off 



URI: [ncit:C169005](http://purl.obolibrary.org/obo/NCIT_C169005)
Alias: reason_off

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [OffProtocolTherapyOrStudy](OffProtocolTherapyOrStudy.md) |  |  no  |







## Properties

* Range: [ReasonOffEnum](ReasonOffEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 13005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C169005 |
| native | pcdc:reason_off |




## LinkML Source

<details>
```yaml
name: reason_off
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.OffProtocolTherapyOrStudy.reason_off
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '13005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C169005
alias: reason_off
domain_of:
- OffProtocolTherapyOrStudy
range: ReasonOffEnum
required: false
multivalued: true

```
</details>