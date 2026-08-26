# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Jekyll static site, vanilla HTML/CSS/JavaScript, deployed by GitHub Pages. The repository contains the existing build workflow, popular-post generation, asset pipeline, and site checks; no framework migration is part of this product.

## Users

zjc and experienced database developers, kernel readers, or performance engineers who want to understand MySQL 8.0 from source. They need module maps, build and debug methods, and explanations that connect parser, optimizer, executor, InnoDB internals, transactions, replication, DDL, and diagnostics.

## Product Purpose

MySQL 8.0 源码与内核实战 is a focused reading room for database internals. It turns a 31-chapter source guide into durable, searchable articles. Success means a reader can locate a subsystem, understand its role in a query or transaction path, and connect source behavior to observable performance and diagnostics.

## Positioning

The site is a kernel-reading guide, not a beginner SQL tutorial. Its distinctive path moves from build and debugging into server modules and InnoDB storage mechanisms, then out to replication, DDL, parallel query, cloning, and source-level diagnosis.

## Operating Context

Content covers the source landscape, compilation and debugging, reading methods, module maps, connection and thread models, parser, AST and rewriting, optimizer, executor, metadata, cost model, InnoDB modules, tablespaces and pages, B+Tree implementation, record formats, Buffer Pool, Change Buffer and AHI, Undo and transaction version chains, Redo and WAL, lock system, purge, background threads, replication, group replication, atomic DDL, temporary and memory tables, Parallel Query, Clone Plugin, source-level performance diagnosis, interviews, and a quick-reference appendix. Readers often need source paths, structure explanations, flow diagrams, commands, and diagnostic evidence together.

## Capabilities and Constraints

- Preserve existing Jekyll routes and article behavior.
- Preserve primary Chinese navigation labels and article content.
- Keep desktop popular articles and recommended reading.
- Keep search, categories, bookmarks, about, RSS, PWA, and social sharing behavior.
- Keep the GitHub Pages build compatible; avoid a framework or heavy runtime dependency.
- Keep `/mysql8` as the stable base path.

## Brand Commitments

Site name is MySQL 8.0 源码与内核实战. Default author is zjc. The site language is primarily Chinese. The logo, favicon, and source-level engineering visual language are part of the brand.

## Evidence on Hand

- 32 Markdown articles under `_posts/`, organized by year/month/day.
- Article dates run from 2026-01-01 through 2026-02-01.
- Chapters span source setup, server modules, InnoDB internals, transactions and locks, replication and DDL, diagnostics, interviews, and a quick-reference appendix.
- Existing logo, favicon, search index, RSS, and PWA assets are present.
- No testimonials, customer claims, or commercial metrics are available; none may be invented.

## Product Principles

1. Source explanations follow executable query and transaction paths.
2. Module maps, source paths, diagrams, and diagnostic evidence remain first-class content.
3. Internals are connected to observable performance rather than isolated trivia.
4. Reading order supports progressive comprehension.
5. Performance and accessibility constrain every visual decision.
