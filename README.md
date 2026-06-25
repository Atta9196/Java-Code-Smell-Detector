# Code Smell Detection Tool

A web-based static analysis tool for **Java** source code. Built for academic software re-engineering courses, it detects classic code smells without executing or compiling the code.

Paste Java into the UI, run analysis, and receive a structured report with smell type, location, severity, explanation, and suggested refactoring.

---

## Features

- **14 code smells** across four categories (Bloaters, OO Abusers, Dispensables, Couplers)
- **AST-based parsing** using the `javalang` library
- **Severity ratings** (High, Medium, Low) with refactoring recommendations
- **Syntax error handling** with clear feedback when Java code cannot be parsed
- **Single-file analysis** with a 500-line limit (academic constraint)

---

## Architecture

```
┌─────────────────┐     POST /analyze      ┌──────────────────┐
│  React + Vite   │  ───────────────────►  │  FastAPI         │
│  (port 5173)    │  ◄───────────────────  │  (port 8000)     │
└─────────────────┘     JSON report        └────────┬─────────┘
                                                    │
                                                    ▼
                                           ┌──────────────────┐
                                           │  javalang AST    │
                                           │  + smell rules   │
                                           └──────────────────┘
```

| Layer | Technology |
|-------|------------|
| Frontend | React 18, Vite, Axios |
| Backend | Python, FastAPI, Pydantic |
| Parser | `javalang` (Java AST) |
| Communication | REST API (JSON) |

---

## Supported Code Smells

| Category | Smell | Heuristic |
|----------|-------|-----------|
| **Bloaters** | Long Method | > 40 lines (estimated) |
| | Large Class | > 15 methods |
| | Long Parameter List | > 4 parameters |
| | Primitive Obsession | > 50% of fields are primitives |
| | Data Clumps | Groups of ≥ 3 parameters repeated in ≥ 2 methods |
| **OO Abusers** | Switch Statements | > 5 cases |
| | Temporary Field | Field used in only 1 method (excluding accessors) |
| | Refused Bequest | Method throws `UnsupportedOperationException` |
| **Dispensables** | Duplicate Code | Identical block > 6 lines |
| | Dead Code | Private method never called within the class |
| | Lazy Class | < 3 methods and < 2 fields |
| | Data Class | > 90% getters/setters |
| **Couplers** | Message Chains | `a().b().c().d()` pattern (> 3 chained calls) |
| | Feature Envy | Method uses frequent foreign data (simplified) |
| | Middle Man | Method purely delegates to another object |

Detection thresholds are configurable in `backend/smells.py`.

---

## Prerequisites

- **Python** 3.8+
- **Node.js** 18+ and npm

---

## Setup & Running

Start the backend first, then the frontend.

### 1. Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

The API runs at `http://localhost:8000`.

Interactive docs: `http://localhost:8000/docs`

### 2. Frontend

```bash
cd frontend
npm install
npm run dev
```

The app opens at `http://localhost:5173`.

---

## Usage

1. Open `http://localhost:5173` in your browser.
2. Paste Java source code into the editor (or use the built-in sample).
3. Click **Analyze Code**.
4. Review the report: line count, total smells, and per-smell details.

**Sample file:** `final_comprehensive_smell.java` contains examples of most supported smells for testing.

---

## API

### `POST /analyze`

Analyze Java source code and return detected smells.

**Request body:**

```json
{
  "sourceCode": "public class Example { ... }"
}
```

**Success response:**

```json
{
  "summary": {
    "totalLines": 42,
    "totalSmells": 3
  },
  "smells": [
    {
      "type": "Long Method",
      "location": "complexLogic()",
      "severity": "High",
      "reason": "Method length estimated at 85 lines",
      "suggestedRefactoring": "Extract Method"
    }
  ]
}
```

**Constraints:**

- Source code must not be empty (400)
- Maximum 500 lines per submission (400)
- Syntax errors return an `error` field with a parse message

### `GET /`

Health check. Returns API status.

---

## Project Structure

```
ReProject/
├── backend/
│   ├── main.py          # FastAPI app and /analyze endpoint
│   ├── analyzer.py      # Parses Java and orchestrates detectors
│   ├── smells.py        # Smell detection rules by category
│   └── requirements.txt
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   └── components/
│   │       ├── CodeInput.jsx   # Code editor and analyze trigger
│   │       └── Report.jsx      # Results display
│   └── package.json
├── final_comprehensive_smell.java   # Sample smelly Java for testing
├── PROJECT_REPORT.md                # Full academic project report
└── README.md
```

---

## Academic Context

This tool follows the software re-engineering framework:

| Phase | What the tool provides |
|-------|------------------------|
| **Detection** | Automated identification of design flaws |
| **Diagnosis** | Explanations and code locations |
| **Prescription** | Suggested refactoring techniques |

For a detailed write-up (problem statement, literature review, architecture, testing, limitations), see [PROJECT_REPORT.md](PROJECT_REPORT.md).

---

## Limitations

- **Java only** — single-file analysis; no multi-file or project-wide scans
- **Static analysis** — no runtime behavior, compilation, or execution
- **Heuristic-based** — tuned for learning; not a replacement for tools like SonarQube or SpotBugs
- **No auto-refactoring** — suggests fixes but does not modify code

---

## License

Academic / educational use. See course or institution guidelines for distribution.
