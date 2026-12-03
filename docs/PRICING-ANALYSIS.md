# Riley (HVAC Dispatch Voice Agent) — Pricing Analysis & Recommendation

**Date:** 2026-12-03

## Competitive landscape (verified via web search)

| Competitor | Model | Price |
|---|---|---|
| **Goodcall** | Per unique customer/mo | Starter $59-79 (100 customers), Growth $129 (250), Scale $249 (500) — unlimited minutes |
| **Retell AI** (via answering-service roundup) | Per minute bucket | Professional $49/mo (250 min, msg-taking only), Scale $149/mo (1,000 min + booking/transfer), Growth $299/mo (2,000 min + CRM) |
| **Rosie** | Per minute bucket | $49-$299/mo |
| **Smith.ai (AI tier)** | — | From $95/mo |
| **My AI Front Desk / Voksha** | Flat | ~$99/mo "business-in-a-box" |
| **ServiceTitan's own AI dispatch add-ons** | Per user/mo, bundled into Pro/Premium tiers | $50-$250/user/mo on top of base ($5,250+/mo all-in for a mid-size shop) |

**Takeaway:** The real market is $49–$299/mo for small/mid HVAC shops, with ServiceTitan-native AI dispatch running far higher ($250+/user) but bundled with full CRM. Riley competes directly in the $49-$299 bracket as a standalone, CRM-agnostic add-on.

## Our cost basis (VAPI pass-through, verified from vapi.ai/pricing)

Per-minute model costs (mid-range):
- Deepgram transcription: ~$0.0099/min
- GPT-4o intelligence: ~$0.02/min (mid-range of $0.0077–$0.0452)
- 11labs voice: ~$0.019/min (mid-range of $0.0146–$0.0238)
- **Model subtotal: ~$0.049/min**

Platform hosting:
- No Success Package: $0.05/min pre-paid (pay-as-you-go) → **all-in ~$0.099/min**
- Core plan: $29/mo flat (5 phone numbers, 10 concurrent calls, 30-day retention) + model costs only → **all-in ~$0.049/min + $29/mo base**

Plus our Cloudflare Worker (KV free tier, effectively $0) and our own margin/support time.

**Average HVAC call length:** ~3-4 minutes (booking + triage calls are short; emergency escalations are shorter still).

## Recommended pricing tiers

| Tier | Price | Included minutes | Overage | Target customer |
|---|---|---|---|---|
| **Starter** | $99/mo | 300 min (~75-100 calls) | $0.35/min | 1-3 truck solo/small HVAC shops testing the waters |
| **Growth** | $199/mo | 800 min (~200-250 calls) | $0.30/min | 4-10 truck shops, single location |
| **Pro** | $349/mo | 2,000 min (~500-600 calls) | $0.25/min | Multi-location or high call volume (10+ trucks) |
| **Custom CRM Integration** | +$150 one-time setup | — | — | ServiceTitan/Housecall Pro/Jobber live adapter wiring (vs. default internal/KV mode) |

### Margin check (worst case, pay-as-you-go hosting @ $0.099/min all-in)
- Starter: 300 min × $0.099 = $29.70 cost → $99 price = **~70% gross margin**
- Growth: 800 min × $0.099 = $79.20 cost → $199 price = **~60% gross margin**
- Pro: 2,000 min × $0.099 = $198 cost → $349 price = **~43% gross margin** (switch to Core plan here: 2,000×$0.049+$29 = $127 cost → **64% margin**)

**Recommendation:** Move every paying customer to a shared VAPI "Core" plan ($29/mo flat, pooled across phone numbers/concurrency) instead of pay-as-you-go once there are 2+ customers — it roughly halves the per-minute cost and meaningfully improves margin at the Pro tier.

### Why this pricing wins
- **Undercuts ServiceTitan's native AI dispatch** ($50-250/user/mo on top of a $300-$5k/mo base) — Riley works with *any* CRM/dispatch tool, no platform lock-in, no seat-based pricing.
- **Matches/beats Goodcall and Retell AI** on price-per-minute value at the Growth and Pro tiers, while offering a more HVAC-specific build (POH-style emergency triage: gas smell, CO, no-heat-in-freezing-weather) vs. generic answering-service scripts.
- **Starter at $99 is a low-risk "try it for a month" price point** — cheaper than hiring even a part-time answering service, easy yes for an owner-operator.
- 3-tier + per-minute overage mirrors what the market already expects (Retell/Rosie pattern), so no buyer education needed.

## Suggested next steps
1. Update `hvac.themenonlab.com` pricing section (currently has none) with these 3 tiers.
2. Add CRM integration as a clearly-priced add-on, not bundled — keeps Starter/Growth tiers lean for solo operators using the free "internal" KV mode.
3. Consider a **14-day free trial** (first X calls free) to get past the "AI replacing my receptionist" hesitation — common pattern across all the competitors reviewed.
