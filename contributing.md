# Contributing

This list is maintained by Stefan via a Claude Code skill (`awesome-list`), not by external pull requests. These conventions exist so entries stay consistent and pass `awesome-lint`.

## Entry format

```
- [Name](https://example.com) - One-sentence description, capitalized, ending in a period.
```

- One entry per line.
- `Name` is the resource's actual title (page title or project name), not the URL.
- Description is a single concise sentence explaining what the resource is or why it's worth keeping — not marketing copy.
- No duplicate URLs anywhere in the list.

## Category conventions

- Categories are `##` headings, Title Case (e.g. `## Developer Tools`).
- Entries within a category are sorted alphabetically by `Name`, case-insensitive.
- Categories are listed in the `## Contents` section as `- [Category Name](#category-name)`, in the same order they appear in the document.
- A new category is created only when an entry doesn't clearly fit an existing one. Prefer reusing an existing category over creating a near-duplicate.

## Linting

Run `npx awesome-lint` before pushing. It checks formatting, duplicate links, and structural conventions from the [awesome-lint](https://github.com/sindresorhus/awesome-lint) rule set.
