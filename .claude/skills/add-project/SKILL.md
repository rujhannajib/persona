---
name: add-project
description: Add or update a project card in the Persona portfolio's Featured Projects section (data/projects.ts). Use when the user built something new, wants to showcase a repo, or wants to change a project's description, tags, image or links.
---

# Add a project

Projects live in `data/projects.ts` and are rendered by `components/Projects.tsx`, which reverses the array so the newest project shows first.

## 1. Gather the details

Ask for anything missing:
- Title
- Short description, one or two sentences
- Tags: the tech stack, for example `["Python", "FastAPI", "Supabase"]`. Match the spelling of existing tags such as `Typescript`, `Next.js`, `Python` and `MySQL`.
- `githubUrl`, which is required
- `liveUrl`, which is optional. Leave the field out if there's none.
- Image, which is optional

If the user gives a GitHub repo, you can read its README for the description and stack. Confirm the wording with the user.

## 2. Image

- Put the image in `public/projects/`, for example `public/projects/pimp_front.png`.
- Reference it with **no leading slash**: `image: "projects/pimp_front.png"`. That matches the existing entries.
- Use `image: ""` when there's no image. The image area stays empty.

## 3. Edit `data/projects.ts`

Append the entry to the **end** of the `projects` array:

```ts
  {
    title: "Project Name",
    description: "What it is and why it exists.",
    image: "projects/name.png",
    tags: ["Python", "FastAPI"],
    githubUrl: "https://github.com/rujhannajib/repo",
    liveUrl: "https://example.com", // optional
  },
```

The card uses `title` as its React key, so it must be unique.

## 4. Related content

Many projects also have a blog post, for example IHPM, PIMP and Persona. Offer to write one with the `add-blog-post` skill.

## 5. Verify

Run `pnpm build`.
