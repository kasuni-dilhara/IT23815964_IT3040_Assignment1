# Transliteration Accuracy Testing – Playwright Automation

**Student ID:** IT23815964  
**Name:** K.A.K. Dilhara  
**Module:** IT3040 – ITPM  
**Assignment:** Assignment 1 – Option 1  

---

## Project Overview

This project automates the testing of the **Chat Sinhala transliteration** function available at:  
🔗 [https://www.pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator)

The automation script uses **Playwright** to input chat-style Singlish text into the web application, capture the actual Sinhala output, compare it against the expected output, and record the results (Pass/Fail) in an Excel file.

---

## Project Structure

```
test_automation/
│
├── test_automation.py           # Main Playwright automation script
├── Assignment 1 - Test cases.xlsx  # Excel file with test cases and results
└── README.md                    # This file
```

---

## Prerequisites

Before running the tests, make sure the following are installed on your system:

- **Python 3.11 or 3.12** – [Download here](https://www.python.org/downloads/)
- **Google Chrome** (recommended) – [Download here](https://www.google.com/chrome/)
- **pip** (comes with Python)

---

## Installation

### Step 1 – Clone or extract the project

If cloning from Git:
```bash
git clone <your-repository-url>
cd test_automation
```

Or extract the ZIP file and navigate to the folder:
```bash
cd /d D:\test_automation
```

### Step 2 – Install required dependencies (one-time setup)

Run the following commands in your terminal / Command Prompt from inside the `test_automation` folder:

```bash
pip install -U pip
pip install playwright openpyxl
playwright install
```

---

## Preparing the Excel File

1. Open `Assignment 1 - Test cases.xlsx` in the `test_automation` folder.
2. Fill in values under these columns:
   - `TC ID`
   - `Input length type` (S = ≤30 chars, M = 31–299 chars, L = 300–450 chars)
   - `Input` (Singlish text)
   - `Expected output` (correct Sinhala translation)
3. **Do NOT** manually enter values under `Actual output` or `Status` — these are filled automatically by the script.

---

## Running the Tests

From the `test_automation` directory, run the following command in Command Prompt or terminal:

```bash
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open
```

### Command-line Options

| Option | Description | Default |
|---|---|---|
| `--excel` | Path to the Excel test cases file | `Assignment 1 - Test cases.xlsx` |
| `--url` | Target application URL | `https://www.pixelssuite.com/chat-translator` |
| `--wait-ms` | Wait time (ms) after each input for the output to load | `5000` |
| `--type-delay-ms` | Delay (ms) between keystrokes when typing | `80` |
| `--slow-mo-ms` | Slow motion delay (ms) for browser actions | `200` |
| `--save-every` | Save results to Excel after every N rows | `1` |
| `--keep-open` | Keep browser open after tests complete | `false` |
| `--headless` | Run browser in headless mode (no UI) | `false` |

---

## Checking Results

After the script finishes:

1. Open the `Assignment 1 - Test cases.xlsx` file.
2. Check the `Actual output` column — it contains the text returned by the application.
3. Check the `Status` column:
   - **PASS** – Actual output matches expected output exactly.
   - **FAIL** – Actual output does not match expected output.
   - **UI Error** – An error occurred during browser interaction for that row.

---

## Notes

- All 50 test cases in this project are **negative test cases** (TC IDs begin with `Neg_`), identifying scenarios where the application fails to correctly convert Singlish to Sinhala.
- Test cases cover all **24 Singlish input types** as defined in Appendix 1 of the assignment, with at least 2 test cases per type.
- None of the test cases duplicate the examples provided in Appendix 1 or Appendix 2 of the assignment document.
- The Git repository is **publicly accessible** for marking purposes.
