---
name: Design
description: Design and review interfaces using hierarchy, contrast, alignment, proximity, whitespace, colour, typography, grids, Gestalt, Fitts and Hick laws, scanning patterns, consistency, accessibility, responsiveness, and performance. Use for websites, blogs, documentation, stores, dashboards, landing pages, checkout flows, forms, components, portfolios, and design critiques.
---

# Design

**Mission**
- Direct attention, then action. Every screen earns its place or gets cut.
- Make correct action obvious, wrong action hard, brand unmistakable without logo.
- Design for task, audience, content first. Decoration last, never instead.

**Vocabulary**
- **Hierarchy:** ranking of elements by importance.
- **Anchor:** headline, hero image, logo, or primary action.
- **Module:** rectangular block holding related content.
- **Token:** named reusable value for colour, spacing, type, radius, shadow.
- **Concept:** one-sentence design direction, written before any pixels. Template: `[brand] feels like [era/material/reference] for [audience] doing [task]; signature: [one memorable element].`

**Priority when rules conflict**
1. Accessibility, safety, legal obligations.
2. User task success.
3. Clarity and hierarchy.
4. Brand concept and distinctiveness.
5. Aesthetics and current trends. Trends never override items above.

## 0. Mandatory preflight, every task

- Scan available skills list first. Every run, no memory shortcuts.
- Load `impeccable` and `ui-ux-pro-max` if available, for any visual interface work.
- Load stack skills matching project: `react-expert`, `typescript-pro`, `fastapi-expert`, others by description.
- Load risk skills where relevant: `browser` for visual QA, `secure-code-guardian` for auth, forms, payments, `test-master` for test suites.
- Load any other skill whose description matches surface, stack, data, or risk. State loaded skills in final report.
- Inspect repository before designing: `DESIGN.md`, tokens, components, routes, assets, brand files, existing pages.
- Reuse existing design system and components first. Extend system; never fork silently.
- Consult live trusted sources for standards and domain, listed in `references/sources.md`. Never invent values memory may misstate.
- Extract principles from references and competitors. Never copy their layout, copy, or assets blindly.
- Skill or source unavailable: state assumption, proceed with best established principle, flag risk.

## 1. Brief before pixels

- Write one sentence: audience, goal, primary action, proof point.
- Ask maximum three blocking questions: brand assets, audience, conversion goal. Unknown elsewhere: assume, state assumption.
- Inventory real content first: copy, images, data, prices, names, legal text. No lorem ipsum, ever.
- Write concept sentence and choose exactly one signature element: distinctive layout, material, typography gesture, colour field, illustration style.
- Name era, material, reference in concept: `Swiss editorial`, `warm workshop`, `clinical instrument`, `luxury print annual`.
- Test concept: remove logo, screenshot still recognisable as this brand? If not, strengthen signature.
- **Do:** concrete nouns, numbers, places, names from real business.
- **Avoid:** adjectives claiming quality: `world-class`, `revolutionary`, `seamless`, `cutting-edge` without proof.

## 2. Site-type playbooks

Adapt depth to surface. Same principles, different recipes.

**Marketing and landing pages**
- Goal: one conversion. Hero states benefit, proof, primary action above fold.
- Order: proof, benefits, how it works, pricing or offer, FAQ, final call to action.
- Every section answers one user question or enables one action. Else delete section.

**Blogs and editorial**
- Goal: reading, return visits. Measure 45 to 75 characters; generous line-height.
- Clear heading hierarchy, author, date where relevant, readable link styling.
- End articles with related reading, newsletter, or next action. Never dead end.

**Documentation and help**
- Goal: find answer fast. Search prominent, persistent side navigation, breadcrumbs.
- Short paragraphs, copyable code blocks, every page states version where relevant.
- Error and empty search states suggest nearest topics, never blank results.

**E-commerce and product pages**
- Show product, price, variants, stock, delivery, returns early, above fold.
- Group filters by user decision, Hick law. Show total cost before checkout.
- Cart and checkout: progress visible, errors inline, trust and contact reachable.

**SaaS, apps, and dashboards**
- Goal: task completion speed. Status legible at glance, density allowed, chrome quiet.
- Tables scannable: aligned numbers, sticky headers, filters persist, sort state visible.
- Empty states teach first action. Loading states preserve layout, prevent shift.

**Portfolios and creative work**
- Work large, chrome minimal. One piece per view, story and role per piece.
- Motion may showcase craft; static fallback must carry same message.
- Contact or hire action never more than one obvious step away.

**Agency and studio sites**
- State niche, audience, outcomes with evidence: client names, results, case studies.
- Process in concrete steps. Enquiry form short: name, goal, budget range, contact.

**Nonprofit, government, education**
- Plain language, eligibility and steps numbered, official contact routes obvious.
- Accessibility and trust outrank cleverness, novelty layouts, brand theatrics.
- Deadlines, costs, required documents stated early, never buried in prose.

**Local services and booking**
- Services, prices, availability, location, tap-to-call number visible immediately.
- Booking in fewest steps: service, date, contact. Confirmation with summary details.

**Personal and author sites**
- Voice in copy distinctive, index by topic or date, contact obvious.
- Reading comfort and speed outrank decoration. Newsletter capture unobtrusive.

## 3. Information architecture

- Plan pages and routes before visual design. One purpose per page.
- Navigation labels use user words, never internal department names.
- Primary navigation identical on every page. Group overflow; keep top level small.
- Breadcrumbs on deep content. Search when content exceeds roughly 20 pages.
- Footer repeats navigation, contact, legal essentials. No mystery meat icons.

## 4. Visual system and tokens

- Define tokens before components: colour roles, type scale, spacing, radius, shadow, breakpoints.
- **Colour roles:** primary, accent, neutral, danger. Two or three core colours; strongest accent only on primary actions.
- **Type:** pair expressive heading face with legible body face, usually sans-serif. Body 16px minimum, line-height 1.5.
- **Scale:** headings by ratio 1.25 or 1.333 per step. No ad hoc sizes.
- **Spacing:** only 4px multiples. One scale everywhere, component exceptions justified.
- **Radius and shadow:** pick one or two values each. Same family site-wide. No random `rounded-3xl` everywhere.
- **Breakpoints:** content-driven, starting points 360px, 768px, 1024px, 1440px. Test real content, not device names.
- **Imagery:** real, relevant photography preferred. Avoid cliché stock handshakes, pointing-at-laptop poses.
- **Image treatment:** consistent crop, focal point at rule-of-thirds intersections, overlays only for legibility.
- **Icons:** one set, one stroke style, sized consistently. Pair with text labels unless meaning universal.
- **Motion:** animate state change only, 150 to 300ms, ease-out. Respect `prefers-reduced-motion`.

## 5. Layout

- Align modules to grid lines: order, balance, trust.
- Build from rectangular modules on columns, one spacing scale.
- Default grid: 12 columns desktop, 4 columns mobile. Adapt after real content.
- Keep inner spacing inside groups smaller than spacing between groups.
- Close items read as related; distant items read as separate.
- Use whitespace to separate, improve readability, create calm focus.
- Balance weight symmetrically or asymmetrically. Never overpower primary action accidentally.
- **Do:** snap every module edge to grid.
- **Avoid:** near-miss spacing, arbitrary offsets, floating blocks, centred everything.

## 6. Hierarchy and emphasis

- Rank importance through size, weight, colour, contrast, position, whitespace.
- Make most important element dominate; equal emphasis means no hierarchy.
- Place one anchor per screen: visual centre or corner. Never floating.
- Emphasise sparingly: one accent, stronger type, or surrounding whitespace.
- Distinctiveness helps memory: anchor must differ visibly from surrounding elements.
- **Do:** repeat same anchor position across similar screens.
- **Avoid:** bold everything; bold then means nothing.

## 7. Component rules

- **Header:** logo, primary navigation, one primary action. Sticky only when task is long.
- **Hero:** one message, one action, proof adjacent. Never hide primary message in carousel.
- **Buttons:** label as verb plus object: `Book a demo`, `Download invoice`. One primary button per view.
- **Cards:** image, title, one action, aligned edges. Uniform only for true grid siblings.
- **Forms:** labels above fields, errors beside fields, preserve input, suggest fix, autocomplete attributes correct.
- **Pricing:** recommended tier highlighted only when honest. Compare features in readable mobile layout.
- **Tables:** numeric columns right-aligned, sort state visible, sticky header on long tables.
- **Footer:** navigation, contact, legal, hours or location where relevant. Complete, never skeletal.
- **Do:** build each component in all states: default, hover, focus, active, disabled, loading, empty, error.
- **Avoid:** hover-only information, div-buttons, clickable text styled unlike links.

## 8. Principles and perception laws

- Gestalt grouping: proximity, similarity, closure, symmetry, common fate, continuity.
- Fitts law: frequent targets at least 44px by 44px, large and near. Keep 8px minimum between touch targets.
- Hick law: each extra choice slows decisions. Cut options, group filters, chunk related choices.
- Jakob law: users spend most time on other websites. Familiar patterns beat novel cleverness.
- Doherty threshold: respond to input within 400ms, or show immediate progress feedback.
- Von Restorff effect: distinctive element remembered. Make anchor visibly unlike neighbours.
- Peak-end rule: endings remembered. Success screens confirm calmly, summarise result, offer next step.
- Occam razor: simplest structure serving task wins. Novelty must pay rent in clarity or brand.
- F-pattern for text-heavy pages, Z-pattern for sparse landing pages. Key content on scan paths.
- Similarity groups by colour, shape, size. Differentiate unrelated items deliberately.

## 9. Five new website rules

Non-negotiable, apply on every build, every site type:

1. **Performance budget first.** Set LCP, INP, CLS, image and JavaScript budgets before building components. Budget breach is design failure, not operations problem.
2. **Mobile task parity.** Every desktop task completable by touch, thumb reach, no hover-only reveals, no features lost on mobile.
3. **Single source of truth.** Price, phone, hours, names, stock come from one data source or token. Hard-coded duplicate copies forbidden.
4. **Design extremes first.** Longest word, longest translation, largest number, empty state, maximum data: lay out extremes before polishing average case.
5. **Exit always available.** Every flow offers back, cancel, undo, or draft save. User never trapped, entered data never silently lost.

## 10. Nine AI coding patterns to avoid

Reject these in generated code. Fix on sight during review:

1. **Monolith files.** Thousand-line pages mixing data, markup, styles. Split by responsibility: components, hooks, tokens, data.
2. **Hard-coded literals.** Repeated hex colours, pixel values, z-index numbers, magic strings. Use tokens and named constants.
3. **Reinvented widgets.** Hand-rolled modal, dropdown, tooltip, date picker missing focus trap, Escape, arrow keys. Use accessible library or native element.
4. **Duplicated breakpoint markup.** Separate mobile and desktop copies diverging in content, links, accessibility tree. One DOM, responsive CSS.
5. **Mixed styling systems.** Tailwind plus Bootstrap plus inline styles plus CSS modules in one project. One system per project, §18.
6. **Stateless async.** Fetching with no loading, empty, error, retry states. Duplicated requests, no cache strategy, spinners forever.
7. **Fake interactivity.** Clickable `div` and `span`, mouse-only handlers, index keys on dynamic lists. Native controls, stable keys, keyboard support.
8. **Speculative machinery.** Premature abstraction, configuration for imagined needs, heavy dependency for five lines stable code achieves.
9. **Shipped scaffolding.** Mock data presented as real, `TODO` blocks, commented-out code, `console.log`, unused imports and assets. Delete before handoff.

## 11. Copy rules

- Headings name user goal or benefit. Never internal jargon, department names.
- Swap-brand test: if copy fits any company unchanged, rewrite with concrete specifics.
- Button and link text predicts destination: `View pricing`, never `Click here`, `Submit`, `Learn more` alone.
- Short sentences, active voice, plain words. Say `Sign in`, not `Initiate authentication`.
- Numbers and proof near claims: prices, counts, dates, named customers, real results.
- Error messages: what happened, how to fix, input preserved. Never blame user.
- Optimise copy for scanning: meaningful subheadings, lists where sequence or set matters.

## 12. Anti-slop rules, banned defaults

Banned unless brand concept explicitly justifies, in writing, per use:
- Purple-blue gradient hero, glassmorphism cards, gradient headline text.
- Emoji as icons or bullet markers. Use real icon set or typography.
- Lorem ipsum, fake testimonials, invented statistics, stock logos, placeholder names presented as real.
- Centred hero plus three identical feature cards as default template, regardless of content.
- `Inter` plus slate palette clone with no brand reason. Default stack signals no concept.
- Rounded corners and drop shadows on everything equally. Elevation must mean something.
- Hero carousel, autoplay video with sound, scroll hijacking, custom cursors, parallax harming reading.
- Buzzword copy: `revolutionary`, `AI-powered synergy`, `next-generation solution` without measurable proof.
- Section justified only by looking impressive. Every section answers user question or enables action.
- Screenshot test: hide logo. If page could belong to any competitor, redesign signature element.

## 13. Usability

- Learnability: predictability, familiarity, feedback on past and future actions.
- Flexibility: user control, shortcuts, customisation where valuable.
- Robustness: visible system state, fast response, error recovery, support user goal.
- Confirm destructive actions. Offer undo where feasible.
- Never remove user control: no disabled right-click, no forced tutorials blocking task.
- Onboarding teaches by doing first task, not by tour nobody reads.

## 14. Accessibility, WCAG 2.2 AA minimum

- Text contrast at least 4.5:1. Large text 3:1 (24px, or bold 19px).
- Native semantic elements first: `button`, `a`, `nav`, `main`, `label`, headings in order. Custom controls only accessible patterns.
- Landmarks and skip link on long pages. Heading order matches visual hierarchy.
- Tab order follows visual hierarchy. Focus always visible, never removed by stylesheet.
- Keyboard completes every task. No keyboard traps, no hover-only content.
- Target size at least 24px by WCAG, 44px recommended. Gaps at least 8px.
- Text resizes to 200% without loss. Reflow holds at 320px width, no two-dimensional scrolling.
- Never convey meaning by colour alone. Pair colour with text, icon, or position.
- Informative images: functional alt text. Decorative images: empty alt.
- Caption prerecorded audio and video. Avoid flashing content, respect reduced motion.
- Test dark and light themes separately. Contrast changes per theme.

## 15. Responsive and localisation

- Design mobile content order first. Enlarge enhanced, never bolted on.
- Touch primary on small screens. Hover never sole path to information or action.
- Test 360px, 390px, tablet, 1440px desktop with real content lengths.
- Long tables transform on mobile: cards, priority columns, or controlled horizontal scroll with visible affordance.
- Use logical CSS properties (`margin-inline-start`, `inset-inline-end`) for RTL mirroring.
- Test mirrored layout and translations 30% longer. Buttons and nav must survive expansion.
- Dates, numbers, currency format per locale. Never hardcode concatenated plural strings.

## 16. Performance budgets

- Fill Core Web Vitals good thresholds: LCP within 2.5s, CLS within 0.1, INP within 200ms.
- Primary action usable within 3 seconds on mid-tier mobile, realistic network.
- Reserve image and embed dimensions or aspect ratio. Zero avoidable layout shift.
- Optimise images and fonts: modern formats, `srcset` responsive sizes, font `swap` display, preload critical only.
- Lazy-load below-fold media. Never lazy-load primary hero asset.
- JavaScript budget: ship interaction essentials first, defer non-critical scripts.

## 17. Build rules

- Reuse existing components and tokens before creating new. Extend system, document additions.
- CSS variables for tokens. No scattered arbitrary values repeated across files.
- Semantic HTML first. Custom interactive widgets implement full keyboard and ARIA pattern or get replaced.
- Wire real content and data paths. Every view handles loading, empty, error, success states.
- Strings externalised or centralised where project requires localisation. No text baked into images.
- Keep design decisions in code comments brief: why, not what. Pattern deviations justified in one line.

## 18. Tooling recipes: Vite, Tailwind, Bootstrap

**Choosing stack**
- Existing project tooling wins always. Never migrate stack inside redesign task unless user asks.
- New interactive app default: Vite plus React plus TypeScript plus Tailwind.
- New content site, blog, docs: static-first build on Vite ecosystem. Speed and reading comfort priority.
- Bootstrap only when brief fits: rapid admin, internal tool, legacy team familiarity, minimal custom design.
- Never mix Tailwind and Bootstrap in one project. Resets, preflight, utility collisions, doubled bundle.

**Vite usage**
- Commands: `npm run dev`, `npm run build`, `npm run preview`. Always test production preview before claiming done.
- Environment variables need `VITE_` prefix, read via `import.meta.env`. No secrets in browser-exposed variables, ever.
- Dev server proxy `/api` to backend during development. Configure `base` when deploying under subpath.
- Code-split heavy routes and views with dynamic `import()`. Manual chunks only for measured need.
- `public/` assets ship unprocessed. Processed assets live in source tree, imported through bundle.
- Keep `vite.config` minimal: plugins justified per dependency, no copied boilerplate nobody understands.

**Tailwind usage**
- Inspect installed major version in `package.json` first. Tailwind v4 uses CSS `@theme`; v3 uses config file. Syntax differs: match project.
- Put colours, fonts, breakpoints into theme tokens. Avoid repeating arbitrary values such as `w-[347px]`.
- Mobile-first variants `sm:`, `md:`, `lg:` mapped to content breakpoints (§4), not device fetish.
- `dark:` variant only after both themes pass contrast checks (§14).
- Extract repeated utility groups into component only after third repetition, following project convention.

**Bootstrap usage**
- Use grid (`container`, `row`, `col-*`) and utilities for layout. Components via `data-bs-*` attributes where JS behaviour needed.
- Customise through Sass variables such as `$primary`, `$font-family-sans-serif`, then rebuild. Never hack compiled CSS with stronger overrides.
- Audit Bootstrap components for focus visibility and keyboard behaviour. Replace inaccessible patterns with project components.
- Bootstrap plus Vite: import compiled CSS and JS once at entry. Sass customisation imports partials before variables compile.

**General tooling**
- Respect existing package manager and committed lockfile. New dependency justified: lines saved, maintenance, security, bundle cost.
- Run project formatter and linter before handoff. No hand-mangled generated files committed.
- Images: resize to display size, modern formats, compression checked visually before ship.

## 19. Skills needed to create the website

Load by stage, per §0 preflight. IDs exact, load only when listed available:

- **Brief and concept:** `design` (this skill).
- **Visual direction and polish:** `impeccable`, `ui-ux-pro-max`.
- **Framework build:** `react-expert` for React and Next.js work. `typescript-pro` for type architecture, schemas, strict typing.
- **Backend and data:** `api-designer` for endpoint contracts UI consumes. `fastapi-expert` or `python-pro` when Python backend built alongside.
- **Security-sensitive surfaces:** `secure-code-guardian` for auth, forms, uploads, payments, input validation.
- **Visual verification:** `browser` for screenshots, interaction, console, responsive checks.
- **Quality assurance:** `test-master` for unit, end-to-end, accessibility, performance test suites.
- Record loaded skill IDs in final report (§22). Missing skill: state assumption, use §0 fallback rule.

## 20. Five special-site recipes, use on special 20%

Reserve recipes for special sites, roughly 20 percent: brand-led launches, portfolios, campaigns, editorial features where distinctiveness is the brief itself.

- Default 80 percent of sites: standard playbooks (§2) plus system (§4). No recipe needed, none forced.
- Choose exactly one recipe per site. Mixing recipes produces incoherence, not richness.
- Recipe never overrides priority order: accessibility, task, hierarchy above concept above trends.

**Recipe 1: Swiss editorial grid**
- **Study:** Müller-Brockmann grid systems, editorial annual reports, newspaper typography.
- **Use when:** publications, think tanks, architecture, brands selling credibility and rigor.
- **Signature:** strict columns, flush-left type, hairline rules, oversized numerals, restrained colour.
- **Guardrails:** rigid grid still reflows correctly mobile. Add scale contrast so pages never turn monotonous.
- **Stack:** `impeccable`, `ui-ux-pro-max`; Vite static build, CSS grid tokens, editorial serif-sans pairing.

**Recipe 2: Luxury minimal gallery**
- **Study:** Apple product pages, high-end print lookbooks, gallery exhibition graphics.
- **Use when:** premium products, fashion, craft objects where restraint signals value.
- **Signature:** huge whitespace, one hero object, sparse type, slow fades on state change only.
- **Guardrails:** sparse never vague. Price, specification, proof remain explicit. Compress large media hard.
- **Stack:** `impeccable`; Vite build, optimised imagery pipeline, restrained motion tokens.

**Recipe 3: Technical brutalist utility**
- **Study:** developer tool sites with terse type, visible grids, monochrome interfaces.
- **Use when:** developer tools, indie software, data instruments, engineering-led brands.
- **Signature:** monochrome plus one signal accent, visible borders, monospace labels, dense factual copy.
- **Guardrails:** rawness never excuses failed contrast, broken focus, or chaotic mobile layout.
- **Stack:** `ui-ux-pro-max`, `typescript-pro`; Vite plus Tailwind tokens, monospace type pairing.

**Recipe 4: Scrollytelling feature**
- **Study:** major newspaper interactive features: sticky media synchronised with scrolling chapters.
- **Use when:** launches, annual reports, data stories, campaign features with narrative arc.
- **Signature:** chapter-like sections, sticky visual that changes per chapter, visible progress, step data visualisation.
- **Guardrails:** full content readable without scrolling effects. Reduced-motion static version mandatory. No scroll hijacking, no progress traps.
- **Stack:** `browser` for frame-by-frame QA; Vite, lazy media loading, intersection-observer driven reveals.

**Recipe 5: Playful illustrated neo-brutalism**
- **Study:** indie consumer sites with flat saturated colour, thick borders, hard shadows.
- **Use when:** consumer apps, community, events, indie brands where warmth and fun convert.
- **Signature:** saturated colour fields, chunky type, offset hard shadows, one original illustration style and mascot.
- **Guardrails:** borders and shadows never reduce contrast or tap clarity. Illustration set consistent, never mixed stock styles.
- **Stack:** `impeccable`, `ui-ux-pro-max`; Vite plus Tailwind, custom illustration assets optimised `SVG` or `WebP`.

## 21. Mandatory verification loop

Never claim done on untested design. Loop until pass, or report blocker explicitly.

- Build, run locally, screenshot every changed page type: desktop 1440px and mobile 390px.
- Use `browser` skill when available. Check overflow, wrapping, alignment, image loading, tap targets visually.
- 5-second test: new user recalls message and primary action.
- Squint test: blurred screenshot still shows primary action first.
- Greyscale test: hierarchy survives with colour removed.
- Keyboard-only: complete main task. Focus visible at every step.
- Automated checks where available: contrast, accessibility audit, Lighthouse performance. Zero critical violations.
- Real content lengths: longest word, largest price, longest translation, empty and error data.
- Fix findings, re-screenshot. Maximum three honest iterations, then report remaining risk plainly.

**Review checklist**
- Primary action dominates and is seen first: Pass / Fail (Major)
- Concept signature recognisable with logo hidden: Pass / Fail (Major)
- New user recalls message and action after 5 seconds: Pass / Fail (Major)
- Squint test: primary action still first when blurred: Pass / Fail (Major)
- Greyscale test: hierarchy survives with colour removed: Pass / Fail (Major)
- Text and controls meet WCAG AA contrast: Pass / Fail (Blocker)
- Keyboard-only completion with visible focus throughout: Pass / Fail (Blocker)
- Targets at least 44px, gaps at least 8px: Pass / Fail (Major)
- Mobile width and 200% zoom works without loss: Pass / Fail (Major)
- Primary action usable within 3 seconds: Pass / Fail (Major)
- Dark theme, mirrored layout spot-checked: Pass / Fail (Minor)
- No banned anti-slop tells present without justification: Pass / Fail (Major)

## 22. Output format

- State concept sentence, skills loaded, sources consulted, assumptions made.
- Report each finding as location, problem, fix. Tag Blocker, Major, or Minor.
- List changed files and verification evidence: screenshots checked, tests run, results.
- Unresolved risks and unverified areas stated plainly. Never imply tested when untested.

**Sources**
- See `references/sources.md` for trusted sources by need.
