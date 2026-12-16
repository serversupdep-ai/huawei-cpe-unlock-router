# Code rejected? It may be the wrong code type — NCK vs SP key vs SIM PIN

Unlock service pages and forum threads keep surfacing the same failure: a code is entered, the router rejects it, and the owner assumes the code (or the seller) is fake. Sometimes it is. But often the problem is code *type* — several different locks can sit on one device, and each wants a different code:

1. **Network unlock code (NCK / V5)** — removes the carrier simlock. On current Huawei/Brovi 5G CPE models (H122, H155, H158, H312 and friends) this is a per-IMEI 16-digit V5 code, entered with a foreign SIM in, usually via the admin page at `192.168.8.1`.
2. **Service provider key (SP key)** — a second, separate lock some carriers activate on top of the network lock. Unlocking pages note carriers may enable it rarely; if your prompt asks for an SP/service-provider code after the network code, the NCK alone will not finish the job, and re-entering the NCK only burns attempts.
3. **SIM PIN / PUK** — protects the SIM card itself, not the router. A PIN prompt after inserting a new SIM is the SIM asking, and the PUK comes from the SIM's own carrier. Neither unlocks a simlocked router.
4. **Bootloader code** — the old 16-digit code for bootloader unlocking (public service ended in 2018). Same length as a V5 network code, completely different lock; entering one on a simlock prompt wastes an attempt.

## Before entering anything

- **Read the exact prompt wording** and note it down: network unlock, service provider, SIM PIN, or something else? Sellers and carrier support both need this to send the right code.
- **Check attempts remaining.** Huawei's SIM-lock FAQ notes generally a maximum of 10 attempts (varying by custom version); once the maximum is reached, the device can no longer be unlocked by code. A rejected code is a reason to stop and identify the lock, not to try the next guess.
- **Free calculators do not fix this.** The calculator pages still ranking in search produce 8-digit v1/v2 codes for older modems. On a 16-digit V5 prompt — or an SP prompt — their output is simply a wrong entry that spends an attempt.
- **Second-hand unit?** Ask the seller which prompt it shows and how many attempts remain before you buy. Attempts spent by a previous owner do not come back.

We do not offer firmware flashing, IMEI changing, or help with lost/stolen/blocked devices. If your unit asks for a network code and attempts remain, a per-IMEI simlock code is the clean route — and if it asks for something else, we will tell you before you pay, not after.

## Order a code privately

Telegram **@RemotePro** or **serversupdep@gmail.com** — send exact model + IMEI there, never in public. Also tell us: carrier, exact prompt wording, and attempts remaining. Price by DM only, confirmed before payment. Refund if no code can be sourced.

Sources: [Huawei V5 unlock guide for 5G CPE routers](https://techunlockhub.com/how-to-unlock-huawei-h112-370-h112-372-h112-380-h122-373-h122-379-h138-380-h155-381-h158-381-h312-371-n5368x-5g-cpe-routers/), [Huawei SIM network unlock codes](https://www.simunlock.com/huawei-network-unlock.html), [router unlock calculator — v1/v2 only](https://2clickkit.app/tools/developer/router-unlock/).
