

# Slot: purpose 



URI: [ncit:C185526](http://purl.obolibrary.org/obo/NCIT_C185526)
Alias: purpose

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [BiopsyAndSurgicalProcedures](BiopsyAndSurgicalProcedures.md) |  |  no  |







## Properties

* Range: [PurposeEnum](PurposeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 26015000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185526 |
| native | pcdc:purpose |




## LinkML Source

<details>
```yaml
name: purpose
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.BiopsyAndSurgicalProcedures.purpose
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '26015000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185526
alias: purpose
domain_of:
- BiopsyAndSurgicalProcedures
range: PurposeEnum
required: false
multivalued: true

```
</details>