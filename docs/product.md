

# Slot: product 



URI: [ncit:C173287](http://purl.obolibrary.org/obo/NCIT_C173287)
Alias: product

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [TransfusionMedicineProcedure](TransfusionMedicineProcedure.md) |  |  no  |







## Properties

* Range: [ProductEnum](ProductEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 31005000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C173287 |
| native | pcdc:product |




## LinkML Source

<details>
```yaml
name: product
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.TransfusionMedicineProcedure.product
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '31005000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C173287
alias: product
domain_of:
- TransfusionMedicineProcedure
range: ProductEnum
required: false
multivalued: true

```
</details>