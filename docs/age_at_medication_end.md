

# Slot: age_at_medication_end 



URI: [ncit:C172686](http://purl.obolibrary.org/obo/NCIT_C172686)
Alias: age_at_medication_end

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Medication](Medication.md) |  |  no  |







## Properties

* Range: [Integer](Integer.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 27003000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C172686 |
| native | pcdc:age_at_medication_end |




## LinkML Source

<details>
```yaml
name: age_at_medication_end
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Medication.age_at_medication_end
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '27003000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C172686
alias: age_at_medication_end
domain_of:
- Medication
range: integer
required: false
multivalued: true

```
</details>