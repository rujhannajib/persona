---
name: add-blog-post
description: Add a new blog post to the Persona portfolio (data/blog.ts), including images in public/blogs/. Use when the user wants to write, publish, add or draft a blog post, article or story for the site.
---

# Add a blog post

Posts are stored inline in `data/blog.ts` and served at `/blog/<slug>`.

## 1. Gather the content

Ask for anything missing. Don't invent it:
- The post itself: a draft, notes or bullet points. If the user only gives notes, draft from them in their voice and show the draft before saving.
- Title, and a one-line excerpt that appears on the card
- Category. Reuse an existing one if it fits: `Career`, `Cybersecurity`, `Finance` or `Tech`.
- Cover image, which is optional, plus any inline images

Defaults, unless the user says otherwise:
- `date`: today, as `"Month D, YYYY"`
- `slug`: kebab-case from the title. Check that it isn't already used in `blogPosts`.
- `readTime`: word count / 200, rounded up, as `"N min read"`

## 2. Images

- Put image files in `public/blogs/`, with lowercase names and underscores, for example `mara_meeting.jpg`. If the user gives a local file path, copy it there.
- Cover image: `image: "/blogs/<file>"`. Use `""` for no cover.
- Inline image: a line of its own, `![caption](/blogs/<file>)`. External URLs work too.

## 3. Write the entry

Append the entry to the **end** of the `blogPosts` array, before the commented-out example. The UI reverses the array, so the newest post shows first.

```ts
  {
    slug: "my-new-post",
    title: "My New Post",
    excerpt: "One-line summary",
    date: "November 29, 2026",
    readTime: "3 min read",
    image: "/blogs/cover.jpg",
    category: "Tech",
    content: `
      First paragraph...

      ![Caption shown under the image](/blogs/photo.jpg)

## A heading must start at column 0
- Bullets must start at column 0 too
      Indented paragraph lines are fine.
      `,
  },
```

Renderer rules, from `app/blog/[slug]/page.tsx`:
- Headings (`## `, `### `), bullets (`- `) and numbered items (`1. `) render only when they start at **column 0**. If indented, they appear as plain paragraphs.
- Each non-empty line is its own paragraph. Don't hard-wrap sentences across lines.
- Inline support covers only `` `code` ``, `**bold**` and `[text](url)`. There's no italics.
- Escape backticks inside the template literal as `` \` ``, and `${` as `\${`.

## 4. Voice

This is the author's personal writing: first person, casual, candid, sometimes funny. Fix spelling and grammar. Don't add claims, opinions, names or events the user didn't give you, and keep their phrasing and jokes.

## 5. Verify

Run `pnpm build` and confirm `/blog/<slug>` appears in the generated routes. Then tell the user the slug and the file paths of any images you added.
