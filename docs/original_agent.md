

# Slot: original_agent 



URI: [ncit:C185650](http://purl.obolibrary.org/obo/NCIT_C185650)
Alias: original_agent

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProtocolTreatmentModifications](ProtocolTreatmentModifications.md) |  |  no  |







## Properties

* Range: [OriginalAgentEnum](OriginalAgentEnum.md)

* Multivalued: True





## Comments

* 

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 28010000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | ncit:C185650 |
| native | pcdc:original_agent |




## LinkML Source

<details>
```yaml
name: original_agent
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.ProtocolTreatmentModifications.original_agent
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '28010000'
comments:
- ''
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ncit:C185650
alias: original_agent
domain_of:
- ProtocolTreatmentModifications
range: OriginalAgentEnum
required: false
multivalued: true

```
</details>