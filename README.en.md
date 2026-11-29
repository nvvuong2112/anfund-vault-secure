# AnFund

> **Connecting capital, elevating ambition** — an open-source reference for reverse-auction lending in Vietnam.

[Tiếng Việt](README.md)

> [!IMPORTANT]
> AnFund is a **product concept and open-source reference implementation**, not a bank, finance company or credit institution. It does not extend credit, take deposits or move real money. The `/demo` route runs entirely on in-browser sample data.

## Why this exists

In Vietnam, retail and small-business borrowers usually go looking for capital one lender at a time, and the lender sets the price. Since July 2025, Decree 94/2025/NĐ-CP has opened a controlled regulatory sandbox for peer-to-peer (P2P) lending, run by the State Bank of Vietnam. Teams building in that sandbox have little shared, open code to start from: Vietnamese-language UX, VND formatting, rate conventions and an auction model that a borrower can actually understand.

AnFund flips the usual flow. A verified borrower opens a time-boxed auction; funds, companies and individuals compete by lowering their rate; the borrower picks the best overall offer, not just the cheapest.

The project is designed by a working retail-credit officer at a Vietnamese commercial bank, so the business rules come from day-to-day lending practice rather than from guesswork.

## Core business rules

| Rule                                   | Value                                     |
| -------------------------------------- | ----------------------------------------- |
| Minimum auction length                 | **8 hours**                               |
| Application lead time and verification | **5 days** / at least **5 business days** |

Flow: submit profile at T-5 → AnFund verifies by T-0 → auction opens for at least 8 hours → match and sign.

Both constants live at the bottom of [`src/components/demo/types.ts`](src/components/demo/types.ts).

## Quick start

```bash
bun install
npm run dev     # http://localhost:8080
npm run check   # typecheck + lint + unit tests
```

| Route   | What it shows                                                        |
| ------- | -------------------------------------------------------------------- |
| `/`     | Landing page (14 sections, Vietnamese)                               |
| `/demo` | Interactive demo: borrower, auction floor and lender on three phones |

## Roadmap

- [x] Landing page and interactive three-role demo
- [x] Unit tests (Vitest) and end-to-end tests (Playwright)
- [ ] Extract VND / interest-rate / countdown helpers into a standalone, reusable package
- [ ] Offer-ranking rules that weigh rate, term, collateral and conditions, documented and tested
- [ ] AI layer built on Claude (Anthropic) — see [docs/AI-ARCHITECTURE.md](docs/AI-ARCHITECTURE.md)
- [ ] Compliance notes for the P2P sandbox and Vietnam's Personal Data Protection Law (Law 91/2025/QH15)

## Contributing

Contributions are welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Issues labelled `good first issue` are a good place to start.

## Built with Claude

Most of this codebase was written with [Claude Code](https://claude.com/claude-code), directed by a banker without formal computer-science training. [`CLAUDE.md`](CLAUDE.md) records the conventions used. AnFund plans to use Claude as its AI infrastructure when the AI layer is built.

## License

Code: [Apache-2.0](LICENSE). The AnFund name, logo and the "Rồng Việt" brand assets are **not** covered by the code license — see [TRADEMARK.md](TRADEMARK.md).
