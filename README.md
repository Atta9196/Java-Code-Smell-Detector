# Code Smell Detection Tool

> A web-based static analysis application for detecting classic Java code smells through automated AST inspection—designed for software re-engineering education and code quality assessment.

---

## Table of Contents

- [Overview](#overview)
- [Key Capabilities](#key-capabilities)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Detected Code Smells](#detected-code-smells)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Application](#running-the-application)
- [Usage Guide](#usage-guide)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [Re-Engineering Framework](#re-engineering-framework)
- [Limitations](#limitations)
- [Further Reading](#further-reading)

---

## Overview

Manual identification of code smells in Java source code is time-consuming, inconsistent, and error-prone—especially as classes grow in size and complexity. This project addresses that gap with a lightweight, browser-accessible analysis tool that scans Java code **without execution or compilation**.

The application parses source code into an Abstract Syntax Tree (AST), applies heuristic-based detection rules across four smell categories, and returns a structured report with severity ratings, explanations, and refactoring recommendations.

**Scope:** Single-file Java analysis, maximum 500 lines per submission.

---

## Key Capabilities

| Capability | Description |
|------------|-------------|
| Static analysis | Inspects source structure via AST parsing (`javalang`) |
| 14 smell detectors | Covers Bloaters, OO Abusers, Dispensables, and Couplers |
| Severity classification | Each finding rated High, Medium, or Low |
| Refactoring guidance | Actionable suggestions (e.g., Extract Method, Introduce Parameter Object) |
| Syntax validation | Clear error messages when Java code cannot be parsed |
| Interactive UI | Code editor with line numbers and real-time analysis feedback |

---

## Technology Stack

| Component | Technology | Role |
|-----------|------------|------|
| Frontend | React 18, Vite 6 | User interface and code input |
| HTTP client | Axios | Frontend-to-backend communication |
| Backend | FastAPI, Uvicorn | REST API and request handling |
| Parser | javalang | Java AST generation |
| Validation | Pydantic | Request schema validation |

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client (Browser)                        │
│                    React + Vite  →  localhost:5173              │
└─────────────────────────────┬───────────────────────────────────┘
                              │  POST /analyze  (JSON)
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Analysis Server                            │
│                 FastAPI + Uvicorn  →  localhost:8000            │
│  ┌─────────────┐   ┌──────────────┐   ┌───────────────────────┐ │
│  │ main.py     │ → │ analyzer.py  │ → │ smells.py             │ │
│  │ API layer   │   │ Orchestrator │   │ Detection heuristics  │ │
│  └─────────────┘   └──────────────┘   └───────────────────────┘ │
└─────────────────────────────┬───────────────────────────────────┘
                              │
                              ▼
                    Structured JSON Report
              (summary, smells[], severity, refactoring)
```

**Data flow**

1. User submits Java source code through the web interface.
2. The frontend sends a `POST` request to `/analyze`.
3. The backend parses the code into an AST and runs category-specific detectors.
4. Results are aggregated and returned as a JSON report for display.

---

## Detected Code Smells

Detection rules are heuristic-based and configurable. Default thresholds are defined in `backend/smells.py`.

### Bloaters

Code that has grown beyond a manageable size or complexity.

| Smell | Detection Rule | Suggested Refactoring |
|-------|----------------|----------------------|
| Long Method | Method exceeds 40 estimated lines | Extract Method |
| Large Class | Class contains more than 15 methods | Extract Class |
| Long Parameter List | Method has more than 4 parameters | Introduce Parameter Object |
| Primitive Obsession | More than 50% of fields are primitives | Replace Data Value with Object |
| Data Clumps | Parameter group (≥ 3) repeated across ≥ 2 methods | Extract Class |

### OO Abusers

Misuse or awkward application of object-oriented design principles.

| Smell | Detection Rule | Suggested Refactoring |
|-------|----------------|----------------------|
| Switch Statements | Switch contains more than 5 cases | Replace Conditional with Polymorphism |
| Temporary Field | Field used in only one method | Extract Class |
| Refused Bequest | Method throws `UnsupportedOperationException` | Push Down Method / Extract Superclass |

### Dispensables

Code that adds little value and can be removed or consolidated.

| Smell | Detection Rule | Suggested Refactoring |
|-------|----------------|----------------------|
| Duplicate Code | Identical block exceeds 6 lines | Extract Method |
| Dead Code | Private method never invoked within the class | Inline Method / Delete Code |
| Lazy Class | Fewer than 3 methods and fewer than 2 fields | Collapse Hierarchy / Inline Class |
| Data Class | More than 90% of methods are accessors | Move Method |

### Couplers

Excessive coupling between classes or objects.

| Smell | Detection Rule | Suggested Refactoring |
|-------|----------------|----------------------|
| Message Chains | Chained calls pattern `a().b().c()` with depth > 3 | Hide Delegate |
| Feature Envy | Method accesses foreign data more than local (simplified) | Move Method |
| Middle Man | Method only delegates to another object | Remove Middle Man |

---

## Getting Started

### Prerequisites

Ensure the following are installed on your system:

| Requirement | Minimum Version |
|-------------|-----------------|
| Python | 3.8+ |
| pip | Latest recommended |
| Node.js | 18+ |
| npm | Bundled with Node.js |

### Installation

**Clone the repository** (if applicable) and install dependencies for both services.

**Backend**

```bash
cd backend
pip install -r requirements.txt
```

**Frontend**

```bash
cd frontend
npm install
```

### Running the Application

Both services must be running. Start the backend first.

**Terminal 1 — API server**

```bash
cd backend
uvicorn main:app --reload
```

| Endpoint | URL |
|----------|-----|
| API base | `http://localhost:8000` |
| Interactive docs (Swagger) | `http://localhost:8000/docs` |
| Health check | `http://localhost:8000/` |

**Terminal 2 — Web application**

```bash
cd frontend
npm run dev
```

| Application | URL |
|-------------|-----|
| Web UI | `http://localhost:5173` |

**Production build (frontend only)**

```bash
cd frontend
npm run build
npm run preview
```

---

## Usage Guide

1. Navigate to `http://localhost:5173`.
2. Paste Java source code into the editor, or modify the preloaded sample.
3. Confirm the submission is within the **500-line limit** (displayed in the action bar).
4. Click **Analyze Code**.
5. Review the analysis report:
   - Total lines of code
   - Number of identified smells
   - Per-smell details: type, location, severity, reason, and refactoring suggestion

**Test input:** Use `final_comprehensive_smell.java` in the project root for a file containing examples of most supported smells.

---

## API Reference

### `GET /`

Returns API health status.

**Response**

```json
{
  "status": "active",
  "message": "Code Smell Detection API is running"
}
```

---

### `POST /analyze`

Analyzes submitted Java source code and returns detected smells.

**Request**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `sourceCode` | string | Yes | Java source code to analyze |

```json
{
  "sourceCode": "public class Example {\n  public void run() { }\n}"
}
```

**Success response** `200 OK`

```json
{
  "summary": {
    "totalLines": 42,
    "totalSmells": 2
  },
  "smells": [
    {
      "type": "Long Method",
      "location": "processData()",
      "severity": "High",
      "reason": "Method length estimated at 85 lines",
      "suggestedRefactoring": "Extract Method"
    }
  ]
}
```

**Error responses**

| Status | Condition |
|--------|-----------|
| `400` | Empty source code |
| `400` | Source exceeds 500 lines |

**Parse failure response** (returned in body, not as HTTP error)

```json
{
  "error": "Syntax Error: ... at line N",
  "summary": { "totalLines": 10, "totalSmells": 0 },
  "smells": []
}
```

---

## Project Structure

```
ReProject/
│
├── backend/
│   ├── main.py              # FastAPI application and route definitions
│   ├── analyzer.py          # Parse orchestration and report assembly
│   ├── smells.py            # Smell detection logic and thresholds
│   └── requirements.txt     # Python dependencies
│
├── frontend/
│   ├── src/
│   │   ├── App.jsx                    # Root application component
│   │   ├── main.jsx                   # Application entry point
│   │   ├── index.css                  # Global styles
│   │   └── components/
│   │       ├── CodeInput.jsx          # Source code editor
│   │       └── Report.jsx             # Analysis results panel
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
│
├── final_comprehensive_smell.java     # Sample file for testing detectors
├── PROJECT_REPORT.md                  # Academic project documentation
└── README.md
```

---

## Configuration

Detection thresholds are centralized in `backend/smells.py`:

```python
THRESHOLDS = {
    "LONG_METHOD": 40,
    "LARGE_CLASS_METHODS": 15,
    "LONG_PARAMETER_LIST": 4,
    "SWITCH_CASES": 5,
    "DUPLICATE_CODE_BLOCK": 6,
    "DATA_CLUMP_FIELDS": 3,
    "MESSAGE_CHAIN_LENGTH": 3,
    "LAZY_CLASS_METHODS": 3,
}
```

Adjust these values to tune sensitivity for your use case or coursework requirements.

The frontend API base URL is configured in `frontend/src/App.jsx` (default: `http://localhost:8000`).

---

## Re-Engineering Framework

This tool implements a three-phase approach aligned with software re-engineering methodology:

| Phase | Implementation |
|-------|----------------|
| **Detection** | Automated scanning identifies structural design flaws |
| **Diagnosis** | Each finding includes location context and a human-readable explanation |
| **Prescription** | Refactoring techniques are recommended for remediation |

This cycle supports both educational assessment and developer awareness of maintainability risks.

---

## Limitations

The following constraints apply by design:

- **Language support:** Java only; no support for other languages
- **Analysis scope:** Single-file input; no cross-file or dependency analysis
- **Analysis type:** Static only; no runtime profiling or bytecode inspection
- **Output:** Recommendations only; no automatic code modification
- **Accuracy:** Heuristic-based detection suitable for learning; not equivalent to enterprise tools such as SonarQube, PMD, or SpotBugs
- **Input size:** Maximum 500 lines per analysis request

---

## Further Reading

For the complete academic project report—including problem statement, literature review, system design, testing methodology, and future enhancements—see [PROJECT_REPORT.md](PROJECT_REPORT.md).

**Related tools and references**

- [SonarQube](https://www.sonarqube.org/) — Enterprise code quality platform
- [PMD](https://pmd.github.io/) — Source code analyzer for Java and other languages
- [SpotBugs](https://spotbugs.github.io/) — Static analysis for Java bytecode
- Fowler, M. — *Refactoring: Improving the Design of Existing Code* (code smell taxonomy)

---

<p align="center">
  <sub>Built for software re-engineering education · Static analysis · Java code quality</sub>
</p>
