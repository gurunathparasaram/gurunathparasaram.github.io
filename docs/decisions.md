# Decisions and to-dos

Why the site looks the way it does. Newest first within each section. Update this file when a decision changes.

## Contents
- [Content and wording](#content-and-wording)
- [Features](#features)
- [Design](#design)
- [Open to-dos for Guru](#open-to-dos-for-guru)
- [Changelog](#changelog)

## Content and wording
- **Facts match the résumés (2026-12-18).** Contracts are "screened" (not "searchable"); audits grew from about 50 hospitals a year ("dozens a year" on the site) to thousands; EXL says "accuracy for specific query categories from 30% to 90%+" with no rep count; Tiger title is "Data Scientist (AI Engineer)".
- **Name.** The site uses "Guru Parasaram" (2026-12-18), matching the résumés and LinkedIn. The legal name is not shown on the site. Links: linkedin.com/in/guruparasaram, github.com/guruparasaram, guruparasaram.github.io.
- **Travel map.** Real state outlines (us-atlas, Albers USA projection with Alaska and Hawaii inset), inline SVG with no map library. Each state is a focusable button: hover, tap or Tab shows its name and visit details; a second tap or Escape hides it. Coordinates rounded to whole pixels to keep the page light (about 25 KB gzipped). A tile grid was tried first but replaced with real outlines at Guru's request.
- **Experience, not CV.** The work-history page is "Experience" at `/experience/`; `/cv/` and `/resume/` redirect. The PDF is `assets/guru-parasaram.pdf`. No job-seeking language anywhere.
- **Credit for the payment-integrity result.** It came from a multi-team program. Guru led technical development of its AI core (agentic contract extraction) and worked with business and legal leads. Wording: "Led the AI core of a payment-integrity program that identified millions of dollars in overpayments." Never imply he alone found or saved the money. This matches his LinkedIn.
- **General figures, in words.** "millions of dollars", "tens of thousands of contracts", "thousands of service reps", "tens of thousands of requests per second". No exact amounts or counts, and no placeholders like `$xx M`.
- **Short experience.** 1-3 sentences per role plus a stack line; the PDF has the full résumé. The Tiger Analytics title is **Data Scientist (AI Engineer)**, matching the résumés.
- **Privacy.** No client names, internal product names, client-related US states, visa or work-authorization status, phone number, or home city. Job locations say "USA" or "India".
- **Voice.** Plain, factual, no inflated adjectives.
- **Data analysis** is a focus area and a skills row (EDA, statistical analysis, SQL, PySpark, pandas, NumPy, Matplotlib).
- **Removed:** the Llama-3-70B training project, the Telugu panel on Home (Telugu stays under Life), city references, the RSS feed, the sample blog post (its how-to moved to the docs), and career or education items in News.

## Features
- **News** = blog posts (automatic) + manual items in `_data/news.yml` (LinkedIn posts, talks). LinkedIn cannot be pulled automatically.
- **X feed** for `@guru__nath`: X's live timeline (often empty for logged-out visitors) plus hand-picked posts in `_data/x_posts.yml`, which always show. A paid X API integration was considered and not set up.
- **Reading** has three shelves: Fiction (Dan Brown; *The Secret of Secrets* in progress), Non-fiction (*Atomic Habits*), and Technical articles and blogs (Jay Alammar, colah's blog).
- **Travel** lists all 50 US states with a `visited` flag (Utah so far), plus optional places on a world map.
- **Plain and game modes stay in sync** through `_data/levels.yml`; game mode only changes navigation and styling.

## Design
- **Phones (≤720px): header is not sticky.** With both the header and the game HUD sticky at the top, the HUD slid under the header and its buttons could not be reached. Now only the HUD sticks in game mode, and plain mode gets the full screen for content. Links that stand alone have a tap area of about 40px.
- Redesigned in Nov 2026, replacing a Minimal Mistakes fork that still carried a previous owner's papers, CV files and travel list (all removed).
- Plain mode: warm paper palette, Fraunces headings, system body font. Game mode: meadow (light) or night-sky (dark) palette, Press Start 2P for labels, chunky borders, quest map, HUD, toast.
- Inspirations, not copied: text-first AI researcher sites; recruiter-friendly impact up front; game-style portfolios that keep a professional default and an easy exit.

## Open to-dos for Guru
- [ ] Replace the placeholder `assets/guru-parasaram.pdf` with the Overleaf export.
- [ ] Mark visited states in `_data/travel.yml`.
- [ ] Add posts to `_data/x_posts.yml`; check the live X timeline in a normal and a private browser window.
- [ ] Add LinkedIn posts or talks to `_data/news.yml` as they happen.
- [ ] Check the Telugu phrases and add notes in `_data/telugu.yml`.
- [ ] Confirm the Google Scholar link in `_data/profile.yml` is your profile, and that Matplotlib belongs in the skills.
- [ ] Click through a few Reading article links once to confirm they open.
- [ ] Decide what to do with `LICENSE` (still the old theme's MIT license).
- [ ] Optional: link the X profile from the Home buttons and footer.

## Changelog
- **2026-12-18** · Facts aligned with the résumés; travel map (real outlines, hover/tap); certifications.
- **2026-12-18** · Phone layout decision added (non-sticky header, tap areas).
- **2026-12-18** · Name decision added (Guru Parasaram); PDF path is now `assets/guru-parasaram.pdf`.
- **2026-11-02** · First version, collected from the redesign and follow-up sessions (PRs #1-#6).
