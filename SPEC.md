# Personal Portfolio: Specification

Status: template, content pending. Last updated: 2026-12-10.

## 1. Purpose and audience

- **Owner:** a fresher. Artificial Intelligence and Data Science graduate with full-stack development experience, now moving into UI/UX design.
- **Goal:** get shortlisted for UI/UX design roles (target role: *to be confirmed*, for example UI/UX designer, product designer, design engineer).
- **Primary audience:** recruiters and hiring managers. They skim first, so the page must work in under two minutes.
- **Secondary audience:** design leads who read the process in depth.
- **Core promise:** the owner understands the problem before designing, and can also build what they design.

## 2. Personal value proposition (to complete)

Template: *I help [audience] get [outcome] by [unique approach].*

The owner's unique approach is expected to combine design thinking with full-stack ability. This is not confirmed until the owner writes the final statement. It appears in the hero and should echo in About.

## 3. Guiding principles (from the owner's notes)

1. **Three to six case studies.** The owner has four, so four case studies.
2. **Quality over quantity.** Show only projects that fit the target role.
3. **Process over polish.** Hiring managers care more about how the solution was reached than the final screens. Every case study shows reasoning, trade-offs and reflection.
4. **Career-switch story.** Show the AI/Data Science and full-stack work (frontend and backend) alongside the design work.
5. **No copied templates.** Original structure, voice and visuals.
6. **Attention to detail.** No typos or grammar errors. No time spent on personal logos.
7. **Show design judgement.** Explain which design principle guided each decision, not only which tool was used.
8. **Respect NDAs.** Recreate or blur confidential material and describe the process instead.
9. **Honest numbers.** Quantify outcomes where possible. Never fabricate.

## 4. Page structure

Order follows the owner's notes: hook, research, design, prototyping, outcomes, then projects and about.

| # | Section | Job |
| --- | --- | --- |
| 1 | Home (hook) | Headline, short intro, personal value proposition, two CTAs, process strip, animated background. |
| 2 | Research / case studies | Four compact case study cards. **Explore more** opens one case study's full process. |
| 3 | Design | Goals, principles, insight-to-decision comparison, information architecture, user flow, design system, before/after decision, rationale. |
| 4 | Prototyping | Tabs: Sketches, Wireframes, Final Designs, Prototypes. Iteration timeline (V1 to V3). |
| 5 | Outcomes and lessons | Final solution, metric cards, before/after bars, user feedback, achievements, challenges, lessons, what to improve. |
| 6 | Featured projects | Four project cards, plus a full-stack block (frontend, backend and data, where design meets code). |
| 7 | About | Intro, interests, skills and tools, education and experience. |
| 8 | Contact | Closing headline, invitation, email, LinkedIn, GitHub, footer. |

### Case study card (short view)

Each of the four cards shows: case study number and name, one-sentence core value, and three columns: **Overview**, **Layout & design**, **Outcomes**, plus an **Explore more** button.

### Full process view

Opened per case study. Sections 2 to 5 above become visible, with a **All case studies** button to return. Design and Prototyping appear in the nav and in the hero strip only while a full case study is open, so no link points at hidden content.

### Core value statement

Each case study states its primary value, skill or unique solution in one concise sentence, with the outcome.

## 5. Visual design

**Direction:** minimal dark, bento-grid layout, subtle futuristic touches. Professional, not neon, not gaming.

| Token | Value |
| --- | --- |
| Background | `#101014` |
| Surface | `#17171E`, raised `#1F1F29` |
| Primary text | `#F5F5F7` |
| Secondary text | `#A1A1AA` |
| Accent | lavender `#A78BFA`, deep violet `#7C5CF0` |
| Warm accent | peach `#FFB38A` |
| Placeholder marker | peach `#FFB38A` (orange text and dashed outlines) |
| Radius | 14px cards, 10px buttons |
| Headings | Space Grotesk |
| Body | Inter |

Rules:

- Violet-to-peach gradient is used selectively: headline emphasis, metric numbers, card hairlines, the logo mark. Never as large washes.
- No neon glow, heavy glassmorphism or decorative clutter. The nav has a light blur only.
- Layouts vary by section (bento, accordion, tabs, timeline, comparison). Avoid repeating one card pattern everywhere.
- Hero background: slow gradient drift, faint grid, orbit rings and small floating particles. All motion stops for users who prefer reduced motion.

## 6. Interactions

- Smooth scrolling and active nav state based on scroll position.
- Scroll-triggered reveal on cards (CSS scroll-driven animation where the browser supports it; content simply shows otherwise).
- Hover lift and border highlight on cards; image zoom on project cards.
- Expandable research insights (accordion, one open at a time).
- Insight-to-design selector (three pairs).
- Before/after toggle for a UI decision.
- Working sample components: switch, input, buttons.
- Prototyping tabs and a three-screen clickable prototype.
- Case study cards with Explore more and All case studies.
- Mobile menu.

## 7. Accessibility and quality bar

- Real buttons and links with visible focus outlines. Tabs, switches, accordions and toggles expose their state to assistive tech.
- Text contrast at least 4.5:1 on its background. Touch targets at least 44px.
- Skip link, descriptive labels on icon-only buttons, descriptive text for placeholder charts.
- Responsive from phone to wide desktop. Desktop is the primary polish target.
- No disabled or placeholder links presented as working. Unfinished links are visibly disabled.
- Proofread all copy before release.

## 8. Content checklist (owner to supply)

**Global**

- [ ] Name, role line, city (if wanted)
- [ ] Headline. Draft it, show it to a few people, refine it.
- [ ] Personal value proposition
- [ ] Target role and the audience it speaks to
- [ ] Seven benchmarked portfolios and what was learned from them (private notes, not shown on the page)
- [ ] Photo
- [ ] Email, LinkedIn, GitHub URLs

**Per case study (x4)**

- [ ] Name, role, timeline, team, tools
- [ ] Core value statement (one sentence, with outcome)
- [ ] Problem statement and research objectives
- [ ] Methods and real counts (participants, responses, sessions)
- [ ] Real survey or interview data for the charts
- [ ] Competitor analysis (criteria and products)
- [ ] Three to four insights with evidence, pain point and design implication
- [ ] Reflection: assumption, evidence, what to do differently
- [ ] Design goals and principles; insight-to-decision pairs with reasoning
- [ ] Information architecture and primary user flow
- [ ] Palette, typography, key components
- [ ] Sketches (annotated: problem explored, what it taught), low-fi and hi-fi wireframes, final screens
- [ ] Prototype link or embed
- [ ] Iterations (V1 to V3): what testing showed and what changed
- [ ] Outcomes: real metrics only, before/after, feedback quotes with permission
- [ ] Achievements, challenges, lessons, what to improve
- [ ] NDA check: anything confidential blurred or recreated

**Full-stack work**

- [ ] Frontend project(s) and tech
- [ ] Backend and data project(s) and tech
- [ ] One example where engineering knowledge improved a design (or the reverse)

**About**

- [ ] Short intro, interests and expertise
- [ ] Skills and tools (only ones the owner can stand behind)
- [ ] Education and experience

## 9. Out of scope (for now)

- Blog, CMS, login or admin area
- A contact form with a backend (needs hosting and a mail service; add only if wanted)
- Analytics or tracking
- Multiple languages

## 10. Delivery plan

1. **Template (done):** design finished in the design editor and exported as `Personal Portfolio.html`.
2. **Content pass:** owner supplies the checklist above; placeholders are replaced.
3. **Review:** owner checks copy, order and tone. Test in a real browser on desktop and phone.
4. **Conversion:** convert to a normal project (plain HTML/CSS/JS or React, to be decided), with the content in one editable file.
5. **Verify before release:** click-test every control, check responsive layouts, run an accessibility check, proofread, then deploy.

Open decisions: target role, hosting (for example GitHub Pages, Netlify or Vercel), plain HTML versus React, custom domain.

## 11. Acceptance criteria

- A recruiter can understand who the owner is, what role they want and the strongest project within 60 seconds.
- All four case studies follow the same order: overview, research, design, prototyping, outcomes.
- No placeholder text, fabricated metric or dead link remains at release.
- Every interactive element works with mouse, touch and keyboard.
- The page has no layout break from 360px to 1920px wide.
