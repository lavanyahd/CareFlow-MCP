
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06283D,50:0891B2,100:14B8A6&height=220&section=header&text=CareFlow-MCP&fontSize=50&fontColor=FFFFFF&animation=fadeIn" width="100%" />

### AI-Powered Referral Triage & Waiting List Prioritisation

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&pause=1000&color=14B8A6&center=true&vCenter=true&width=650&lines=Healthcare+Artificial+Intelligence;Human-in-the-Loop+Decision+Support;Machine+Learning+%7C+RAG+%7C+FHIR" alt="Project introduction"/>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Scikit-learn](https://img.shields.io/badge/Scikit_Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)

**AI Triage • Red-Flag Detection • Clinical Review • RAG • FHIR**

</div>

---

> [!IMPORTANT]
> CareFlow-MCP is an NHS-style synthetic healthcare AI prototype developed for educational, research, demonstration and portfolio purposes. It is not an official NHS product, a clinically validated medical device, or a system intended for real patient diagnosis or decision-making.

---

## 🎯 Project Overview

CareFlow-MCP explores how artificial intelligence can support healthcare referral management through automated text processing, urgency prediction, waiting list prioritisation and clinician review.

The system follows a **human-in-the-loop decision-support approach**, where AI assists staff and clinicians retain responsibility for final decisions.

## 📊 Experimental Model Performance

<div align="center">

![Emergency Recall](https://img.shields.io/badge/Emergency_Recall-90.5%25-0D9488?style=for-the-badge)
![Accuracy](https://img.shields.io/badge/Accuracy-75.4%25-0284C7?style=for-the-badge)
![Macro F1](https://img.shields.io/badge/Macro_F1-74.2%25-7C3AED?style=for-the-badge)

</div>

| Evaluation Metric | Logistic Regression | Random Forest |
|---|---:|---:|
| Accuracy | 75.4% | — |
| Macro F1-score | **74.2%** | 71.0% |
| Emergency Recall | **90.5%** | 76.2% |

Logistic Regression achieved higher macro F1 and emergency recall in the reported experiments.

These results were obtained using synthetic referral data and do not establish real-world clinical effectiveness.

---

## 🏗️ System Architecture

The following diagram provides a high-level conceptual view of the application.

```mermaid
flowchart TD
    A["Referral Upload"] --> B["React Frontend"]
    B --> C["FastAPI Backend"]

    C --> D["Referral Text Parser"]
    D --> E["Rule-Based Red-Flag Detection"]
    D --> F["ML Triage Prediction"]

    C --> G["DNA Risk Prediction"]

    E --> H["Waiting List Prioritisation"]
    F --> H
    G --> H

    H --> I["Clinician Review"]

    I --> J["PDF Reports"]
    I --> K["Mock FHIR Records"]

    C --> L["RAG Referral Assistant"]
    C --> M["SLM Summary Engine"]
    C --> N["SQLite Database and Audit Logs"]

    F --> O["Model Monitoring Dashboard"]

    style A fill:#0891B2,color:#fff
    style C fill:#1D4ED8,color:#fff
    style H fill:#0F766E,color:#fff
    style I fill:#7C3AED,color:#fff
```

---

## ✨ Core Features

| Module | Functionality |
|---|---|
| 📋 Referral Management | Upload and store synthetic patient referral details |
| 🧠 Intelligent Parsing | Extract symptoms, conditions and symptom duration |
| 🚨 Red-Flag Detection | Identify predefined potentially urgent symptom combinations |
| 🤖 ML Triage | Predict referral urgency |
| 📅 DNA Prediction | Estimate missed appointment risk |
| 📊 Waiting List Management | Rank referrals for review |
| 👩‍⚕️ Clinician Review | Approve, override or request additional information |
| 🔐 Audit Logging | Record major application actions |
| 📄 PDF Generation | Generate structured referral reports |
| 🔗 Mock FHIR Integration | Generate FHIR-style healthcare records |
| 📈 Model Monitoring | Display model evaluation metrics |
| 💬 RAG Assistant | Answer referral-specific questions |
| 📝 SLM Summarisation | Generate concise referral summaries |

---

## 🔍 Feature Details

### 1. Referral Upload

Staff can enter:

- Patient ID
- Age and gender
- Department
- Waiting days
- Referral note

Referral information is stored in the backend database and displayed on the dashboard.

### 2. Intelligent Referral Parser

Extracts symptoms, existing conditions and symptom duration from referral text.

Example symptoms include chest pain, shortness of breath, fever, cough, dizziness, abdominal pain, headache, weakness, weight loss and blood in stool.

### 3. Rule-Based Red-Flag Detection

The prototype evaluates predefined symptom combinations, including:

- Chest pain with shortness of breath
- Blood in stool with weight loss in older patients
- Severe headache with weakness or speech difficulty
- Pregnancy with severe abdominal pain

The corresponding rule explanation is displayed for transparency. These illustrative rules are not clinically validated.

### 4. Machine Learning Triage

The system evaluates synthetic referrals using Logistic Regression and Random Forest.

| Predicted Urgency |
|---|
| 🔴 Emergency |
| 🟠 Urgent |
| 🟡 Soon |
| 🟢 Routine |
| 🔵 Self-care |

These are prototype model output categories, not clinical recommendations.

### 5. DNA Missed Appointment Prediction

DNA stands for **Did Not Attend**.

Prediction features include:

- Waiting days
- Previous missed appointments
- Appointment time
- Distance band
- Reminder status
- Previous cancellations

The system returns Low, Medium or High risk.

### 6. Waiting List Prioritisation

Referrals are ranked using:

- Predicted urgency and triage risk score
- Red-flag score
- Waiting days
- DNA risk

### 7. Human-in-the-Loop Review

Clinicians can:

- Approve an AI prediction
- Override predicted urgency
- Request additional information
- Add review notes

The referral status is updated following review.

### 8. Audit Logging

The application records major events, including:

- Referral creation and parsing
- Red-flag detection
- Triage and DNA prediction
- Clinician review
- PDF generation
- FHIR record viewing
- RAG assistant usage
- SLM summary generation

### 9. PDF Report Generation

Structured reports include patient details, referral notes, extracted symptoms and conditions, red-flag assessment, triage results, DNA risk, clinician review and a safety note.

### 10. Mock FHIR Patient Records

FHIR stands for **Fast Healthcare Interoperability Resources**.

The application generates mock FHIR-style bundles containing:

- Patient
- ServiceRequest
- Observation
- Condition

Records can be viewed as readable cards or raw JSON.

This is a demonstration of FHIR-style data structures, not a certified FHIR integration.

### 11. Model Monitoring

The monitoring dashboard displays:

- Model name
- Accuracy
- Macro F1-score
- Recall scores
- Priority score
- Training and test sample counts
- Model comparison results

### 12. RAG Referral Assistant

The assistant uses referral, triage, DNA and clinician review data to answer questions such as:

- Why was this referral classified as emergency?
- Which red flag was detected?
- What is the predicted DNA risk?
- What next steps does the prototype display?
- Has a clinician reviewed this referral?

### 13. SLM Referral Summary

The summary endpoint supports a local language model through Ollama when available.

If a local model is unavailable, the application uses a fallback summary engine.

---

## 🔄 Referral Workflow

```mermaid
flowchart LR
    A["Upload"] --> B["Parse"]
    B --> C["Predict"]
    C --> D["Prioritise"]
    D --> E["Review"]
    E --> F["Generate Report"]

    style A fill:#0891B2,color:#fff
    style C fill:#2563EB,color:#fff
    style D fill:#0F766E,color:#fff
    style E fill:#7C3AED,color:#fff
```

---

## 🛠️ Technology Stack

### Frontend

![Frontend](https://skillicons.dev/icons?i=react,vite,bootstrap,js)

- React
- Vite
- Bootstrap
- Axios
- React Router

### Backend

![Backend](https://skillicons.dev/icons?i=python,fastapi,sqlite)

- FastAPI
- SQLAlchemy
- SQLite
- Pydantic
- ReportLab

### Machine Learning

![ML](https://skillicons.dev/icons?i=python,sklearn)

- Python
- scikit-learn
- pandas
- joblib
- Logistic Regression
- Random Forest

### Development Tools

![Tools](https://skillicons.dev/icons?i=git,github,vscode)

---

## 📁 Repository Structure

```text
CareFlow-MCP/
├── backend/
│   ├── app/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── ml_models/
│   │   ├── models.py
│   │   ├── schemas.py
│   │   ├── database.py
│   │   └── main.py
│   ├── requirements.txt
│   └── run.py
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── components/
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
├── ml/
│   ├── data/
│   ├── scripts/
│   ├── models/
│   └── evaluation/
│
├── docs/
├── README.md
└── .gitignore
```

---

## 🚀 Getting Started

Clone the repository:

```bash
git clone https://github.com/lavanyahd/CareFlow-MCP.git
cd CareFlow-MCP
```

### Backend Dependencies

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment on Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

### Frontend Dependencies

Open a separate terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

Refer to `backend/run.py` and the backend configuration for the API startup command and environment requirements.

---

## 🛡️ Responsible AI & Limitations

- Uses synthetic healthcare data.
- Designed for research and demonstration.
- Includes human-in-the-loop review.
- Provides rule-based explanations and audit logging.
- Model predictions may contain errors or biases.
- Requires further validation, security assessment and regulatory review before any real-world clinical use.
- Real patient information should not be uploaded to this prototype.

---

## 👩‍💻 Developer

**Lavanya Hanumanathappa Dineshbabu**

MSc Artificial Intelligence  
University of Surrey, United Kingdom

[![Portfolio](https://img.shields.io/badge/Portfolio-0D9488?style=for-the-badge&logo=googlechrome&logoColor=white)](https://lavanyahd.github.io/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lavanya-hd-a24055238/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/lavanyahd)

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06283D,50:0891B2,100:14B8A6&height=100&section=footer" width="100%" />

</div>
