

# Slot: total_dose_intended 



URI: [ncit:C173294](http://purl.obolibrary.org/obo/NCIT_C173294)
Alias: total_dose_intended

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Medication](Medication.md) |  |  no  |







## Properties

* Range: [Decimal](Decimal.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 27014000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C173294 |
| native | pcdc:total_dose_intended |




## LinkML Source

<details>
```yaml
name: total_dose_intended
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Medication.total_dose_intended
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '27014000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C173294
alias: total_dose_intended
domain_of:
- Medication
range: decimal
required: false
multivalued: true

```
</details>