

# Slot: product_type 



URI: [ncit:C185655](http://purl.obolibrary.org/obo/NCIT_C185655)
Alias: product_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [TransfusionMedicineProcedure](TransfusionMedicineProcedure.md) |  |  no  |







## Properties

* Range: [ProductTypeEnum](ProductTypeEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 31006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185655 |
| native | pcdc:product_type |




## LinkML Source

<details>
```yaml
name: product_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.TransfusionMedicineProcedure.product_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '31006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185655
alias: product_type
domain_of:
- TransfusionMedicineProcedure
range: ProductTypeEnum
required: false
multivalued: true

```
</details>