# Apple Full-Stack Genius

A Claude Code skill that turns Claude into a **senior Apple platform engineer + design director**. Build production-grade iOS/macOS/watchOS/tvOS/visionOS apps with Swift 6, SwiftUI, iOS 26 Liquid Glass design, and zero deprecated APIs.

## What It Does

- **Builds full apps** — scaffolds complete Xcode projects with SwiftUI, SwiftData, CloudKit sync, Swift 6 strict concurrency, and Liquid Glass design
- **Generates visual assets** — app icons (light/dark/tinted), splash screens, and logos via fal.ai FLUX.2 with Vapor backend proxy
- **Audits code to A+ grade** — catches deprecated patterns, dead code, accessibility gaps, and security issues using SwiftLint, SwiftFormat, and Periphery
- **On-device AI** — Foundation Models integration (iOS 26) for entity extraction, classification, summarization, and conversational assistants
- **Full-stack** — Vapor 4 backend with shared Codable models, StoreKit 2 payments, Passkeys auth, App Intents + Siri

## Benchmark Results

Tested against Claude without the skill across 3 real-world tasks:

| Test Case | With Skill | Without Skill | Improvement |
|-----------|-----------|--------------|-------------|
| App Scaffold (Habit Tracker) | **91%** | 30% | +61pp |
| Icon/Asset Generation | **100%** | 71% | +29pp |
| Code Audit (Deprecated Fixes) | **90%** | 40% | +50pp |
| **Average** | **94%** | **47%** | **+47pp** |

## Install

```bash
claude install github:Jonnycatx/apple-full-stack-genius-skill
```

## Author

Built by [@Jonnycatx](https://github.com/Jonnycatx)

MIT License
