# Enterprises FS — B2B SaaS Studio & Trust Center

**Enterprises FS** builds deterministic, proof-first B2B SaaS tools powered exclusively by official public data sources and transparent billing.

- **Official Support:** `contato@meuelo.online`
- **Brazil Payments:** [Asaas](https://www.asaas.com/) (PIX, Credit Card & Boleto — 7-day CDC refund guarantee, cancel anytime)
- **Global Payments (USD):** [Paddle](https://www.paddle.com/) Merchant of Record (Apple Pay, PayPal & Credit Card — 14-day refund guarantee, cancel anytime)

---

## Live Production Products

| Product | Market | Purpose & Official Data Source | Live Free Diagnostic | Machine-Readable Info |
| :--- | :---: | :--- | :--- | :--- |
| **LicitaRadar AI** | Brazil (BRL) | Monitors public procurement tenders by CNPJ/CNAE directly from Brazil's official **PNCP (`pncp.gov.br`)** with AI PDF checklist extraction & winning-price history. | [licita.meuelo.online](https://licita.meuelo.online/) | [`llms.txt`](https://licita.meuelo.online/llms.txt) |
| **AccessGuard WCAG Patcher** | Global (USD) | Multi-page **W3C WCAG 2.1 AA / ADA / EAA** source-code scanner delivering copy-paste BEFORE/AFTER HTML patches (no cosmetic overlays). | [access.meuelo.online](https://access.meuelo.online/) | [`llms.txt`](https://access.meuelo.online/llms.txt) |
| **ComprasGuard NF-e Auditor** | Brazil (BRL) | Deterministic **SEFAZ NF-e XML** auditor detecting hidden supplier unit-price inflation (normalized kg/L), comparing suppliers & generating WhatsApp renegotiation scripts. | [compras.meuelo.online](https://compras.meuelo.online/auditoria-gratis) | [`llms.txt`](https://compras.meuelo.online/llms.txt) |
| **RevWatch Ads & Pixel Sentinel** | Global (USD) | 24/7 ad landing page & checkout monitor (HTTP, TTFB, Out-of-Stock, Meta Pixel, GA4, TikTok Pixel) with automatic double-check anti-false-positive alerts. | [revwatch.meuelo.online](https://revwatch.meuelo.online/) | [`llms.txt`](https://revwatch.meuelo.online/llms.txt) |
| **JusVigia · AlertaCNPJ** | Brazil (BRL) | Daily court-case monitor connected directly to Brazil's official **CNJ DataJud Public API**, translating judicial movements into plain Portuguese with SISBAJUD/risk alerts. | [jus.meuelo.online](https://jus.meuelo.online/) | [`llms.txt`](https://jus.meuelo.online/llms.txt) |

---

## Engineering & Security Guarantees

- **Zero Fabricated Data:** Every free diagnostic runs live against official public registries (PNCP, CNJ DataJud, W3C DOM checks, user-uploaded SEFAZ XMLs, live HTTP headers).
- **No Credit Card Storage:** Card numbers never touch Enterprises FS servers — all checkout flows are processed exclusively by certified gateways (Asaas in Brazil, Paddle globally).
- **Transparent Legal & Cancellation:** Every product publishes `/sobre`, `/terms`, `/privacy`, `/refund`, `/robots.txt`, `/sitemap.xml`, and `/llms.txt`.
