# fried-skills

Operator-grade [OpenCode](https://opencode.ai/) skills that make AI coding models behave like senior engineers and designers: structured reasoning, proven principles, anti-slop rules, and mandatory verification before anything is called done.

Two deep, general-purpose skills. No code, no dependencies — just battle-tested markdown instructions any model can load.

## Skills

| Skill | What it does | Use it for |
|---|---|---|
| [`design`](skills/design/SKILL.md) | Full website design recipe: skill-loading preflight, design brief and concept, 10 site-type playbooks (marketing, blogs, docs, e-commerce, SaaS, portfolios, agencies, nonprofit/gov, local booking, personal), visual tokens, component rules, perception laws, copy rules, anti-slop bans, WCAG 2.2 accessibility, performance budgets, Vite/Tailwind/Bootstrap tooling, 5 special-site recipes, and a screenshot verification loop. | Building or reviewing any website, landing page, blog, dashboard, store, or UI |
| [`coding`](skills/coding/SKILL.md) | General engineering operating system: problem framing (first principles, inversion, Pareto), trade-off records, KISS/YAGNI/DRY-with-restraint, parse-don't-validate boundaries, make illegal states unrepresentable, idempotency, scientific debugging (reproduce → hypothesise → one change → Five Whys), testing pyramid, security boundaries, observability, measured performance, and 9 AI coding patterns to avoid. | Writing, fixing, refactoring, or reviewing code in any language; architecture decisions; bug hunts |

Both skills share the same discipline: inspect the existing project first, load matching skills, consult trusted sources, make the smallest correct change, then prove it with executed evidence — never claim success from reading code.

## Repository structure

```text
fried-skills/
├── skills/
│   ├── design/
│   │   ├── SKILL.md
│   │   └── references/
│   │       └── sources.md
│   └── coding/
│       ├── SKILL.md
│       └── references/
│           └── sources.md
└── LICENSE
```

Each `SKILL.md` carries frontmatter (`name`, `description`) plus the full recipe. Supporting research lives in `references/sources.md` per skill, loaded on demand.

## Installation

**Option 1 — copy into a project (recommended)**

```bash
git clone <this-repo-url> fried-skills
mkdir -p your-project/.opencode/skills
cp -R fried-skills/skills/design your-project/.opencode/skills/
cp -R fried-skills/skills/coding your-project/.opencode/skills/
```

**Option 2 — copy globally (all projects)**

```bash
cp -R fried-skills/skills/design ~/.config/opencode/skills/
cp -R fried-skills/skills/coding ~/.config/opencode/skills/
```

Windows global path: `%USERPROFILE%\.config\opencode\skills\`.

**Option 3 — register the folder directly** in `opencode.jsonc`:

```jsonc
{
  "skills": ["./fried-skills/skills"]
}
```

OpenCode watches skill folders and reloads on change; run `/reload` if a newly added skill does not appear.

## Usage

Skills auto-invoke when their `description` matches your task. You can also force-load one by mentioning it:

```text
@design Build a landing page for a small accounting studio. Calm, Swiss, credible.
```

```text
@coding Fix this race condition. Reproduce it first, then fix the root cause and prove it with a regression test.
```

Combine them for full builds — design first, then engineering discipline throughout:

```text
@design @coding Build a small e-commerce product page with cart. Vite + React + TypeScript. Screenshot-verify mobile and desktop before calling it done.
```

## What makes these skills different

- **Recipes, not tips.** Sequential sections with mandatory preflight, priority rankings for conflicts, and a verification loop that must pass before handoff.
- **Anti-slop rules.** Banned AI defaults (gradient heroes, emoji icons, fake testimonials, monolith files, hallucinated APIs, shipped mock data) are named explicitly, per skill.
- **Measurable thresholds.** 44px touch targets, 4.5:1 contrast, 3-second primary-action budget, Core Web Vitals limits — opinions replaced by numbers.
- **Real engineering factors.** Trade-off records, reversibility, blast radius, observability, estimates as ranges, and thinking in consequences — from the Laws of Software Engineering and Meziantou's essential rules.
- **Stack-aware.** Works with existing project design systems and tooling; includes Vite, Tailwind (v3/v4), and Bootstrap usage rules, plus routing to companion skills by task stage.

## Sources

Design principles synthesised from trusted sources only, including Lucid Media's golden rules of design, Tilda Education's web design principles, Atelier Studios' principles guide, and Vilnius University design rules — full lists in each skill's `references/sources.md`, alongside WCAG 2.2, GOV.UK and USWDS design systems, Apple HIG, and Material 3.

Coding principles drawn from the Laws of Software Engineering, Meziantou's essential rules of software engineering, and the core design/data rules (KISS, YAGNI, DRY with restraint, parse-don't-validate, idempotency by default).

## Contributing

Improvements welcome. Keep the format: frontmatter with a clear trigger-rich `description`, imperative bullets, one rule per bullet, numbers over adjectives, and sources updated in `references/`. Test that the skill loads (`skill` tool, ID = folder name) before opening a PR.

## License

[MIT](LICENSE)
