---
name: resume-screen-review
description: Use when the user gives a job description (link or text) and wants their resume screened by an ATS agent, then a recruiter agent, then a hiring manager agent, with one combined report.
---

# Resume screen review (ATS -> Recruiter -> Hiring manager)

Three reviewers check the user's resume against one job description, in order. Each one gets the resume, the job description and the reports before it. Each runs as its own fresh agent (Agent tool, run_in_background false, one after another) so no reviewer grades work it wrote.

## Inputs

1. Job description: a link (fetch it) or pasted text. If it's missing, ask for it.
2. Resume: the PDF the user attaches. If none, use the master resume file the user has named in their settings (see "User settings" in the job-search-and-apply skill). If you don't know where it is, ask once. Extract the text with pdftotext so the ATS agent sees what a parser sees.
3. Pass the agents only the resume text, the JD text, and the earlier reports. Tell each agent: judge only what is written. Never invent facts about the candidate.

## Agent 1: ATS screen

Prompt it to act as an applicant tracking system plus the recruiter's keyword filter. It returns:
- Required and preferred keywords from the JD, each marked found / missing / found under a different word (e.g. JD says "TypeScript", resume says "TS").
- A match score out of 100, with how it was counted.
- Knockout checks: years of experience, title level, location / remote, work authorization or sponsorship wording, degree.
- Parsing risks: non-standard section headings, dates the parser may misread, text in tables or columns, missing contact info.
- Verdict: PASS / BORDERLINE / FAIL, with the top 3 reasons.

## Agent 2: Recruiter skim

Prompt it to act as a recruiter at the hiring company, skimming for about 30 seconds after the ATS passed it along. It gets the ATS report. It returns:
- What stands out first (top half of page 1): title, years, latest company, first 2 bullets.
- Does the title and level read as a fit for this role? Flag mismatches (e.g. official title "Software Engineer" vs a Staff / Lead role).
- Red flags a recruiter notices: gaps, short stints, location, job-hopping, vague bullets, too long.
- Would they book a screen call? YES / MAYBE / NO, and why in 2-3 lines.
- 3 questions they would ask on the screen call.

## Agent 3: Hiring manager review

Prompt it to act as the hiring manager for this role, reading the resume in full after the recruiter sent it over. It gets both earlier reports. It returns:
- Must-have skills from the JD, each with the resume bullet that proves it, or "no evidence".
- Scope and seniority: does the evidence match the level (team size, cross-team impact, ownership, numbers)?
- Weak or unbelievable claims, and claims they would probe in an interview.
- 5 likely interview questions based on this resume and JD.
- Decision: INTERVIEW / ON THE FENCE / PASS, with reasons.

## Final step: combined report (you, not an agent)

Give the user one short report in chat, phone-friendly:
1. Scorecard: ATS score + verdict, recruiter call yes/no, HM decision.
2. Top red flags, worst first (max 5).
3. Fixes: exact resume line -> suggested rewrite. Use only facts the user has already given. If a fix needs a fact they haven't given, ask one short question instead of guessing.
4. Missing keywords they can honestly add, and ones they should NOT add because they lack the experience.
5. Interview prep: the questions all three agents would ask.

Check every rewrite with the ai-writing-check skill so it sounds like the user.

## If the user says to apply the fixes

- Rebuild the resume as a PDF with the same file name and layout as their master (no company name in the file name).
- Save tailored copies only in the folder the user chose for applied resumes. Don't touch the master copy unless they ask.
- Optionally re-run Agent 1 on the new version and show the score change.

## Rules

- Never invent experience, numbers, titles or skills.
- Keep the user's own positioning. Don't relabel them (for example "frontend only" or "manager") unless the JD calls for it and they agree.
- Be honest. If the role is a poor fit, say so plainly in the report.
