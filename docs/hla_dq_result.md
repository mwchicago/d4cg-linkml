

# Slot: hla_dq_result 



URI: [ncit:C168927](http://purl.obolibrary.org/obo/NCIT_C168927)
Alias: hla_dq_result

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [HlaDqResultEnum](HlaDqResultEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30016000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168927 |
| native | pcdc:hla_dq_result |




## LinkML Source

<details>
```yaml
name: hla_dq_result
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.hla_dq_result
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30016000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168927
alias: hla_dq_result
domain_of:
- StemCellTransplant
range: HlaDqResultEnum
required: false
multivalued: true

```
</details>