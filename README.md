# 🎯 Fit Check: AI-Powered Resume & JD Alignment Engine

**Fit Check** tells you how well your resume actually fits a specific job. Upload your resume, add a job link or paste the job description, and get a score out of 100, the evidence behind it, and what to do next.

Built with **Streamlit**, **LangGraph**, **Instructor**, **Pydantic**, and **Anthropic Claude** (`claude-haiku-5-5`).

---

## 🚀 Key Features

- **Job link or pasted text:** Reads the job description from a URL (via [Jina Reader](https://jina.ai/reader/)) or from pasted text. If you provide both, the link is used first, and the pasted text is the backup if the link fails or isn't a job description.
- **Parallel parsing:** The resume (PDF) and job description are parsed at the same time into structured Pydantic models.
- **Three-part score:** Hard skills (40), competency proof (40), and seniority & scope (20). Claude scores each part, and the total is calculated in code.
- **Evidence audit:** Each job requirement is marked as demonstrated, partially shown, or missing, with a citation from your resume or an explanation of the gap.
- **Advice based on your score:** Bullet rewrites for stronger matches, career-pivot guidance for low ones.
- **Visual results:** Animated score ring, sub-score bars, color-coded audit cards, and side-by-side bullet rewrites.
- **Input checks:** Flags scanned PDFs, unreadable links, and text that isn't a real resume or job description.

### Fit tiers

| Score | Category | What you get |
|---|---|---|
| 80–100 | High Fit | 2 bullet rewrites that sharpen ownership and impact |
| 50–79 | Competitive Fit | 2–3 bullet rewrites aimed at the role's required competencies |
| Below 50 | Low Fit (Pivot Needed) | Core blockers, stepping-stone roles, and skills or projects to complete first |

---

## 🛠️ Architecture & Workflow

The pipeline is a `LangGraph` state graph:

```text
               ┌─► parse_resume ─┐
START ─────────┤                 ├─► score_match ──► [route_by_score]
               └─► parse_jd ─────┘                          │
                                               ┌────────────┼────────────┐
                                         >= 80 │      50-79 │       < 50 │
                                               ▼            ▼            ▼
                                           high_fit  competitive_fit  low_fit
                                               └────────────┼────────────┘
                                                            ▼
                                                           END
```

If the resume or job description is invalid, scoring is skipped and the app shows an error instead.

| File | Purpose |
|---|---|
| `fit_check.py` | Streamlit app: inputs, link extraction, and results display |
| `graph.py` | LangGraph pipeline: parsing, scoring, routing, and advice |
| `schemas.py` | Pydantic models for the structured Claude outputs |

---

## 💻 Run Locally

You need Python 3.11 and an [Anthropic API key](https://console.anthropic.com/settings/keys).

```bash
git clone https://github.com/sundaramgupta/FitCheck.git
cd FitCheck
pip install -r requirements.txt
```

Create `.streamlit/secrets.toml` (already ignored by git):

```toml
ANTHROPIC_API_KEY = "your-key-here"
```

You can also set `ANTHROPIC_API_KEY` as an environment variable. Then start the app:

```bash
streamlit run fit_check.py
```

On Streamlit Community Cloud, add the same key under **Settings → Secrets**.

---

## ⚠️ Limitations

- Some job sites block automated readers or require a login. If a link fails, paste the job description instead.
- Scanned or image-only PDFs aren't supported, because there is no text to read.
- Scores are AI-generated guidance, not a hiring decision, and can vary slightly between runs.
- Resume and job description text is sent to Anthropic for analysis, and job links are sent to Jina Reader.
