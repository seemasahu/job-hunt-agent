# Job Hunt Agent

A Claude plugin that helps you apply to fewer jobs, but better ones.

Most resumes are rejected before a hiring manager reads them. Job Hunt Agent checks your resume against each job the way hiring teams do: first the ATS, then a recruiter, then the hiring manager. It fills in an application only when your resume would pass all three, so you stop sending hundreds of applications that go nowhere.

## What it does

For each matching job it finds:

1. **Quick knockout check.** Skips jobs that need something you truly don't have (a required language, clearance, or no visa sponsorship).
2. **Three reviewer agents** read your resume against the job description, one after another:
   - **ATS agent**: keyword match, score out of 100, parsing risks
   - **Recruiter agent**: the 30-second skim, title and level fit, red flags
   - **Hiring manager agent**: proof for each must-have skill, seniority, likely interview questions
3. **Pass bar:** ATS 80+ and PASS, recruiter says YES, hiring manager says INTERVIEW.
4. **Tailors only if needed.** If your master resume passes, it uses it as is. If not, it tailors the resume to fix what the agents flagged, then screens again.
5. **Never invents experience.** If the only way to pass is to claim something you haven't done, it skips the job.
6. **Fills in the application in Chrome**, up to 4 jobs a day by default, and stops before the final Submit. You review each one and submit it yourself. It ends with a report of scores and changes.

## Skills included

| Skill | What it does |
|---|---|
| `job-search-and-apply` | Finds jobs on LinkedIn, screens, tailors and fills in applications for you to submit |
| `resume-screen-review` | Runs the ATS, recruiter and hiring manager agents on one job |
| `ai-writing-check` | Keeps cover letters, emails and resume lines sounding human |

## Setup

1. Add the plugin to Claude. In Claude Code, run:

   ```
   /plugin install job-hunt-agent --marketplace seemasahu/job-hunt-agent
   ```
2. Connect Claude in Chrome and Google Drive.
3. Say "run my job search". Claude asks for your resume location, target roles, locations, daily limit and standing form answers, and uses them for that conversation.
4. Terminal use
      /job-hunt-agent:resume-screen-review <job link>

## Example prompts

- "Run my job search."
- "Screen my resume for this job: <link>"
- "Check this cover letter for signs of AI writing."

## Troubleshooting

- **Browser not responding:** check that Claude in Chrome is connected, then run again.
- **Resume not found:** attach the PDF in the chat.
- **A job is marked "In progress":** the report lists the question Claude needs you to answer.

## Privacy

- The plugin collects nothing and sends nothing to the author or any server.
- When it fills in an application, your resume and form answers go to the job site you are applying on (for example LinkedIn, Greenhouse, Ashby, Lever or the employer's own careers site), through your own browser. Nothing is sent until you review the application and submit it.
- Your resume and LinkedIn profile are read only when you ask, and only to screen your resume and fill in applications.
- Nothing is saved between conversations, and your personal details are not stored in the plugin files.
- Claude never handles passwords, CAPTCHAs, SSNs or ID numbers. It hands those back to you.

## Support

Open an issue at https://github.com/seemasahu/job-hunt-agent/issues

Built by Seema Sahu.
