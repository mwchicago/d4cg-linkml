# Enum: ToxicityDetailEnum 



URI: [ToxicityDetailEnum](ToxicityDetailEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Allergic Reaction | ncit:C114476 | An immune response that occurs following re-exposure to an innocuous antigen,... |
| Cardiac Toxicity | ncit:C27994 | Toxicity that impairs or damages the heart |
| Endocrine Toxicity | ncit:C138163 | Indicates that a toxicity adverse effect has been experienced during endocrin... |
| GI Toxicity | ncit:C185646 | Toxicity that impairs or damages the gastrointestinal system |
| Hepatic Toxicity | ncit:C185645 | Toxicity that impairs or damages the liver |
| Infection | ncit:C128320 | The invasion of an organism's body tissues by disease-causing agents and thei... |
| Mucositis | ncit:C115965 | Inflammation of the mucous membranes |
| Musculoskeletal Toxicity | ncit:C185647 | A toxicity that impairs or damages the musculoskeletal system |
| Neuropathy | ncit:C4731 | A disorder affecting the cranial nerves or the peripheral nervous system |
| Neutropenia | ncit:C80520 | A decrease in the number of neutrophils in the peripheral blood |
| Psychiatric Toxicity | ncit:C185648 | Toxicity that develops due to the administration of psychiatric medications |
| Pulmonary Toxicity | ncit:C177374 | Toxicity that impairs or damages the lung(s) |
| Rashes | ncit:C39594 | Any change in the skin which affects its appearance or texture |
| Renal Toxicity | ncit:C115459 | Toxicity that impairs or damages the kidney |
| Thrombocytopenia | ncit:C3408 | A laboratory test result indicating that there is an abnormally small number ... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |




## Slots

| Name | Description |
| ---  | --- |
| [toxicity_detail](toxicity_detail.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ToxicityDetailEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Allergic Reaction:
    text: Allergic Reaction
    description: An immune response that occurs following re-exposure to an innocuous
      antigen, and that requires the presence of existing antibodies against that
      antigen. This response involves the binding of IgE to mast cells, and may worsen
      with repeated exposures.
    meaning: ncit:C114476
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Allergic Reaction
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Cardiac Toxicity:
    text: Cardiac Toxicity
    description: Toxicity that impairs or damages the heart. This condition is often
      caused by the administration of a pharmaceutical agent that initiates a poisonous
      or toxic response in cardiac tissue.
    meaning: ncit:C27994
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Cardiac Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Endocrine Toxicity:
    text: Endocrine Toxicity
    description: Indicates that a toxicity adverse effect has been experienced during
      endocrine drug treatment.
    meaning: ncit:C138163
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Endocrine Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  GI Toxicity:
    text: GI Toxicity
    description: "Toxicity that impairs or damages the gastrointestinal system.\t"
    meaning: ncit:C185646
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.GI Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Hepatic Toxicity:
    text: Hepatic Toxicity
    description: "Toxicity that impairs or damages the liver.\t"
    meaning: ncit:C185645
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Hepatic Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Infection:
    text: Infection
    description: The invasion of an organism's body tissues by disease-causing agents
      and their multiplication, as well as the reaction by the host to these organisms
      and/or toxins that the organisms produce.
    meaning: ncit:C128320
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Infection
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Mucositis:
    text: Mucositis
    description: Inflammation of the mucous membranes.
    meaning: ncit:C115965
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Mucositis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Musculoskeletal Toxicity:
    text: Musculoskeletal Toxicity
    description: A toxicity that impairs or damages the musculoskeletal system.
    meaning: ncit:C185647
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Musculoskeletal
            Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Neuropathy:
    text: Neuropathy
    description: A disorder affecting the cranial nerves or the peripheral nervous
      system. It manifests with pain, tingling, numbness, and muscle weakness. It
      may be the result of physical injury, toxic substances, viral diseases, diabetes,
      renal failure, cancer, and drugs.
    meaning: ncit:C4731
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Neuropathy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Neutropenia:
    text: Neutropenia
    description: A decrease in the number of neutrophils in the peripheral blood.
    meaning: ncit:C80520
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Neutropenia
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Psychiatric Toxicity:
    text: Psychiatric Toxicity
    description: "Toxicity that develops due to the administration of psychiatric\
      \ medications.\t"
    meaning: ncit:C185648
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Psychiatric
            Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Pulmonary Toxicity:
    text: Pulmonary Toxicity
    description: Toxicity that impairs or damages the lung(s). This condition is often
      caused by the administration of a pharmaceutical agent that causes damage to
      the lungs.
    meaning: ncit:C177374
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Pulmonary Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Rashes:
    text: Rashes
    description: Any change in the skin which affects its appearance or texture. A
      rash may be localized to one part of the body, or affect all the skin. Rashes
      may cause the skin to change color, itch, become warm, bumpy, dry, cracked or
      blistered, swell and may be painful.
    meaning: ncit:C39594
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Rashes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Renal Toxicity:
    text: Renal Toxicity
    description: Toxicity that impairs or damages the kidney. This condition is often
      caused by the administration of a pharmaceutical agent that causes damage to
      the kidney.
    meaning: ncit:C115459
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Renal Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Thrombocytopenia:
    text: Thrombocytopenia
    description: A laboratory test result indicating that there is an abnormally small
      number of platelets in the circulating blood.
    meaning: ncit:C3408
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Thrombocytopenia
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007777'
    comments:
    - ''
  Other:
    text: Other
    description: Different than the one(s) previously specified or mentioned.
    meaning: ncit:C17649
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.ProtocolTreatmentModifications.toxicity_detail.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '28007888'
    comments:
    - ''

```
</details>
