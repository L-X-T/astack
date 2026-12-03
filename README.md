# astack

The agent skills I use every day for Angular and agentic engineering, cleaned up so anyone can use them. They work in Claude Code, Codex and OpenCode. Some use the threads of [T3 Code](https://github.com/pingdotgg/t3code) when they are available and fall back to a single session when they are not.

astack is inspired by [pstack](https://github.com/cursor/plugins/tree/main/pstack) by poteto and [tstack](https://github.com/t3dotgg/tstack) by Theo. It is the skill set of my [Guide to Agentic Engineering](https://agentic-software.io/agentic#agent-instructions-and-workflows) and of the [ng-agentic](https://github.com/L-X-T/ng-agentic) workshop.

Each skill folder contains a `SKILL.md` plus optional `references/`, `scripts/` or `assets/` support files that are loaded just in time. The 35 skills fall into two groups: 24 **custom skills** I wrote myself, and 11 **third-party skills** copied or adapted from public sources.

## Workflow skills

Three skills are procedures rather than knowledge. Together they take work from an issue to a merged pull request.

| Skill                                              | Say                    | What it does                                                                                                                                                                                                                                                                               |
| -------------------------------------------------- | ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`issue-to-pr`](skills/issue-to-pr/SKILL.md)       | an issue number or URL | Takes issue numbers to published pull requests: a coordinator thread starts one thread per issue, which reads the issue, reproduces the bug or clarifies the feature, implements in its own worktree, verifies, commits and opens a draft – and asks before marking it ready.              |
| [`review-council`](skills/review-council/SKILL.md) | "council"              | Has three models – Claude Fable 5.2, Gemini 4 Neon and GPT-6.2 Sol – review and score the same diff in parallel before the first push. The coordinator convenes it, never the thread that wrote the change; the findings are verified against the code, and you decide finding by finding. |
| [`pr-babysitter`](skills/pr-babysitter/SKILL.md)   | "babysit"              | Watches your published pull requests from one standing thread until they are merged: it rebases on a conflict, prepares fixes for failed checks and drafts the replies to reviewer comments.                                                                                               |

Some skills call others. Install the ones they need too:

- `issue-to-pr` uses `review-council`, `pr-babysitter`, `create-e2e-tests` and `diagnosing-bugs`, and falls back to `code-review` without a council.
- `review-council` uses the reviewer template of `code-review`.
- `test-driven-development` uses `ng-testing` and `create-e2e-tests`.
- `ng-refactor` uses `ng-migrate`.
- `diagnosing-bugs` uses `ng-review-architecture`, `grill-me` and `handover`.

## Pick by activity

Start with `create-a-skill` and one task skill. Install `code-review` when reviewing a diff; use `grill-me` or `brainstorming` only when design uncertainty justifies it. The rest is there when you need it – installing every skill is not a prerequisite.

| Activity            | First choice                                                              | Boundary                                                     |
| ------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Start an app        | ng-app-generator                                                          | New apps only; ng-refactor and ng-migrate own existing apps  |
| Build               | implement-plan for approved plans; ng-forms or ng-data-access for a slice | Discover dependencies before generating                      |
| Diagnose            | diagnosing-bugs                                                           | Reproduce before changing production code                    |
| Verify              | ng-verify-feature; code-review; ng-testing; create-e2e-tests              | Review claims; don't confuse unit and browser runners        |
| Deliver             | issue-to-pr; review-council; pr-babysitter                                | One issue per branch; a person approves and merges           |
| Modernize           | ng-migrate for schematics; ng-refactor for the overall process            | ng-refactor delegates migrations; it does not duplicate them |
| Coordinate          | handover; grill-me or grill-with-style; brainstorming                     | Decisions, planning and transfer have different outputs      |
| Inspect a specialty | ng-accessibility, ng-security, ng-performance                             | Load the lens that the task actually needs                   |

## Custom skills

Written by me; each row links to the skill's `SKILL.md`.

| Skill                                                              | What it does                                                                                                                                                                                                                                                                     |
| ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [create-a-skill](skills/create-a-skill/SKILL.md)                   | **Meta-skill** for authoring, editing, pruning, and reviewing agent skills – invocation model, information hierarchy, completion criteria. Combines and extends Matt Pocock's and Minko Gechev's skill-authoring guidance.                                                       |
| [create-e2e-tests](skills/create-e2e-tests/SKILL.md)               | Writes **one behaviour-level e2e spec** for an _Angular_ component on the installed platform (Playwright or Cypress), with a bounded run-and-fix loop.                                                                                                                           |
| [git-stack-rewrite](skills/git-stack-rewrite/SKILL.md)             | Folds staged changes or a commit into an older commit and **rebases every dependent branch stack**, with backup refs and a verification pass.                                                                                                                                    |
| [grill-with-style](skills/grill-with-style/SKILL.md)               | Grilling session that stress-tests a plan against **the code's actual domain model and the project style guides**, sharpening terminology as it goes.                                                                                                                            |
| [handover](skills/handover/SKILL.md)                               | Compacts the conversation into a **handover document** pointing the next agent at existing artifacts, skills, and style guides.                                                                                                                                                  |
| [issue-to-pr](skills/issue-to-pr/SKILL.md)                         | Delivers GitHub issues as **published pull requests** – a coordinator thread starts one thread per issue and convenes the council; the issue thread reproduces or clarifies, implements in a worktree, verifies, opens a draft, then asks one closing question to mark it ready. |
| [ng-accessibility](skills/ng-accessibility/SKILL.md)               | Makes _Angular_ apps accessible – semantic HTML, keyboard/focus, ARIA bindings, CDK a11y – **verified against WCAG 2.x AA with automated AXE checks**.                                                                                                                           |
| [ng-app-generator](skills/ng-app-generator/SKILL.md)               | Creates a **new Angular app** from a bundled template – instructions, tooling and skills plus one of three design systems – green before the first screen is built.                                                                                                              |
| [ng-data-access](skills/ng-data-access/SKILL.md)                   | Builds the typed server-communication layer for _Angular_ v22+ – **httpResource/resource/rxResource over HttpClient** – with functional interceptors, loading/error/reload state, and SSR-safe transfer caching.                                                                 |
| [ng-forms](skills/ng-forms/SKILL.md)                               | Builds **type-safe Signal Forms** (_Angular_ v22+) – model/schema, validation, dynamic fields – through a lean router with just-in-time references.                                                                                                                              |
| [ng-migrate](skills/ng-migrate/SKILL.md)                           | Runs `ng update` and official migration schematics **one gauntlet-verified checkpoint at a time**, with a residual-pattern check so nothing is skipped.                                                                                                                          |
| [ng-performance](skills/ng-performance/SKILL.md)                   | Optimizes _Angular_ initial-load and runtime performance – bundles, `@defer`, SSR/hydration, zoneless – **measure-first with a re-measure verify loop**.                                                                                                                         |
| [ng-prototype](skills/ng-prototype/SKILL.md)                       | Builds a **clearly-marked throwaway** _Angular_ prototype – terminal logic app or toggleable UI variations – to answer a design question, then absorb or delete it.                                                                                                              |
| [ng-refactor](skills/ng-refactor/SKILL.md)                         | Refactors a dusty _Angular_ component into a clean, signal-based one via a **7-step, gauntlet-verified blueprint** with a human checkpoint every step.                                                                                                                           |
| [ng-review-architecture](skills/ng-review-architecture/SKILL.md)   | Reviews _Angular_ architecture through **two composed lenses – DDD boundaries and module depth** – then drills into findings via a grilling loop.                                                                                                                                |
| [ng-review-style-guide](skills/ng-review-style-guide/SKILL.md)     | Sweeps the **whole codebase against every project style guide** (auto-selected by file type), reports severity-ranked drift, then fixes on approval.                                                                                                                             |
| [ng-security](skills/ng-security/SKILL.md)                         | Hardens _Angular_ apps – sanitization/XSS, **nonce-based CSP and Trusted Types**, HttpClient XSRF, SSR allowed hosts, and dependency hygiene.                                                                                                                                    |
| [ng-signal-store](skills/ng-signal-store/SKILL.md)                 | Manages genuinely shared state with NgRx SignalStore – entities, `rxMethod`, store testing – **gated behind a local-signals-first decision tree** so a store is added only when state is truly multi-consumer.                                                                   |
| [ng-styling](skills/ng-styling/SKILL.md)                           | Audits _Angular_ styling – bindings, encapsulation, SCSS architecture, tokens, **framework-class leakage** – against three sources, fixing in verified batches.                                                                                                                  |
| [ng-testing](skills/ng-testing/SKILL.md)                           | Writes **Vitest unit and component tests** for _Angular_ – TestBed on zoneless, signal assertions, HTTP mocking, CDK harnesses – with a red→green verify loop.                                                                                                                   |
| [pr-babysitter](skills/pr-babysitter/SKILL.md)                     | Babysits published pull requests from **one standing babysitter thread** (one pass per request without threads) – rebases only on conflict, chases failed checks, drafts reviewer replies for approval, cleans up after the merge.                                               |
| [review-council](skills/review-council/SKILL.md)                   | Gate before a branch's first push: **Claude Fable 5.2, Gemini 4 Neon and GPT-6.2 Sol** score the same diff, findings are verified, the user decides each one, and a ledger records it.                                                                                           |
| [update-skills](skills/update-skills/SKILL.md)                     | Checks vendored skills for upstream changes and applies requested updates while preserving local adaptations, recording reviewed revisions, and verifying snapshot digests.                                                                                                      |
| [update-skills-directory](skills/update-skills-directory/SKILL.md) | Audits a project's skills folder so every skill has **valid frontmatter, lean structure, and a one-to-one index link** – reports gaps, fixes on approval.                                                                                                                        |

## Third-party skills

Copied or adapted from public sources; the origin column records where each skill came from. Each keeps its upstream license: the license file travels along as `references/LICENSE.txt` in the skill folder, and `angular-developer` declares MIT in its frontmatter as upstream does.

| Skill                                                              | What it does                                                                                                                                                            | Origin                                                                                               |
| ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| [angular-developer](skills/angular-developer/SKILL.md)             | The _Angular_ team's **official developer skill** – generates code and architectural guidance across signals, forms, DI, routing, SSR, testing, and CLI/MCP tooling.    | [`angular/skills`](https://github.com/angular/skills)                                                |
| [brainstorming](skills/brainstorming/SKILL.md)                     | **Design-first workflow**: chooses a feasibility spike, a short design, or a full specification according to the request.                                               | [`obra/superpowers`](https://github.com/obra/superpowers)                                            |
| [code-review](skills/code-review/SKILL.md)                         | Reviews current, staged, last-commit, or merge/PR work in **two passes – requirements, then style-guide and _Angular_ v22+ conformance** – via a reviewer subagent.     | [`obra/superpowers`](https://github.com/obra/superpowers) (adapted)                                  |
| [diagnosing-bugs](skills/diagnosing-bugs/SKILL.md)                 | Six-phase bug hunt that **builds a red-capable feedback loop before hypothesising** – vitest/Playwright/`curl`/`git bisect` – then fixes behind a regression test.      | [`mattpocock/skills`](https://github.com/mattpocock/skills) (adapted)                                |
| [frontend-design](skills/frontend-design/SKILL.md)                 | Anthropic's visual design guidance for distinctive UI – aesthetic direction, typography, layout, motion, and interface copy.                                            | [`anthropics/skills`](https://github.com/anthropics/skills/tree/main/skills/frontend-design)         |
| [grill-me](skills/grill-me/SKILL.md)                               | Interrogates a plan **one question at a time** – recommending an answer for each – until shared understanding; no building until you confirm.                           | [`mattpocock/skills`](https://github.com/mattpocock/skills)                                          |
| [implement-plan](skills/implement-plan/SKILL.md)                   | Executes an approved plan in small working slices, verifies each slice, and reconciles the final result with the acceptance criteria.                                   | [`obra/superpowers`](https://github.com/obra/superpowers) (adapted from `executing-plans`)           |
| [ng-verify-feature](skills/ng-verify-feature/SKILL.md)             | Verifies a running Angular feature against acceptance criteria in Chrome, reporting coverage and reproduction evidence.                                                 | [`vercel-labs/agent-browser`](https://github.com/vercel-labs/agent-browser) (adapted from `dogfood`) |
| [spartan](skills/spartan/SKILL.md)                                 | Adds, composes, styles, and debugs spartan/ui components across **Brain (headless) and Helm (styled)** via the `@spartan-ng/cli` generators and MCP tools.              | [`spartan-ng/spartan`](https://github.com/spartan-ng/spartan)                                        |
| [test-driven-development](skills/test-driven-development/SKILL.md) | Enforces **red-green-refactor discipline** – no production code without a failing test you watched fail – delegating test mechanics to ng-testing and create-e2e-tests. | [`obra/superpowers`](https://github.com/obra/superpowers) (adapted)                                  |
| [unslop](skills/unslop/SKILL.md)                                   | Edits prose to **cut AI-writing tells**, mannered language, and over-compression while preserving meaning and improving clarity.                                        | [`cursor/plugins`](https://github.com/cursor/plugins) (adapted)                                      |

`angular-developer` and `test-driven-development` are here as optional examples, even though I no longer use them in my daily workflow: frontier models carry the `angular-developer` knowledge built in, and I prefer writing e2e tests alongside the implementation over strict red-green-refactor.

### Local adaptations

Every vendored copy is normalized to my conventions: support docs move into `references/`, the description is rewritten to state _what it does + when to use it_ (that text triggers skill selection), commands use pnpm (`pnpm add`, `pnpm exec`, `pnpm dlx`), prose uses the spaced en dash, and any upstream auto-commit step becomes "surface the diff – the user commits". Normalization is not an adaptation. The table records each vendored skill's status; the bullets below hold the behavioural details.

| Skill                   | Status                           | What differs from upstream                                                                                                                            |
| ----------------------- | -------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| angular-developer       | normalized + content corrections | `signal-forms.md` on the stable v22 API; `tailwind-css.md` gated on detection; e2e setup deferred to create-e2e-tests whenever a runner is configured |
| brainstorming           | adapted + privacy hardening      | visual-companion scripts bind `127.0.0.1`, per-session key, branding image opt-in                                                                     |
| code-review             | adapted                          | see bullet                                                                                                                                            |
| diagnosing-bugs         | adapted                          | see bullet                                                                                                                                            |
| frontend-design         | normalized only                  | upstream design workflow retained; trigger wording, typography, formatting, and license path normalized                                               |
| grill-me                | adapted (instructions inlined)   | retains one-question-at-a-time interviews; upstream now delegates to round-based `grilling`                                                           |
| implement-plan          | adapted from `executing-plans`   | see bullet                                                                                                                                            |
| ng-verify-feature       | adapted from `dogfood`           | see bullet                                                                                                                                            |
| spartan                 | normalized only                  | exact copy apart from layout and pnpm commands (`pnpm exec nx g`, `pnpm add`); `user-invocable: false` upstream, so it triggers implicitly            |
| test-driven-development | adapted                          | see bullet                                                                                                                                            |
| unslop                  | adapted                          | see bullet                                                                                                                                            |

- **brainstorming** – adopts spike, bounded, and architectural paths while retaining the narrow design-first trigger, existing session authorization, local planning fallback, and hardened visual-companion scripts. Small, already-specified tasks do not trigger brainstorming.
- **code-review** – renamed from `requesting-code-review`: four review scopes (current / staged / last-commit / merge-PR), a no-subagent fallback, and a second pass against the project style guides and _Angular_ v22+ baseline. Reviews report findings first; edits require authorization. The skill stays with one reviewer; the three reviewers on different models belong to `review-council`, which reuses the reviewer template.
- **diagnosing-bugs** – feedback loops named for this stack (vitest, Playwright, `curl`, `git bisect run`); upstream's `CONTEXT.md` and handoff commands repointed to an `ADR.md` (when present) and the `ng-review-architecture` / `grill-me` / `handover` skills.
- **implement-plan** – adapted from `executing-plans`: working slices and project-owned checks; required Superpowers sibling skills, automatic Git operations, and unconditional subagent routing are replaced with the existing project workflow.
- **ng-verify-feature** – adapted from `dogfood`: feature acceptance coverage, existing Chrome tools, and evidence proportional to the finding. No agent-browser dependency, issue quota, mandatory video, automatic server/browser startup, or authentication-state export.
- **test-driven-development** – pnpm/vitest commands; test-writing mechanics delegated to [ng-testing](skills/ng-testing/SKILL.md) and [create-e2e-tests](skills/create-e2e-tests/SKILL.md) so discipline and how-to stay separate.
- **unslop** – keeps the spaced en dash ( – ), leaves heading case to the project's Markdown guide, and keeps intentional emojis. Em dashes remain banned.

### Scanning skills for vulnerabilities

Skills are executable instructions, so a third-party skill is as risky as any dependency you pull in – including this repository. [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) is an open-source security scanner built for exactly this: point it at a skill and it flags vulnerabilities, malicious patterns, and security risks before you install it. See the [scanning guide](https://docs.nvidia.com/skills/scanning-agent-skills) for the workflow.

## Install

```bash
git clone https://github.com/L-X-T/astack
cp -R astack/skills/* ~/.claude/skills/        # Claude Code, for every project
cp -R astack/skills/* ~/.codex/skills/         # Codex, for every project
cp -R astack/skills/* <project>/.agents/skills/ # one project, every harness that reads .agents/skills
```

Copy only the skills you want; see [Pick by activity](#pick-by-activity).

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`) for `issue-to-pr`, `review-council` and `pr-babysitter`.
- [pnpm](https://pnpm.io) and Node.js for the Angular skills and for the scripts of `ng-app-generator` and `update-skills`.
- `review-council` needs subagents on other providers' models. T3 Code does this with delegated threads. Otherwise you need a harness that can run those models, or the council falls back to three subagents of the session model and says so.
- **Project instructions.** The skills point to a project's own rules instead of restating them: an `AGENTS.md`, a `CODING_STANDARDS.md` and a style guide per file type. Without them the skills still run, but they have less to check against. [ng-agentic-skills](https://github.com/L-X-T/ng-agentic-skills) is a complete Angular workspace with all three, and `ng-app-generator` creates one for a new app.

## Why skills keep your context clean

Reaching for a task-specific skill instead of loading everything from `AGENTS.md` is one of the most important things you can do for output quality. `AGENTS.md` is always in context, so every piece of general guidance it carries crowds the window with instructions irrelevant to the task at hand. A skill is pulled in only when the task calls for it.

That keeps the working context lean and focused – and a lean, focused context is exactly what gets good results out of an LLM. So prefer a narrow skill for a specific job over piling more general rules into `AGENTS.md`.

## Make them yours

These are starting points. Edit them. Put personal settings, like which models sit on your council, in your `CLAUDE.md` or `AGENTS.md`, so you can update the skills without losing them. To write your own, start with [`create-a-skill`](skills/create-a-skill/SKILL.md).

More background: the [skills blog post](https://agentic-software.io/blog/ae-skills) and the [Guide to Agentic Engineering](https://agentic-software.io/agentic).

## License

[MIT](LICENSE). The third-party skills keep their own licenses, see [Third-party skills](#third-party-skills).
