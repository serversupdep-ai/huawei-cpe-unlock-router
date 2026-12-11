# App or carrier says "unlocked" — but the router still asks for a code

A recurring forum pattern with Huawei 5G CPE routers, especially the **H122-373 (5G CPE Pro 2)**: the carrier's support team — or even the Huawei AI Life app — says the router is unlocked, yet inserting another network's SIM brings up a prompt asking for a **16-digit network unlock code**, with a limited number of attempts remaining.

## Why this happens

- **Carrier policy is not the same as the device state.** A carrier may have a general "we don't lock devices" policy while a specific batch of hubs still shipped with a simlock active. Front-line staff checking an account screen may not see the lock that the router itself enforces.
- **The app can disagree with the router.** Owners report AI Life showing "unlocked" while the web interface still demands a code for a foreign SIM. The prompt on the router is the ground truth — if it asks for a code, it is locked.
- **A SIM PIN or PUK is not the network unlock code.** The 16-digit code the CPE asks for is a different thing from the 4-digit SIM PIN and the 8-digit PUK. Entering PIN/PUK guesses burns unlock attempts.

## What to do

1. Insert a SIM from a different network and open the router admin page (usually `192.168.8.1`).
2. Note exactly what it asks for: 8-digit or 16-digit code, and **how many attempts remain**. Do not guess — wrong entries consume attempts, and at zero attempts a code can no longer help.
3. Screenshot the prompt (without showing your IMEI) if you need to convince carrier support or a seller that the unit really is locked.
4. If the carrier refuses or cannot produce the code — common for second-hand units where you are not the original account holder — a per-IMEI code can normally be sourced for supported models.

## Order a code privately

Telegram **@RemotePro** or **serversupdep@gmail.com** — send exact model + IMEI there, never in public. Price by DM only, confirmed in writing before payment, including delivery time and what happens if no code can be sourced (refund). Check your attempts remaining before ordering.

## Discussion

Has your carrier or the AI Life app told you "unlocked" while the router still asks for a code? Post your model + carrier + attempts remaining (no IMEI) — it helps the next buyer recognise the pattern.

Sources: [Three Community — unlock code discussion (H122-373)](https://community.three.co.uk/t5/forums/forumtopicprintpage/board-id/account/message-id/9647/print-single-message/false/page/1), [ISPreview — Three 5G CPE Pro 2 unlock](https://www.ispreview.co.uk/talk/threads/three-5g-cpe-pro-2-unlock-any-ideas.37793/)
