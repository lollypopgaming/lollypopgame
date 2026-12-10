# Lolly Pop Gaming — development brief
Build a production-quality, responsive entertainment-only arcade. Existing index.html is a disposable demo, not production code.
## Nonnegotiable rules
No cash payouts, merchandise, prizes, withdrawals, transfers between players, or redemption for anything of value. Virtual credits have no monetary value. Target price $1 per purchased entertainment credit; keep live billing disabled until processor approval, legal review, and security testing. Prefer transparent fixed-price skill gameplay; review chance-based paid gameplay and consumer protection requirements before release.
## Product
Original pink, purple, green, orange and white brand; polished animated lobby, game thumbnails, sound controls, accessibility and mobile touch support. Build 30+ distinct original games over successive milestones, including fish-target skill games, underwater arcade games, matching, bubble shooters, puzzles, racing, and virtual reel/wheel demos. No copied McLuck assets or code. Use original or appropriately licensed art and audio.
Player registration, secure sessions, credit history, account controls, spending limits and clear pricing. Private owner dashboard with audited administrative credit grants, game catalog, player management, revenue reporting and operator management. White-label tenant isolation, separate branding and operator dashboards. Responsive web and installable PWA first; native app packaging later subject to store review.
## Engineering
Choose and document a maintainable stack. Server-authoritative credit ledger with atomic transactions, idempotency, authorization, tenant isolation, rate limits, audit logs, secure password handling or managed identity, backups and monitoring. Never commit secrets. Use sandbox payment integration only. Test authorization, ledger concurrency, webhook replay, cross-tenant isolation, mobile layouts, accessibility and game logic. Keep repository private before adding proprietary assets.
## Milestones
1. Scaffold application, design system, polished lobby, original assets and automated CI.
2. Implement and test initial skill game engine and game catalog.
3. Secure backend, authentication, ledger and owner dashboard.
4. Expand catalog and implement tenant management.
5. Sandbox billing, PWA, security review, performance and accessibility tests.
6. Deployment and release only after owner approval and independent legal/security review.
Report actual test results and unfinished features; do not claim production readiness without evidence. Work incrementally with commits and clear setup instructions. Do not enable real billing or deploy publicly without explicit owner approval.
