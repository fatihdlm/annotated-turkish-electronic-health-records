# Annotated Turkish Electronic Health Records (TEHRs)

This repository contains a **manually annotated benchmark dataset of Turkish Electronic Health Records (TEHRs)** created for **de-identification and Named Entity Recognition (NER)** research.  
The dataset was developed as part of a **doctoral thesis** and used in an academic study focusing on deep learning and transformer-based models for privacy preservation in clinical text.

📌 **Language**: Turkish  
📌 **Task**: De-identification / Named Entity Recognition (NER)  
📌 **Format**: CoNLL (IOB2 tagging)

Repository URL:  
https://github.com/fatihdlm/annotated-turkish-electronic-health-records

---

## 1. Purpose and Motivation

Electronic Health Records (EHRs) contain sensitive personal and medical information that must be protected before secondary use.  
Although large benchmark datasets exist for English clinical text, **Turkish EHR datasets for de-identification are extremely limited**.

This dataset aims to:

- Provide a **gold-standard annotated benchmark** for Turkish clinical NER
- Support **automated de-identification** research
- Enable reproducible evaluation of **BiLSTM, BiLSTM+CRF, and transformer-based models**
- Address the gap in **non-English, low-resource clinical NLP**

---

## 2. Data Origin and Ethical Context

- **Source**: University hospital clinical records  
- **Collection period**: 2010–2011  
- **Original archive size**:
  - 641,078 clinical documents
  - 38,937 unique patients

At the time of data collection, comprehensive legal frameworks such as the Turkish Personal Data Protection Law (KVKK) were not yet in effect, and formal ethics approval procedures for secondary use of clinical text were not standardized in Türkiye.

⚠️ **Ethical Note**

- The dataset was originally obtained in **non-de-identified form**
- Used **only for retrospective research purposes**
- No patient interaction, no re-identification attempts
- No clinical decision-making involved
- The sole purpose is to develop and evaluate **automated de-identification methods**

---

## 3. Preprocessing Pipeline

Due to substantial quality issues in the raw archive (noise, duplicates, short entries), a multi-stage preprocessing pipeline was applied.

### 3.1 Initial Filtering

The following documents were removed:

- Empty records
- Documents with fewer than **10 characters**
- Duplicate clinical notes

### 3.2 Cleaned Background Dataset

After preprocessing:

- **582,155 documents** retained
- Used **only for corpus characterization**
- **Not used directly** for model training or evaluation

Summary statistics of the cleaned archive:

| Statistic | Value |
|--------|------|
| Total documents | 582,155 |
| Average tokens per document | 65.02 |
| Average characters per document | 505.56 |

---

## 4. Benchmark Dataset Construction

From the cleaned archive:

1. **5,000 documents** containing explicit protected health information (PHI) were identified through manual review
2. **1,000 documents** were selected as a **representative benchmark dataset**
3. Each document corresponds to **one Turkish Electronic Health Record (TEHR)**

📌 **All experimental results reported in the associated paper are based exclusively on this 1,000-document benchmark dataset.**

---

## 5. Annotation Process

### 5.1 Annotation Tool

Annotations were performed using **Doccano**, a web-based open-source annotation platform.

### 5.2 Annotation Scheme

- **Task**: Named Entity Recognition (NER) for de-identification
- **Tagging format**: IOB2
- **Token-level annotation**
- **No lemmatization or stemming applied**

Surface forms were preserved intentionally, as de-identification relies heavily on formatting, capitalization, and morphological cues—particularly in Turkish clinical text.

### 5.3 Annotators

- **Three annotators** with domain knowledge
- Shared annotation guideline
- Joint review of schema and representative examples
- Ambiguous cases resolved via **consensus adjudication**
- Final dataset represents a **gold-standard annotation**

Inter-annotator agreement was measured on a 10% subset (100 documents) before adjudication, achieving a Fleiss' kappa of 0.89, indicating substantial agreement.

---

## 6. Entity Types

The dataset includes the following entity categories relevant to de-identification:

- **PER** – Person names
- **DATE** – Dates
- **AGE** – Age expressions
- **PHONE** – Phone numbers
- **LOC** – Locations
- **ORG** – Organizations
- **MRID** – Medical record identifiers

All entities follow the **IOB2 format** (e.g., `B-PER`, `I-DATE`).

---

## 7. Annotation Statistics

Total tokens: **120,900**

| Entity Type | Token Count | Percentage (%) |
|-----------|------------|----------------|
| O | 113,428 | 93.81 |
| B-DATE | 2,365 | 1.95 |
| I-PER | 1,343 | 1.11 |
| B-AGE | 995 | 0.82 |
| B-PER | 815 | 0.67 |
| I-DATE | 756 | 0.62 |
| B-MRID | 404 | 0.33 |
| B-ORG | 265 | 0.21 |
| I-LOC | 156 | 0.12 |
| I-ORG | 155 | 0.12 |
| B-LOC | 100 | 0.08 |
| I-PHONE | 61 | 0.05 |
| I-AGE | 32 | 0.02 |
| B-PHONE | 25 | 0.02 |

⚠️ The dataset exhibits **strong class imbalance**, reflecting real-world clinical narratives and posing a realistic challenge for NER models.

---

## 8. Dataset Format and Splits

The dataset is provided in **CoNLL format**:

### Predefined Splits

- `train_data.conll`
- `dev_data.conll`
- `test_data.conll`

These predefined splits ensure **reproducibility** and fair model comparison.

---

## 9. Intended Use

This dataset is suitable for:

- De-identification of Turkish Electronic Health Records
- Named Entity Recognition (NER)
- Benchmarking deep learning models
- Transformer fine-tuning
- Academic research and evaluation

---

## 10. Citation

If you use this dataset, please cite the following work:

> **Fatih Dilmaç, Adil Alpkocak**  
> *De-Identification of Electronic Health Records Using Deep Learning and Transformers*  
> (Journal information will be added upon publication)

---

## 11. License and Availability

- The dataset was developed as part of a **doctoral thesis**
- Public release is aligned with journal publication
- Repository structure and documentation are provided to ensure transparency and reproducibility

---

## 12. Contact

For academic inquiries or collaboration:

**Fatih Dilmaç**  
📧 fatih.dilmac@deu.edu.tr


