# Enum: ResponseMethodEnum 



URI: [ResponseMethodEnum](ResponseMethodEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Bone Marrow Biopsy | ncit:C15193 | A biopsy involving the removal of a core tissue containing bone spicules and ... |
| Bone Scan | ncit:C17646 | A nuclear imaging method used to evaluate pathological bone metabolism |
| CT | ncit:C17204 | A method of examining structures within the body by scanning them with X rays... |
| Gallium | ncit:C66798 | An element with atomic symbol Ga, atomic number 31, and atomic weight 69 |
| Imaging | ncit:C17220 | A substance present in or produced by a tumor or by the host, that can be use... |
| MRI | ncit:C16809 | Imaging that uses radiofrequency waves and a strong magnetic field rather tha... |
| Not Applicable | ncit:C48660 | Determination of a value is not relevant in the current context |
| Pathology | ncit:C18189 | The medical science, and specialty practice, concerned with all aspects of di... |
| PET | ncit:C17007 | A technique for measuring the gamma radiation produced by collisions of elect... |
| PET-CT | ncit:C103512 | An imaging technique that utilizes positron emission tomography and computed ... |
| PET-MRI | ncit:C103514 | An imaging technique that utilizes positron emission tomography and magnetic ... |
| Tumor Marker | ncit:C17369 | Any technology or method that aids in the visualization of any biological pro... |
| Ultrasound | ncit:C64384 | High frequency sound, generally with a frequency greater than 20,000 Hz |
| X-ray | ncit:C38101 | A radiographic procedure using the emission of x-rays to form an image of the... |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [response_method](response_method.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: ResponseMethodEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Bone Marrow Biopsy:
    text: Bone Marrow Biopsy
    description: A biopsy involving the removal of a core tissue containing bone spicules
      and hematopoietic elements embedded in the marrow stroma. This procedure is
      done in the hip area mainly for the diagnosis and evaluation of neoplastic and
      non-neoplastic hematopoietic disorders (e.g. anemias, leukemias, lymphomas)
      and the evaluation of the spread of solid tumors (e.g. carcinomas, sarcomas)
      and lymphomas for therapeutic purposes.
    meaning: ncit:C15193
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.Bone Marrow Biopsy
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  Bone Scan:
    text: Bone Scan
    description: A nuclear imaging method used to evaluate pathological bone metabolism.
    meaning: ncit:C17646
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.Bone Scan
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  CT:
    text: CT
    description: A method of examining structures within the body by scanning them
      with X rays and using a computer to construct a series of cross-sectional scans
      along a single axis.
    meaning: ncit:C17204
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.CT
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  Gallium:
    text: Gallium
    description: An element with atomic symbol Ga, atomic number 31, and atomic weight
      69.7. A rare silvery (usually trivalent) metallic element; brittle at low temperatures
      but liquid above room temperature; occurs in trace amounts in bauxite and zinc
      ores.
    meaning: ncit:C66798
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.Gallium
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  Imaging:
    text: Imaging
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
          entity: pcdc.SubjectResponse.response_method.Imaging
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  MRI:
    text: MRI
    description: Imaging that uses radiofrequency waves and a strong magnetic field
      rather than x-rays to provide detailed pictures of internal organs and tissues.
      The technique is valuable for the diagnosis of many pathologic conditions, including
      cancer, heart and vascular disease, stroke, and joint and musculoskeletal disorders.
    meaning: ncit:C16809
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.MRI
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  Not Applicable:
    text: Not Applicable
    description: Determination of a value is not relevant in the current context.
    meaning: ncit:C48660
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.Not Applicable
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  Pathology:
    text: Pathology
    description: The medical science, and specialty practice, concerned with all aspects
      of disease, but with special reference to the essential nature, causes, and
      development of abnormal conditions, as well as the structural and functional
      changes that result from the disease processes. Informally used to mean the
      result of such an examination.
    meaning: ncit:C18189
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.Pathology
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  PET:
    text: PET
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
          entity: pcdc.SubjectResponse.response_method.PET
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  PET-CT:
    text: PET-CT
    description: An imaging technique that utilizes positron emission tomography and
      computed tomography in a single machine.
    meaning: ncit:C103512
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.PET-CT
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  PET-MRI:
    text: PET-MRI
    description: An imaging technique that utilizes positron emission tomography and
      magnetic resonance imaging in a single machine.
    meaning: ncit:C103514
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.PET-MRI
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  Tumor Marker:
    text: Tumor Marker
    description: Any technology or method that aids in the visualization of any biological
      process, cell, tissue or organ for use in screening, diagnosis, surgical procedures
      or therapy.
    meaning: ncit:C17369
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.Tumor Marker
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  Ultrasound:
    text: Ultrasound
    description: High frequency sound, generally with a frequency greater than 20,000
      Hz.
    meaning: ncit:C64384
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.Ultrasound
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
    comments:
    - ''
  X-ray:
    text: X-ray
    description: A radiographic procedure using the emission of x-rays to form an
      image of the structure penetrated by the radiation.
    meaning: ncit:C38101
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.SubjectResponse.response_method.X-ray
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012777'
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
          entity: pcdc.SubjectResponse.response_method.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012888'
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
          entity: pcdc.SubjectResponse.response_method.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012888'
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
          entity: pcdc.SubjectResponse.response_method.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '33012999'
    comments:
    - ''

```
</details>
