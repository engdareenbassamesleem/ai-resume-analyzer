# Resume Evidence

**Compare the skills named in a job description with the lines of a résumé that mention them.**

This local Python app shows exactly which words contributed to a match. It uses a dictionary of skill aliases and preserves the original lines for review.

[Matching logic](analyzer.py) · [Tests](tests/test_analyzer.py) · [Sample résumé](examples/resume.txt) · [Sample vacancy](examples/job.txt)

## Read a result

The [coverage test](tests/test_analyzer.py) compares two short inputs.

| Input | Text |
| --- | --- |
| Résumé | Built Python services. Used SQL. |
| Job description | Python, SQL and Docker |

The analyzer finds evidence for Python and SQL. Docker remains unmentioned, giving **2 / 3 = 66.7%** coverage. This measures mentions only. A reviewer must still judge proficiency, context and the importance of each requirement.

## Try it in one minute

Requires Python 3.10 or newer. No third-party packages, API keys, account, or model downloads.

```bash
git clone https://github.com/engdareenbassamesleem/ai-resume-analyzer.git
cd ai-resume-analyzer
python app.py
```

Open http://127.0.0.1:8765 and select **Load synthetic example**, then **Compare skills**. The included example produces **62.5% mention coverage**: 5 of 8 recognized skills.

## What you can inspect

- Matched skills with the original resume line and job-description line.
- Job skills not found in the resume, plus other skills the resume mentions.
- A canonical dictionary of aliases such as PostgreSQL/postgres and React/react.js.
- Unicode normalization, whole-term matching and deduplication.
- An explicit unknown result when no job skills are recognized.
- A responsive browser interface and a JSON command-line output.

## CLI and API

```bash
python analyzer.py examples/resume.txt examples/job.txt
python -m unittest discover -s tests -v
```

POST /api/analyze accepts a JSON object with string fields **resume** and **job**. Each is limited to 100,000 characters. GET /health returns local service status.

## How the calculation works

1. Normalize each line with Unicode NFKC and case folding.
2. Recognize dictionary terms at word boundaries; do not count repeated keywords twice.
3. Intersect the recognized resume and job skill sets.
4. Calculate 100 × matched skills / recognized job skills. If the denominator is zero, return null.
5. Preserve the original evidence so a person can check context.

The UI treats all result text as text, not executable HTML. The local server binds to loopback, validates host/origin and bounds request size. Submitted texts are neither persisted nor sent to external services.

## Limits that matter

This is **mention coverage**, not an ATS score, suitability assessment or hiring probability. It does not infer experience level, proficiency, negation, required vs optional skills, or qualifications outside the dictionary. For example, “no Python experience” still contains a Python mention; the evidence is shown for review. English skill names are supported inside multilingual text; full Arabic skill translation is not implemented. Inputs are plain text; PDF/DOCX parsing is not implemented.

The standard-library HTTP server is for local demonstrations, not public deployment. Add a production server, authentication and resource controls before hosting for other users.

## Files and engineering focus

| File | Responsibility |
|---|---|
| [analyzer.py](analyzer.py) | Normalization, skill evidence, coverage and CLI |
| [app.py](app.py) | HTTP adapter |
| [webserver.py](webserver.py) | Local HTTP transport and request validation |
| [static/](static/) | Accessible form, evidence cards and responsive styles |
| [examples/](examples/) | Synthetic resume and vacancy |
| [tests/](tests/) | Matching edge cases, CLI and HTTP behavior |

## Development notes

The runnable application lives at the repository root. The `backend/` directory comes from an earlier scaffold. Development included AI coding assistance.

A future evaluation could compare the current dictionary with semantic matching on a labeled set of vacancies.
