

# Slot: stage 



URI: [ncit:C16899](http://purl.obolibrary.org/obo/NCIT_C16899)
Alias: stage

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Staging](Staging.md) |  |  no  |







## Properties

* Range: [StageEnum](StageEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 23004000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C16899 |
| native | pcdc:stage |




## LinkML Source

<details>
```yaml
name: stage
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Staging.stage
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '23004000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C16899
alias: stage
domain_of:
- Staging
range: StageEnum
required: false
multivalued: true

```
</details>