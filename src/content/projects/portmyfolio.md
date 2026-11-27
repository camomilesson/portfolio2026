---
title: "Portmyfolio"
summary: "An AI-assisted portfolio builder that turns a PDF CV and public GitHub READMEs into a website you can edit and publish."
category: "Web application"
technologies: ["PHP", "Laravel", "Blade", "Tailwind CSS", "JavaScript", "PostgreSQL", "Gemini"]
featured: true
order: 1.5
source: "https://github.com/camomilesson/port-my-folio"
accent: "ochre"
visual: "From CV\nto portfolio."
context: "Modern Web Application · Harbour.Space"
image: "/images/portmyfolio/overview.webp"
imageAlt: "Portmyfolio landing page alongside an example portfolio in the Material preset."
imageKind: "screenshot"
screenshots:
  - src: "/images/portmyfolio/overview.webp"
    alt: "Portmyfolio landing page with an Open your workspace button and a Material-style example portfolio."
    title: "A starting point from what you already have"
    caption: "A PDF CV and a few public GitHub repositories supply the material for an editable first draft. The landing page shows an example portfolio."
    width: 1800
    height: 1294
  - src: "/images/portmyfolio/appearance.webp"
    alt: "Private draft with an inline introduction editor and an appearance panel offering Minimal, Material, and Editorial presets and accent colors."
    title: "Make the draft your own"
    caption: "Edit text directly on the page, upload a photo, and choose a preset and accent color. Changes stay private until publication."
    width: 1800
    height: 1271
  - src: "/images/portmyfolio/workspace.webp"
    alt: "Andrei's Portmyfolio workspace listing published portfolios and a draft, with controls to open portfolios and choose a default."
    title: "Keep different portfolios together"
    caption: "The workspace brings drafts and published portfolios into one place, with a default portfolio for the account's public address."
    width: 1800
    height: 1178
draft: false
---

## Making my life difficult

The assignment for my Modern Web Application course at Harbour.Space was to build a simple CRUD app. I decided to make my life difficult by adding AI.

I built Portmyfolio to turn a CV and a few GitHub repositories into a portfolio. Those materials already contain much of what someone needs to introduce themselves and their work. The idea was to generate a useful first draft, then let the person publishing it take control of the result.

## From source material to a first draft

Users sign in with Google, upload a PDF CV, and select up to five public GitHub repositories. An optional target role or audience helps shape the emphasis.

**Gemini** extracts structured facts from the CV and drafts the Home, CV, and project pages. Project evidence comes from GitHub repository metadata and README text; the importer doesn't inspect the source code. The generated text remains editable before publication.

## Watching the draft take shape

Adding AI meant handling work that takes time and can fail partway through. **Laravel queue jobs** validate the inputs, extract CV facts, write individual projects, and assemble the Home and CV pages.

Each stage saves a checkpoint that the private preview can display as soon as it exists. If generation fails, it can resume from completed checkpoints. Processing leases and run versions ensure a late worker cannot overwrite the results of a newer attempt.

That became a substantial part of the project: keeping progress visible and preserving completed work when an external service doesn't return a usable response.

## Editing and choosing a style

Once generation finishes, users can edit text directly on the page, upload a profile photo and project images, and choose among **Minimal, Material, and Editorial** presets with a custom accent color.

The interface uses **Blade, Tailwind CSS, and JavaScript**. Laravel handles authentication through Google OAuth and Socialite, with PostgreSQL storing the application's data. A workspace keeps multiple portfolios together and lets the owner select a published default.

## Publishing a version

I wanted people to keep working on a portfolio after sharing it. Publishing therefore saves a **validated snapshot** of the text, appearance, and file references. Visitors see that version while the owner continues editing a private draft, until they explicitly publish again.

The snapshot also preserves links to the portfolio's images and original CV PDF. Private file storage serves files through the application's access rules, keeping draft changes separate from the published version.

## Project status

Portmyfolio is a course project. The source is available on GitHub; the screenshots show the landing page, editing controls, and portfolio workspace.
