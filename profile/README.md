<picture>
  <source media="(prefers-color-scheme: dark)" srcset="vidoxlabs-banner-dark.svg">
  <img src="vidoxlabs-banner-light.svg" alt="Vidoxlabs mark and wordmark, the tagline Applied AI systems, built with evidence, and a five-colour rule." width="1280">
</picture>

Applied AI systems, built with evidence.

# Vidoxlabs

We build Vivarium, a personal agent platform, and the open systems behind it. Each system is its own small repository: the harness floor, context retrieval, memory, planning and review, tooling, testing, and the workspace that puts them together. videsign is the design system they share.

Earlier Vidoxlabs engineering lived behind gates. This generation opens the lessons instead. Consent-gated memory, structural forgetting, fail-closed checks, deterministic validation: contract code with passing tests, not marketing copy. Every repository says exactly what it ships, and when a capability is specified rather than shipped, the repo says that.

## Vivarium

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/vivarium/main/.github/assets/vivarium-banner-dark.svg">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/vivarium/main/.github/assets/vivarium-banner-light.svg" alt="Vivarium banner: an arched glass case on a base with a young two-leaf sprout inside, and the tagline Seven systems, one agent platform." width="1280">
</picture>

[**Vivarium**](https://github.com/Vidoxlabs/vivarium) is a personal agent platform: a person raises an assistant with a character and a job, gives it memory they consent to keep, and works alongside it. It runs on the person's own machine first, asks before it acts outside its bounds, and leaves a record of what it did.

The [vivarium](https://github.com/Vidoxlabs/vivarium) repository is the umbrella, not the product. It pins the seven systems below at exact commits, with `npm run setup` and `npm run doctor` to bring a fresh clone up and check it. **Status: early.** The first-run setup screens and a first agent session are still specified, not shipped; today [bloom](https://github.com/Vidoxlabs/bloom) is the runnable CLI and terminal UI, and its scripted demo needs no key.

## Start here

1. **[Vivarium](https://github.com/Vidoxlabs/vivarium)** — the umbrella: the seven systems pinned in one tree, with setup and a doctor.
2. **[Bloom](https://github.com/Vidoxlabs/bloom)** — the team workspace. Give a head agent a brief and follow the work from brief to artifact.
3. **[Docs](https://github.com/Vidoxlabs/docs)** — the documentation hub. Pages are written there, and every public repository's documentation is synced in verbatim.
4. **[vidoxlabs.com](https://vidoxlabs.com)** — the website, built from [lattice](https://github.com/Vidoxlabs/lattice).

Products take ordinary botanical words, named for what they do; the full [naming law](https://github.com/Vidoxlabs/vivarium/blob/main/docs/product/naming.md) spells it out. Health is observed, not claimed: trellis runs [dated verification](https://github.com/Vidoxlabs/trellis/blob/main/docs/evidence/family-grid-2026-11-22.md) across the systems and keeps the receipts.

## The seven systems

Each banner below follows the visitor's colour scheme. Click the name to open the repository.

### Interface

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/bloom/main/.github/assets/bloom-banner-dark.png">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/bloom/main/.github/assets/bloom-banner.png" alt="Bloom banner: an opened five-petal flower, and the tagline Workspace, CLI, and terminal UI." width="1280">
</picture>

[**Bloom**](https://github.com/Vidoxlabs/bloom) — The agent workspace: create a head agent, share a desktop, follow the work from brief to artifact. The only composer of the seven.

### Foundation

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/seed/main/.github/assets/seed-banner-dark.png">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/seed/main/.github/assets/seed-banner.png" alt="Seed banner: a seed with a vertical contract seam, and the tagline Contracts and schemas for the runtime." width="1280">
</picture>

[**Seed**](https://github.com/Vidoxlabs/seed) — Harness foundation for agent workspaces: run contracts, tool identity, provider adapters.

### Context and memory

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/capillary/main/.github/assets/capillary-banner-dark.png">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/capillary/main/.github/assets/capillary-banner.png" alt="Capillary banner: branching capillary veins, and the tagline Context with its sources attached." width="1280">
</picture>

[**Capillary**](https://github.com/Vidoxlabs/capillary) — Context retrieval and relations for agent workspaces: provenance-honest sources, bounded packets.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/myosotis/main/.github/assets/myosotis-banner-dark.png">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/myosotis/main/.github/assets/myosotis-banner.png" alt="Myosotis banner: a five-petal forget-me-not, and the tagline Memory that keeps only what you allow." width="1280">
</picture>

[**Myosotis**](https://github.com/Vidoxlabs/myosotis) — Governed memory for agents: consent to keep, structural forget.

### Plans and tools

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/aestivation/main/.github/assets/aestivation-banner-dark.png">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/aestivation/main/.github/assets/aestivation-banner.png" alt="Aestivation banner: a closed bud with wrapping sepals, and the tagline Plans, verdicts, and the assembly gate." width="1280">
</picture>

[**Aestivation**](https://github.com/Vidoxlabs/aestivation) — Admission and review for agent work: plan validation, verdicts, the assembly gate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/drosera/main/.github/assets/drosera-banner-dark.png">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/drosera/main/.github/assets/drosera-banner.png" alt="Drosera banner: sundew tendrils ending in small hooks, and the tagline Tools, skills, hooks, and cookbooks." width="1280">
</picture>

[**Drosera**](https://github.com/Vidoxlabs/drosera) — Tooling for agents: tool faces, skills, hooks, cookbooks.

### Testing

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/trellis/main/.github/assets/trellis-banner-dark.png">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/trellis/main/.github/assets/trellis-banner.png" alt="Trellis banner: a lattice with five check-points, and a tagline about multi-point tests." width="1280">
</picture>

[**Trellis**](https://github.com/Vidoxlabs/trellis) — Multi-point testing from outside the call path: shape, behavior, consistency, operational.

## Documentation and design

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/docs/main/.github/assets/docs-banner-dark.png">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/docs/main/.github/assets/docs-banner.png" alt="Docs banner: a leaf that also reads as a page, and the tagline The documentation hub." width="1280">
</picture>

[**Docs**](https://github.com/Vidoxlabs/docs) — Documentation for Vivarium and its systems: written here, synced from every public repository. Linked from Vivarium, not pinned in it.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Vidoxlabs/videsign/main/brand/brand_lockup_horizontal-dark_v004.svg">
  <img src="https://raw.githubusercontent.com/Vidoxlabs/videsign/main/brand/brand_lockup_horizontal-light_v005.svg" alt="Vidoxlabs horizontal lockup: the five-facet mark beside the wordmark." width="226">
</picture>

[`videsign`](https://github.com/Vidoxlabs/videsign) is the shared design system: tokens, components, and an MCP server. The README banners, including Vivarium's, and the org banner follow its brand fields and signature colours. The website at [vidoxlabs.com](https://vidoxlabs.com) is built from [lattice](https://github.com/Vidoxlabs/lattice) on the design system.

## The engineering law

- MIT on the Vivarium systems and `docs`, zero runtime dependencies, Node >= 22.13. `npm test` must pass; the built-in runner is enough. videsign states its own terms in its license file.
- Claim labels stay true. `implemented` means a passing test by that name; `specified` means the contract exists, not that it ships.
- Fail closed everywhere, including in the tests that check the products.
- No secrets, hostnames, or network detail in public files.
- Deterministic checks outrank judgment, and what an owner must ratify, an owner ratifies.

## Public repositories

The catalog below is refreshed automatically. The banners and short descriptions above are the readable map; this table is the full public list, including this profile repository.

<!-- BEGIN REPO TABLE -->
| Repository | Description | Language | Stars |
|---|---|---|---|
| [.github](https://github.com/Vidoxlabs/.github) | Vidoxlabs org profile: the agentic frameworks family, its shared engineering law, and org-wide contributor, security, and issue tooling. | - | 0 |
| [aestivation](https://github.com/Vidoxlabs/aestivation) | Admission and review for agent work: plan validation, verdicts, the assembly gate. | JavaScript | 0 |
| [bloom](https://github.com/Vidoxlabs/bloom) | The agent workspace: create a head agent, share a desktop, follow the work from brief to artifact. | JavaScript | 0 |
| [capillary](https://github.com/Vidoxlabs/capillary) | Context retrieval and relations for agent workspaces: provenance-honest sources, bounded packets. | JavaScript | 0 |
| [docs](https://github.com/Vidoxlabs/docs) | Documentation for the Vidoxlabs agent family: written here, synced from every public repository. | JavaScript | 0 |
| [drosera](https://github.com/Vidoxlabs/drosera) | Tooling for agents: tool faces, skills, hooks, cookbooks. | JavaScript | 0 |
| [lattice](https://github.com/Vidoxlabs/lattice) | The Vidoxlabs website: Vivarium, its systems, live status and docs. | JavaScript | 0 |
| [myosotis](https://github.com/Vidoxlabs/myosotis) | Governed memory for agents: consent to keep, structural forget. | JavaScript | 0 |
| [seed](https://github.com/Vidoxlabs/seed) | Harness foundation for agent workspaces: run contracts, tool identity, provider adapters. | JavaScript | 0 |
| [trellis](https://github.com/Vidoxlabs/trellis) | Multi-point testing for the agent family: shape, behavior, consistency, operational. | JavaScript | 0 |
| [videsign](https://github.com/Vidoxlabs/videsign) | Component library for stylistic consistency and modular placement across developments. | JavaScript | 0 |
| [vivarium](https://github.com/Vidoxlabs/vivarium) | Vivarium: the personal agent platform. Seven systems, one pinned tree. | JavaScript | 0 |
<!-- END REPO TABLE -->

_Auto-synced weekly (see the [sync workflow](https://github.com/Vidoxlabs/.github/blob/main/.github/workflows/sync-repo-table.yml))._

## Contributing and license

- [Contributing guide](https://github.com/Vidoxlabs/.github/blob/main/CONTRIBUTING.md)
- [Security policy](https://github.com/Vidoxlabs/.github/blob/main/SECURITY.md)
- The Vivarium systems (`seed`, `bloom`, `capillary`, `myosotis`, `aestivation`, `drosera`, `trellis`), `vivarium`, `docs`, and `lattice` are [MIT](https://github.com/Vidoxlabs/seed/blob/main/LICENSE). Each repository carries its own license file. videsign states its own terms.

## Connect

- **Website:** [vidoxlabs.com](https://vidoxlabs.com)
- **Email:** admin@vidoxlabs.dev
- **Location:** United States

---

<sub>Vidoxlabs LLC — agent frameworks, built with evidence.</sub>
