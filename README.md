# Huawei CPE Unlock Router — Simlock / Network Unlock Code Discussion

Discussion only about Huawei CPE unlock routers — and how to get a working SIM lock (simlock) code for one.

**🛒 Order online (check model, pay USDT/BTC/LTC, submit order): [https://serversupdep-ai.github.io/huawei-cpe-unlock-router/](https://serversupdep-ai.github.io/huawei-cpe-unlock-router/)**

**Locked router? Start here:** [**Sales page — order an unlock code**](SALES.md) · [How to check if your router is network locked](topics/09-how-to-check-if-locked.md) · [Unlock code FAQ](topics/08-faq-simlock-code.md) · [Supported 5G models](topics/models/README.md) · [Unlock by carrier](topics/carriers/README.md)

**Order a code privately:** Telegram **@RemotePro** or **serversupdep@gmail.com** — send exact model + IMEI there, never in public. Price by DM only, confirmed before payment; refund if no code can be sourced.

This repo is for discussion, not for free code generators, firmware dumps, or IMEI changing.

## What this repo is for

- Which Huawei CPE router you have, and whether it can be unlocked by code
- V4 vs V5 codes: 8-digit vs 16-digit, and how to tell which one your router asks for
- What to check before you order a code: exact model, IMEI, carrier, and remaining unlock attempts
- Sharing experiences: what worked, what didn't, and how long delivery took

## What this repo is NOT for

- Free V5 calculators or "free code" downloads — most use an old salt and fail on current firmware, and many bundle malware
- Posting your IMEI, serial number, or other device identifiers in public — never post those here
- IMEI changing, firmware flashing to bypass locks, or any other modification — that is out of scope here
- Stolen / blocked devices — a simlock code cannot unblock a device reported lost or stolen

## How unlocking by code works

1. Insert a SIM from a different carrier. The router will ask for a SIM lock / unlock code.
2. Find the exact model (on the label on the base/back, e.g. H122-373, B535-932) and the 15-digit IMEI (on the label, or in the admin page at `192.168.8.1` under Device Information).
3. Check how many unlock attempts you have left. Most Huawei modems lock after 3–10 wrong attempts, and a hard-locked device may need a paid firmware recovery. Do not guess codes.
4. Get a code made for that one IMEI. A code is per-device — it will not work on a second router, even of the same model.
5. Enter the code once, with the foreign SIM in. A successful V5 unlock is permanent and survives firmware updates and factory resets.

## How to get a simlock code

Send, privately — never in a public issue or discussion:

- Router model (exact, e.g. H122-373, B535-932, B628-350)
- 15-digit IMEI
- Carrier it is locked to, if you know it
- What the router asks for: an 8-digit code or a 16-digit code

Contact: **serversupdep@gmail.com**
Telegram: **@RemotePro**

You will get a reply with availability, price, and delivery time before any payment. Codes are normally delivered in 1–48 hours, depending on the model. If no code can be sourced for your IMEI, you get a refund.

**Payment options:** USDT (BEP20/ERC20/TRC20 — addresses on the [store page](https://serversupdep-ai.github.io/huawei-cpe-unlock-router/)) · BTC `bc1qg7vr65k6m0cx70df6rkpsjpkjzf6kalq28vp7y` · LTC `ltc1qwd5fy5wgymx0ywuxdy4er4ly2x6h9u8qhwqzge`

**Order first — do not pay yet.** Exact price and delivery are confirmed before payment. Verify the payment address on Telegram @RemotePro before sending.

## 5G router unlock — supported models

**Service status:** Stable, working 100%

Each supported 5G model has its own discussion topic in [topics/models/](topics/models/README.md) — Huawei H112-370 / H112-372 / H112-380, H122-372 / H122-373 / H122-379, Brovi H138-380, H151-370, H155-380 / H155-381 / H155-382 / H155-383, H158-381, H312-371, H312m-371, H352-381 / H352-382, H353-381, H362, N5368X, and H165-383.

## Discussion topics

Start in the `topics/` folder, or open a GitHub Discussion / Issue with the topic number in the title:

1. [V5 codes — why free calculators fail](topics/01-v5-codes.md)
2. [5G CPE Pro / Pro 2 — H112, H122, H155, H312, N5368X](topics/02-5g-cpe-pro.md)
3. [B535-932 and other 4G CPE routers](topics/03-b535-932.md)
4. [Carrier rebrands — B628-350, B2328, B2338, B2368, B900](topics/04-carrier-rebrands.md)
5. [SoftBank & Y!mobile Japan — V4 vs V5](topics/05-softbank-ymobile.md)
6. [Trust and safe unlocking — attempts, scams, and refunds](topics/06-trust-and-safe-unlocking.md)
7. [Forum news — December 2026](topics/07-forum-news-december-2026.md) — B535-932 code-vs-openline confusion, H155-381/H122-373 demand, price and trust debate, free V5 calculators, second-hand locked units, and newer variants (H153-381, H155-385)
8. [Simlock code FAQ](topics/08-faq-simlock-code.md) — price, delivery, refund, attempts, V4 vs V5, carrier refusals
9. [How to check if your router is network locked](topics/09-how-to-check-if-locked.md) — the 2-minute foreign-SIM check
10. [Daily forum updates](topics/10-daily-forum-updates.md) — updated every day with what forums/groups are discussing
11. [Resellers & shops](topics/11-resellers.md) — wholesale code supply for locked stock
12. [Customer proof](topics/12-customer-proof.md) — real unlock reports, with permission
13. [Unlock by carrier](topics/carriers/README.md) — Zain, STC, Vodafone, Three UK, Globe, WE, du, Mobily
14. [App/carrier says "unlocked" but router asks for a code](topics/13-app-says-unlocked-but-asks-code.md) — H122-373 pattern, PIN/PUK vs 16-digit network code, attempts
15. [Unlock code field greyed out — is it hard-locked?](topics/14-greyed-out-unlock-field.md) — greyed box vs exhausted attempts, checklist before paying for a code
16. [ZLT S20 and firmware checks](topics/15-zlt-s20-and-firmware-checks.md) — ZLT S20 support, H155-381 firmware/system-info check, admin access vs simlock
17. [Carrier sent two codes — first one invalid](topics/16-carrier-sent-two-codes.md) — H122-373 two-code pattern, attempts safety, second-hand carrier refusals
18. [B535-932: admin access is not openline](topics/17-b535-932-admin-vs-openline.md) — admin menus vs band lock vs simlock, firmware-version check, never post IMEI/password publicly
19. [Code rejected? It may be the wrong code type](topics/18-wrong-code-type-nck-sp-pin.md) — NCK vs SP key vs SIM PIN/PUK vs bootloader code, read the prompt before spending attempts

20. [Unlocked but no internet? Check the APN](topics/19-unlocked-but-no-internet-apn.md) — simlock vs APN profile vs IP type (IPv4/IPv6), checklist after a successful unlock
21. ["Try all four codes" — generator advice that burns attempts](topics/20-try-all-four-codes.md) — V1/V2/V3/flash generators vs 16-digit V5, B2328/B2338/B2368/B900 note, read the prompt before spending attempts
22. ["Invalid SIM" but nowhere to enter a code](topics/21-no-unlock-prompt-invalid-sim.md) — no unlock prompt at all vs greyed-out field vs "Enter Unblock Code", checklist before paying for a code
23. ["Eligibility check" first, "premium service" later](topics/22-eligibility-check-premium-upsell.md) — H155-383/Zain upsell pattern in unlock-site reviews, one total price + refund rule in writing before paying
24. [Band lock, cell lock, location lock — none of them is a simlock](topics/23-band-location-lock-not-simlock.md) — band/cell selection vs carrier simlock vs SIM-side location/approved-device blocking (incl. H155-386 note), which lock do you have?
25. [Factory reset will not unlock your router](topics/24-factory-reset-wont-unlock.md) — reset clears settings only, simlock and attempts counter survive; a real unlock also survives resets
26. [Second-hand carrier router? Check you actually own it](topics/25-loaned-router-ownership-check.md) — loaned-equipment terms, proof of purchase, wrong-IMEI warning, checklist before paying to unlock a used unit
27. [Can't log in at 192.168.8.1? That is not a simlock](topics/26-admin-login-is-not-simlock.md) — Wi-Fi password vs admin login vs simlock, login lockout/one-session, H165-383/H168-383 variant check
28. [Buying a second-hand locked CPE: 5 checks before you pay the seller](topics/27-buying-second-hand-locked-cpe-checks.md) — exact label model, code prompt + attempts remaining, label/admin IMEI match (private), own-router only, bands/APN/SIM-plan check after unlocking

## Searches this repo answers

Huawei CPE unlock code · Brovi unlock code · H155-381 unlock · H122-373 unlock code · H112-372 network unlock · H158-381 V5 code · H312-371 unlock · N5368X unlock · B535-932 unlock code · Huawei 5G CPE Pro unlock · Zain / STC / Vodafone / Three / Globe / WE / du router unlock · Huawei V5 16-digit code · simlock code by IMEI · ZLT S20 unlock

When you post, include: exact model, carrier, what the router asks for (8 or 16 digits), and how many attempts are left. Do not include your IMEI.
