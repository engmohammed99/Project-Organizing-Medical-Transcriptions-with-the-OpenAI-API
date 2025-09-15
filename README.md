![electronic_medical_records](electronic_medical_records.png)
# Organizing Medical Transcriptions with the OpenAI API

Medical professionals often summarize patient encounters in transcripts written in natural language, which include details about symptoms, diagnoses, and treatments.  
While these transcripts are valuable for insurance and medical documentation, they are dense and unstructured, making key data extraction challenging.

This project, developed at **Lakeside Healthcare Network**, leverages the **OpenAI API** to automatically extract critical medical information from transcriptions and match it to the appropriate **ICD-10 codes** — a global standard for diagnoses and billing.

---

## 🚀 Project Overview

- **Goal:** Automate the extraction of patient age and recommended treatments/procedures from medical transcripts.
- **Outcome:** Structured data (age, procedure, medical specialty) ready for ICD-10 coding and billing workflows.
- **Tech Stack:** Python, Pandas, OpenAI API (function calling), GitHub.

---

## 📝 The Data

The dataset contains **anonymized medical transcriptions** categorized by specialty.

### `transcriptions.csv`

| Column               | Description                                                          |
|----------------------|----------------------------------------------------------------------|
| `medical_specialty`  | The medical specialty associated with each transcription.             |
| `transcription`      | Detailed medical transcription text, with insights into the medical case. |

---

## 🧠 Approach

1. **Read the CSV** containing transcriptions and their medical specialties.  
2. **Send each transcription to the OpenAI API** with a function-calling prompt to extract:
   - Patient age  
   - Recommended treatment or procedure  
3. **Collect structured outputs** in a new DataFrame containing:
   - `medical_specialty`  
   - `age`  
   - `procedure`  
4. (Optional) **Map extracted data to ICD-10 codes** for diagnosis and billing automation.

---


