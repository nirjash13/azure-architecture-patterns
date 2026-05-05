# azure-architecture-patterns

> Battle-tested Azure architecture patterns from real projects.
> Curated by [Safkat Nirjash](https://nirjash.com) — Senior .NET / Azure Architect.

Most "Azure pattern" docs are theoretical. This repo is the opposite: each pattern here came out of an actual production system I shipped or helped fix — with the failure mode that pushed us to it, the trade-off we accepted, and the operational consequences three months later.

## Patterns

| # | Pattern | Origin |
|---|---------|--------|
| 01 | Outbox pattern | AML/BSA compliance — guaranteed event delivery for audit trails |
| 02 | Saga (orchestration) | Loyalty platform — multi-step refund workflow |
| 03 | Idempotent consumers | Payment retries causing double-charges |
| 04 | Strangler fig | Monolith → microservices migration over 18 months |
| 05 | Cache-aside with stampede protection | Real-time pricing, 500K daily lookups |
| 06 | Bulkhead isolation | A noisy tenant taking down shared infrastructure |
| 07 | Circuit breaker with fallback | Third-party FX rates API outage |
| 08 | Event sourcing for audit | Regulated industries (healthcare, finance) |

(Adding more as I ship them. Star to follow.)

## How to read each pattern

Every pattern doc follows the same shape:

1. **The problem** — what was breaking, with concrete numbers
2. **The pattern** — diagram + 5-line explanation
3. **The Azure-specific recipe** — exact services, with config
4. **The trade-off** — what you give up
5. **The operational reality** — what hurts at 3am six months in

## Why this exists

Azure has 200+ services and the docs read like a catalog. When you're three weeks into building something and it's not working, you don't need the catalog — you need someone who's already shipped it to tell you which 4 services to wire together and what to watch out for. That's what's here.

## License

CC BY 4.0 for the docs, MIT for any sample code.

## About

Safkat Nirjash — 13+ years in production .NET on Azure. Currently AI Engineering Lead at Inument/Gifty. AZ-305 + AI-102 + AWS SAP. [nirjash.com](https://nirjash.com)
