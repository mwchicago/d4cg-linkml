

# Slot: age_at_ihc 



URI: [ncit:C175006](http://purl.obolibrary.org/obo/NCIT_C175006)
Alias: age_at_ihc

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Immunohistochemistry](Immunohistochemistry.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 21002000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C175006 |
| native | pcdc:age_at_ihc |




## LinkML Source

<details>
```yaml
name: age_at_ihc
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Immunohistochemistry.age_at_ihc
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '21002000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C175006
alias: age_at_ihc
domain_of:
- Immunohistochemistry
range: integer
required: false
multivalued: true

```
</details>