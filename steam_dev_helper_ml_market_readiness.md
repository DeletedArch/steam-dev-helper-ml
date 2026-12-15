# Steam Dev Helper ML — Market Readiness

**Current Stage:** Functional Prototype / Early Beta

## Market Readiness Scorecard

| Dimension | Current Status | Key Gap to Close |
| :--- | :--- | :--- |
| **Core ML Product** | Medium-High | Needs confidence scores and "why" explanations, not just a single tier output. |
| **UX & Input Flow** | Medium | 10-feature input needs Steam tag autocomplete and defaults for first-time devs. |
| **Infrastructure** | Low-Medium | 256 MB RAM free-tier limits risk OOM crashes under concurrent FastAPI + SVC load. |
| **Market Demand** | High (Niche) | Indie devs struggle with pricing, especially pre-launch before wishlist velocity exists. |
| **Monetization Fit** | Low (As-Is) | Single-use pricing tool won't sustain monthly subscriptions; needs a one-off or bundled model. |

## Current Readiness Breakdown

* **Core ML Product:** Trained RBF SVC model is operational with ~70–75% top-1 accuracy using 10 pre-launch metadata features. Outputs a single price-tier classification without probability distributions or comparable titles.
* **UX & Input Flow:** Working Tailwind frontend captures all 10 model inputs manually. Lacks Steam tag autocomplete and explicit cold-start handling for first-time or self-published developers.
* **Infrastructure:** Backend runs on FastAPI + Uvicorn serving the serialized scikit-learn model within a 256 MB RAM free-tier ceiling. No rate limiting, load testing, or memory profiling under concurrent requests is in place.
* **Market Demand:** Targets an active pain point among indie developers who need pre-launch pricing benchmarks before wishlist or post-launch sales data exists.
* **Monetization Fit:** Operates as a standalone, single-use prediction tool with no billing layer, usage gating, or repeat-visit workflow.