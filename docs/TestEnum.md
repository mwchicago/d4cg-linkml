# Enum: TestEnum 



URI: [TestEnum](TestEnum.md)

## Permissible Values

| Value | Meaning | Description |
| --- | --- | --- |
| AFP | ncit:C21577 | This gene plays a role in fetal progression |
| Albumin | ncit:C64431 | A quantitative measurement of albumin present in a sample |
| Alkaline Phophatase | ncit:C64432 | A quantitative measurement of alkaline phosphatase present in a sample |
| Auer Rods | ncit:C74657 | The determination of the number of Auer rods present in a biospecimen |
| Blasts | ncit:C74605 | The determination of the number of blast cells present in a blood sample |
| CD34 | ncit:C102260 | The determination of the amount of CD34 expressing cells present in a sample |
| cfDNA | ncit:C128274 | DNA that is found in blood plasma and is not associated with cells in the cir... |
| CRP | ncit:C64548 | A quantitative measurement of the amount of C-reactive protein present in a s... |
| Cytology Malignant Cells | ncit:C74660 | The determination of the number of malignant cells present in a sample |
| EBV DNA | ncit:C166035 | The determination of the amount of Epstein-Barr virus DNA present in a sample |
| EBV IgG | ncit:C184675 | The determination of the amount of Epstein-Barr virus in a biological sample |
| Eosinophils | ncit:C64550 | The determination of the number of eosinophils in a blood sample |
| ESR | ncit:C74611 | A quantitative measurement of the distance that red blood cells travel in one... |
| Ferritin |  |  |
| Free T4 | ncit:C74786 | The determination of the amount of free thyroxine present in a sample |
| Hemoglobin | ncit:C64848 | A quantitative measurement of the amount of hemoglobin present in a biospecim... |
| LDH | ncit:C64855 | A quantitative measurement of the amount of lactate dehydrogenase present in ... |
| Lymphocytes | ncit:C12535 | The determination of the number of lymphocytes in a blood sample |
| miR-367-3p | ncit:C177302 | The determination of the amount of human microRNA 367-3p present in a sample |
| miR-371a-3p | ncit:C158711 | The human MIR371A wild-type allele is located in the vicinity of 19q13 |
| miR-372-3p | ncit:C82190 | The human MIR372 wild-type allele is located in the vicinity of 19q13 |
| miR-373-3p | ncit:C82191 | The human MIR373 wild-type allele is located in the vicinity of 19q13 |
| miR-375-3p | ncit:C101665 | Human MIR375 wild-type allele is located in the vicinity of 2q35 and is appro... |
| Monocytes | ncit:C64823 | The determination of the number of monocytes in a blood sample |
| Myelocyte | ncit:C13115 | A cell derived from a promyelocyte |
| Neutrophils | ncit:C51950 | A test to determine the number of neutrophils in a sample of blood |
| Phosphorus | ncit:C47934 | An element with atomic symbol P, atomic number 15, and atomic weight 30 |
| Platelets | ncit:C51951 | The determination of the number of platelets in a biospecimen |
| Protein Total | ncit:C64858 | A quantitative measurement of the amount of total protein present in a sample |
| RBC | ncit:C51946 | The determination of the number of erythrocytes in a biospecimen |
| Segmented Neutrophils | ncit:C81997 | The determination of the amount of segmented neutrophils present in a sample |
| Total T4 | ncit:C74794 | The determination of the amount of free and bound thyroxine present in a samp... |
| TSH | ncit:C64813 | A quantitative measurement of the amount of thyrotropin present in a sample |
| Uric Acid | ncit:C62652 | A white tasteless odorless crystalline product of protein metabolism, found i... |
| WBC | ncit:C51948 | A test to determine the number of leukocytes in a biospecimen |
| β-hCG | ncit:C64851 | A determination of the presence of Choriogonadotropin Beta protein |
| Echocardiogram | ncit:C16525 | A test that uses high-frequency sound waves (ultrasound) to create an image o... |
| EKG | ncit:C168186 | A record of the electrical activity of the heart |
| Pulmonary Function Test | ncit:C38081 | A broad range of tests that are performed to assess how well lungs inhale and... |




## Slots

| Name | Description |
| ---  | --- |
| [test](test.md) |  |






## Identifier and Mapping Information







### Schema Source


* from schema: https://example.org/pcdc/schema






## LinkML Source

<details>
```yaml
name: TestEnum
from_schema: https://example.org/pcdc/schema
rank: 1000
permissible_values:
  AFP:
    text: AFP
    description: This gene plays a role in fetal progression.
    meaning: ncit:C21577
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.AFP
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Albumin:
    text: Albumin
    description: A quantitative measurement of albumin present in a sample.
    meaning: ncit:C64431
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Albumin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Alkaline Phophatase:
    text: Alkaline Phophatase
    description: A quantitative measurement of alkaline phosphatase present in a sample.
    meaning: ncit:C64432
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Alkaline Phophatase
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Auer Rods:
    text: Auer Rods
    description: The determination of the number of Auer rods present in a biospecimen.
    meaning: ncit:C74657
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Auer Rods
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Blasts:
    text: Blasts
    description: The determination of the number of blast cells present in a blood
      sample.
    meaning: ncit:C74605
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Blasts
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  CD34:
    text: CD34
    description: The determination of the amount of CD34 expressing cells present
      in a sample.
    meaning: ncit:C102260
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.CD34
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  cfDNA:
    text: cfDNA
    description: DNA that is found in blood plasma and is not associated with cells
      in the circulation.
    meaning: ncit:C128274
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.cfDNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  CRP:
    text: CRP
    description: A quantitative measurement of the amount of C-reactive protein present
      in a sample.
    meaning: ncit:C64548
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.CRP
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Cytology Malignant Cells:
    text: Cytology Malignant Cells
    description: The determination of the number of malignant cells present in a sample.
    meaning: ncit:C74660
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Cytology Malignant Cells
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  EBV DNA:
    text: EBV DNA
    description: The determination of the amount of Epstein-Barr virus DNA present
      in a sample.
    meaning: ncit:C166035
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.EBV DNA
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  EBV IgG:
    text: EBV IgG
    description: The determination of the amount of Epstein-Barr virus in a biological
      sample.
    meaning: ncit:C184675
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.EBV IgG
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Eosinophils:
    text: Eosinophils
    description: The determination of the number of eosinophils in a blood sample.
    meaning: ncit:C64550
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Eosinophils
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  ESR:
    text: ESR
    description: A quantitative measurement of the distance that red blood cells travel
      in one hour in a sample of unclotted blood.
    meaning: ncit:C74611
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.ESR
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Ferritin:
    text: Ferritin
    description: ''
    meaning: ''
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Ferritin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Free T4:
    text: Free T4
    description: The determination of the amount of free thyroxine present in a sample.
    meaning: ncit:C74786
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Free T4
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Hemoglobin:
    text: Hemoglobin
    description: A quantitative measurement of the amount of hemoglobin present in
      a biospecimen.
    meaning: ncit:C64848
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Hemoglobin
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  LDH:
    text: LDH
    description: A quantitative measurement of the amount of lactate dehydrogenase
      present in a sample.
    meaning: ncit:C64855
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.LDH
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Lymphocytes:
    text: Lymphocytes
    description: The determination of the number of lymphocytes in a blood sample.
    meaning: ncit:C12535
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Lymphocytes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  miR-367-3p:
    text: miR-367-3p
    description: The determination of the amount of human microRNA 367-3p present
      in a sample.
    meaning: ncit:C177302
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.miR-367-3p
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  miR-371a-3p:
    text: miR-371a-3p
    description: The human MIR371A wild-type allele is located in the vicinity of
      19q13.42 and is approximately 67 bases in length. This allele, which encodes
      MIR371A pre-miRNA, may be involved in the regulation of target gene expression.
      Alteration in the expression of this gene is associated with malignant germ
      cell tumors.
    meaning: ncit:C158711
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.miR-371a-3p
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  miR-372-3p:
    text: miR-372-3p
    description: The human MIR372 wild-type allele is located in the vicinity of 19q13.41
      and is approximately 66 bases in length. This allele, which encodes MIR372 pre-miRNA,
      plays a role in the regulation of gene expression. Alteration in the expression
      of this gene is associated with development of testicular germ cell tumor and
      non-small cell lung cancer.
    meaning: ncit:C82190
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.miR-372-3p
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  miR-373-3p:
    text: miR-373-3p
    description: The human MIR373 wild-type allele is located in the vicinity of 19q13.41
      and is approximately 68 bases in length. This allele, which encodes MIR373 pre-miRNA,
      plays a role in the regulation of gene expression. Alteration in the expression
      of this gene is associated with development of testicular germ cell tumor and
      breast cancer.
    meaning: ncit:C82191
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.miR-373-3p
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  miR-375-3p:
    text: miR-375-3p
    description: Human MIR375 wild-type allele is located in the vicinity of 2q35
      and is approximately 70 bases in length. This allele, which encodes MIR375 pre-miRNA,
      is involved in the modulation of gene expression.
    meaning: ncit:C101665
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.miR-375-3p
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Monocytes:
    text: Monocytes
    description: The determination of the number of monocytes in a blood sample.
    meaning: ncit:C64823
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Monocytes
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Myelocyte:
    text: Myelocyte
    description: A cell derived from a promyelocyte. It differentiates into a metamyelocyte.
      It has a diameter of 10-18 micrometer, and an oval or round nucleus with finely
      granulated chromatin.
    meaning: ncit:C13115
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Myelocyte
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Neutrophils:
    text: Neutrophils
    description: A test to determine the number of neutrophils in a sample of blood.
    meaning: ncit:C51950
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Neutrophils
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Phosphorus:
    text: Phosphorus
    description: An element with atomic symbol P, atomic number 15, and atomic weight
      30.97.
    meaning: ncit:C47934
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Phosphorus
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Platelets:
    text: Platelets
    description: The determination of the number of platelets in a biospecimen.
    meaning: ncit:C51951
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Platelets
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Protein Total:
    text: Protein Total
    description: A quantitative measurement of the amount of total protein present
      in a sample.
    meaning: ncit:C64858
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Protein Total
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  RBC:
    text: RBC
    description: The determination of the number of erythrocytes in a biospecimen.
    meaning: ncit:C51946
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.RBC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Segmented Neutrophils:
    text: Segmented Neutrophils
    description: The determination of the amount of segmented neutrophils present
      in a sample.
    meaning: ncit:C81997
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Segmented Neutrophils
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Total T4:
    text: Total T4
    description: The determination of the amount of free and bound thyroxine present
      in a sample.
    meaning: ncit:C74794
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Total T4
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  TSH:
    text: TSH
    description: A quantitative measurement of the amount of thyrotropin present in
      a sample.
    meaning: ncit:C64813
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.TSH
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Uric Acid:
    text: Uric Acid
    description: A white tasteless odorless crystalline product of protein metabolism,
      found in the blood and urine, as well as trace amounts found in the various
      organs of the body. It can build up and form stones or crystals in various disease
      states.
    meaning: ncit:C62652
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.Uric Acid
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  WBC:
    text: WBC
    description: A test to determine the number of leukocytes in a biospecimen.
    meaning: ncit:C51948
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.WBC
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  β-hCG:
    text: β-hCG
    description: A determination of the presence of Choriogonadotropin Beta protein.
    meaning: ncit:C64851
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.LaboratoryTest.test.β-hCG
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '17005777'
    comments:
    - ''
  Echocardiogram:
    text: Echocardiogram
    description: A test that uses high-frequency sound waves (ultrasound) to create
      an image of the heart.
    meaning: ncit:C16525
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.test.Echocardiogram
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20004001'
    comments:
    - ''
  EKG:
    text: EKG
    description: A record of the electrical activity of the heart.
    meaning: ncit:C168186
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.test.EKG
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20004002'
    comments:
    - ''
  Pulmonary Function Test:
    text: Pulmonary Function Test
    description: A broad range of tests that are performed to assess how well lungs
      inhale and exhale air and how efficiently they transfer oxygen into the blood.
    meaning: ncit:C38081
    extensions:
      provenance:
        tag: provenance
        value:
        - agent: mwatkins
          entity: pcdc.FunctionTest.test.Pulmonary Function Test
          type: authored
          method: script
          description: Initializing PCDC Data Model LinkML schema.
          date: '20250808'
    annotations:
      sequence_group:
        tag: sequence_group
        value: '20004003'
    comments:
    - ''

```
</details>
