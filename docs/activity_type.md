

# Slot: activity_type 


_The kind of provenance activity being reported for this entity._





URI: [prov:Activity](http://www.w3.org/ns/prov#Activity)
Alias: activity_type

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [ProvenanceEvent](ProvenanceEvent.md) | A record of provenance activity describing an action on a schema component |  no  |







## Properties

* Range: [ActivityTypeEnum](ActivityTypeEnum.md)

* Required: True





## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | prov:Activity |
| native | pcdc:activity_type |




## LinkML Source

<details>
```yaml
name: activity_type
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: ProvenanceEvent.activity_type
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
description: The kind of provenance activity being reported for this entity.
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: prov:Activity
alias: activity_type
domain_of:
- ProvenanceEvent
range: ActivityTypeEnum
required: true

```
</details>