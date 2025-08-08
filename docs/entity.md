

# Slot: entity 


_The schema element for which this ProvenanceEvent was generated._





URI: [prov:Entity](http://www.w3.org/ns/prov#Entity)
Alias: entity

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProvenanceEvent](ProvenanceEvent.md) | A record of provenance activity describing an action on a schema component |  no  |







## Properties

* Range: [String](String.md)

* Required: True





## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | prov:Entity |
| native | pcdc:entity |




## LinkML Source

<details>
```yaml
name: entity
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: ProvenanceEvent.entity
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
description: The schema element for which this ProvenanceEvent was generated.
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: prov:Entity
alias: entity
domain_of:
- ProvenanceEvent
range: string
required: true

```
</details>