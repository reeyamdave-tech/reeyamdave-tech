<p align="center">
  <img src="assets/banner.svg" alt="Reeya Dave · Health Informatics" width="100%">
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/reeyamdave"><img src="https://img.shields.io/badge/LinkedIn-reeyamdave-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/reeyamdave-tech/hl7-fhir-pipeline"><img src="https://img.shields.io/badge/Project-HL7%20%E2%86%92%20FHIR-0f766e?style=flat" alt="HL7 to FHIR project"></a>
  <a href="https://github.com/reeyamdave-tech/medical-qa-nlp"><img src="https://img.shields.io/badge/Project-Medical%20NLP-7c3aed?style=flat" alt="Medical NLP project"></a>
</p>

I started in patient care as a **nursing assistant and phlebotomist**, and spent **six years entering EHR records and ICD-10-CM codes**. Now I build the data side: **HL7 and FHIR interfaces, clinical data analysis, and healthcare NLP**. I'm looking for **entry-level roles in health informatics, clinical data, and interface analysis**.

---

## 🩺 HL7 v2 → FHIR Integration Pipeline
*Interface engine · Dec 2026*

An **Open Integration Engine (Mirth Connect fork)** channel that reads HL7 v2 ADT messages, checks them, converts them to **FHIR R4 Patient** resources, and sends them to a live FHIR server. Also built in **Python**.

<p align="center">
  <img src="https://raw.githubusercontent.com/reeyamdave-tech/hl7-fhir-pipeline/main/docs/images/dashboard.png" alt="OIE dashboard showing messages received, filtered, sent and errored" width="100%">
</p>

| **3** | **11** | **2** | **0** |
|:---:|:---:|:---:|:---:|
| destinations | test messages run | bad messages caught | left stuck in the queue |

- **Routes by event type:** admits (A01) and registrations (A04) become FHIR; updates (A08) are filtered
- **Catches silent bad data:** a blank MRN and a month-13 birth date both looked "successful" until I added checks
- **Retry queue:** messages wait and resend when the FHIR server is down

`HL7 v2` `FHIR R4` `Mirth / OIE` `JavaScript` `Python` `REST APIs` `Synthea`

**[→ See the project](https://github.com/reeyamdave-tech/hl7-fhir-pipeline)**

---

## 🧠 Patient vs. Doctor Language in Medical NLP
*Clinical NLP · Rutgers course project · 2026*

Does a model trained on clinical text still work when patients write in their own words? I compared NER, text classification, and question answering on **16,407 medical Q&A pairs**.

<p align="center">
  <img src="https://raw.githubusercontent.com/reeyamdave-tech/medical-qa-nlp/main/images/classification_accuracy.svg" alt="Classification accuracy chart" width="80%">
</p>

| **96.07%** | **63.4%** | **16** |
|:---:|:---:|:---:|
| accuracy on doctor text | accuracy on patient questions | question types |

- **Fine-tuned DistilBERT** beat a Naive Bayes baseline by a wide margin
- **The gap matters:** accuracy dropped about 33 points on patient wording, and NER found no diseases at all in patient questions
- **Takeaway:** patient-facing AI has to be tested on real patient language

`Python` `Hugging Face` `DistilBERT` `spaCy / scispaCy` `scikit-learn` `PyTorch`

**[→ See the project](https://github.com/reeyamdave-tech/medical-qa-nlp)**

---

## 📊 More of my work
- **Drug Trial Analysis (SAS):** merged 2 trial files into 3,196 patients and compared drug vs. placebo across 3 sites with two-way ANOVA
- **Hospital Database (MySQL):** designed a 6-table database with 16 queries, including joins, a view, an index, and a rollback transaction
- **Diabetes Risk Factors (Tableau):** a 10-view story on 22 years of diabetes data
- **Research:** co-author on a systematic review of multimorbidity in Alzheimer's disease and a CDC BRFSS study on stress and mental health

---

## 🧰 Skills
| Area | Tools |
|---|---|
| Interoperability | HL7 v2 (ADT), FHIR R4, Mirth Connect / Open Integration Engine, REST APIs |
| Data & programming | Python (Pandas, NumPy, Statsmodels), SQL / MySQL, R, SAS, SPSS, JavaScript |
| AI & NLP | Hugging Face Transformers, spaCy, text classification |
| Analytics | Tableau, Excel, Jupyter, regression, ANOVA |
| Healthcare | EHR, ICD-10-CM, HIPAA, phlebotomy, patient care |

---

## 💡 How I work
- **Patients first.** I've drawn the blood and charted the vitals, so I know what bad data costs at the bedside.
- **Make errors loud.** A message that fails quietly is worse than one that fails with a clear reason.
- **Clear beats clever.** Plain notes, mapping tables, and a README anyone can follow.

<p align="center"><sub>All project data is synthetic or public. No real patient information.</sub></p>
