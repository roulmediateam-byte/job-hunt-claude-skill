# Applying in bulk

## Browser
- Use the user's own Chrome with the Claude in Chrome extension (or the browser tool your client provides). Work in a new tab.
- If several browsers are connected, ask which one. Check it is signed in to the user's own job-board account before doing anything.

## Building the queue
1. Search each job board in PROFILE.md with the user's target roles and locations. Prefer listings from the last 7 days.
2. Collect job id, title, company, location, link.
3. Remove: anything already applied to (check the log and the board's "applied" list), excluded employers, expired or closed listings, and roles that fail the fit filter below.
4. Show the user the count and a sample of 10 titles before the first run of a new search.

## Fit filter (drop unless PROFILE.md says otherwise)
- Needs a licence, registration or clearance the user lacks (nursing, teaching, driving, trades, security, customs broker, etc.).
- Senior, manager, head of, director, lead, principal, or "3+ years" when the user is entry level.
- School-based traineeships, apprenticeships, cadetships, school-leaver programs when the user has a degree.
- Language-specific roles in a language the user does not speak.

## Filling forms
- Answer only from PROFILE.md "Standing answers". Typical: work rights, sponsorship, salary, notice period, start date, degree completed, relocation, licence.
- A question you cannot answer truthfully from PROFILE.md: stop that application, mark it NEED, and list the exact question for the user.
- Legal declarations: follow the PROFILE.md setting (accept, or ask each time).
- External "apply on company site" links: record as EXTERNAL and move on, unless the user asked to do company sites.

## Limits and pace
- Many boards cap daily submissions (for example SEEK stops at roughly 75 a day; LinkedIn Easy Apply has a daily limit and can pause accounts that apply too fast). When a cap or warning appears, stop for the day.
- So "apply to 500" means several days. Say this up front, keep the rest queued, and continue next session.

## Logging (every run)
Create `Apply_Log_<YYYY-MM-DD>.md` with:
- Run number, date, board, browser used.
- Counts: sent, NEED (with the exact question), EXTERNAL, expired, skipped by filter.
- Full list: number, job id, title, company, result.
- Poor-fit roles that slipped through, so the user can withdraw if they call.
- Running grand total. Update JOB_HUNT_STATE.md with the total and the queue size.
