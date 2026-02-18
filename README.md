# PostGraphile Skill for Claude Code

A comprehensive skill that enables Claude to work effectively with **PostGraphile V5** (Release Candidate) — automatic GraphQL API generation from PostgreSQL schemas.

## What This Skill Provides

- **Schema Translation** — PostgreSQL tables, columns, functions → GraphQL types and operations
- **Smart Tags** — `@name`, `@behavior`, `@fieldName`, `@interface`, `@implements`, polymorphism
- **Behavior System (V5)** — Fine-grained control over exposed operations
- **Computed Columns & Custom Mutations** — PostgreSQL function patterns
- **RLS Security** — Row Level Security with `pgSettings` and JWT integration
- **Subscriptions** — `LISTEN/NOTIFY` realtime patterns with Grafast steps
- **Plugins & Configuration** — Presets, `graphile.config.mjs`, `TagsFilePlugin`
- **Full V5 Reference** — 100+ documentation pages in `version-5/`

## Installation

### Manual

```bash
git clone https://github.com/qwexs/postgraphile-skill.git ~/.claude/skills/postgraphile
```

Or copy to your project-level skills directory:

```bash
git clone https://github.com/qwexs/postgraphile-skill.git .claude/skills/postgraphile
```

## Usage

The skill activates automatically when Claude detects PostGraphile usage in your project. It provides quick-reference tables, patterns, and links to the full V5 documentation.

## Structure

```
postgraphile/
├── SKILL.md           # Quick reference (main entry point)
├── schema.md          # PostgreSQL → GraphQL translation rules
├── smart-tags.md      # @name, @behavior, polymorphism tags
├── functions.md       # Computed columns, custom queries/mutations
├── security.md        # RLS, pgSettings, JWT integration
├── subscriptions.md   # LISTEN/NOTIFY, realtime, Grafast steps
├── plugins.md         # Configuration, presets, community plugins
└── version-5/         # Full PostGraphile V5 documentation (100+ pages)
```

## Requirements

- PostGraphile V5 (RC)
- PostgreSQL 12+
- Node.js / Bun

## Related Skills

- [kysely-postgres-skill](https://github.com/qwexs/kysely-postgres-skill) — Type-safe Kysely queries for PostgreSQL

## License

MIT
