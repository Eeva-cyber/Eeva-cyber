# Starting a new repo well

A short checklist to run through whenever I create a repo. It takes about ten minutes and saves a messy profile later.

## Before creating it

- [ ] **Decide visibility on purpose.** University coursework is **always private** (academic integrity). Client work and work projects stay private unless the owner says otherwise. Everything else can start private and go public once it has a README.
- [ ] **Decide the owner.** Work for NUU Cognition, clubs or clients belongs in that organisation, not in my personal account. Don't put copies or backups of other people's code in personal repos.
- [ ] **Pick a clear name.** Use lowercase-with-dashes and say what it is (`phishing-detector`, not `test2`). Hackathon repos get the project name, with the event name in the description instead.

## When creating it

- [ ] **Description (one line).** Say what it does and who it's for, with no buzzwords.
  - Good: "Paste a suspicious email and get a rule-based phishing verdict with the signals that triggered it."
  - Bad: "🚀 AI-powered next-gen security platform."
- [ ] **Topics (3–5).** Main language or framework, domain, and context, e.g. `nextjs`, `typescript`, `phishing-detection`, `hackathon`.
- [ ] **Website field.** If it's deployed (Vercel etc.), put the URL in the repo's "Website" field.
- [ ] **`.gitignore` from the start.** Use GitHub's template for the language, and add `.env`, `.env.local`, `venv/`, `.venv/`, `node_modules/`, `.DS_Store` and build output.
- [ ] **Never commit secrets.** Commit a `.env.example` with placeholder values. If a real key ever gets committed, **rotate the key first**, then clean the history.

## README (before the repo goes public)

Keep it short and true. Only describe features that exist in the code.

```markdown
# Project name

One or two sentences: what it is, who it's for, why it exists.

(Optional: screenshot or link to the live site.)

## What it does
- 3–6 bullets of real, working features.

## Run it locally
Exact commands, plus any env vars needed (point to .env.example).

## Stack
One line or a short list.

## Status / credits
Hackathon, team members and their roles, what's unfinished.
```

- [ ] Replace framework boilerplate READMEs ("This is a Next.js project bootstrapped with…", "A new Flutter project.").
- [ ] For team projects, **credit teammates** and say what I worked on.

## Licence (where sensible)

- **Personal open-source projects or libraries others might reuse:** add `MIT` (simple and permissive). On GitHub: *Add file → Create new file → name it `LICENSE` → "Choose a licence template"*.
- **Team or hackathon projects:** agree with the team before adding one.
- **Client, work, coursework or private repos:** no open-source licence. Without a licence, all rights are reserved by default, which is what you want there.

## After the first real version

- [ ] Commit messages describe the actual change ("Add header analysis", not "update"). Never make commits just to fill the contribution graph.
- [ ] Consider pinning it if it's among my best six.
- [ ] Mark finished or abandoned repos as **archived** (reversible) instead of leaving them looking half-done.
- [ ] Add a line to the profile README's "Building now" if it's a headline project.
