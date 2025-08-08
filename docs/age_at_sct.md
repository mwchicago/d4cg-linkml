

# Slot: age_at_sct 



URI: [ncit:C168853](http://purl.obolibrary.org/obo/NCIT_C168853)
Alias: age_at_sct

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [StemCellTransplant](StemCellTransplant.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 30002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168853 |
| native | pcdc:age_at_sct |




## LinkML Source

<details>
```yaml
name: age_at_sct
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.StemCellTransplant.age_at_sct
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '30002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168853
alias: age_at_sct
domain_of:
- StemCellTransplant
range: integer
required: false
multivalued: true

```
</details>