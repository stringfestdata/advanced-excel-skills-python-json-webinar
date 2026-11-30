# Advanced Copilot Skills in Excel: Python and JSON

A focused 30-minute Stringfest Analytics webinar with George Mount. Use JSON settings to vary a report, then run and check a saved Python procedure inside a custom Copilot skill in Excel.

**[Download the complete learner kit (ZIP)](https://github.com/stringfestdata/advanced-excel-skills-python-json-webinar/archive/refs/heads/main.zip)**

Start with **[the learner guide](learner-guide.pdf)**. The editable **[slides](webinar-slides.pptx)** include presenter notes.

## Try the two examples

1. Extract the ZIP. Install the complete `variance-review-json` and `expense-check-python` folders in your OneDrive custom-skills folder, sync and refresh the list.
2. Open `json-skills-practice.xlsx` and run JSON 1 and JSON 2 from `practice-prompts.txt`. Review has 8 columns; Manager has 5. Both keep the same 8 rows and dollar amounts.
3. Open `python-skills-practice.xlsx` and run PYTHON 1. Food and Repairs qualify; Supplies at exactly $500 over does not. Change Data!C7 from 1500 to 1501 and run PYTHON 2. The flagged count changes from 2 to 3.

The guide contains setup details, result checks and reset instructions. Use fresh working copies; keep starter files unchanged. The Python result is a snapshot and needs another run after input changes.

## Access and scope

You need Copilot workbook editing and Custom skills. The Python example additionally requires Python execution in that Copilot session. No GitHub account or local Python installation is needed. This session covers custom-skill Python and JSON only, with a brief SKILL.md orientation. It does not teach the PY worksheet feature, VBA or Office Scripts.

`fallback/json-skills-completed.xlsx` is the saved October blog walkthrough result, with beige styling changed to white. It is a comparison/fallback used in the session, not a newly executed Copilot result. All business data is fictional. The restaurant review includes selected categories rather than a complete P&L.

## Sources and team training

- [JSON tutorial](https://stringfestanalytics.com/json-copilot-excel-skills-output-structure/)
- [Python script tutorial](https://stringfestanalytics.com/python-scripts-custom-excel-skills/)
- [Microsoft custom-skills setup](https://support.microsoft.com/en-us/excel/copilot/copilot-in-excel-skills)

For paid team workshops or scoped consulting, [tell George about your workflow, audience and timing](https://stringfestanalytics.com/contact/).

