# "Try all four codes" — generator advice that burns your attempts

A Huawei unlock-code generator page now ranking in search is unusually honest about its own limits — and still gives one dangerous instruction. It computes the four old offline codes (V1, V2, V3/201 and the flash code) from an IMEI and tells owners: nothing in the IMEI says which one your device uses, so try them in the order shown; one will be accepted, the rest rejected.

On a router with a limited attempts counter, "try them all" is how a fixable lock becomes permanent.

## What the page itself admits

- Those four algorithms belong to roughly 2008–2015 hardware: E-series dongles and B-series home routers of that era.
- From roughly 2015 onwards Huawei moved to server-side, per-device codes — and no offline generator, that page included, can produce those.
- Most Huawei devices allow around ten wrong unlock attempts before the unlock function is disabled permanently.
- The flash code is not an unlock code at all; it authorises firmware writes.

Current 5G CPE models (H112, H122, H138, H155, H158, H312, N5368X and friends) ask for a per-IMEI 16-digit V5 code. None of the four generated 8-digit codes is that code. Entering them anyway does not test anything — it spends attempts. Three or four "tests" can be a third of your total budget gone before a correct code ever arrives.

## The safe order instead

1. Foreign SIM in, open `192.168.8.1`, log in as admin. Read the prompt: how many digits does it ask for, and how many attempts remain?
2. **16 digits** = V5 generation. No calculator or generator produces it; the code is sourced per IMEI. Do not enter any 8-digit code.
3. **8 digits** on a genuinely old dongle/router = the V1/V2/V3 era. Even then, identify the exact model and era first instead of trying all three — each wrong entry counts.
4. Never enter a flash code on a simlock prompt, and never enter a simlock code where firmware is asking for a flash code. See [Code rejected? It may be the wrong code type](18-wrong-code-type-nck-sp-pin.md).
5. Attempts already low or zero? Stop. A correct code needs a live prompt to go into — see [Unlock code field greyed out — is it hard-locked?](14-greyed-out-unlock-field.md).

## B2328 / B2338 / B2368 / B900 note

Current unlock guides for the B2328, B2338, B2368 and B900 families (including B2338-168, B2338-68, B900-230, B2368-A01) describe the same pattern as the 5G models: carrier-locked units, a 16-digit V5 code entered at `192.168.8.1` with a foreign SIM in, permanent after entry. Exact sub-variant decides support, so send the full model from the label for a check before paying anyone — and check attempts first, because these units are often second-hand with unknown history.

Sources: [Huawei unlock code generator page](https://rjovieira.github.io/unlockgen/), [B2328/B2338/B2368/B900 V5 guide](https://techunlockhub.com/how-to-unlock-huawei-b2328-b2328-42-b2338-b2338-168-b2338-68-b2368-b900-b900-230-routers/), [Huawei V5 calculator guide](https://techunlockhub.com/huawei-v5-unlock-code-calculator/)

**Order a code privately:** Telegram **@RemotePro** or **serversupdep@gmail.com** — exact model + IMEI there, never in public. Price by DM only, confirmed before payment. Refund if no code can be sourced.
