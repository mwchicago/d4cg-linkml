# Enum: SomaticMalignancyTypeEnum 



URI: [SomaticMalignancyTypeEnum](SomaticMalignancyTypeEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| Adenocarcinoma | ncit:C2852 | A common cancer characterized by the presence of malignant glandular cells |
| Malignant Histiocytosis | ncit:C7202 | An antiquated term referring to cases of systemic non-Hodgkin lymphomas which... |
| Primitive Neuroectodermal Tumor | ncit:C3716 | A malignant neoplasm that originates in the neuroectoderm |
| Rhabdomyosarcoma | ncit:C3359 | A rare aggressive malignant mesenchymal neoplasm arising from skeletal muscle |
| Sarcoma, NOS | ncit:C9118 | A usually aggressive malignant neoplasm of the soft tissue or bone |
| Squamous Cell Carcinoma | ncit:C2929 | A carcinoma arising from squamous epithelial cells |
| Other | ncit:C17649 | Different than the one(s) previously specified or mentioned |
| Unknown | ncit:C17998 | Reported as unknown by the data contributor |
| Not Reported | ncit:C43234 | Not provided or available |




## Slots

| Name | Description |
| ---  | --- |
| [somatic_malignancy_type](somatic_malignancy_type.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: SomaticMalignancyTypeEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  Adenocarcinoma:
    text: Adenocarcinoma
    description: A common cancer characterized by the presence of malignant glandular
      cells. Morphologically, adenocarcinomas are classified according to the growth
      pattern (e.g., papillary, alveolar) or according to the secreting product (e.g.,
      mucinous, serous). Representative examples of adenocarcinoma are ductal and
      lobular breast carcinoma, lung adenocarcinoma, renal cell carcinoma, hepatocellular
      carcinoma (hepatoma), colon adenocarcinoma, and prostate adenocarcinoma.
    meaning: ncit:C2852
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.somatic_malignancy_type.Adenocarcinoma
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018777'
    comments:
    - ''
  Malignant Histiocytosis:
    text: Malignant Histiocytosis
    description: An antiquated term referring to cases of systemic non-Hodgkin lymphomas
      which are composed of large, atypical neoplastic lymphoid cells and cases of
      hemophagocytic syndromes. In the past, cases of anaplastic large cells lymphoma
      were called malignant histiocytosis.
    meaning: ncit:C7202
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.somatic_malignancy_type.Malignant Histiocytosis
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018777'
    comments:
    - ''
  Primitive Neuroectodermal Tumor:
    text: Primitive Neuroectodermal Tumor
    description: A malignant neoplasm that originates in the neuroectoderm. The neuroectoderm
      constitutes the portion of the ectoderm of the early embryo that gives rise
      to the central and peripheral nervous systems and includes some glial cell precursors.
    meaning: ncit:C3716
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.somatic_malignancy_type.Primitive Neuroectodermal
            Tumor
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018777'
    comments:
    - ''
  Rhabdomyosarcoma:
    text: Rhabdomyosarcoma
    description: A rare aggressive malignant mesenchymal neoplasm arising from skeletal
      muscle. It usually occurs in children and young adults. Only a small percentage
      of tumors arise in the skeletal muscle of the extremities. The majority arise
      in other anatomic sites.
    meaning: ncit:C3359
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.somatic_malignancy_type.Rhabdomyosarcoma
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018777'
    comments:
    - ''
  Sarcoma, NOS:
    text: Sarcoma, NOS
    description: A usually aggressive malignant neoplasm of the soft tissue or bone.
      It arises from muscle, fat, fibrous tissue, bone, cartilage, and blood vessels.
      Sarcomas occur in both children and adults. The prognosis depends largely on
      the degree of differentiation (grade) of the neoplasm. Representative subtypes
      are liposarcoma, leiomyosarcoma, osteosarcoma, and chondrosarcoma.
    meaning: ncit:C9118
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.somatic_malignancy_type.Sarcoma, NOS
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018777'
    comments:
    - ''
  Squamous Cell Carcinoma:
    text: Squamous Cell Carcinoma
    description: A carcinoma arising from squamous epithelial cells. Morphologically,
      it is characterized by the proliferation of atypical, often pleomorphic squamous
      cells. Squamous cell carcinomas are graded by the degree of cellular differentiation
      as well, moderately, or poorly differentiated. Well differentiated carcinomas
      are usually associated with keratin production and the presence of intercellular
      bridges between adjacent cells. Representative examples are lung squamous cell
      carcinoma, skin squamous cell carcinoma, and cervical squamous cell carcinoma.
    meaning: ncit:C2929
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.Diagnosis.somatic_malignancy_type.Squamous Cell Carcinoma
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018777'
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
          entity: pcdc.Diagnosis.somatic_malignancy_type.Other
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018888'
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
          entity: pcdc.Diagnosis.somatic_malignancy_type.Unknown
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018888'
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
          entity: pcdc.Diagnosis.somatic_malignancy_type.Not Reported
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '22018999'
    comments:
    - ''

```
</details>
