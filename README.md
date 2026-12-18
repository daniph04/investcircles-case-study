<a href="assets/investcircles-simulator-demo.mp4"><img src="assets/banner.svg" width="100%" alt="InvestCircles: talk about investments in private groups, and choose what each group sees. Archived product case."></a>

<p align="center">
  <a href="assets/investcircles-simulator-demo.mp4"><img src="assets/btn-video.svg" height="36" alt="Watch the walkthrough"></a>
  <a href="docs/PRODUCT_DECISIONS.md"><img src="assets/btn-docs.svg" height="36" alt="Product decisions"></a>
  <a href="https://daniph04.github.io"><img src="assets/btn-dani.svg" height="36" alt="Ask DANI about it"></a>
</p>

# InvestCircles

A web and iOS product I developed for discussing investments in private groups while choosing which portfolio information each group can see.

**Archived product, March–August 2026.** The live application has been retired. [investcircles.com](https://investcircles.com) now presents the case study. The iOS app was tested in Simulator and was not published in the App Store.

## See it

**[Watch the simulator walkthrough](assets/investcircles-simulator-demo.mp4)**

<p align="center">
  <img src="assets/simulator-home.jpg" alt="InvestCircles portfolio home with synthetic demo balances" width="42%">
  <img src="assets/simulator-privacy.jpg" alt="Controls for deciding which portfolio information a private group can see" width="42%">
</p>

All screenshots and video use a synthetic account. The figures, transactions and conversations are demonstration data.

## What I built and decided

- Defined the concept, user journeys, product rules and acceptance criteria, then directed an AI-assisted build using **Next.js, React, TypeScript, Supabase/PostgreSQL and Capacitor**.
- Brought holdings, transaction history, market events and group discussion into one product. Statement imports and broker connections were designed for read-only access, rather than placing orders.
- Made visibility a rule in the data layer, with separate controls for holdings, percentages and amounts, rather than simply hiding numbers on screen.
- Worked through incomplete transaction histories and conflicting market-event data. Where the evidence was incomplete, the product was meant to show that instead of inventing a confident explanation.
- Reviewed generated changes, traced failures across the interface and data layer, tested edge cases and documented the release checks.

## Engineering record

The **10 August 2026** local verification recorded **194 passing TypeScript tests**, passing type and lint checks, a production web build and unsigned iOS Simulator builds. These are results for a dated build, not a measure of adoption or production reliability.

The implementation was substantially AI-assisted. My contribution was the product direction, requirements, review, testing and decisions about the result.

## Explore the details

- [Product decisions](docs/PRODUCT_DECISIONS.md)
- [Architecture and data-access rules](docs/ARCHITECTURE.md)
- [Verification record and limitations](docs/EVIDENCE.md)
- [AI-assisted development](docs/AI_ASSISTANCE.md)
- [Media provenance and additional screens](docs/MEDIA.md)

The source and private working archive remain private. This repository contains the public case study and synthetic media.
