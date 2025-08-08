

# Slot: sensitivity 



URI: [ncit:C168957](http://purl.obolibrary.org/obo/NCIT_C168957)
Alias: sensitivity

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [MinimalResidualDisease](MinimalResidualDisease.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 34008000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168957 |
| native | pcdc:sensitivity |




## LinkML Source

<details>
```yaml
name: sensitivity
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.MinimalResidualDisease.sensitivity
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '34008000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168957
alias: sensitivity
domain_of:
- MinimalResidualDisease
range: decimal
required: false
multivalued: true

```
</details>