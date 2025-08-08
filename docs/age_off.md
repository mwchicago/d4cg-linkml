

# Slot: age_off 



URI: [ncit:C172678](http://purl.obolibrary.org/obo/NCIT_C172678)
Alias: age_off

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [OffProtocolTherapyOrStudy](OffProtocolTherapyOrStudy.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 13002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C172678 |
| native | pcdc:age_off |




## LinkML Source

<details>
```yaml
name: age_off
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.OffProtocolTherapyOrStudy.age_off
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '13002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C172678
alias: age_off
domain_of:
- OffProtocolTherapyOrStudy
range: integer
required: false
multivalued: true

```
</details>