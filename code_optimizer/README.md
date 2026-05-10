# Code Optimizer - Multi-Language Code Optimization Tool

A web-based code optimization tool for **C, C++, and Java**. It analyzes source code, applies common optimization techniques, and shows the optimized output with line-wise reports and execution-time estimates.

## Features

### Optimization Techniques

1. **Constant Folding**
   - Evaluates constant arithmetic expressions at optimization time.
   - Example: `a = 2 + 3` becomes `a = 5`.
   - Supports addition, subtraction, multiplication, division, and modulo.

2. **Dead Code Elimination**
   - Removes unreachable code after statements such as `return` and `break`.
   - Helps reduce unnecessary code and improves readability.

3. **Unused Variable Removal**
   - Finds variables that are assigned but never used.
   - Comments out unused declarations instead of deleting them, so the original intent remains visible.

4. **Redundant Assignment Removal**
   - Detects variables that are assigned multiple times without being used between assignments.
   - Removes unnecessary earlier assignments when a later assignment replaces them.

### Supported Languages

- **Java** (`.java`)
- **C++** (`.cpp`, `.cc`, `.cxx`)
- **C** (`.c`)

### Additional Features

- Auto language detection with confidence scoring
- Side-by-side comparison of original and optimized code
- Detailed optimization reports
- Line reduction and estimated execution-time statistics
- Expression parse-tree display
- REST API for programmatic access
- Interactive web interface

## Tech Stack

- **Backend:** Python, Flask, Flask-CORS
- **Frontend:** HTML, CSS, JavaScript
- **API Format:** JSON

## Project Structure

```text
code_optimizer/
├── backend/
│   ├── optimizer/
│   │   ├── __init__.py
│   │   ├── analyzer.py
│   │   ├── ast_utils.py
│   │   ├── language_detector.py
│   │   ├── optimizations.py
│   │   └── simulator.py
│   ├── app.py
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── test_backend.py
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.8 or later
- pip
- A modern browser such as Chrome, Edge, or Firefox

### 1. Clone the Repository

```bash
git clone https://github.com/vaibhavrawat25/Code-Optimisation-Tool.git
cd Code-Optimisation-Tool/code_optimizer
```

### 2. Install Backend Dependencies

```bash
cd backend
python -m pip install -r requirements.txt
```

On Windows, if `python` is unavailable, use:

```powershell
py -m pip install -r requirements.txt
```

### 3. Start the Backend API

From the `code_optimizer/backend` directory, run:

```bash
python app.py
```

On Windows, you can also use:

```powershell
py app.py
```

The backend runs at:

```text
http://localhost:5001
```

Health check:

```bash
curl http://localhost:5001/health
```

### 4. Start the Frontend

Open a second terminal and run:

```bash
cd Code-Optimisation-Tool/code_optimizer/frontend
python -m http.server 8000
```

On Windows, if needed:

```powershell
py -m http.server 8000
```

Open the app in your browser:

```text
http://localhost:8000
```

If the page still shows old JavaScript or CSS after an update, hard-refresh the browser with `Ctrl+F5`.

## How to Use

1. Select a language: Java, C++, or C.
2. Paste source code into the original code editor.
3. Click **Optimize Code**.
4. Review the optimized code, output, statistics, line-wise optimization report, and parse-tree details.

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/health` | Checks whether the backend is running. |
| `POST` | `/optimize` | Optimizes submitted source code. |
| `GET` | `/supported-languages` | Returns the supported language list. |
| `GET` | `/sample-code` | Returns sample code for the selected language. |

## Example API Request

```bash
curl -X POST http://localhost:5001/optimize \
  -H "Content-Type: application/json" \
  -d '{
    "code": "int main() { int a = 2 + 3; return a; }",
    "language": "c"
  }'
```

## Notes

- Run the backend before using the frontend.
- The frontend expects the backend to be available at `http://localhost:5001`.
- Python code optimization is not currently supported by the backend.
