

# Class: ProvenanceEvent 


_A record of provenance activity describing an action on a schema component._





URI: [pcdc:ProvenanceEvent](https://example.org/pcdc/ProvenanceEvent)






```mermaid
 classDiagram
    class ProvenanceEvent
    click ProvenanceEvent href "../ProvenanceEvent"
      ProvenanceEvent : activity_method
        
          
    
        
        
        ProvenanceEvent --> "1" ActivityMethodEnum : activity_method
        click ActivityMethodEnum href "../ActivityMethodEnum"
    

        
      ProvenanceEvent : activity_type
        
          
    
        
        
        ProvenanceEvent --> "1" ActivityTypeEnum : activity_type
        click ActivityTypeEnum href "../ActivityTypeEnum"
    

        
      ProvenanceEvent : agent
        
      ProvenanceEvent : date
        
      ProvenanceEvent : description
        
      ProvenanceEvent : entity
        
      
```




<!-- no inheritance hierarchy -->


## Slots

| Name | Cardinality and Range | Description | Inheritance |
| ---  | --- | --- | --- |
| [agent](agent.md) | 1 <br/> [String](String.md) | The person responsible for the activity | direct |
| [entity](entity.md) | 1 <br/> [String](String.md) | The schema element for which this ProvenanceEvent was generated | direct |
| [activity_type](activity_type.md) | 1 <br/> [ActivityTypeEnum](ActivityTypeEnum.md) | The kind of provenance activity being reported for this entity | direct |
| [activity_method](activity_method.md) | 1 <br/> [ActivityMethodEnum](ActivityMethodEnum.md) | How the provenance activity was carried out | direct |
| [description](description.md) | 0..1 <br/> [String](String.md) | Optional free-text description of the ProvenanceEvent | direct |
| [date](date.md) | 1 <br/> [Datetime](Datetime.md) | The date (YYYYMMDD) when this ProvenanceEvent occurred | direct |









## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema




## Mappings

| Mapping Type | Mapped Value |
| ---  | ---  |
| self | pcdc:ProvenanceEvent |
| native | pcdc:ProvenanceEvent |







## LinkML Source

<!-- TODO: investigate https://stackoverflow.com/questions/37606292/how-to-create-tabbed-code-blocks-in-mkdocs-or-sphinx -->

### Direct

<details>
```yaml
name: ProvenanceEvent
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: ProvenanceEvent
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
description: A record of provenance activity describing an action on a schema component.
from_schema: https://example.org/pcdc/schema
slots:
- agent
- entity
- activity_type
- activity_method
- description
- date

```
</details>

### Induced

<details>
```yaml
name: ProvenanceEvent
extensions:
  provenance:
    tag: provenance
    value:
    - agent: mwatkins
      entity: ProvenanceEvent
      type: authored
      method: script
      description: Initializing PCDC Data Model LinkML schema.
      date: '20250808'
description: A record of provenance activity describing an action on a schema component.
from_schema: https://example.org/pcdc/schema
attributes:
  agent:
    name: agent
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.agent
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    description: The person responsible for the activity.
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: prov:Agent
    alias: agent
    owner: ProvenanceEvent
    domain_of:
    - ProvenanceEvent
    range: string
    required: true
  entity:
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
    owner: ProvenanceEvent
    domain_of:
    - ProvenanceEvent
    range: string
    required: true
  activity_type:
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
    owner: ProvenanceEvent
    domain_of:
    - ProvenanceEvent
    range: ActivityTypeEnum
    required: true
  activity_method:
    name: activity_method
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.activity_method
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    description: How the provenance activity was carried out.
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: prov:used
    alias: activity_method
    owner: ProvenanceEvent
    domain_of:
    - ProvenanceEvent
    range: ActivityMethodEnum
    required: true
  description:
    name: description
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.description
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    description: Optional free-text description of the ProvenanceEvent.
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: rdfs:comment
    alias: description
    owner: ProvenanceEvent
    domain_of:
    - ProvenanceEvent
    range: string
    required: false
  date:
    name: date
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: ProvenanceEvent.date
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    description: The date (YYYYMMDD) when this ProvenanceEvent occurred.
    from_schema: https://example.org/pcdc/schema
    rank: 1000
    slot_uri: prov:generatedAtTime
    alias: date
    owner: ProvenanceEvent
    domain_of:
    - ProvenanceEvent
    range: datetime
    required: true

```
</details>