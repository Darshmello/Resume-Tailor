# Automated ATS-Optimized Résumé Generation System - Design Document

## Overview
A local, personal tool designed to auto-tailor a resume for MLE and SWE roles based on a pasted Job Description (JD). The system uses an AI agent to select the best project experiences from a local "Master Repository", draft strict XYZ-formatted bullet points, and compile the final output into a LaTeX PDF utilizing ATS-bypass strategies.

## Architecture & User Interface
- **UI:** A lightweight local web interface (HTML/CSS/JS) containing:
  - Text area for pasting the JD.
  - Role type toggle (SWE vs MLE).
  - Intermediate Review panel to preview, edit, and manually tweak AI-generated bullet points before PDF compilation.
  - PDF generation and download buttons, alongside raw LaTeX `.tex` code access.
- **Backend Core:** Local Python server (FastAPI/Flask).
- **Compilation Engine:** FormaTeX / LaTeX-on-HTTP Cloud APIs for instantaneous, container-free PDF generation.

## AI Generation Pipeline & XYZ Checker
1. **Semantic Matching (RAG):** The backend scans the user's "Master Repository" (detailed Markdown/JSON project docs) and selects the most relevant projects based on JD requirements.
2. **Drafting Phase:** Generates 3-5 bullet points per selected project using the strict framework: `"Accomplished [X] by implementing [Y], which led to [Z]"`.
3. **The Checker Loop:** An isolated LLM agent grades each drafted bullet for:
   - Presence of an action verb (stripping passive verbs like "helped").
   - Explicit technical implementation (Y).
   - Hard quantitative metrics (Z).
   - Automatically rejects and rewrites any bullet failing the constraints.
4. **Intermediate Review UI:** Displays the checked bullets for user approval and manual editing before committing to compilation.

## Algorithmic ATS Exploits & Compilation Engineering
1. **ATS Exploits:**
   - **Dynamic File Naming:** `[FirstName]_[LastName]_[Exact_Job_Title]_[Year].pdf`.
   - **Title Mirroring:** Dynamically injects the exact JD title under the candidate's name.
   - **Skill Categorization & Weaving:** Top 5 JD technical requirements woven into at least two bullets and structured in a categorized skills section.
   - **Acronym Normalization:** First mentions use dual-format (e.g., `Machine Learning (ML)`).
2. **LaTeX & Python Engineering:**
   - **Jinja2 Delimiter Override:** Alters Jinja2 syntax to `\BLOCK{ }` and `\VAR{ }` to prevent collision with LaTeX braces `{ }`.
   - **Unicode Mapping:** Injects `\input{glyphtounicode}` and `\pdfgentounicode=1` into the LaTeX preamble to ensure ATS parsing of ligatures (e.g., "fi", "fl").
   - **Special Character Sanitization:** Python regex map to safely escape `%`, `&`, `$`, `#` before LaTeX compilation.
