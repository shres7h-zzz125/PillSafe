# PillSafe
### Medicine Interaction and Dosage Conflict Checker

PillSafe is a medicine safety application designed to help users identify medicines, understand their active ingredients, detect duplicate ingredients, and check for potential drug interactions.

The application aims to make medicine information easier to understand and accessible, especially for elderly users and people managing multiple medicines.

**Important:** PillSafe is an informational support tool, not a replacement for professional medical advice. It must never recommend starting, stopping, or changing prescribed medication or dosage.

---

# 1. Project Overview

The planned application workflow:

1. User scans a medicine strip using the camera.
2. OCR extracts the medicine-related text.
3. The backend normalizes the extracted text.
4. The user confirms the identified medicine.
5. The backend retrieves medicine information and active ingredients.
6. The system checks for duplicate ingredients and potential interactions using verified data.
7. Results are displayed using simple, understandable warning statuses.
8. Users can manage their medicines and schedule reminders.

### Result Statuses

| Status | Meaning |
|---|---|
| 🟢 Green | No known problem found |
| 🟡 Yellow | Ask your doctor |
| 🔴 Red | Do not take together without asking your doctor |
| ⚪ Grey | Could not check |

An unknown or unverified result must never be shown as green. A green result is not a guarantee of safety.

---

# 2. Technology Stack

### Backend
- Python
- FastAPI
- Uvicorn
- Pydantic
- Pytest
- HTTPX

### Data Sources and Integrations
- **RxNorm:** Medicine name normalization and related medicine information.
- **openFDA:** Medicine labeling information.
- **CDCI:** Intended integration for Indian medicine codes and local medicine lookup.
- **ABDM:** Potential integration with India's digital health ecosystem.
- **DrugBank:** Potential source for automated drug-drug interaction checking, subject to API access and licensing.

### Other Components
- OCR normalization
- API response caching
- Local medicine datasets
- Automated backend testing

---

# 3. Backend Architecture

The backend is organized into separate components to keep the code modular and maintainable.

```text
backend/
│
├── app/
│   ├── clients/
│   │   ├── abdm.py
│   │   ├── cdci.py
│   │   ├── interactions.py
│   │   ├── openfda.py
│   │   └── rxnorm.py
│   │
│   ├── core/
│   ├── routers/
│   ├── schemas/
│   │
│   ├── services/
│   │   ├── interaction_checker.py
│   │   ├── medicine_detail.py
│   │   ├── medicine_search.py
│   │   └── ocr_normalizer.py
│   │
│   ├── dependencies.py
│   └── main.py
│
├── data/
├── tests/
├── .env.example
├── requirements.txt
└── README.md
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| `clients/` | Communicates with external APIs and medicine data sources. |
| `core/` | Shared configuration, safety rules, and backend utilities. |
| `routers/` | Defines API endpoints. |
| `schemas/` | Defines API request and response structures. |
| `services/` | Handles medicine search, medicine details, OCR normalization, and interaction checking. |
| `dependencies.py` | Creates and provides service dependencies. |
| `main.py` | Initializes the FastAPI application. |
| `data/` | Stores local medicine datasets. |
| `tests/` | Contains automated tests. |

---

# 4. Work Completed So Far

The following components have been created and developed in the backend.

### A. Backend Setup
- Python virtual environment configured.
- FastAPI application initialized.
- Uvicorn server configured.
- Project dependencies installed.
- Backend successfully runs locally.

### B. Medicine Data Integration
- Separate client modules created for RxNorm, openFDA, CDCI, ABDM, and interaction-related integrations.
- RxNorm API request handling implemented.
- Handling for unsuccessful API responses added.
- HTTP 404 and HTTP 429 responses handled.
- Invalid JSON response handling added.
- Caching support included to reduce repeated API requests.

### C. Medicine Search
- Medicine search service implemented.
- Search results can be retrieved through the backend API.
- RxNorm rate-limit handling added.
- Search-result caching included.
- Medicine confirmation requirements included in the workflow.

### D. Medicine Details
- Medicine detail service implemented.
- Support for RxCUI-based and CDCI-code-based identification included.
- Medicine properties and active ingredient retrieval implemented.
- FDA labeling integration included.
- Source attribution and confirmation requirements included.

### E. OCR Normalization
- OCR normalization service created.
- Handling for common scanning noise and text variations included.

### F. Interaction Checking
- Interaction-checking service created.
- Duplicate active ingredient detection implemented.
- Medicine confirmation workflow included.
- Unknown or unavailable interaction information is designed to return a grey status.

**Current limitation:** The interaction-checking service exists, but a complete, verified interaction dataset has not yet been integrated. The presence of the service does not mean all drug interactions can currently be checked.

---

# 5. Current Testing and Progress

The backend has been tested locally using Pytest.

### Latest successful test result

```text
8 passed, 1 warning
```

The automated tests cover:

- OCR normalization and scanning noise.
- Medicine data source attribution and caching.
- Medicine search confirmation requirements.
- RxNorm rate-limit handling.
- CDCI local TSV loading and search.
- Medicine detail retrieval and not-found handling.
- Medicine confirmation workflow and list management.
- Duplicate ingredient detection and grey-status handling.

One deprecation warning was reported from the test client dependency. It did not prevent the tests from passing.

### API Verification

The backend was successfully started using:

```bash
uvicorn app.main:app --reload
```

The following were accessed successfully during local testing:

- FastAPI documentation: `/docs`
- OpenAPI schema: `/openapi.json`
- Medicine search endpoint: `GET /api/v1/medicines/search`

The medicine search endpoint returned HTTP 200 during local testing.

### Latest Backend Commit

```text
Branch: backend/setup
Commit: aac556e
Message: Fix RxNorm error handling
```

The changes were committed and pushed to the GitHub repository.

---

# 6. Remaining Backend Development Work

The following tasks are important for completing the backend. They are grouped by priority to help the team plan development.

## Priority 1 – Medicine Data and Interaction Checking

This is the most important area because the core purpose of PillSafe is to identify potential medicine-related problems.

### 1. Integrate a Verified Drug Interaction Dataset
- Identify a reliable drug-drug interaction dataset.
- Check its licensing and usage permissions.
- Verify its coverage and update frequency.
- Integrate the dataset into the interaction-checking service.
- Map medicine identifiers and active ingredients to the dataset.
- Implement pairwise interaction checking.
- Return the correct warning status based on verified results.
- Return grey when the data is missing, unavailable, or insufficient.

### 2. Improve Indian Medicine Coverage
- Obtain a reliable Indian medicine dataset.
- Build brand-name-to-active-ingredient mapping.
- Support common Indian medicine brands.
- Handle different spellings and brand-name variations.
- Include strength and dosage-form information where available.
- Add tests for common Indian medicine examples.

### 3. Complete CDCI Integration
- Verify the availability of CDCI dataset files.
- Obtain the required CSV/TSV files.
- Place the files in `backend/data/cdci/`.
- Implement and test local medicine lookup.
- Verify that the data maps correctly to medicine identifiers and ingredients.

**Current limitation:** The project setup currently indicates that the required CDCI dataset files are unavailable.

## Priority 2 – API Development and Integration

### 4. Complete and Verify API Contracts

The backend and Flutter team must agree on request and response formats before integration.

Important endpoints include:

| Endpoint | Purpose |
|---|---|
| `GET /api/v1/medicines/search` | Search for medicines. |
| `GET /api/v1/medicines/{medicine_id}` | Retrieve medicine details. |
| `POST /api/v1/check` | Check a selected medicine list for duplicates and potential interactions. |

The exact request and response schemas must be documented and agreed upon by both teams.

### 5. Improve API Error Handling
- Handle external API timeouts.
- Handle unavailable data sources.
- Handle invalid medicine identifiers.
- Handle empty search results.
- Handle incomplete medicine information.
- Return consistent error responses.
- Avoid exposing internal errors to the frontend.

### 6. Complete Frontend Integration
- Coordinate with the Flutter team.
- Connect medicine search to the UI.
- Connect medicine detail retrieval.
- Connect medicine confirmation.
- Connect interaction-checking results.
- Ensure the four result statuses are returned consistently.
- Test the complete scan-to-result workflow.

## Priority 3 – OCR and Medicine Identification

### 7. Improve OCR Normalization
- Handle blurred or unclear medicine-strip text.
- Improve spelling correction and text normalization.
- Handle different medicine packaging formats.
- Improve confidence-based identification.
- Ask users to confirm low-confidence results.
- Never automatically select an uncertain medicine.

### 8. Improve Medicine Matching
- Match brand names with generic names.
- Normalize active