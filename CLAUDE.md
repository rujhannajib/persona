# CLAUDE.md

Persona is Rujhan Najib's personal portfolio and blog: a single-page Next.js 16 (App Router) site with React 19, TypeScript and Tailwind CSS 4. Use pnpm.

## Commands

- `pnpm dev`: dev server on port 3000
- `pnpm build`: production build. This is the only check there is (no lint or test scripts), so run it after every change to confirm types and pages still compile.

## Layout

- `app/page.tsx`: the home page, a client component that stacks Header, Hero, About, Skills, Projects, Blog and Footer.
- `app/blog/[slug]/page.tsx`: blog post page. Statically generated from `data/blog.ts`, with a small hand-rolled markdown renderer.
- `components/`: one file per section. `figma/ImageWithFallback.tsx` renders an empty box when an image fails to load.
- `data/`: all site content. Most content updates only touch this folder:
  - `timeline.ts`: work and education history, shown in About
  - `projects.ts`: project cards
  - `blog.ts`: blog posts, with the content inline as template strings
- `public/blogs/` and `public/projects/`: images
- `styles/tailwind.css`: theme. The accent colour is `--color-accent` (#E85C2C, orange). Use `accent`, `black` and `white` classes; don't add new colours.

## Content conventions

- **Order**
  - `blog.ts` and `projects.ts`: append new entries to the **end** of the array. The UI calls `.toReversed()`, so the newest entry shows first.
  - `timeline.ts`: put new entries at the **top**. It renders in array order.
- **Blog post content renderer.** It is custom, not a full markdown parser. Each line of `content` is handled on its own:
  - `## ` and `### ` headings, `- ` bullets and `1. ` numbered items work only when the line starts at column 0, with no leading spaces. Indented paragraph text is fine.
  - Every non-empty line becomes its own `<p>`.
  - An image needs a line of its own: `![caption](/blogs/file.jpg)`. The alt text is shown as the caption.
  - Inline support covers only `` `code` ``, `**bold**` and `[text](url)`. Links open in a new tab. There's no italics, blockquotes or tables.
  - Escape backticks inside the template string as `` \` ``.
- **Image paths**
  - Blog images use absolute paths such as `/blogs/x.jpg`.
  - Project images currently use paths with no leading slash, such as `projects/x.png`. That works because they only render on `/`.
  - `image: ""` hides the image area.
- **Dates**
  - Blog posts: `"Month D, YYYY"`, for example `"April 5, 2026"`.
  - Timeline: `"Mon YYYY - Mon YYYY"`, `"Mon YYYY - Present"` or `"Summer 2025"`.
- **Read time**: `"N min read"`, at roughly 200 words per minute.
- **Voice.** Blog posts are Rujhan's own first-person writing: casual, candid, sometimes humorous. Fix grammar and typos, but don't rewrite his voice or invent experiences, facts or opinions. Ask him for missing details.

## Known quirks
- Skills are hardcoded in `components/Skills.tsx`, not in `data/`.
- The About section's intro paragraph is hardcoded in `components/About.tsx`.

## Skills

Project skills in `.claude/skills/` cover the common content updates: `add-blog-post`, `add-experience`, `add-project` and `update-skills`.
