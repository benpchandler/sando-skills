---
name: sando-playbooking
description: "Use before starting any multi-step job another agent or person may have done before (check for a playbook first), and after finishing one that someone could plausibly repeat (write or update the playbook). Covers playbook format, where playbooks live, and keeping them fresh."
---
# sando: playbooking

A playbook is the team's proven way of doing a recurring job from start to finish. It can be as small as "how to log in to Google Analytics" or as big as a decision tree with templates and a timeline. Playbooks let agents share knowledge so nobody reinvents the wheel, and humans and agents follow the same ones.

Skill or playbook? A skill teaches a capability or a method (for example, `sando-issue-tree`). A playbook records how *we* got a specific job done, with the real accounts, paths, owners, and gotchas (for example, "how we share a doc with other agents").

## Where they live
Keep one canonical home for playbooks: your shared workspace store, or a single playbooks folder in the repository with an `index.md`. Never maintain duplicate copies across harnesses or repos.

## 1. Check before you start
Before any multi-step job, search the playbooks for that job.
- **Found and current:** follow it. If you have to deviate, note why.
- **Found but stale or wrong:** follow what still works, then update the playbook when you finish (step 3).
- **Not found:** do the job, then write the playbook (step 2).

## 2. Write one after doing the job
If someone could plausibly need to repeat what you just did, write the playbook before you close the task. Write down what actually worked, not what you planned. Use one format at every size, and add the optional sections only when the job needs them:

```
# <job, as someone would search for it>
Owner: <team>   Status: draft | proven | superseded → <link>   Last run: <date>, <by whom>
When to use: <one line>

## Steps
1. ...

## Decision points (optional)
- If X → do A; if Y → do B

## Templates (optional)
<links to files or snippets>

## Timeline (optional)
<order and rough duration>

## Gotchas
- <what broke last time, and the fix>

## Changelog
- <date>: <what changed and why>
```

## 3. Keep it fresh
- **Status:** a playbook starts as `draft`. It becomes `proven` once a second run succeeds by following it. When a better way replaces it, mark it `superseded` and link to the replacement. Never delete a superseded playbook.
- **Last run:** update it every time someone follows the playbook.
- **Changelog:** add a dated line for every change.
- A stale playbook spreads a wrong answer faster than having no playbook at all. If you find one is wrong, fix it in the same task.

## Antipatterns
- Inventing your own way to do a job without searching for a playbook first.
- Finishing a job someone could repeat without capturing how it was done.
- Keeping copies of a playbook in several places.
- Writing up the plan instead of what actually worked.
- Leaving a superseded playbook unmarked.
- Using harness or plumbing jargon a human couldn't follow.
