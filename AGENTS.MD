# Project Vision
- Establish a cohesive Minecraft mod ecosystem that supports modular expansions, starting with the Noita-inspired wand sub-mod focused on spellcrafting depth and emergent gameplay.
- Deliver a maintainable codebase that balances experimentation with stability so new sub-mods can be onboarded without regressions.

# Architecture Boundaries
- **Core Framework Responsibilities**
  - Provide shared utilities: event bus wrappers, configuration loader, capability registration, and cross-mod data models.
  - Define contracts for spell systems, item registries, and progression hooks consumed by sub-mods.
  - Maintain stable APIs with semantic versioning to protect dependent sub-mods.
- **Sub-Mod Responsibilities**
  - Implement gameplay features within the abstractions exposed by the core framework.
  - Own content assets (textures, sounds, lang entries) and localized balancing logic.
  - Noita-inspired wand sub-mod must adhere to spell-slot, mana, and chaos mechanics while respecting core serialization and networking layers.

# Coding Standards
- **Languages**: Kotlin preferred for logic, with Java allowed for compatibility or performance-critical segments. JSON/TOML for data assets.
- **Packaging**: Use `com.mmod2025.<module>` packages; core lives in `com.mmod2025.core`, Noita wand sub-mod in `com.mmod2025.wand`.
- **Naming**: CamelCase for classes, lowerCamelCase for methods/fields, SCREAMING_SNAKE_CASE for constants. Resource files use lowercase_with_underscores.
- **Formatting**: Follow Kotlin official style (ktlint). Keep line length ≤ 120 chars. Document public APIs with KDoc/Javadoc.

# Workflow Expectations
- **Branching**: `main` is stable. Feature branches follow `feature/<scope>` (e.g., `feature/wand-spellcasting`). Hotfixes use `hotfix/<issue>`.
- **Commits**: Small, logical units with imperative messages ("Add wand spell registry"). Reference issue IDs when applicable.
- **Pull Requests**: Require two approvals; request review from core and relevant sub-mod maintainers. Summaries must note impact on Noita wand systems when relevant.
- **Testing**: Run unit/integration tests and in-game smoke tests before PR submission, especially for spell interactions in the Noita wand module.

# Project & Product Management
- **Issues**: Apply labels (`core`, `wand`, `ui`, `bug`, `enhancement`, `tech-debt`). Noita wand work should also carry the `wand` label for prioritization.
- **Milestones**: Track against quarterly releases. Early milestones center on delivering MVP wand crafting and spell mixing.
- **Releases**: Cadence of 6 weeks. Publish changelog with highlights for core and each sub-mod.

# Quality Gates
- Continuous integration must pass linting (ktlint), static analysis (Detekt), unit tests, and Noita wand spell regression suite.
- Performance profiling required before releases; ensure wand spellcasting tick cost stays within budget.

# Documentation Requirements
- Maintain `/docs` with architecture diagrams, API docs, and sub-mod design notes. Keep Noita wand design doc updated with spell taxonomy and balancing rationale.
- Update README and changelog when adding or altering wand mechanics or core contracts.

# Contribution & Onboarding
- New contributors complete environment setup guide, run full CI locally, and review coding standards.
- Pair with existing maintainer for first PR, ideally on a wand sub-mod issue to learn core extension points.
- Provide step-by-step reproduction details in bug reports, including wand-specific states when relevant.

# Expansion Hooks
- Core framework must expose registries and data-driven configuration to allow future sub-mods (alchemy, creatures) to plug in without code forks.
- Keep dependency inversion layers abstract so Noita wand mechanics can inspire future spell-like systems while remaining loosely coupled.
