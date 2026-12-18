# NovaPay · AI-Agent-Driven Bug Fix & Regression Testing on AWS

**Role:** Software Engineer (Dev & QA) · **Engagement:** hands-on, based on a real fintech scenario, on a payments
platform deployed in my own AWS account · **Stack:** Python · AWS Lambda · API Gateway · DynamoDB · pytest · Claude Code ·
Git/GitHub

![Solution architecture](architecture.png)

## The problem
A merchant reported a mismatch on a $10.59 purchase: the receipt said **$10.59**, the dashboard recorded **$10.58**.
In a payments platform, one cent off is a financial accuracy defect. The team's rule for money: every amount is a whole
number of cents, never a float.

## What I did (directing a team of AI agents)
- Set up a team of role agents in Claude Code (`qa-engineer`, `backend-developer`, defined as files in
  `.claude/agents/`) and a `CLAUDE.md` that states the money rule.
- Reproduced the defect with the exact cart: $4.85 + $3.55 + $2.19.
- Had the `qa-engineer` agent prove it with a regression test that failed (red) before any fix.
- Had the `backend-developer` agent run the root cause analysis and fix the money math on its own branch
  (`fix/one-cent-rounding`).
- Reviewed every plan before saying go, reviewed the pull request myself, and merged it.
- My part, in my words: [how you briefed the agents, what you checked in their plans and their code].

## Results
- **Root cause found:** Python adds 4.85 + 3.55 + 2.19 as `10.589999999999998`, and `int(price * 100)` cut it to
  1058 cents.
- **Fix:** money counted in whole cents from the start (`Decimal` with explicit `ROUND_HALF_UP`), in
  `app/api/novapay_api.py`.
- **Regression test:** `1 failed` (`assert 1058 == 1059`) before the fix, **8 passed** after.
- **Verified end to end on the live deployment:** deployed with `novapay deploy`, bought the same cart again: **$10.59** on
  the receipt and on the dashboard.
- **Shipped through review:** a pull request with a plain-words description, reviewed and merged.

## The test
~~~python
[paste your test here]
~~~

## Evidence
| What it shows | Screenshot |
|---|---|
| The agent's plan and my "go" | ![plan](01-plan-and-go.png) |
| The agents and CLAUDE.md with the money rule | ![agents](02-agents-and-claude-md.png) |
| The defect: receipt $10.59, dashboard $10.58 | ![bug](03-receipt-vs-dashboard.png) |
| The regression test, red then green | ![test](04-test-fails-1058.png), ![test](05-tests-pass-after-fix.png) |
| The live dashboard at $10.59 after the deploy | ![live](08-live-dashboard-10-59.png) |
| The merged pull request and the history | ![pr](06-pr-approved.png), ![pr](07-pr-merged.png) |

## How it works
1. Reproduce the defect with the exact cart in a copy of the app.
2. Prove it with a test that fails.
3. Fix the money math, run the tests until they pass, and deploy.
4. Buy the same cart again on the live app, then review and merge the pull request.

## What I learned
- [one thing about directing AI agents]
- This is my brand new experience with creating Claude agents and adding skills into them for usage. Created few agents namely backend-developer, qa-engineer, code-reviewer and upgrade-engineer. They their skills, tools, access rules(access to github and AWS), functional rules(behaviour of the web and api), guard rails(dos and donts).
- Here they are, your four agents:
  a. backend-developer writes the code.
  b. code-reviewer checks every change.
  c. qa-engineer, the test engineer, proves bugs with tests.
  d. upgrade-engineer keeps the code up to date.
- They are created right away when AWS cloud formation is run based on md files in .claude folder.
- The Novapay web app and API are also created and deployed to live AWS during cloud formation.
- There are novapay commands to deploy web, API with respective changes that are exposed to the agents to run as per prompts.
- There are roles and users that work on various aspects of Novapay app development and maintenance, and I play the role of Tech lead who can direct the agents using Claude.
- As Tech lead I must know when to use which agent like reproducing a bug using qa-engineer or fix a bug and test the API code locally in cloud server.
- The agents are instructed in various prompt formats like below
  1. Use the backend-developer agent in the foreground. <Instruct the backend-developer agent with clear instructions to plan steps like change code, test it locally in preview and if it works then commit changes, send PR link to me and deploy to live once I approve> Then wait for my OK.
  2. Use the qa-engineer agent in the foreground, <Instruct the qa-engineer with its skills to plan and run steps like reproduce a bug, prove that it is failing a scenario, not to fix the bug themselves, wait for backend-engineer to fix and deploy to live for then to retest> Then wait for my OK.

- [one thing about reviewing an agent's plan and its code]
  3. As you can see above the prompts are clearly indicating which agent is used at that moment and what is the clear goal that is not make any changes directly but just planning to do it. The last sentence clearly instructs agents that human in loop in this case my OK or GO is needed for it to execute the plan.
  4. Note that some information gathering prompts dont need the "Then wait for my OK." if I know it will certainly wont change anything in DB.

- [one thing about money and floating-point numbers]
-  Float vs cents, in one story. A computer stores decimal numbers on a ruler marked only in halves, quarters, eighths, sixteenths… Some numbers fall exactly on a mark ($3.00, that's why the Espresso test passed). Others, like 4.85, fall between two marks, so the computer stores the nearest mark, a hair below. Add three of those hairs and you get 10.589999999999998. Then int doesn't round: it's a pair of scissors that cuts everything after the decimal point. So the database gets 1058. The receipt formats the same number to two decimals, and formatting rounds: $10.59. The cure: don't measure money with a ruler, count it like coins. Turn the text "4.85" into 485 whole cents once, then only add whole numbers, which are always exact. That's Mei's rule: **money is never a float.**

---
Sandeep Deshmukh · https://www.linkedin.com/in/sandeep-deshmukh-06694719

Built hands-on during the AI Agents Bootcamp (The Cloud Bootcamp).
