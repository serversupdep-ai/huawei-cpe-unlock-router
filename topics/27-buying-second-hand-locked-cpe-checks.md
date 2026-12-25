# Buying a second-hand locked CPE: 5 checks before you pay the seller

A locked Huawei/Brovi CPE router can be a good buy — if it is really the model in the listing, still has unlock attempts left, and will work on the SIM you plan to use. Check these five things *before* money changes hands, not after. A simlock code only removes the carrier lock on your own router; it cannot fix a wrong model, a burned attempts counter, or a unit that is lost, stolen, blocked, or still loaned by a carrier.

## 1. Exact model from the label, not the listing title

Listings often say "5G CPE Pro" for several different routers. Ask for a photo of the label on the base/back (cover the IMEI) and read the exact sub-variant: H122-373 is not H122-379, and H155-380 / H155-381 / H155-382 / H155-383 are different units. Code support is per exact model, so a neighbouring model's support proves nothing. Stable/working models we can check include Huawei H112-370/372/380, H122-372/373/379, H312-371, H312m-371, H352-381/382, H353-381, H362, N5368X, H165-383; Brovi H138-380, H151-370, H155-380/381/382/383, H158-381; and ZLT S20. Anything else: ask for a support check first, before paying the seller or anyone else.

## 2. Foreign SIM in: does it ask for a code, and how many attempts remain?

This is the single most important check. With a SIM from a different carrier inserted, a normally locked router asks for an unlock code (16 digits on current 5G CPE models) and shows attempts remaining. Ask the seller for a screenshot of that prompt — model and prompt only, no IMEI.

- **Prompt + attempts remaining** → a per-IMEI code is the normal route.
- **No prompt at all, just "Invalid SIM" / "No service"** → do not assume a code can be entered; check first whether the prompt is hidden by firmware or the block is something else.
- **Zero attempts / greyed-out field / "Enter Unblock Code"** → walk away or price it as parts. Guessing and generator codes are how attempts get burned; a factory reset does not restore them.

## 3. Label IMEI matches Device Information — checked privately

The code is made for one IMEI. Before buying, confirm the IMEI on the label matches the IMEI in Device Information at `192.168.8.1`, digit by digit. A mismatch means a swapped board, a relabelled unit, or a code that will not work. Never post the IMEI in a public listing, thread, or screenshot to check this — compare it in person or in a private message, and keep it private when you order.

Also confirm you can actually log in as admin with the label password. Without admin access you cannot see Device Information, the unlock prompt, or the APN settings you will need after unlocking. Wi-Fi password, admin password, and simlock are three different locks.

## 4. It is the seller's to sell — own-router only

Ask plainly: bought outright, or supplied on a contract/loan? Some carrier hubs remain the carrier's property with a return expected, even after the contract ends. An unlock code does not transfer ownership, and no code can unblock a device reported lost or stolen. This service is for your own router only — not lost/stolen/blocked units, and no IMEI changing. If the seller cannot explain where the unit came from, that is your answer. See also: [Second-hand carrier router? Check you actually own it](25-loaned-router-ownership-check.md).

## 5. Will it work on your SIM after unlocking?

Unlocked does not automatically mean online. Before buying, check:

- **Bands:** does this sub-variant support the 4G/5G bands your carrier uses where you live? A router unlocked for another country's bands can connect slowly or not at all.
- **SIM/plan type:** some fixed-wireless SIMs are tied to an address, tower, or approved-device list. That block is on the SIM side; no router code removes it.
- **APN:** after a successful unlock you may still need your carrier's APN profile (and the right IP type) before internet works. That is a settings step, not a second lock.
- **Basics:** correct power adapter, SIM tray present and undamaged, and the SIM size your carrier issues fits.

## Before you pay anyone for a code

Exact model first, then prompt type and attempts remaining, then price and delivery confirmed in writing before payment. Order first — do not pay yet. If no code can be sourced for that IMEI, you get a full refund.

**Order a code privately:** Telegram **@RemotePro** or **serversupdep@gmail.com** — exact model + IMEI there, never in public. Price by DM only, confirmed before payment. Refund if no code can be sourced. Store: https://serversupdep-ai.github.io/huawei-cpe-unlock-router/

Discussion: buying a locked CPE second-hand — which check saved you, or which one did you skip? Exact model + original carrier + attempts remaining, no IMEI in public.
