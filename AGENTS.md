# Repository Agent Rules

This file governs all AI-driven code generation, modifications, and content updates for this personal website project.

---

## 1. Project Overview

This is a **minimalist personal portfolio website** built with [Hugo](https://gohugo.io/), deployed to GitHub Pages. It showcases research work, publications, talks, teaching, and community engagement for Orlando E. Martínez-Durive.

- **Site**: https://14ndy15.github.io/
- **Theme**: Custom `monospace` theme
- **Build Tool**: Hugo
- **Deployment**: GitHub Pages (from `public/` directory)

---

## 2. Build & Development Commands

- **Install Hugo**: Follow [official installation](https://gohugo.io/installation/)
- **Local development**: `hugo server` (live-reloads at http://localhost:1313/)
- **Build for production**: `hugo` (generates `public/` directory)
- **Clean build**: `rm -rf public && hugo`

---

## 3. Project Structure

```
.
├── archetypes/              # Template files for new content
├── content/                 # Site content (markdown files)
│   ├── _index.md           # Home page
│   ├── projects/           # Research projects
│   ├── talks/              # Conference talks & presentations
│   ├── teaching/           # Teaching & mentorship
│   ├── community/          # Service & community engagement
│   ├── media/              # Interviews, podcasts, appearances
│   ├── pics/               # Photo gallery
│   └── cv/                 # Curriculum vitae
├── themes/monospace/        # Custom site theme
│   ├── layouts/            # HTML templates
│   │   ├── _default/       # Default layouts
│   │   └── shortcodes/     # Custom shortcodes
│   └── static/             # Static assets (CSS, fonts, etc.)
├── static/                 # Static files (images, documents, etc.)
│   └── img/               # Images (profile pic, etc.)
├── hugo.toml               # Hugo configuration
└── README.md               # This file
```

---

## 4. Content Standards

### File Organization

- **Leaf pages** (individual content): Use `index.md` (e.g., `content/projects/bgp-max-prefix/index.md`)
- **Section landing pages** (list children): Use `_index.md` (e.g., `content/projects/_index.md`)
- **Images**: Place in `static/img/` and reference as `/img/filename.ext`
- **PDFs/documents**: Place in `static/` and reference by path

### Frontmatter Format

All markdown files must include YAML frontmatter:

```yaml
---
title: "Page Title"
description: "Short description for SEO"
date: 2026-09-03
draft: false
---
```

### Markdown Style

- **US English spelling**: optimize, behavior, analyze, modeling, utilize
- **Active voice, first person**: "I research X", not "X is researched"
- **Number-first**: "22.2% improvement", not "a large improvement"
- **Consistent terminology**: Pick a term (e.g., "threshold") and stick with it
- **Bold for labels only**: `**Label:**` for run-in definitions, never for emphasis
- **Define acronyms on first use**: "Machine Learning (ML)", then reuse "ML"
- **Cut filler**: Avoid "moreover", "leverage", "robust", "comprehensive", "showcase"

### Content Types

#### Projects (`content/projects/`)
- Describe the research problem, approach, and impact
- Include figures/diagrams where helpful
- Link to papers, code, or external resources
- Teaser images are 80% width (`width: 80%` in CSS)

#### Talks (`content/talks/`)
- Event name, date, and location
- Abstract or summary
- Link to slides (if public) or video

#### Teaching (`content/teaching/`)
- Course name, institution, role
- Brief description of responsibilities
- Mention mentored students

#### Community (`content/community/`)
- TPC roles, conference organization, review activities
- Dates and event names

#### Media (`content/media/`)
- Interview/podcast title and publication
- Link to full article/episode
- Brief description of topic

#### CV (`content/cv/`)
- Formatted resume/CV content
- Uses Hugo shortcode `{{< students >}}` for supervised students

---

## 5. Styling & CSS

### Design Principles

- **Minimalist monospace aesthetic**: Terminal-style UI with monospace fonts (Menlo, Courier New)
- **Responsive mobile-first**: Works at all widths from 320px to 4K
- **Dark/light mode**: CSS variables swap based on `prefers-color-scheme`
- **Accessibility**: Semantic HTML, sufficient contrast, keyboard navigation

### CSS Structure

- **Main stylesheet**: `themes/monospace/static/css/style.css`
- **CSS Variables** (at `:root`):
  - Colors: `--text-color`, `--background-color`, `--accent-color`
  - Typography: `--font-family`, `--font-weight-normal`, `--font-weight-bold`
  - Spacing: `--line-height`, `--border-thickness`
- **Media queries**: Mobile `max-width: 768px` for responsive adjustments
- **Layout**: CSS Grid for page structure, Flexbox for components

### Common Patterns

**Images**: `width: 80%; margin: 2rem 0;` (left-aligned, 80% width)

**Responsive text**: Use `font-size: 0.95rem;` for smaller text, `font-size: 1.5rem;` for headers

**Tree navigation** (mobile): 
- Use `<details>/<summary>` for collapsible sections
- Apply tree lines with `border-left` and pseudo-elements (`:before`, `:after`)
- Align with flex containers when needed

---

## 6. Performance & Optimization

- **Image compression**: 
  - Screenshots/teaser images: PNG/JPG, `dpi=200`, ~256-500KB
  - Profile pictures: JPG 80% quality
  - Use `width: 80%` responsive scaling
- **Avoid large PDFs**: Link to external sources instead of hosting
- **Font loading**: Use system fonts (Menlo, Courier) — no external font files
- **Build size**: Monitor `public/` directory; keep under 50MB

---

## 7. Git Standards

### Branching Strategy

- Branch off `main` with descriptive names in kebab-case
- Branch prefixes:
  - `feature/` — new content or functionality
  - `fix/` — bug fixes or styling corrections
  - `content/` — content updates (projects, talks, etc.)
  - `docs/` — documentation or README changes
  - `design/` — theme or CSS changes

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <description>

<optional body>
```

**Types**: `feat`, `fix`, `design`, `content`, `docs`, `chore`

**Scopes**: `(nav)`, `(css)`, `(projects)`, `(talks)`, `(home)`, `(mobile)`, etc.

**Examples**:
```
feat(nav): add mobile hamburger menu with scroll-to-close
fix(css): align level-2 navigation items on wide screens
content(projects): add RAN Digital Twin project page
design(theme): improve dark mode contrast for readability
docs(readme): update build instructions
```

### Atomic Commits

- Each commit should be a single, self-contained logical change
- Enables easier bisecting and reverting
- Keep commits focused: "one thing per commit"

---

## 8. Accessibility & Performance

### HTML & Semantics

- Use semantic HTML: `<nav>`, `<article>`, `<section>`, `<header>`, `<footer>`
- Every image must have `alt` text
- Links must have descriptive text (not "click here")
- Color alone should not convey information (use text + color)

### Mobile Responsiveness

- Test at mobile breakpoint (768px)
- Touch targets ≥ 44px for buttons/links
- Navigation hamburger menu collapses on mobile
- Images scale to 100% width on small screens

### Performance Checklist

- Run `hugo` to build and check for errors
- Keep images optimized (< 500KB each)
- Minimize custom CSS
- Test locally: `hugo server` and visit http://localhost:1313/

---

## 9. Hugo Shortcodes

Custom shortcodes live in `themes/monospace/layouts/shortcodes/`:

- `{{< students >}}` — Renders supervised students list (from shortcode, not markdown)
- Create new shortcodes in this directory as `.html` files

---

## 10. Deployment

- **Hosting**: GitHub Pages (repo `14ndy15.github.io`)
- **Branch**: Built `public/` directory is pushed to `main` (GitHub Pages serves from `/`)
- **Build before push**: Always run `hugo` and verify `public/` before committing
- **GitHub Actions**: `.github/workflows/hugo.yml` automates builds (optional; can build locally)

---

## 11. Writing Style

Consistent prose across all documentation and content:

- **US English**: optimize, behavior, analyze, modeling, utilize
- **Active voice, first person**: "I research X" or "We found that Y"
- **Avoid hedging**: "22.2% improvement" not "potentially significant improvement"
- **Repeat nouns, don't cycle synonyms**: use "threshold" consistently, not "threshold / limit / boundary"
- **Bold labels only**: `**Label:**` for definitions, never for emphasis
- **Define terms on first use**: "Machine Learning (ML)" then reuse the short form
- **Cut filler words**: Remove "Moreover", "Furthermore", "leverage", "robust", "comprehensive", "showcase"
- **Prefer semicolons/colons over em-dashes**

---

## 12. QA Checklist Before Pushing

- [ ] Run `hugo` to build; check for errors
- [ ] Verify new/changed pages render correctly at `http://localhost:1313/`
- [ ] Test mobile view (< 768px width)
- [ ] Check dark mode (browser devtools)
- [ ] Verify images load and display correctly
- [ ] Test navigation (hamburger menu on mobile, desktop menu)
- [ ] Check links are correct (internal and external)
- [ ] Verify frontmatter is valid YAML
- [ ] Run spell check on content
- [ ] Commit message follows Conventional Commits format

---

## 13. Common Tasks

### Add a New Project

1. Create `content/projects/my-project/index.md`
2. Add frontmatter (title, description, date)
3. Write markdown content
4. Add images to `static/img/` and reference as `/img/filename.ext`
5. Run `hugo server` to preview
6. Commit with message: `feat(projects): add my project page`

### Update Home Page

1. Edit `content/_index.md`
2. Update frontmatter and content as needed
3. Preview at `http://localhost:1313/`
4. Commit: `content(home): update bio and news section`

### Fix Styling Issue

1. Edit `themes/monospace/static/css/style.css`
2. Test in `hugo server` (auto-reloads)
3. Verify on mobile and desktop
4. Commit: `fix(css): correct navigation alignment on wide screens`

### Update CV

1. Edit `content/cv/_index.md`
2. Update timeline, experience, skills, etc.
3. Preview at `http://localhost:1313/cv/`
4. Commit: `content(cv): update professional experience`

---

## 14. Contact & Questions

For site-specific questions or updates, refer to this file first. If guidelines are unclear, improve this document in the next commit.
