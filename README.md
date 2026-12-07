# Resume Job Match

A Claude plugin that screens your resume against a job before you apply.

Most resumes are rejected before a hiring manager reads them. Resume Job Match checks your resume against a job the way hiring teams do: first the ATS, then a recruiter, then the hiring manager. You see whether it would pass all three, and what to fix, before you spend an application on it.

## What it does

Give it a job link or a pasted job description, and your resume:

1. **Three reviewer agents** read your resume against the job description, one after another:
   - **ATS agent**: keyword match, score out of 100, knockout checks, parsing risks
   - **Recruiter agent**: the 30-second skim, title and level fit, red flags
   - **Hiring manager agent**: proof for each must-have skill, seniority, likely interview questions
2. **One combined report:** a scorecard, the top red flags, and line-by-line fixes.
3. **Pass bar:** ATS 80+ and PASS, recruiter says YES, hiring manager says INTERVIEW.
4. **Never invents experience.** Fixes use only facts you have given. If the only way to pass is to claim something you haven't done, it tells you the job is a poor fit.
5. **Interview prep:** the questions all three reviewers would ask you.

You apply yourself. The plugin does not open job sites or submit anything for you.

## Skills included

| Skill | What it does |
|---|---|
| `resume-screen-review` | Runs the ATS, recruiter and hiring manager agents on one job |
| `ai-writing-check` | Keeps cover letters, emails and resume lines sounding human |

## Setup

1. Add the plugin to Claude. In Claude Code, run:

   ```
   /plugin install resume-job-match --marketplace seemasahu/job-hunt-agent
   ```
2. Share a job link or paste the job description, attach your resume PDF, and say "screen my resume for this job".

In Claude Code you can also call a skill directly:

```
/resume-job-match:resume-screen-review <job link>
```

## Example prompts

- "Screen my resume for this job: <link>"
- "Apply the fixes and show me the new ATS score."
- "Check this cover letter for signs of AI writing."

## Troubleshooting

- **Job link won't load:** paste the job description text instead.
- **Resume not found:** attach the PDF in the chat.
- **Score looks too low:** ask which keywords were marked missing. Some may be in your resume under a different word.

## Privacy

- The plugin collects nothing and sends nothing to the author or any server.
- Your resume is read only when you provide it, and only to screen it against the job.
- Nothing is saved between conversations, and your personal details are not stored in the plugin files.

## Support

Open an issue at https://github.com/seemasahu/job-hunt-agent/issues

Built by Seema Sahu.
