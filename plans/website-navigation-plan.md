# Personal Website — Navigation and Layout Implementation Plan

## Objective

Refactor the existing Astro website (`udit.sh`) into a minimal, consistent, text-first site. Implement the navigation contract below without rewriting existing content, introducing new dependencies, or changing the deployment architecture.

## 1. Route and navigation contract

```mermaid
flowchart TD
    H[Home /] -->|View all posts| B[Blog index /blog/]
    H -->|Recent post title| P[Blog article /blog/slug/]
    B -->|Post title| P
    P -->|All posts| B
    B -->|Site name| H
    P -->|Site name| H
    H -->|Document title| E[External document URL]
```

| Route | Required content | Navigation |
| --- | --- | --- |
| `/` | Blog Posts, then Documents | Recent post titles, View all posts, external document links |
| `/blog/` | Complete blog index, newest first | Post titles; site name returns home |
| `/blog/<slug>/` | Article title, date and existing content | All posts returns to `/blog/`; site name returns home |

Do not introduce a separate Documents index unless explicitly requested. Keep existing project and other routes accessible by their existing URLs; remove Projects from shared header navigation, not from the filesystem. Do not add self-referential links, duplicate navigation controls, or redundant intermediate pages. Intentional return navigation is permitted.

## 2. Shared layout and header

Inspect existing layouts, components, global styles and page templates before editing. Identify every independent header implementation and consolidate them into one shared component and, where appropriate, one shared base layout. Reuse existing abstractions rather than creating parallel ones.

- The header must contain only the existing site name (`Udit`), with the same typography, positioning, width, spacing and divider on every HTML page using the site layout.
- On the homepage, render the site name as plain text, not a self-link. On other pages, the name must link to `/`.
- Remove the Projects link and any other page-specific navigation from the header. Do not relocate Projects into another global navigation bar.
- Keep the article-specific `All posts` link in the article body above its title, outside the header.
- Reuse a shared footer with consistent styling and existing appropriate content. Do not add new navigation links or duplicate existing links merely to fill space.
- Preserve the current visual design, readable article width, responsive behavior and accessibility. Use semantic HTML and visible keyboard focus styles.

## 3. Homepage

Render the sections in this exact order:

1. Blog Posts
2. Documents

The Blog Posts section contains at most the five newest published posts, displayed as simple text links with their existing date metadata where appropriate. Include a single `View all posts` link to `/blog/`. Do not use thumbnails, cards with images, or duplicate links to the same post.

Make the recent-post limit editable in one obvious source-code location. Prefer an existing site configuration module; otherwise use a clearly named constant in the homepage source or a small shared configuration module:

```ts
export const HOME_RECENT_POST_LIMIT = 5;
```

Use the existing Astro content collection or equivalent source of truth. Sort published posts by date descending before applying the limit; use a stable slug tie-breaker for equal dates. Reuse the same sorting and publication filtering for the full blog index. Do not hardcode post URLs or duplicate post metadata. If fewer than five posts exist, show all available posts. If no posts exist, render a short empty state without broken links. The full index must not inherit the homepage limit.

The Documents section should retain the existing document labels and external destinations as simple text links. Reuse the current data source or consolidate existing document definitions in one place if currently duplicated. Do not invent destinations, add thumbnails, or force links through intermediate local pages. Preserve existing external-link behavior unless it is broken.

## 4. Implementation sequence

1. Audit the repository: locate the homepage, blog index, dynamic article route, content collection, document definitions, header/footer components, layout hierarchy, styles and npm scripts. Check `git status` and avoid overwriting unrelated work.
2. Establish a shared header and base layout, migrate affected pages to them, and remove duplicated header markup/styles only when no longer used.
3. Establish a shared published-post ordering mechanism using existing collection conventions and define the homepage limit in one place.
4. Update the homepage section order and recent-post rendering. Retain all existing document links.
5. Update or verify the complete blog index and article-level return navigation. Preserve existing slugs, frontmatter, article bodies, assets and direct URLs.
6. Audit all site-owned HTML routes for inconsistent headers, self-links and obsolete global navigation. Do not remove unrelated routes or features without reporting why.
7. Validate and report the results. Keep the diff narrowly scoped to this plan.

## 5. Acceptance criteria

- The homepage header displays only `Udit` and contains no link back to itself.
- The homepage displays Blog Posts above Documents, with no more than five newest published posts by default.
- Changing one named configuration value changes the homepage limit without affecting the blog index. Verify with a temporary different value, then restore five.
- `View all posts` opens `/blog/`, which lists every published post in reverse chronological order.
- Each post title opens the correct article. `All posts` on an article opens `/blog/`.
- The site name on the blog index and articles returns to `/`.
- The shared header is visually consistent across all site pages and contains no Projects link. The footer is also consistently rendered.
- Existing document links still point directly to their external destinations.
- No thumbnails, self-links, duplicate navigation controls, broken internal links or unintended route removals are introduced.
- Existing article content, dates, slugs and images remain intact.
- Layout and navigation work on desktop and mobile and with keyboard navigation.

## 6. Verification

Run the existing project checks and production build:

```sh
npm ci
npm run check
npm run build
npm run preview
```

If an npm script does not exist, use the repository's equivalent and report it. Inspect the generated `dist/` pages, including the homepage, full blog index, representative articles and existing project pages. Verify links against generated routes, not just the development server. Check that internal paths resolve with the site's existing Astro base and trailing-slash configuration.

Use existing test infrastructure where available; do not introduce a new framework solely for this refactor. Where practical, add lightweight regression checks using existing tooling for section order, recent-post limit, header consistency and route targets. Do not claim visual or browser checks were performed if the environment cannot perform them.

## 7. Scope and completion report

Do not upgrade dependencies, change package names, rewrite Markdown posts, modify GitHub Actions, alter DNS, or redesign the website as part of this task. Do not commit or push unless asked separately.

At completion, report changed files, the location of `HOME_RECENT_POST_LIMIT`, the shared layout/header entry points, any assumptions or deviations, and actual verification results. If existing structure differs from the illustrative names or routes above, adapt implementation to the existing repository while maintaining the navigation contract.
