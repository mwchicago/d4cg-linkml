# Enum: CourseEnum 



URI: [CourseEnum](CourseEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Chemoimmunotherapy | ncit:C94251 | Chemotherapy combined with immunotherapy |
| Chemotherapy | ncit:C15632 | The use of synthetic or naturally-occurring chemicals for the treatment of di... |
| Consolidation | ncit:C15679 | Treatment that is given after initial therapy to kill any remaining cancer ce... |
| Immunotherapy | ncit:C15262 | Therapy designed to induce changes in a patient's immune status in order to t... |
| Induction | ncit:C158876 | The first choice of treatment for a particular type of cancer |
| Intensification | ncit:C173105 | A second round of intense chemotherapy as part of consolidation therapy |
| Maintenance | ncit:C15688 | Continuation of treatment for an extended period of time to prevent relapse |
| Palliative Treatment | ncit:C15292 | The patient- and family-centered active holistic care of patients with advanc... |
| Prephase | ncit:C168826 | A chemotherapy treatment administered prior to the definitive chemotherapy tr... |
| Radiation Therapy | ncit:C15313 | Treatment of a disease by means of exposure of the target or the whole body t... |
| Stem Cell Transplant Conditioning | ncit:C168794 | A regimen that can be used as a conditioning regimen for hematopoietic stem c... |




## Slots

| Name | Description |
| ---  | --- |
| [course](course.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: CourseEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Chemoimmunotherapy:
    text: Chemoimmunotherapy
    description: Chemotherapy combined with immunotherapy. Chemotherapy uses different
      drugs to kill or slow the growth of cancer cells; immunotherapy uses treatments
      to stimulate or restore the ability of the immune system to fight cancer.
    meaning: ncit:C94251
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Chemoimmunotherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Chemotherapy:
    text: Chemotherapy
    description: The use of synthetic or naturally-occurring chemicals for the treatment
      of diseases.
    meaning: ncit:C15632
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Chemotherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Consolidation:
    text: Consolidation
    description: Treatment that is given after initial therapy to kill any remaining
      cancer cells.
    meaning: ncit:C15679
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Consolidation
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Immunotherapy:
    text: Immunotherapy
    description: Therapy designed to induce changes in a patient's immune status in
      order to treat disease.
    meaning: ncit:C15262
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Immunotherapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Induction:
    text: Induction
    description: The first choice of treatment for a particular type of cancer.
    meaning: ncit:C158876
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Induction
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Intensification:
    text: Intensification
    description: A second round of intense chemotherapy as part of consolidation therapy.
    meaning: ncit:C173105
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Intensification
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Maintenance:
    text: Maintenance
    description: Continuation of treatment for an extended period of time to prevent
      relapse.
    meaning: ncit:C15688
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Maintenance
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Palliative Treatment:
    text: Palliative Treatment
    description: 'The patient- and family-centered active holistic care of patients
      with advanced, progressive disease. Essential components of Palliative Care
      are: pain and symptom control, communication regarding treatment and alternatives,
      prognosis, and available services, rehabilitation services, care that addresses
      treatment and palliative concerns, intellectual, emotional, social, and spiritual
      needs, terminal care, support in bereavement. The goal of Palliative Care is
      an achievement of the best quality of life for patients and their families.'
    meaning: ncit:C15292
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Palliative Treatment
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Prephase:
    text: Prephase
    description: A chemotherapy treatment administered prior to the definitive chemotherapy
      treatment.
    meaning: ncit:C168826
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Prephase
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Radiation Therapy:
    text: Radiation Therapy
    description: Treatment of a disease by means of exposure of the target or the
      whole body to radiation. Radiation therapy is often used as part of curative
      therapy and occasionally as a component of palliative treatment for cancer.
      Other uses include total body irradiation prior to transplantation.
    meaning: ncit:C15313
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Radiation Therapy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''
  Stem Cell Transplant Conditioning:
    text: Stem Cell Transplant Conditioning
    description: A regimen that can be used as a conditioning regimen for hematopoietic
      stem cell transplantation (HSCT).
    meaning: ncit:C168794
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Timing.course.Stem Cell Transplant Conditioning
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '12006777'
    comments:
    - ''

```
</details>
