# GTM + GA4 60-Day Mastery Course

An interactive, mobile-friendly 60-day self-study course and practice hub for **Google Tag Manager (GTM)** and **Google Analytics 4 (GA4)**.

## What's Inside

- **60 Daily Lessons (1 hour/day)** across 5 phases:
  - Phase 1: Foundation — GTM (Days 1–15)
  - Phase 2: Foundation — GA4 (Days 16–30)
  - Phase 3: Advanced GTM (Days 31–40)
  - Phase 4: Advanced GA4 (Days 41–50)
  - Phase 5: Real Projects & Audits (Days 51–60)
- **Interactive Practice Lab (`#lab`)**:
  - `dataLayer.push()` Builder & Simulated Tag Assistant Timeline
  - GA4 UTM Campaign URL Builder & Default Channel Group Classifier
  - GTM / GA4 RegEx Tester with real-world presets
  - GA4 Event & Parameter Naming / PII Validator
- **Daily Quizzes & 9 Assessments**: 8 weekly assessments + 1 final exam with instant explanations.
- **Built-in 60m Study Timer, Bookmarks, Personal Notes & PDF Export**: Progress, study minutes, bookmarks, and notes persist in `localStorage` and can be exported/restored via code or `.json` backup.
- **Glossary & Curated Resources**: Searchable glossary linking back to each lesson + official docs, YouTube, blogs, and AI tutor prompts.

## Deploy on Render (Static Site)

This repository includes [`render.yaml`](./render.yaml) for zero-config deployment on Render:

1. Push this repository to GitHub.
2. In the [Render Dashboard](https://dashboard.render.com/), click **New +** > **Static Site** (or **Blueprint**).
3. Connect the GitHub repository `GTM_GA4_60Day_Course_Latest`.
4. Confirm settings:
   - **Build Command**: *(leave blank)*
   - **Publish Directory**: `.`
5. Click **Create Static Site**.

## Deploy on GitHub Pages

1. Go to repository **Settings** > **Pages**.
2. Set **Source** to **Deploy from a branch** (`main`, `/ (root)`).
3. Save and open your published URL.
