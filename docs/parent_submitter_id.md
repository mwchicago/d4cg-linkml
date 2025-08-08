

# Slot: parent_submitter_id 



URI: []()
Alias: parent_submitter_id

<!-- no inheritance hierarchy -->





## Applicable Classes

| Name | Description | Modifies Slot |
| --- | --- | --- |
| [Timing](Timing.md) |  |  no  |







## Properties

* Range: [String](String.md)

* Multivalued: True





## Comments

* D4CGNote: Mandatory field for time periods that fall within the context of a 'parent' time period. For example, a time period observation that represents the induction therapy (COURSE = 'Induction') of a frontline trial should reference a time period observation that represents the frontline trial (DISEASE_PHASE = 'Initial Diagnosis'). This ensures that multiple time period observations of the same type (e.g., the induction, consolidation, and maintenance courses of frontline therapy and the induction, consolidation, and maintenance courses of relapse therapy) can be easily grouped.

## Identifier and Mapping Information





### Annotations

| property | value |
| --- | --- |
| sequence_group | 12003000 |




### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self |  |
| native | pcdc:parent_submitter_id |




## LinkML Source

<details>
```yaml
name: parent_submitter_id
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: pcdc.Timing.parent_submitter_id
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
annotations:
  sequence_group:
    tag: sequence_group
    value: '12003000'
comments:
- 'D4CGNote: Mandatory field for time periods that fall within the context of a ''parent''
  time period. For example, a time period observation that represents the induction
  therapy (COURSE = ''Induction'') of a frontline trial should reference a time period
  observation that represents the frontline trial (DISEASE_PHASE = ''Initial Diagnosis'').
  This ensures that multiple time period observations of the same type (e.g., the
  induction, consolidation, and maintenance courses of frontline therapy and the induction,
  consolidation, and maintenance courses of relapse therapy) can be easily grouped.'
from_schema: https://example.org/pcdc/schema
rank: 1000
slot_uri: ''
alias: parent_submitter_id
domain_of:
- Timing
range: string
required: false
multivalued: true

```
</details>