

# Slot: diagnosis 



URI: [ncit:C15220](http://purl.obolibrary.org/obo/NCIT_C15220)
Alias: diagnosis

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Diagnosis](Diagnosis.md) |  |  no  |







## Properties

* Range: [DiagnosisEnum](DiagnosisEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 22006000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C15220 |
| native | pcdc:diagnosis |




## LinkML Source

<details>
```yaml
name: diagnosis
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Diagnosis.diagnosis
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '22006000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C15220
alias: diagnosis
domain_of:
- Diagnosis
range: DiagnosisEnum
required: false
multivalued: true

```
</details>