

# Slot: age_at_staging 



URI: [ncit:C177359](http://purl.obolibrary.org/obo/NCIT_C177359)
Alias: age_at_staging

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Staging](Staging.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 23002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C177359 |
| native | pcdc:age_at_staging |




## LinkML Source

<details>
```yaml
name: age_at_staging
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Staging.age_at_staging
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '23002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C177359
alias: age_at_staging
domain_of:
- Staging
range: integer
required: false
multivalued: true

```
</details>