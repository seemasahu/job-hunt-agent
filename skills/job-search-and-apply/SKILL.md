---
name: job-search-and-apply
description: Find recent jobs that match the user's LinkedIn profile and resume, screen each with ATS, recruiter and hiring-manager agents (tailor only if needed), and apply to a few strong jobs a day in Chrome. Use when the user asks to find jobs, run their job search, or apply to jobs.
---

# Job search and apply

Apply on the user's behalf using Claude in Chrome (their real browser and sign-ins).

## 0. User settings (ask once, then reuse)

This skill holds no personal data. The first time it runs, ask the user for anything below that you don't already know, and reuse their answers in later runs. Never guess these.

- **Which computer / Chrome** to use, if they have more than one connected. If that browser isn't connected, stop and tell them.
- **Master resumes:** which file(s), where they live (for example a Google Drive folder), and which file goes with which kind of role.
- **Folder for tailored resumes:** one folder only. Never create files anywhere else.
- **Target roles, roles to skip, and locations** (cities, remote, hybrid).
- **Daily limit:** how many applications to submit per day (default **4**).
- **Standing form answers:** work authorization, visa sponsorship, salary expectation, start date, background check, years of experience per skill, highest degree, relocation, demographic questions (default: decline to answer).

## 1. Get the user's details

- **Profile:** read their LinkedIn profile (https://www.linkedin.com/in/me/): name, headline, location, current job, About, skills, experience, education and contact info. Use it for job matching and to fill in application forms.
- **Resumes:** use only the master files from their settings. If they've attached a resume in the chat, that one wins. Record which file you used for each job in the report.
  - LinkedIn Easy Apply: on every application, actively select the right resume for the role. Don't trust whatever LinkedIn pre-selects.
  - Company sites: attach the tailored file for that job (see step 3), or the master if no tailoring was needed. If upload fails: on **Greenhouse** use the **Google Drive** button or **Enter manually** and paste the resume text; on **Ashby, Lever and others** use any attach-from-Drive or paste-resume option. Upload to the "Resume" input, not an "autofill from resume" input. If nothing works, fill in everything else, leave the tab open and mark the job **Needs you**.
- **Form answers:** use the standing answers from their settings. Any question not covered → in a scheduled run, never ask: mark the job In progress and list the question. If the user is chatting live, ask once and reuse the answer for the run.
- **Daily limit:** submit at most the user's daily limit (default 4) per calendar day in their time zone, counting all runs that day. At the start of a run, check LinkedIn My Jobs → Applied for applications already submitted today, and only fill the remaining slots. Jobs that are skipped or fail the screen don't count.
- Don't re-apply: skip jobs LinkedIn marks as "Applied" or that are already in this run's table.

## 2. Find and shortlist jobs

- Search for the user's target roles in their locations. Skip the roles they said to skip.
- **Sponsorship (if the user needs it):** skip postings that say "no sponsorship", "US citizens only", "green card holders only", ITAR / "U.S. person required", or a security clearance. Mark ✅ if the posting mentions sponsorship, otherwise ❓.
- **Freshness:** LinkedIn Jobs, Date posted: Past week (Past 24 hours first). Run 6–8 searches across their target titles and locations. Don't filter to Easy Apply only.
- **Rank:** for each job, record the title, company, location, salary if shown, posted date, applicants, apply type, sponsorship, and a one-line fit reason. Sort by fit first, then newest. Work down the list in order until today's limit is reached. Only if the user is chatting live and asks to choose, show the top 8–10 first.

## 3. Screen every job with 3 agents, tailor only if needed

Before applying to any job, run the 3-reviewer screen from the **resume-screen-review** skill (ATS agent, then recruiter agent, then hiring-manager agent). Each one runs as its own fresh agent (Agent tool, run_in_background false, one after another), and gets only the resume text, the job description text and the earlier reports. Tell each agent to judge only what is written and never invent facts about the user.

**Pass bar (all three must be true):**
- ATS score **80/100 or higher** and verdict PASS
- Recruiter: **YES** to a screen call
- Hiring manager: **INTERVIEW** (ON THE FENCE is not a pass)

**Flow for each job:**

1. **Quick knockout check first (no agents yet).** If the job requires something the user truly doesn't have (a required language, platform, clearance, degree or certification) or rules out their work authorization, skip it as **Skipped – not a fit** with the reason.
2. **Screen the master resume.** If it passes → no tailoring needed; apply with the master.
3. **If it fails, tailor it** to fix the exact issues the agents raised.
4. **Re-run all 3 agents on the tailored version.** Pass → apply. Still failing → tailor once more only if the agents point to a fix backed by real experience, then re-screen. If it still fails, don't apply; mark it **Skipped – failed screen** with the scores and top reason.
5. Never add skills, numbers, titles or experience just to reach 80. If the only way to pass is to claim something the user hasn't done, skip the job.

**Tailoring rules**

- Adjust the headline and summary toward the job's focus, reorder bullets so the most relevant work comes first, sharpen wording with the job's keywords, and add a skill only where it's backed by real experience. Never invent experience.
- Keep the master's layout and file name. PDF only, never a company name in the file name.
- Save each tailored PDF only in the user's chosen folder, in a subfolder named `YYYY-MM-DD Company - Role`.
- Tailored resumes never replace the master.
- Check every rewrite with the **ai-writing-check** skill.

## 4. Filling in forms

- Use the profile, the resume and the standing answers. Never invent an answer. Answer "years of X" only from the resume, profile or settings.
- Defaults: "How did you hear about us" → LinkedIn. Referred / worked here before → No, unless the user says otherwise. SMS, marketing and job-alert opt-ins → No. Privacy acknowledgements required to apply → Acknowledge.
- Autofill can fill in wrong answers. Re-check every field just before submitting.
- If a required question isn't covered (essays, pledges, broad disclosures), fill in everything else, leave the job **In progress**, and list the open question.

**Site tips**

- **LinkedIn Easy Apply:** pick the right resume, go through each step, review, submit.
- **Greenhouse:** for dropdowns, click the control, type to filter, then **click the option**. **Never press Enter in a dropdown**, because it can submit the form.
- **Ashby:** add `/application` to the job URL. Upload to the "Resume" input. Confirm the "Success" message.
- **Lever:** fill fields by name and check the select questions.
- **Workday and other account-based portals:** ask the user before creating an account. They type passwords themselves.

## 5. When to stop and hand off

- For a CAPTCHA, verification code, sign-in, password, SSN, date of birth or ID number: never handle these yourself. Tell the user which tab needs them, and move on.
- Any other blocker: mark the job **In progress** and continue. If the browser extension fails 2–3 times in a row, stop and report.

## 6. Report

- Count a job as submitted only after seeing a confirmation ("Thank you for applying", "Success" or a confirmation page).
- End with a table: company | role | applicants | sponsorship | screen result (ATS score before → after, recruiter, hiring manager) | resume used (master, or tailored + 1-line summary of changes) | status (Submitted / In progress + reason / Skipped + reason). Then suggest the next 2–3 jobs to try.
