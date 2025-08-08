# Enum: DetectionMethodEnum 



URI: [DetectionMethodEnum](DetectionMethodEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Biopsy | ncit:C15189 | The removal of tissue specimens or fluid from the living body for microscopic... |
| Bone Marrow Results | ncit:C190021 | The results of bone marrow laboratory tests |
| Bone Scan |  |  |
| Cerebrospinal Fluid Results | ncit:C168884 | The results of cerebrospinal fluid laboratory tests |
| Clinical Signs or Symptoms | ncit:C100104 | Objective evidence of disease perceptible to the examining practitioner (sign... |
| CT Scan | ncit:C17204 | A method of examining structures within the body by scanning them with X rays... |
| Gallium Scan  | ncit:C38087 | A nuclear imaging procedure in which gallium-67 is used as the radiopharmaceu... |
| Imaging | ncit:C17369 | Any technology or method that aids in the visualization of any biological pro... |
| Imaging, NOS | ncit:C17369 | Any technology or method that aids in the visualization of any biological pro... |
| Lymphangiogram | ncit:C16805 | An x-ray image of the lymphatic system using a radiopaque imaging agent |
| MRI |  |  |
| PET Scan | ncit:C17007 | A technique for measuring the gamma radiation produced by collisions of elect... |
| PET-CT |  |  |
| PET-MRI |  |  |
| Physical Examination | ncit:C20989 | A systemic evaluation of the body and its functions using visual inspection, ... |
| Staging Laparotomy | ncit:C185327 | A laparotomy performed with the intent of staging a disease from the observat... |
| Ultrasound |  |  |
| X-Ray |  |  |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |
| CT |  |  |
| Gallium |  |  |
| PET |  |  |
| Tumor marker | ncit:C17220 | A substance present in or produced by a tumor or by the host, that can be use... |




## Slots

| Name | Description |
| ---  | --- |
| [detection_method](detection_method.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: DetectionMethodEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Biopsy:
    text: Biopsy
    description: The removal of tissue specimens or fluid from the living body for
      microscopic examination, performed to establish a diagnosis.
    meaning: ncit:C15189
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Biopsy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  Bone Marrow Results:
    text: Bone Marrow Results
    description: The results of bone marrow laboratory tests.
    meaning: ncit:C190021
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.detection_method.Bone Marrow Results
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009777'
    comments:
    - ''
  Bone Scan:
    text: Bone Scan
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Bone Scan
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  Cerebrospinal Fluid Results:
    text: Cerebrospinal Fluid Results
    description: The results of cerebrospinal fluid laboratory tests.
    meaning: ncit:C168884
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.detection_method.Cerebrospinal Fluid
            Results
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009777'
    comments:
    - ''
  Clinical Signs or Symptoms:
    text: Clinical Signs or Symptoms
    description: Objective evidence of disease perceptible to the examining practitioner
      (sign) and subjective evidence of disease perceived by the patient (symptom).
    meaning: ncit:C100104
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Clinical Signs or Symptoms
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  CT Scan:
    text: CT Scan
    description: A method of examining structures within the body by scanning them
      with X rays and using a computer to construct a series of cross-sectional scans
      along a single axis.
    meaning: ncit:C17204
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.detection_method.CT Scan
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009777'
    comments:
    - ''
  'Gallium Scan ':
    text: 'Gallium Scan '
    description: A nuclear imaging procedure in which gallium-67 is used as the radiopharmaceutical.
      Gallium binds to transferrin, leukocyte lactoferrin, bacterial siderophores
      and inflammatory proteins and thereby can be used to localize foci of infection.
      It is also taken up by several tumors, thus gallium scintigraphy can be used
      for the staging of tumors.
    meaning: ncit:C38087
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: 'pcdc.DiseaseSiteAssessment.detection_method.Gallium Scan '
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009777'
    comments:
    - ''
  Imaging:
    text: Imaging
    description: Any technology or method that aids in the visualization of any biological
      process, cell, tissue or organ for use in screening, diagnosis, surgical procedures
      or therapy.
    meaning: ncit:C17369
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Imaging
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  Imaging, NOS:
    text: Imaging, NOS
    description: Any technology or method that aids in the visualization of any biological
      process, cell, tissue or organ for use in screening, diagnosis, surgical procedures
      or therapy.
    meaning: ncit:C17369
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Imaging, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  Lymphangiogram:
    text: Lymphangiogram
    description: An x-ray image of the lymphatic system using a radiopaque imaging
      agent.
    meaning: ncit:C16805
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.detection_method.Lymphangiogram
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009777'
    comments:
    - ''
  MRI:
    text: MRI
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.MRI
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  PET Scan:
    text: PET Scan
    description: A technique for measuring the gamma radiation produced by collisions
      of electrons and positrons (anti-electrons) within living tissue. In positron
      emission tomography (PET), a subject is given a dose of a positron-emitting
      radionuclide attached to a metabolically active substance (for example, 2-fluoro-2-deoxy-D-glucose
      (FDG), which is similar to a naturally occurring sugar, glucose, with the addition
      of a radioactive fluorine atom). When living tissue containing the positron
      emitter is bombarded by electrons, gamma radiation produced by collisions of
      electrons and positrons is detected by a scanner, revealing in fine detail the
      tissue location of the metabolically-active substance administered.
    meaning: ncit:C17007
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.detection_method.PET Scan
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009777'
    comments:
    - ''
  PET-CT:
    text: PET-CT
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.PET-CT
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  PET-MRI:
    text: PET-MRI
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.PET-MRI
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  Physical Examination:
    text: Physical Examination
    description: A systemic evaluation of the body and its functions using visual
      inspection, palpation, percussion and auscultation. The purpose is to determine
      the presence or absence of physical signs of disease or abnormality for an individual's
      health assessment.
    meaning: ncit:C20989
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.detection_method.Physical Examination
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009777'
    comments:
    - ''
  Staging Laparotomy:
    text: Staging Laparotomy
    description: A laparotomy performed with the intent of staging a disease from
      the observations.
    meaning: ncit:C185327
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseSiteAssessment.detection_method.Staging Laparotomy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009777'
    comments:
    - ''
  Ultrasound:
    text: Ultrasound
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Ultrasound
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  X-Ray:
    text: X-Ray
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.X-Ray
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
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
          entity: pcdc.DiseaseSiteAssessment.detection_method.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '24009888'
    comments:
    - ''
  Unknown:
    text: Unknown
    description: Reported as unknown by the data contributor.
    meaning: ncit:C17998
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003888'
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
          entity: pcdc.DiseaseCharacteristics.detection_method.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003999'
    comments:
    - ''
  CT:
    text: CT
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.CT
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  Gallium:
    text: Gallium
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Gallium
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  PET:
    text: PET
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.PET
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''
  Tumor marker:
    text: Tumor marker
    description: A substance present in or produced by a tumor or by the host, that
      can be used for differentiating neoplastic from normal tissue based on measurements
      in body fluids, secretions, cells, and/or tissues. Markers are used in diagnosis,
      staging and prognosis of cancer, provide an estimation of tumor burden, and
      serve for monitoring effects of therapy, detecting recurrence, localization
      of tumors, and screening in general populations.
    meaning: ncit:C17220
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.DiseaseCharacteristics.detection_method.Tumor marker
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '25003777'
    comments:
    - ''

```
</details>
