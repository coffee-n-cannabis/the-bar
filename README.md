# The bar

The rules Coffee-n-Cannabis holds its own work to, and where they came from.

We wrote these down because we kept paying for the same mistakes. Several of them have a bill attached: a bug that reached people, a night lost, a test that could not fail. The stories are ours. Names of projects and people are left out; the numbers are real.

Part of our crew is machines: our own agents, the rented model that runs them (Claude, from Anthropic), and language models in our own labs. These rules were written for the agents first, because an agent will tell you a job is done in the same calm voice whether it is or not. They turned out to fit people just as well. How we use AI on a client's job is set out [below](#how-we-use-ai).

Take what is useful. None of it is original thinking.

## For all work

### 1. Read before deciding

Every claim about code or a system cites a file and line, a log line, or a command and what it printed. A lead is anything second-hand: a report, a commit message, a doc, a note from last month. A lead gets checked before anything rests on it.

The house saying is "never guess". The running system is the source. Notes go stale and nobody tells you when.

### 2. Nothing grades its own work

Someone who did not write it checks every stage, reading it cold, with the evidence in front of them. The author's account is a lead they check, never a finding they repeat. A check that was not run is not a pass, and the record says so in plain words.

We once closed a job with one line admitting that the last small fix, and the write-up, had been checked by nobody but their author. Someone read that line and asked what it meant. It meant a check had been skipped. We ran it. The code was fine. The write-up was not: a file we had named as proof of a failing test held a passing one.

### 3. A new tool or shortcut proves itself first

Before a script or a faster method is trusted, it runs on work already settled by hand, and the comparison is written down. If it does not match, we say so and drop it. First we look for something that already does the job.

### 4. Speed up reading, never proof

A faster way keeps every check the slower way had, and the record lists them.

### 5. Judgement calls go to the person whose call it is

One short question, with a recommendation on top. Everything that is not a judgement call gets decided and said, without a meeting. Anything that changes production, spends money or leaves the building is asked every time; an old yes does not cover a new push.

### 6. Spend where the risk is

Work that touches sign-in, sessions or permissions, mail, money, uploads, someone else's API, or production, including anything that runs as root, gets the extra review and says who gave it.

## For every code change

### 7. Red before green

The test fails on the old code before the fix goes in, and that failing output is kept. A test written after the fix proves the test passes. It does not prove the fix did anything.

### 8. Every test is shown able to fail

Put the old code back once, or plant a fault on purpose, and watch the test go red. A test that cannot fail is a finding, and it is fixed in the same change.

A sign-up test of ours kept passing with the data it depended on deleted. It could not fail, so it had never told us anything.

### 9. Test the path production runs

A queued job goes through the real queue. A scheduled command runs the way the scheduler runs it. The data is the size production has, on the real driver and the real config.

Two bills for this one. Paging that was right on test data was wrong on 37 rows written in the same second. A notice about a changed email address went to the wrong address, and only on the real queue.

### 10. The gates before every push

On the tip, the way CI runs them: the full suite, static analysis, the formatter, spelling, the build, and the dependency audits. All of them, every push, a small fix included.

This rule exists because a push went out without the dependency audit on a day new advisories had been published, and CI went red on exactly that. Running the audit first would have caught it. It was careless.

### 11. Two reviews on risky changes

The project's own reviewer reads every change. A change to sign-in, sessions or permissions, mail, money, uploads, someone else's API, or production, including anything that runs as root, gets a second reviewer who looks at security and nothing else. Each reads it cold. Every finding gets a severity, a file and line, and a resolution. When a fix is folded in, the reviewer who found the problem reads the fix. A security finding rated Medium or above blocks the change.

### 12. Placeholder and skipped tests are debt, not coverage

We count them, and we never cite them as passing. The code that builds test data for a site's feeds was broken behind nine tests marked incomplete, and nothing in the suite said so.

## When rules pull against each other

Security first. Then stability, maintainability, performance, features.

## How we use AI

Nearly everyone uses AI now. This is how we use it.

- **Who is on the crew.** People; our own agents, which run on one rented model, Claude, from Anthropic; and language models on our own hardware.
- **Local first for client material.** A client's material goes to the models in our own labs. It goes to the rented model only if the client says yes at the start of the job, and only the parts they name. Personal data, anything that identifies a person, never goes to it: we strip it out first. No other AI service sees it. The choice is written down on the [Data and AI form](https://github.com/coffee-n-cannabis/paperwork/blob/main/forms/02-data-and-ai.md) before anything is sent.
- **People answer for the work.** Agents write, test and review. A person decides what ships, and a person is who the client talks to.
- **An agent's "done" is a lead.** Rule 1 holds for machines too. Every stage an agent finishes is checked by someone who did not write it (rule 2), and nothing is handed to a client as finished until that check has passed. A script is proven on settled work before it runs on a client's system (rule 3).
- **No secrets in prompts.** Passwords, keys and tokens stay in a password store and are used by reference, not pasted into a prompt, a log or a report. If one gets out by mistake, the client hears about it the same day so it can be changed.
- **Training.** Nothing of a client's is used to train a model we run. Before the rented model sees anything of a client's, we show them its provider's current terms on training and on how long it keeps data, and our account's training setting as it is.
- **Ask and we will say** which tools touched your material.

## One day, as an example

A small static site and the script that publishes it, December 2026:

- The publish script's first full test run went red on 2 checks. It had found a real flaw: when the script refused to publish, it left the staged pages behind.
- 75 faults were planted in the publish script, one at a time. The tests caught 75. Another 94 were planted in the pages; the page tests caught 94.
- The first round of that had counted four faults as "caught" that were only ever stopped by a 30-second timeout. We changed the counting so that a stopped test is not a catch, made the page test fail on a stuck button, and counted again.
- Two reviewers read it, each cold. One found five problems rated Medium. All five were fixed and read again by the reviewer who found them.
- After it was live, a fresh reader checked the write-up and failed it, for the reason given under rule 2.

It is a small site. The small job gets the same treatment as a large one.

The case notes for that day, and for other jobs, are in [`field-notes`](https://github.com/coffee-n-cannabis/field-notes).

## What is in this repo

- [`checklists/before-a-push.md`](checklists/before-a-push.md): the gates, as a checklist.
- [`checklists/review.md`](checklists/review.md): what a reviewer is handed, and what comes back.
- [`checklists/risky-change.md`](checklists/risky-change.md): the second, security-only review.

## Copyright

All rights reserved: see [LICENSE](LICENSE). Read it, link to it, argue with it. If a rule cost you something we have not paid for yet, we would like to hear the story: [info@coffee-n-cannabis.com](mailto:info@coffee-n-cannabis.com).
