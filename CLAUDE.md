# Portfolio & Blog Site - Design Specification

## Overview
A minimal, clean portfolio and blog site inspired by zachholman.com. Single-page layout with a hero section, sidebar bio, and chronological blog post listing.

## Design Reference
The design follows the Zach Holman portfolio style:
- Large hero banner with gradient background and profile photo
- Sidebar with bio information (sticky on desktop)
- Main content area with blog posts grouped by year
- Clean, minimal typography with generous whitespace

---

## Layout Structure

### Desktop Layout (3-column grid)
```
+--------------------------------------------------+
|                   HERO BANNER                    |
|  [Photo]     "Name is a [role] and [role]..."   |
|              "Here's what I've written."         |
+--------------------------------------------------+
|         |                    |                   |
|  YEAR   |  DATE  POST TITLE  |    SIDEBAR BIO   |
|  2025   |  Oct 30 Post One   |    Currently/... |
|         |  Sep 29 Post Two   |    Previously/...|
|  2024   |  Aug 28 Post Three |    Links/Socials |
|         |                    |                   |
+--------------------------------------------------+
```

### Mobile Layout (stacked)
- Hero banner (full width, photo above text)
- Sidebar bio (collapsible or below hero)
- Blog posts list (year headings, date + title rows)

---

## Components

### 1. Hero Banner
- **Background**: Purple/blue gradient (left-to-right, violet to magenta)
- **Photo**: Cutout-style image, positioned left, overlapping gradient
- **Text**: White, centered-right
  - Main tagline: "Name is a [highlighted word] and [highlighted word] in Location."
  - Highlighted words have subtle border/pill style
  - Sub-tagline: "Anyway, here's a bunch of stuff I've written."

### 2. Sidebar Bio (Right side, sticky)
- **Name**: Bold, link-style (blue)
- **Sections** with bold labels:
  - "Currently /" - current role/projects
  - "Previously /" - past work
  - "Other /" - interests, hobbies
- **Links**: Inline, blue colored
- **"More about [Name]"**: Arrow link at bottom
- **Social icons**: Row of small icons (Twitter/X, LinkedIn, GitHub, etc.)

### 3. Blog Post List
- **Year headings**: Left column, bold, gray, only shown once per year group
- **Date**: Middle-left, gray, format "Mon DD" (e.g., "Oct 30")
- **Post title**: Main column, dark text, link on hover
- **Hover state**: Title becomes blue/underlined

---

## Typography

- **Font family**: System font stack or clean sans-serif (Inter, -apple-system, etc.)
- **Hero tagline**: ~24-32px, white, medium weight
- **Sidebar name**: ~18px, bold, blue
- **Sidebar text**: ~14px, regular, gray/dark
- **Year headings**: ~16px, bold, gray
- **Post dates**: ~14px, regular, light gray
- **Post titles**: ~16px, medium weight, dark gray/black

---

## Color Palette

```css
--gradient-start: #7c3aed;    /* violet-600 */
--gradient-end: #c026d3;      /* fuchsia-600 */
--text-primary: #1f2937;      /* gray-800 */
--text-secondary: #6b7280;    /* gray-500 */
--text-muted: #9ca3af;        /* gray-400 */
--link-color: #3b82f6;        /* blue-500 */
--link-hover: #2563eb;        /* blue-600 */
--highlight-bg: rgba(255,255,255,0.2);
--highlight-border: rgba(255,255,255,0.4);
--background: #ffffff;
```

---

## File Structure (Target)

```
src/
├── components/
│   ├── Hero.astro           # Hero banner with gradient + photo
│   ├── Sidebar.astro        # Bio sidebar
│   ├── PostList.astro       # Blog posts grouped by year
│   └── SocialIcons.astro    # Social media icons row
├── layouts/
│   └── BaseLayout.astro     # Main HTML wrapper
├── pages/
│   ├── index.astro          # Home page
│   └── blog/
│       └── [slug].astro     # Individual blog post pages
├── content/
│   └── blog/                # Markdown blog posts
│       └── *.md
└── styles/
    └── global.css           # Global styles, CSS variables
```

---

## Content Collections

### Blog Posts (`src/content/blog/*.md`)
```yaml
---
title: "Post Title"
date: 2025-01-27
description: "Brief description"
tags: ["tag1", "tag2"]
---
```

---

## Responsive Breakpoints

- **Desktop**: >= 1024px (3-column layout)
- **Tablet**: 768px - 1023px (2-column, sidebar below hero)
- **Mobile**: < 768px (single column, stacked)

---

## Implementation Notes

1. Use Tailwind CSS for styling (install @astrojs/tailwind)
2. Content collections for blog posts (src/content/blog/)
3. Dynamic routing for blog post pages
4. Sort posts by date descending, group by year
5. Sticky sidebar on desktop (position: sticky)
6. Hero image should be PNG with transparent background for cutout effect

---

## Tech Stack

- Astro 5.x
- Tailwind CSS
- Content Collections (Astro built-in)
- TypeScript (strict mode)
- Deploy target: GitHub Pages (fshrr.github.io)
