# TOKR Laboratory

**TOKR Laboratory** makes small, focused apps for Mac, iPhone and Android, and tools for developers.

Website: **[tokrl.com](https://tokrl.com)**

## About

Everything here is AI systems engineering. The lab is a place to experiment: to try new technologies, especially around AI and AI agents, and see what holds up in real use.

Some experiments stay experiments. Others grow into apps, and into the shared tools that build them.

## Apps

Details, screenshots, release notes and privacy policies are on [tokrl.com/apps](https://tokrl.com).

- **Released:** [Octopulse](https://tokrl.com/apps/octopulse/), [Voqey](https://tokrl.com/apps/voqey/), [ReadMachine](https://tokrl.com/apps/readmachine/)
- **Nearly there:** [TyYa](https://tokrl.com/apps/tyya/) (compare a shared, changing code during a call), [Errandi](https://tokrl.com/apps/errandi/) (everyday errands, shopping and expenses)
- **In development:** [Plurami](https://tokrl.com/apps/plurami/), [ArtBranch](https://tokrl.com/apps/artbranch/), [Argute](https://tokrl.com/apps/argute/), [Heapad](https://tokrl.com/apps/heapad/)

## How the lab is built

Every app is its own repository. What they share lives in a few libraries and one release toolchain, so that a fix is made once and each app picks it up by version.

```mermaid
flowchart LR
    kit["TokrlKit<br/>shared Swift package"] --> apps["Mac and iPhone apps"]
    retally["Retally<br/>LLM recovery"] -.-> apps
    ci["TokrlCI<br/>checks and releases"] --> apps
    apps --> stores["App Store, Google Play,<br/>direct download"]
    ci --> status["local/check status<br/>on every commit"]
    web["tokrl.com<br/>site, API, admin"] --> apps
    stores --> web
```

### Shared libraries

| Library | What it is | Status |
| --- | --- | --- |
| **TokrlKit** | A Swift package of the parts every Mac and iPhone app used to copy from the one before. It is split into products, and an app links only the ones it needs: `Core` (About data, licence notices, folder bookmarks), `UI` (the About page, resizable split, Liquid Glass helpers), `Mac` (Settings window, Launch at Login, window handling, image viewers), `iOS`, `Updates` (Sparkle, direct-download builds only) and `AI`. | Private. Used by Octopulse, Voqey, ReadMachine and ArtBranch. |
| **TokrlKit AI** | Provider-neutral AI for apps: typed requests and errors, keys the user brings, stored in the Keychain, and adapters for Anthropic, OpenAI and Gemini. A ready-made settings page lets an app explain what it uses AI for. | Part of TokrlKit. |
| **[Retally](https://github.com/tokrl/retally)** | Resumable LLM requests for Swift. A workflow that fails on its fifth request reuses the four completed responses instead of paying for them again. | Public, early development. |

The rule for TokrlKit: it provides structure (windows, About, updates, AI plumbing); each app keeps its own content, texts and links, and the kit never contains an app’s name.

### Releases: TokrlCI

macOS runner minutes are scarce, so checks and releases run on the maintainer’s Mac with **TokrlCI**, a small set of scripts every project calls the same way (`scripts/tokrl`) and pins by version.

- `check` runs the tests and builds for iOS, macOS, Swift packages, Node and Android, then marks the pushed commit on GitHub with a `local/check` status.
- `appstore` archives, exports and uploads iPhone, Apple Watch and Mac builds to App Store Connect, with a timestamp as the build number so an upload never collides.
- `play` builds a signed Android App Bundle for Google Play.
- `release` does a direct macOS release: build, notarize, Sparkle appcast, website update and GitHub release.
- A shipped build must have its icon, and a direct build its update feed: the scripts stop otherwise.

### The website: tokrl.com

A TypeScript monorepo (pnpm and Turborepo) that owns everything public.

- **Site:** Astro with React islands, shadcn/ui and Tailwind. Each app’s overview, What’s New, Support and Privacy pages are generated from one data file, so every policy and release note has a single source.
- **Backend:** one small API on AWS Lambda (Hono) with a single DynamoDB table. It serves waitlists and update subscriptions, and a private admin that sends email to subscribers.
- **Infrastructure as code:** one AWS CDK stack: a private S3 bucket behind CloudFront, certificate, DNS, the API, the admin’s sign-in (Cognito) and the GitHub Actions role.
- **Deployment:** GitHub Actions deploys with short-lived credentials (OIDC), so no long-lived AWS keys are stored. Every deployment is named by its commit at `/release.json` and smoke-tested, with a documented rollback.
- **Process:** GitHub Issues are the single source of truth for what the site should do. Every behavior change starts as an issue and lands in a pull request that links it. Accessibility and performance budgets run in CI and block a deployment when they fail.

### Distribution

Mac apps ship through the Mac App Store and, where it makes sense, as notarized direct downloads that update with Sparkle. iPhone and Apple Watch apps ship through the App Store, and Android through Google Play. Apps are local-first: no account or server unless a feature needs one, and no analytics.
