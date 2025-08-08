# Enum: CauseOfDeathDetailEnum 



URI: [CauseOfDeathDetailEnum](CauseOfDeathDetailEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Bacterial Infection | ncit:C2890 | An acute infectious disorder that is caused by gram positive or gram negative... |
| Cardiac Disease | ncit:C3079 | A non-neoplastic or neoplastic disorder that affects the heart and/or the per... |
| Cardiac Failure | ncit:C50577 | Inability of the heart to pump blood at an adequate rate to meet tissue metab... |
| Fungal Infection | ncit:C3245 | An infection caused by a fungus |
| Graft Versus Host Disease | ncit:C3063 | A reaction, which may be fatal, in an immunocompromised subject (host) who ha... |
| Hemorrhage | ncit:C26791 | In medicine, loss of blood from damaged blood vessels |
| Infection, NOS | ncit:C128320 | The invasion of an organism's body tissues by disease-causing agents and thei... |
| Infection, Not Otherwise Specified | ncit:C128320 | The invasion of an organism's body tissues by disease-causing agents and thei... |
| Organ Failure, NOS | ncit:C185320 | The failure of an essential system in the body |
| Pulmonary Disease | ncit:C3198 | A non-neoplastic or neoplastic disorder affecting the lung |
| Sinusoidal Obstruction Syndrome | ncit:C26793 | A disorder characterized by inflammation and damage of the hepatic sinusoidal... |
| Surgical Complication | ncit:C164157 | A disease or disorder that occurs during, soon after or as a result of a surg... |
| Unacceptable Toxicity |  |  |
| Viral Infection | ncit:C3439 | Any disease caused by a virus |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [cause_of_death_detail](cause_of_death_detail.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: CauseOfDeathDetailEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Bacterial Infection:
    text: Bacterial Infection
    description: An acute infectious disorder that is caused by gram positive or gram
      negative bacteria; representative examples include pneumococcal, streptococcal,
      salmonella, and meningeal infections.
    meaning: ncit:C2890
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Bacterial Infection
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Cardiac Disease:
    text: Cardiac Disease
    description: A non-neoplastic or neoplastic disorder that affects the heart and/or
      the pericardium. Representative examples include endocarditis, pericarditis,
      atrial myxoma, cardiac myeloid sarcoma, and pericardial malignant mesothelioma.
    meaning: ncit:C3079
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Cardiac Disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Cardiac Failure:
    text: Cardiac Failure
    description: 'Inability of the heart to pump blood at an adequate rate to meet
      tissue metabolic requirements. Clinical symptoms of heart failure include: unusual
      dyspnea on light exertion, recurrent dyspnea occurring in the supine position,
      fluid retention or rales, jugular venous distension, pulmonary edema on physical
      exam, or pulmonary edema on chest x-ray presumed to be cardiac dysfunction.'
    meaning: ncit:C50577
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Cardiac Failure
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Fungal Infection:
    text: Fungal Infection
    description: An infection caused by a fungus.
    meaning: ncit:C3245
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Fungal Infection
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Graft Versus Host Disease:
    text: Graft Versus Host Disease
    description: A reaction, which may be fatal, in an immunocompromised subject (host)
      who has received an antigenically incompatible tissue transplant (graft) from
      an immunocompetent donor. The reaction is secondary to the activation of the
      transplanted cells against those host tissues that express an antigen not expressed
      by the donor, and is seen most commonly following bone marrow transplantation;
      acute disease is seen after 5-40 days, and chronic disease occurs weeks to months
      after transplantation.
    meaning: ncit:C3063
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Graft Versus
            Host Disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Hemorrhage:
    text: Hemorrhage
    description: In medicine, loss of blood from damaged blood vessels. A hemorrhage
      may be internal or external, and usually involves a lot of bleeding in a short
      time.
    meaning: ncit:C26791
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Hemorrhage
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Infection, NOS:
    text: Infection, NOS
    description: The invasion of an organism's body tissues by disease-causing agents
      and their multiplication, as well as the reaction by the host to these organisms
      and/or toxins that the organisms produce.
    meaning: ncit:C128320
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Infection, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Infection, Not Otherwise Specified:
    text: Infection, Not Otherwise Specified
    description: The invasion of an organism's body tissues by disease-causing agents
      and their multiplication, as well as the reaction by the host to these organisms
      and/or toxins that the organisms produce.
    meaning: ncit:C128320
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Infection, Not
            Otherwise Specified
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Organ Failure, NOS:
    text: Organ Failure, NOS
    description: The failure of an essential system in the body.
    meaning: ncit:C185320
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Organ Failure,
            NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Pulmonary Disease:
    text: Pulmonary Disease
    description: A non-neoplastic or neoplastic disorder affecting the lung. Representative
      examples of non-neoplastic disorders include chronic obstructive pulmonary disease
      and pneumonia. Representative examples of neoplastic disorders include benign
      processes (e.g., respiratory papilloma) and malignant processes (e.g., lung
      carcinoma and metastatic cancer to the lung).
    meaning: ncit:C3198
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Pulmonary Disease
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Sinusoidal Obstruction Syndrome:
    text: Sinusoidal Obstruction Syndrome
    description: A disorder characterized by inflammation and damage of the hepatic
      sinusoidal endothelial cells of the hepatic venules that leads to venular occlusion
      and hepatocellular necrosis. It is most often a conditioning-related toxicity
      that results as a complication of hematopoietic stem cell transplantation (HSCT).
      It has also been described in populations of individuals who have ingested pyrrolizidine
      plant alkaloids. The clinical signs and symptoms include hyperbilirubinemia,
      hepatomegaly, and fluid retention.
    meaning: ncit:C26793
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Sinusoidal Obstruction
            Syndrome
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Surgical Complication:
    text: Surgical Complication
    description: A disease or disorder that occurs during, soon after or as a result
      of a surgical procedure.
    meaning: ncit:C164157
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Surgical Complication
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Unacceptable Toxicity:
    text: Unacceptable Toxicity
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Unacceptable
            Toxicity
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Viral Infection:
    text: Viral Infection
    description: Any disease caused by a virus.
    meaning: ncit:C3439
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Viral Infection
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009777'
    comments:
    - ''
  Not Reported:
    text: Not Reported
    description: Not provided or available.
    meaning: ncit:C43234
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SurvivalCharacteristics.cause_of_death_detail.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '14009999'
    comments:
    - ''

```
</details>
