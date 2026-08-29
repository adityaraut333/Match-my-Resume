# 🎯 MatchMyResume — Resume vs JD Analyser

An AI-powered resume optimization tool that analyzes resume alignment against job descriptions, identifies skill gaps, rewrites weak experience bullets without inventing details, and generates tailored cover letters.

🚀 **[Live Demo App](https://resume-radar-33.lovable.app/)**

---

## 📌 Features
- **ATS Match Score & Analysis:** Calculates a match score out of 100 with actionable feedback.
- **Skills Matrix:** Categorizes skills present, partial, or missing relative to job requirements.
- **Keyword Gap Detection:** Highlights top missing ATS keywords as visual tags.
- **Honesty-Constrained Bullet Rewriter:** Rephrases weak resume bullets targeting the specific JD without inventing experience.
- **Instant Cover Letter:** Generates a tailored ~120-word cover letter with a single-click copy feature.

---

## 🧪 Real-World Test Bench
Tested against real active job postings using a standardized engineering profile:

| Job Posting | Match Score | Key Missing Skills / Keywords |
| :--- | :---: | :--- |
| **Software Engineer Intern** | `33 / 100` | REST API Architecture, System Design |
| **Data Analyst** | `22 / 100` | Advanced SQL Joins, Business Intelligence |
| **Frontend Developer** | `35 / 100` | Web Accessibility (a11y), State Management |

---

## 🛠️ Tech Stack & Architecture
- **Frontend UI:** Lovable (React / Tailwind CSS)
- **AI Engine:** Claude System Prompt Engineering with Guardrails
- **Design:** Recruiter-clean aesthetic (White/Slate with Emerald Green highlights)

---

## 🛡️ Key Guardrails & Engineering Decisions
- Built with explicit honesty constraints in the system prompt (`only rephrase, never invent experience`) to prevent hallucinated qualifications during bullet rewrites.
