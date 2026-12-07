# job-hunt: a Claude skill for running your job search

Claude applies to jobs through your own signed-in browser, keeps a log of every application, checks your inbox for recruiter replies, drafts responses for you to approve, and writes interview cheat sheets with short spoken answers.

It never invents experience, never types passwords or ID numbers, never sends a message without your OK, and stops when a job board hits its daily limit.

## What's inside
```
job-hunt/
  SKILL.md                       main instructions
  references/
    applying.md                  queue, fit filter, form answers, limits, logging
    inbox.md                     sorting replies, drafting and sending
    interview_prep.md            cheat sheets and scripts
    status.md                    schedule / status table
    documents.md                 CVs, cover letters, portals
  templates/
    PROFILE_TEMPLATE.md          your facts and standing answers
    JOB_HUNT_STATE_TEMPLATE.md   running tracker
```

## Install

**Claude app (claude.ai or desktop)**
1. Download this repo as a ZIP (Code > Download ZIP), unzip it, then zip just the `job-hunt` folder.
2. Settings > Capabilities > Skills > Upload skill, and pick that zip.
3. Create a Project for your job search and start a chat in it.

**Claude Code**
```
git clone https://github.com/roulmediateam-byte/job-hunt-claude-skill.git
cp -r job-hunt-claude-skill/job-hunt ~/.claude/skills/
```

## First use
Say: "Set up my job hunt." Claude asks for everything in `PROFILE_TEMPLATE.md` (and your CV), then creates `PROFILE.md` and `JOB_HUNT_STATE.md`. Save both in your Project so every chat starts from them.

Then try:
- "status"
- "check email"
- "apply to 50 graduate analyst jobs in Sydney"
- "cheat sheet for my interview with <company> tomorrow"
- "reply to <recruiter> and ask to move it to Teams"

## You need
- Claude in Chrome (browser extension) for applying and reading your inbox, or a Gmail connector for your job-search account.
- To be signed in yourself to your email and job boards in that Chrome.

## Notes
- Job boards cap daily applications (SEEK about 75 a day; LinkedIn has a daily Easy Apply limit and can pause accounts). Big numbers take several days.
- Some employers don't allow AI help during live interviews. Check before using any live assistant.
