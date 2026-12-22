# Personal Website: Orlando E. Martínez-Durive

A minimalist, terminal-style personal portfolio website showcasing research, publications, talks, teaching, and community engagement.

**Live Site**: https://14ndy15.github.io/

---

## Quick Start

### Prerequisites

- [Hugo](https://gohugo.io/installation/) (extended version recommended)
- Git
- A text editor (VS Code, Vim, etc.)

### Local Development

```bash
# Clone the repository
git clone https://github.com/14ndy15/14ndy15.github.io.git
cd 14ndy15.github.io

# Start the local server
hugo server

# Visit http://localhost:1313/ in your browser
# Changes auto-reload
```

### Build for Production

```bash
# Clean build
rm -rf public && hugo

# The 'public/' directory is ready to deploy
```

---

## Project Structure

```
.
├── content/                    # Site content (markdown)
│   ├── _index.md              # Home page
│   ├── projects/              # Research projects
│   ├── talks/                 # Conference talks & presentations
│   ├── teaching/              # Teaching & mentorship
│   ├── community/             # Service & community engagement
│   ├── media/                 # Interviews & media appearances
│   ├── pics/                  # Photo gallery
│   └── cv/                    # Curriculum vitae
├── themes/monospace/          # Custom site theme
│   ├── layouts/              # HTML templates
│   │   ├── _default/         # Default layouts (home, section, single)
│   │   └── shortcodes/       # Custom Hugo shortcodes
│   ├── static/css/           # Main stylesheet
│   └── static/js/            # JavaScript (navigation, interactivity)
├── static/                    # Static files
│   └── img/                  # Images
├── hugo.toml                 # Hugo configuration
└── AGENTS.md                 # Agent rules & guidelines
```

---

## Content Management

### Adding New Content

Each section has its own directory under `content/`:

#### Projects
Create `content/projects/project-name/index.md`:
```yaml
---
title: "Project Title"
description: "Brief description for SEO"
---

Your project content here...
```

#### Talks
Create `content/talks/talk-name/index.md` for individual talks with abstracts, videos, or slides.

#### Teaching
Create `content/teaching/_index.md` for the landing page, or individual course files.

#### CV
Edit `content/cv/_index.md` with your resume content. Uses the `{{< students >}}` shortcode for mentored students.

### Naming Conventions

- Use kebab-case for directory names: `my-project-name/`
- Use YAML frontmatter in all markdown files
- Always include `title` and `description` in frontmatter

### Image Management

- Place images in `static/img/`
- Reference as `/img/filename.ext`
- Optimize before uploading (< 500KB each)
- For teaser images, use CSS `width: 80%` for responsive scaling

---

## Design & Styling

### Theme

The custom `monospace` theme provides:
- **Minimalist aesthetic**: Terminal-style monospace fonts (Menlo, Courier New)
- **Responsive design**: Mobile-first, works at all widths
- **Dark/Light mode**: Auto-switches based on system preference
- **Tree navigation**: Directory-style sidebar with hierarchical structure

### CSS Customization

Main stylesheet: `themes/monospace/static/css/style.css`

**CSS Variables** (`--text-color`, `--background-color`, `--accent-color`, etc.) make global theme changes easy.

**Breakpoints**:
- Mobile: `max-width: 768px`
- Desktop: `min-width: 769px`

**Common patterns**:
- Images: `width: 80%` (responsive scaling)
- Monospace text: Native system fonts (no external dependencies)
- Tree lines: CSS borders and pseudo-elements (`:before`, `:after`)

---

## Development Workflow

### 1. Create a Branch

```bash
git checkout main
git pull origin main
git checkout -b content/my-project
```

Branch naming:
- `feature/` — new content or functionality
- `fix/` — bug fixes
- `content/` — content updates
- `design/` — theme/CSS changes
- `docs/` — documentation

### 2. Make Changes

```bash
# Edit content, add images, test locally
hugo server

# Verify at http://localhost:1313/
```

### 3. Commit with Conventional Commits

```bash
git add .
git commit -m "content(projects): add new research project"
```

Commit types: `feat`, `fix`, `design`, `content`, `docs`, `chore`

### 4. Push & Open PR (if needed)

```bash
git push origin content/my-project
```

---

## Deployment

### Local Build

```bash
# Build the site (outputs to 'public/')
hugo

# GitHub Pages serves from the 'public/' directory
```

### GitHub Pages

The `public/` directory is deployed to GitHub Pages automatically when pushed to `main` branch. Ensure the build succeeds locally before pushing.

---

## QA Checklist

Before pushing changes:

- [ ] Run `hugo` locally and check for errors
- [ ] Preview pages at `http://localhost:1313/`
- [ ] Test mobile view (browser devtools, < 768px)
- [ ] Test dark mode toggle
- [ ] Verify images load correctly
- [ ] Check all links (internal and external)
- [ ] Verify frontmatter is valid YAML
- [ ] Run spell check
- [ ] Commit message follows Conventional Commits

---

## Common Tasks

### Add a New Project

```bash
mkdir content/projects/my-project
# Create content/projects/my-project/index.md with frontmatter
hugo server
# Verify at http://localhost:1313/projects/my-project/
git add .
git commit -m "feat(projects): add my project"
```

### Update Home Page

```bash
# Edit content/_index.md
hugo server
# Verify at http://localhost:1313/
git commit -m "content(home): update bio"
```

### Fix Styling

```bash
# Edit themes/monospace/static/css/style.css
hugo server
# Changes auto-reload; verify mobile and desktop
git commit -m "fix(css): align navigation items"
```

### Add a Talk

```bash
mkdir content/talks/talk-name
# Create content/talks/talk-name/index.md
hugo server
git commit -m "feat(talks): add conference presentation"
```

---

## Style Guide

See [AGENTS.md](./AGENTS.md) for comprehensive development guidelines including:
- Writing style (US English, active voice, no filler)
- Markdown standards
- CSS conventions
- Git workflow
- Performance optimization
- Accessibility requirements

---

## File Size & Optimization

The site is optimized for fast loading:
- **No external fonts**: Uses system monospace fonts
- **Minimal CSS**: Single stylesheet (~10KB)
- **Optimized images**: All under 500KB
- **Static generation**: Hugo pre-builds all pages
- **Target**: Keep `public/` directory under 50MB

---

## Troubleshooting

### Hugo not found
- Ensure Hugo is installed: `hugo version`
- If not, follow [installation guide](https://gohugo.io/installation/)

### Port 1313 already in use
```bash
hugo server --port 1314
# Access at http://localhost:1314/
```

### Images not loading
- Verify images are in `static/img/`
- Check frontmatter doesn't have `draft: true`
- Use correct image paths: `/img/filename.ext`

### Mobile menu not collapsing
- Clear browser cache: Ctrl+Shift+Delete
- Run `hugo server` and reload
- Check mobile view is below 768px

---

## Resources

- **Hugo Documentation**: https://gohugo.io/documentation/
- **Git Workflow**: See [AGENTS.md](./AGENTS.md#7-git-standards)
- **Writing Guide**: See [AGENTS.md](./AGENTS.md#11-writing-style)
- **Deployment**: GitHub Pages serves from `public/` directory on `main` branch

---

## License

This personal website and its content are the copyright of Orlando E. Martínez-Durive.

---

**Last updated**: December 22, 2024

For detailed development guidelines, see [AGENTS.md](./AGENTS.md).
