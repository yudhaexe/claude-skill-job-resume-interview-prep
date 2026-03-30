# Job Prep, Resume Tailoring & Interview Prep (AI Skill)

**Stop letting AI hallucinate your resume.**

Most AI resume builders generate generic, buzzword-filled resumes that fabricate experience. This project is different.

**Job, Resume & Interview Prep** is an open-source AI **Skill** for Claude Code (and compatible AI IDEs like Cursor). It tailors your resume to specific job descriptions and generates custom interview prep — all grounded strictly in your real experience.

## How It Works

You populate a private `library/` folder with your real data (profile, resume, and optionally git commit logs). Then you invoke the `/job-prep` slash command. The AI reads your library and runs a 7-phase workflow:

1. **Company Research** — Parses the JD and researches the company.
2. **CV Analysis** — Scores your current CV against the JD using weighted matching.
3. **Experience Discovery** — Interactive interview to surface hidden skills you forgot to mention.
4. **Role Advisor** — Go/No-Go recommendation with positioning strategy.
5. **Resume Tailoring** — Rewrites your CV grounded in your library. Generates a separate `cautions.md` flagging every change.
6. **ATS-Friendly HTML** — Clean HTML you can print to PDF and upload directly.
7. **Interview Prep** — Technical and behavioral questions mapped to your real experience + a study guide for any gaps.

## Setup

### 1. Clone and populate your Library

```bash
git clone https://github.com/youruser/job-resume-interview-prep.git
cd job-resume-interview-prep
```

Create your private `library/` folder (it's `.gitignore`d — your data stays local):

```
library/
├── profile.md          # Bio, links (GitHub, LinkedIn, portfolio), salary rules, preferences
├── discoveries.md      # Skills surfaced in past discovery sessions (grows over time)
└── resumes/
    └── current.md      # Your baseline markdown resume
```

See `templates/` for examples of how to format these files.

### 2. Add a target job

Save a job description to `jobs/`:
```
jobs/
└── company-role.md     # The job posting you're applying to
```

### 3. Run the Skill

In Claude Code, type:
```
/job-prep
```
Then provide the path to your target job file when prompted.

The AI will process all 7 phases (pausing at checkpoints for your input) and output everything to `output/{job-name}/`.

### For Cursor users
Copy `.claude/skills/job-prep/` to `.cursor/skills/job-prep/` and it works the same way.

## Output

For each job application, you get:
```
output/{job-name}/
├── research.md         # Company research + success profile
├── analysis.md         # CV scoring + gap analysis
├── role-advisor.md     # Fit assessment + strategy
├── cv-tailored.md      # Clean tailored CV (no flags)
├── cautions.md         # Every change flagged (✅ Verified / ⚠️ CV Only / 🔴 Added)
├── cv.html             # ATS-friendly HTML (print to PDF)
└── interview-prep.md   # Q&A + priority study guide
```

## Why "Anti-Hallucination"?

The skill explicitly instructs the AI to:
- **Only** use claims from your library (profile, resume, discoveries).
- Flag anything it adds to meet the JD in a separate `cautions.md` — never silently inject fake experience.
- Tag every interview answer with `[VERIFIED]`, `[CV ONLY]`, or `[ADDED — STUDY PRIORITY]` so you know what's safe to discuss deeply and what needs study.

## Contributing

Contributions, issues, and feature requests are welcome!

## License

[MIT](LICENSE)
