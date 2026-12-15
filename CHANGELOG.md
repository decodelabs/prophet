# Changelog

All notable changes to this project will be documented in this file.<br>
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

### Unreleased
--

---

### [v0.6.4](https://github.com/decodelabs/prophet/commits/v0.6.4) - 15th December 2026

- Updated Claude models in common model catalog to 5.5 (`claude-opus-5.5`, `claude-sonnet-5.5`, `claude-haiku-5.5`)

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.6.3...v0.6.4)

---

### [v0.6.3](https://github.com/decodelabs/prophet/commits/v0.6.3) - 15th December 2026

- Updated common model catalog with GPT-6 models (`gpt-6.3-astra`, `gpt-6.2-sol`, `gpt-6.1-terra`, `gpt-6-luna`) and removed `gpt-4o`
- Changed OpenRouter fallback model from `openai/gpt-4.1-mini` to `openai/gpt-6-luna`
- Targeted PHP 8.5 in static analysis
- Updated Effigy config

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.6.2...v0.6.3)

---

### [v0.6.2](https://github.com/decodelabs/prophet/commits/v0.6.2) - 29th April 2026

- Added weighting to ModelCatalog
- Fixed OpenRouter JSON output

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.6.1...v0.6.2)

---

### [v0.6.1](https://github.com/decodelabs/prophet/commits/v0.6.1) - 29th April 2026

- Updated common model catalog

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.6.0...v0.6.1)

---

### [v0.6.0](https://github.com/decodelabs/prophet/commits/v0.6.0) - 29th April 2026

- Simplified Prophet into a stateless AI response orchestration layer
- Removed assistants, threads, repositories, transcript storage, and polling APIs
- Replaced `generateAdditionalInstructions()` with `generateInput()`
- Added `respond()`, `respondText()`, `respondJson()`, `GenerationOptions`, and `GenerationResult`
- Rebuilt the core OpenRouter adapter around immediate request execution
- Reduced mediums to `text` and `json`
- Added grouped model catalog helpers for provider-aware UI dropdowns
- Added Claude Opus 4.7 to the shared OpenRouter common catalog
- Improved doc comment headers
- Added AGENTS.md
- Integrated Chorus dev dependency
- Simplified CI workflow

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.5.4...v0.6.0)

---

### [v0.5.4](https://github.com/decodelabs/prophet/commits/v0.5.4) - 10th September 2025

- Upgraded Kingdom to v0.2

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.5.3...v0.5.4)

---

### [v0.5.3](https://github.com/decodelabs/prophet/commits/v0.5.3) - 25th August 2025

- Fixed Service generics definitions

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.5.2...v0.5.3)

---

### [v0.5.2](https://github.com/decodelabs/prophet/commits/v0.5.2) - 24th August 2025

- Fixed Generator loader

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.5.1...v0.5.2)

---

### [v0.5.1](https://github.com/decodelabs/prophet/commits/v0.5.1) - 21st August 2025

- Fixed autoloader

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.5.0...v0.5.1)

---

### [v0.5.0](https://github.com/decodelabs/prophet/commits/v0.5.0) - 21st August 2025

- Added Kingdom Service support
- Removed Veneer dependency
- Upgraded Atlas to v0.14
- Upgraded Archetype to v0.4
- Upgraded Dictum to v0.7
- Upgraded Slingshot to v0.3

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.12...v0.5.0)

---

### [v0.4.12](https://github.com/decodelabs/prophet/commits/v0.4.12) - 16th July 2025

- Applied ECS formatting to all code

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.11...v0.4.12)

---

### [v0.4.11](https://github.com/decodelabs/prophet/commits/v0.4.11) - 6th June 2025

- Upgraded Exceptional to v0.6
- Removed Carbon v2 option

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.10...v0.4.11)

---

### [v0.4.10](https://github.com/decodelabs/prophet/commits/v0.4.10) - 21st May 2025

- Upgraded Atlas to v0.13

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.9...v0.4.10)

---

### [v0.4.9](https://github.com/decodelabs/prophet/commits/v0.4.9) - 9th April 2025

- Upgraded Slingshot dependency

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.8...v0.4.9)

---

### [v0.4.8](https://github.com/decodelabs/prophet/commits/v0.4.8) - 20th February 2025

- Upgraded Coercion dependency

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.7...v0.4.8)

---

### [v0.4.7](https://github.com/decodelabs/prophet/commits/v0.4.7) - 15th February 2025

- Updated Exceptional call signature
- Updated dependencies
- Added @phpstan-require-implements constraints
- Upgraded PHPStan to v2
- Tidied boolean logic
- Fixed Exceptional syntax
- Added PHP8.4 to CI workflow
- Made PHP8.4 minimum version

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.6...v0.4.7)

---

### [v0.4.6](https://github.com/decodelabs/prophet/commits/v0.4.6) - 21st August 2024

- Updated dependencies
- Updated Veneer dependency and Stub

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.5...v0.4.6)

---

### [v0.4.5](https://github.com/decodelabs/prophet/commits/v0.4.5) - 19th July 2024

- Added support for Json responses
- Added public loadBlueprint() method to Context

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.4...v0.4.5)

---

### [v0.4.4](https://github.com/decodelabs/prophet/commits/v0.4.4) - 17th July 2024

- Updated Veneer dependency

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.3...v0.4.4)

---

### [v0.4.3](https://github.com/decodelabs/prophet/commits/v0.4.3) - 16th July 2024

- Added Thread polling helpers

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.2...v0.4.3)

---

### [v0.4.2](https://github.com/decodelabs/prophet/commits/v0.4.2) - 16th July 2024

- Added Generator structure

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.1...v0.4.2)

---

### [v0.4.1](https://github.com/decodelabs/prophet/commits/v0.4.1) - 5th July 2024

- Added refreshThread method to Context

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.4.0...v0.4.1)

---

### [v0.4.0](https://github.com/decodelabs/prophet/commits/v0.4.0) - 22nd May 2024

- Improved delete methods on Context
- Fixed limit parameter placement in Context
- Added text content combiner

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.3.2...v0.4.0)

---

### [v0.3.2](https://github.com/decodelabs/prophet/commits/v0.3.2) - 21st May 2024

- Fixed Message jsonSerialize
- Fixed composer dev version

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.3.1...v0.3.2)

---

### [v0.3.1](https://github.com/decodelabs/prophet/commits/v0.3.1) - 21st May 2024

- Fixed File Content type

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.3.0...v0.3.1)

---

### [v0.3.0](https://github.com/decodelabs/prophet/commits/v0.3.0) - 21st May 2024

- Added Message model structures
- Added Suggestions to Repository
- Moved Repository interface to root
- Added JsonSerializable to Suggestion interface
- Improved default isReady() implementation

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.2.1...v0.3.0)

---

### [v0.2.1](https://github.com/decodelabs/prophet/commits/v0.2.1) - 20th May 2024

- Added model traits

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.2.0...v0.2.1)

---

### [v0.2.0](https://github.com/decodelabs/prophet/commits/v0.2.0) - 15th May 2024

- Added Thread reset functionality
- Added Assistant update support
- Added delete handlers to Repository interface

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.1.2...v0.2.0)

---

### [v0.1.2](https://github.com/decodelabs/prophet/commits/v0.1.2) - 29th April 2024

- Fixed Veneer stubs in gitattributes

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.1.1...v0.1.2)

---

### [v0.1.1](https://github.com/decodelabs/prophet/commits/v0.1.1) - 26th April 2024

- Updated Archetype dependency
- Updated dependency list

[Full list of changes](https://github.com/decodelabs/prophet/compare/v0.1.0...v0.1.1)

---

### [v0.1.0](https://github.com/decodelabs/prophet/commits/v0.1.0) - 25th April 2024

- Built initial implementation
