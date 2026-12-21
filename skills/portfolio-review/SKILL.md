---
name: portfolio-review
description: Principles for building or reviewing a designer / design engineer portfolio and its case studies so they survive a hiring manager's scan. Use when creating, redesigning, refining or auditing a portfolio site, a case study page, portfolio copy, or interview stories, especially when AI is used to generate the first draft.
---

# Portfolio Review

Principles distilled from hiring-manager portfolio reviews, a talent-acquisition 1:1 call, interview-rejection analysis and analytics of a live portfolio. Hiring managers and talent acquisition see a lot of portfolios, scan first, and read properly only when something earns it. Build so the scan counts.

> The portfolio is a **trailer**, not the full work. Nobody reads the case study in full: they watch the trailer, and the interview is where the case study gets explained.

## 1. Avoid generic, template-looking output

AI-built is fine. Shipping the raw output is not. If a hiring manager can spot the template, every other one can too.
- Treat AI output as a first draft. Always do a refinement pass.
- Remove the AI tells: stock hero lines, symmetrical three-card grids, gradient blobs, empty superlatives ("passionate", "crafting seamless experiences"), identical section rhythm, emoji bullets, invented metrics.
- Replace generic copy with specific first-person facts: real product, real constraint, real numbers, real decisions.
- Give the site at least one distinctive choice (type, layout, voice, interaction) that comes from the person, not the template.
- **The uniform case-study card is the biggest AI tell.** Everybody uses the same card pattern, and everybody generates it with AI. Identical cards act as a curtain between the work and the viewer.

## 2. Make case studies easy to find
- The best case study is the first thing after the hero. Do not make the reader scroll past testimonials, "What I do", or writing to reach work.
- Use a plain section label: "Work" or "Case studies". Not "Recent work", "Selected works", "Things I'm proud of".
- Keep "Work" and "CV" in the main nav and a CV download button in the hero.
- Never bury the strongest case study behind a carousel, filter, password or login.
- Order cases by relevance to the target role (see section 7), at most 5 on the home page.

## 3. One clear story per case study
Tie these together into one story:
1. **Business opportunity**: the metrics to move (existing or aspirational).
2. **Investigation**: the research that found user problems which, if solved, could move those metrics.
3. **Design decisions**: what was decided, within the real constraints of the team (time, tech, org, data).
4. **Impact / Outcomes**: a dedicated section with results, learnings and next decision.

Each step references the previous one: metric → problem → decision → result. If a decision does not trace back to a problem, or a problem to a metric, fix the link or cut it.
- State **your own contribution in first person** ("I decided…"), then what the team did. "I got involved in all the work process" says nothing.
- Use **one version of every number** and use it identically everywhere (home, case, CV, interviews). Different numbers for the same project destroy credibility, even if the result is good.
- Attribute figures to their source ("reported by X", sample size) and never invent a number. Mark unknowns as `TODO` for the user.

## 4. Make the story scannable
A reader should get the story from headings and the first lines of each section.
- Headings are statements, not labels: "Checkout drop-off was driven by shipping surprises", not "Research".
- The first 1–3 lines of every section say what I did, why, and what came out of it (learned or decided).
- Put role, team, timeline and the key metric in a summary block at the top, and repeat the result in detail under "Impact".
- Short paragraphs, sparing bold, details below the section's first lines.
- **Visual blocks beat text blocks.** In analytics of a live portfolio, visual problem blocks held attention about 13 s median; text blocks ("In 60 seconds", context, role) held about 1 s. Lead with images, motion and diagrams, and keep text short.

## 5. Show craft, not description
- The first screen must prove craft: role + one-line positioning + a real piece of work (animated screens or short video) without scrolling far.
- Show the work itself: real product screens, animated screens, short silent loops (6–20 s), or a 10–20 s reel. Not only layered illustrations or static covers.
- Cover images of each case: real screens in motion, not an illustration layer. Illustrations are a fallback.
- Break the uniformity: one featured case at full width, the rest in varied sizes; one line under the title with role and key figure instead of a two-column Role/Result block.
- Motion rules: muted, loop, `playsInline`, poster image, start only when visible, respect `prefers-reduced-motion` and `saveData`, poster + Play button on small screens, provide pause for loops over 5 s.
- Be ready to answer: "What is the most creative, UI-crafty project you've done that you're proud of?" The portfolio must answer it in seconds.
- Impact numbers and testimonials work; keep them, but next to the work, not instead of it.
- A visual language that is playful (mascots, sounds, tilt effects) competes with the work. Move it to a secondary page or lab.

## 6. Write a positioning hypothesis
A written one-line hypothesis, shown in the hero and repeated in About: "Design engineer who …" or "Senior product designer who prototypes in code".
- A headline that names the role is not enough; it must express a hypothesis about the kind of role being targeted.
- Talent acquisition and hiring managers look for **competency signals**, including ones not listed in the job post ("read between the lines": sector, problem, organization stage).
- The CV and the portfolio must tell the same story of seniority and skill set. Check dates and claims for consistency (e.g. "2022–present" vs. an end date on the CV).

## 7. Position "working backwards" (Amazon method)
1. Pick **3 target companies and roles**. Ask the user; never assume.
2. Study each one's design language: typography, density, color, UI patterns, motion, tone, how they show product, how they talk about craft.
3. Check whether the directions are too different from each other.
4. Look at the user's past work and find the pattern that connects them.
5. Shape the portfolio so the viewer sees a team member already: use the target companies' design language (e.g. Linear: calm, dense, "structure felt not seen"; Vercel: Geist, neutral palette, one grid, real product as imagery, restraint, no decorative gradients or glass effects).
6. Select and order case studies by the signals the target roles want.

### For design engineer roles
- Show hands-on proof: working prototypes, live demos, public PRs, tests, performance, real stack.
- Add a **"Built" strip** to cases you built: what was built, stack, which part is yours, link to a demo or PR. Example: "Built: Next.js and React interface, server-side rules, analytics events. I wrote the code with coding agents and reviewed every change."
- Do not strip technical detail to "product language"; for this role, technical depth is the signal.
- A lab / playground section is proof of craft. Put it in the nav and link it from the home page.
- About gets a "What I build" block with 3 shipped things, stack and links.
- Check that "design engineer" listings are software/product roles and not industrial design.

## 8. Protect confidentiality and legal risk
- Do not expose an employer's confidential material or brand when there is any legal sensitivity. Rework the case as a different company (new UI, colors, system; same process and outcomes), keep it out of the public site (even behind a password), and share it as a PDF with known recipients.
- Check with the user (and their lawyer where relevant) before publishing anything derived from employer work.
- Anonymous prototype cases: caption that it is a prototype and the data is fictional, without naming the client.
- Gated or private cases cannot carry the craft: very few visitors unlock them. The craft must be in the public pages, and private cases only confirm it within ~20 s.

## 9. Use data, not taste
Instrument the portfolio and decide with data (e.g. PostHog), in a way that respects privacy.
- Measure entry pages, scroll depth, time on home, share of sessions reaching a case, case section read time, CV downloads, contact clicks, rage/dead clicks.
- Add events for what is new: tile visibility per case (`home_tile_view` with slug), media play (`media_play` with surface), lab clicks.
- Lessons from real data: about 68% of sessions enter through the home; more than half see no second page; the median time on home is about 13 s; most clicks happen below the first screen. Whatever is not in the first screen is almost not seen.
- About pages are often the most-read page and the source of most CV downloads. Make About carry the same positioning.
- Small samples give direction, not proof. Record "before / after" for each change.

## 10. Interview stories (the portfolio feeds the interview)
Patterns from interview-rejection analysis, applicable when preparing answers or case copy:
- **Headline first, 60–90 s max per answer.** Intro in 3 sentences, then stop. End with "Happy to go deeper on any part".
- **STAR** (situation, task, action, result) in 4–5 sentences, then pause.
- Say what the user did (first person) before what the team did.
- One anchor story, one version of every number.
- Show **craft with a concrete detail** (a specific interface or interaction decision, an observation about the company's product), not tool names or process lists.
- For weaknesses, name **one** bounded weakness and what is being done about it. Do not present "data" or "dev communication" as plain gaps.
- Say what you want to do, not what you want to avoid. Do not open with a layoff story.
- For senior/principal roles, include one real example of mentoring, design reviews or leading a workstream.
- Bring evidence for claims about quality, performance, design system and code alignment ("what's the proof?").

## Workflow when building

0. **Ask for targets and positioning**: 3 target companies and roles, and the one-line hypothesis (sections 6 and 7). Study their design language first.
1. **Gather facts**: per project, the metric, the problem, constraints, decisions, outcome, own contribution, assets (screens, video). Never invent numbers.
2. **Structure**: hero (positioning + work in motion) → work, right after the hero → proof (testimonials) → lab → what I do → writing (max 3) → About / contact. Use plain labels.
3. **Draft** each case with the template below.
4. **Refine**: AI-tell pass on copy and visuals (section 1). Check for uniform cards.
5. **Scan test**: read only headings and first lines. Does the story (what, why, result) come through? Does the first screen show craft?
6. **Confidentiality check** (section 8) and consistency check against the CV.
7. **Instrument** (section 9), then run the checklist.

## Case study template

```md
# [Project]: [outcome in one line]
Role · Team · Timeline · Key metric (with source)

[Cover: real screens in motion, 10–20 s, with a caption that says what flow it shows]

## The opportunity: [metric to move and why it mattered]
## What we found: [user problem(s) linked to the metric]
## What I decided: [design decisions in first person] and the constraints behind them
## Built (design engineer cases): [what, stack, my part, demo or PR link]
## Impact: [results, learnings, next decision]
```

## Pre-ship checklist

- [ ] No generic AI copy or layout tells remain
- [ ] No uniform card wall; real work (screens, animation, video) is visible
- [ ] Homepage shows craft on the first screen and has a written positioning hypothesis
- [ ] Work comes right after the hero, labelled plainly ("Work" / "Case studies")
- [ ] 3 target companies/roles chosen; language and case selection follow them
- [ ] Each case links metric → problem → decision → impact, with own contribution in first person
- [ ] Dedicated "Impact" or "Outcomes" section exists
- [ ] Headings alone tell the story; first lines say what, why, result
- [ ] One version of every number, with source; nothing fabricated
- [ ] Design engineer: "Built" strip, live demo or PR, lab in nav, "What I build" in About
- [ ] CV and portfolio consistent (dates, titles, figures)
- [ ] No employer brand or confidential material exposed
- [ ] Motion respects reduced-motion and data saver; poster fallbacks exist
- [ ] Analytics events in place to compare before / after
