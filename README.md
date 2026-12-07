# Job Hunt Agent

A Claude plugin that applies to fewer jobs, but better ones.

Most resumes are rejected before a hiring manager reads them. Job Hunt Agent checks your resume against each job the way hiring teams do: first the ATS, then a recruiter, then the hiring manager. It applies only when your resume would pass all three, so you stop sending hundreds of applications that go nowhere.

## What it does

For each matching job it finds:

1. **Quick knockout check.** Skips jobs that need something you truly don't have (a required language, clearance, or no visa sponsorship).
2. **Three reviewer agents** read your resume against the job description, one after another:
   - **ATS agent**: keyword match, score out of 100, parsing risks
   - **Recruiter agent**: the 30-second skim, title and level fit, red flags
   - **Hiring manager agent**: proof for each must-have skill, seniority, likely interview questions
3. **Pass bar:** ATS 80+ and PASS, recruiter says YES, hiring manager says INTERVIEW.
4. **Tailors only if needed.** If your master resume passes, it applies as is. If not, it tailors the resume to fix what the agents flagged, then screens again.
5. **Never invents experience.** If the only way to pass is to claim something you haven't done, it skips the job.
6. **Applies in Chrome**, up to 4 jobs a day by default, and ends with a report of scores and changes.

## Skills included

| Skill | What it does |
|---|---|
| `job-search-and-apply` | Finds jobs on LinkedIn, screens, tailors and applies |
| `resume-screen-review` | Runs the ATS, recruiter and hiring manager agents on one job |
| `ai-writing-check` | Keeps cover letters, emails and resume lines sounding human |

## Setup

1. Add the plugin to Claude. In Claude Code, run:

   ```
   /plugin install job-hunt-agent --marketplace seemasahu/job-hunt-agent
   ```
2. Connect Claude in Chrome and Google Drive.
3. Say "run my job search". On the first run, Claude asks for your resume location, target roles, locations, daily limit and standing form answers, then reuses them.

You can also run a single check: share a job link and say "screen my resume for this job".

## Notes

- Claude never handles passwords, CAPTCHAs, SSNs or ID numbers. It hands those back to you.
- Your personal details are not stored in the plugin files.

Built by Seema Sahu.
