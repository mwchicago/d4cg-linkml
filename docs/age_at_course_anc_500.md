

# Slot: age_at_course_anc_500 



URI: [ncit:C168852](http://purl.obolibrary.org/obo/NCIT_C168852)
Alias: age_at_course_anc_500

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Timing](Timing.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 12011000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C168852 |
| native | pcdc:age_at_course_anc_500 |




## LinkML Source

<details>
```yaml
name: age_at_course_anc_500
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Timing.age_at_course_anc_500
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '12011000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C168852
alias: age_at_course_anc_500
domain_of:
- Timing
range: integer
required: false
multivalued: true

```
</details>