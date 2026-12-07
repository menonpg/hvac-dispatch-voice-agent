# Riley (HVAC Dispatch Voice Agent) — Pricing Analysis & Recommendation

**Date:** 2026-12-03 (revised same day — initial $99-349 tiers were underpriced vs. market)

## Competitive landscape (verified via web search)

| Competitor | Model | Price |
|---|---|---|
| **Goodcall** | Per unique customer/mo | Starter $59-79 (100 customers), Growth $129 (250), Scale $249 (500) — unlimited minutes |
| **Retell AI** (via answering-service roundup) | Per minute bucket | Professional $49/mo (250 min, msg-taking only), Scale $149/mo (1,000 min + booking/transfer), Growth $299/mo (2,000 min + CRM) |
| **Rosie** | Per minute bucket | $49-$299/mo |
| **Smith.ai (AI tier)** | Per call, booking as add-on | From $95/mo base; $1.50/booked appointment add-on |
| **My AI Front Desk / Voksha** | Flat | ~$99/mo "business-in-a-box" |
| **Answered HVAC** (HVAC-specific competitor) | Setup + pay-per-booked-job | **$250 one-time start, then pay-per-booked-appointment** (no monthly fee) |
| **"AI-powered plans" industry-wide (BackOps Advantage survey)** | Flat monthly | **$697–$2,197/mo** |
| **Traditional live-agent monthly plans** | Flat monthly | $250–$1,200/mo |
| **Pay-per-call industry rate** | Per minute | $1.50–$3.00/min |
| **ServiceTitan's own AI dispatch add-ons** | Per user/mo, bundled into Pro/Premium tiers | $50-$250/user/mo on top of base ($5,250+/mo all-in for a mid-size shop) |

**Revised takeaway:** My first pass ($99-349/mo) badly undershot the market. HVAC-specific AI answering/dispatch products are routinely priced **$697-$2,197/mo**, and pay-per-call runs $1.50-$3.00/min — 15-30x our actual VAPI cost basis. HVAC shop owners are used to a $250-$1,200/mo live-answering-service baseline already, so "AI for $99" undersells the value and leaves huge margin on the table. There's also a **pay-per-booked-job** model (Answered HVAC: $250 setup + per-job fee) that completely sidesteps the "is this worth the monthly cost" hesitation — this is worth offering as an alternative, not just subscription tiers.

## Our cost basis (unchanged — verified from vapi.ai/pricing)

Per-minute model costs (mid-range): Deepgram ~$0.0099 + GPT-4o ~$0.02 + 11labs ~$0.019 = **~$0.049/min**. Platform hosting: $0.05/min pay-as-you-go OR $29/mo flat Core plan. All-in: **~$0.099/min (pay-as-you-go)** or **~$0.049/min + $29/mo (Core plan)**.

Average HVAC call: ~3-4 min. A $697-$1,200/mo plan with ~2,000 min included still nets **80-90%+ gross margin** on the Core plan — this is a much healthier business than the original $99-349 tiers (43-70% margin).

## Recommended pricing — TWO options, offered side by side

### Option 1: Subscription tiers (revised upward)

| Tier | Price | Included minutes | Overage | Target customer |
|---|---|---|---|---|
| **Starter** | $498/mo | 400 min (~100-130 calls) | $0.60/min | 1-3 truck solo/small shops replacing a basic answering service |
| **Growth** | $997/mo | 1,200 min (~300-400 calls) | $0.50/min | 4-10 truck shops, single location |
| **Pro** | $1,697/mo | 3,000 min (~750-1,000 calls) | $0.40/min | Multi-location or high call volume (10+ trucks) |
| **CRM Integration** | +$250 one-time setup | — | — | ServiceTitan/Housecall Pro/Jobber live adapter wiring |

Margin check (Core plan hosting, $29/mo + $0.049/min model cost):
- Starter: 400×$0.049+$29 = $48.60 cost → $498 price = **~84% gross margin**
- Growth: 1,200×$0.049+$29 = $87.80 cost → $997 price = **~91% gross margin**
- Pro: 3,000×$0.049+$29 = $176 cost → $1,697 price = **~90% gross margin**

This directly undercuts the $697-$2,197/mo "AI-powered plan" industry range while still pricing like a premium product, not a commodity tool — and massively outperforms a live answering service ($250-$1,200/mo) on capability (24/7, instant, CRM-integrated, emergency triage) at a comparable or lower price point.

### Option 2: Pay-per-booked-job (performance pricing, zero/low monthly commitment)

| Plan | Setup | Per booked job/work order | Notes |
|---|---|---|---|
| **Pay-as-you-grow** | $250 one-time setup | **$15 per booked work order** (missed/non-booked calls are free) | No monthly fee — you only pay when Riley actually books a job. Best for owners skeptical of a recurring AI line-item. |

Why $15/booked job works: at even a conservative $150 average ticket, a $15 cost-per-booking is a **10% acquisition cost** — far cheaper than most lead-gen/ad spend, and it's directly tied to Riley producing a result, not just "answering the phone." Mirrors Answered HVAC's own model (which charges a similar $250 start + per-job fee) and Smith.ai's $1.50/booked-appointment add-on concept, scaled up to reflect that Riley is doing full triage + CRM booking, not just message-taking.

## Why offer both
- **Subscription tiers** are better for shops with predictable, decent call volume — flat cost, easiest to budget, best margin per customer over time.
- **Pay-per-job** removes the single biggest objection ("what if it doesn't work / what if no one calls") for skeptical or lower-volume shops — makes the first "yes" much easier to get, and converts naturally to a subscription tier once volume justifies it.
- Presenting both on the site also signals confidence (willing to be paid on performance) which builds trust with an audience wary of AI sales pitches.

## Suggested next steps
1. ✅ Update `hvac.themenonlab.com` pricing section with both options side by side.
2. Add CRM integration as a clearly-priced add-on on both paths.
3. Consider a **14-day free trial** (first X calls free) on the subscription path specifically, since pay-per-job already removes most of that risk.
