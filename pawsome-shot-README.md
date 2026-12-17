# Website Builder Prompt Toolkit

Reusable standards and brief templates for guiding AI website builders toward accurate, usable, distinctive websites.

## What's included

### Guides
- `guides/seo-aeo-standards.txt` — SEO and AEO requirements, keyword worksheet, and builder instructions.
- `guides/ui-ux-standards.txt` — UI/UX principles and design patterns to avoid.

### Templates
- `templates/source-of-truth-template.txt` — approved project facts, policies, and decisions.
- `templates/website-design-brief-template.txt` — site-wide visual and interaction direction.
- `templates/page-by-page-brief-template.txt` — repeatable requirements for each page.

### Project files
- `references/design-inspiration/` — examples for inspiration only. Do not treat these as approved website assets.
- `assets/` — approved assets intended for the site. Organize images in page-specific folders and place reusable images in `assets/images/shared/`.
- `examples/` — completed sample briefs, if useful.

## Recommended workflow

1. Copy the templates into a project-specific folder or repository.
2. Complete the source-of-truth document with verified facts and mark unknowns `TBD`.
3. Complete the design brief and one page-by-page brief for every planned page.
4. Add approved production assets to `assets/`. Keep inspiration material under `references/` and outside the publishable website directory.
5. Point the AI builder to the source of truth, design brief, relevant page briefs, and both standards guides.
6. Ask it to report assumptions, missing information, changed files, and review items before launch.

## Asset guidance

Add a `README.txt` alongside reference images and approved assets to describe each file, intended use, credits or license, and any cropping or editing limits. Use descriptive filenames. Never copy inspiration images into the website unless their use is authorized and explicitly approved.

## Using the toolkit

The standards guides are reusable. Make project-specific copies of the templates so the generic originals stay unchanged. Keep sensitive credentials and private customer data out of this repository.
