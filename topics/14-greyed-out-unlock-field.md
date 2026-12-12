# Unlock code field greyed out — is it hard-locked?

A recurring forum argument on Three/Vodafone 5G CPE units: the owner opens the admin page with a foreign SIM inserted, finds the unlock-code box greyed out, and gets two opposite answers — "it stays greyed until the carrier activates it" versus "greyed out means the attempts are exhausted and there is no way back." Both cannot be right for every unit, and guessing wrong is expensive.

## What a greyed-out field can mean

- **No foreign SIM detected** — with the original carrier's SIM (or no SIM), many firmwares hide or disable the code entry because no lock prompt is triggered. Insert a SIM from a different network, reboot, then check again.
- **Not logged in as admin** — the lock status may be visible while code entry needs the admin password from the label.
- **Attempts exhausted** — if wrong codes were entered until the counter hit zero, the prompt can disappear or stay disabled. Forum reports describe exactly this after a carrier or previous owner burned all 10 attempts; at that point a correct code has nowhere to go.
- **Carrier firmware behaviour** — some carrier builds only enable entry after their own unlock process starts, which is why support answers differ between carriers and even between agents.

## Checklist before you pay anyone

1. Foreign SIM in, reboot, open `192.168.8.1`, log in as admin.
2. Screenshot (for yourself) the exact screen: does it show attempts remaining, a 16-digit prompt, or a greyed box with no counter?
3. If a counter is shown and attempts remain, a per-IMEI 16-digit V5 code can normally be entered once the field is active.
4. If attempts show 0, do not buy a code — ask first, because code entry may no longer be possible.
5. Never test the field with free-calculator codes; every wrong entry burns an attempt you may need.

Related: [App/carrier says "unlocked" but router asks for a code](13-app-says-unlocked-but-asks-code.md) · [How to check if your router is network locked](09-how-to-check-if-locked.md) · [Trust and safe unlocking](06-trust-and-safe-unlocking.md)

Sources: [ISPreview — 5G CPE Pro unlocked device thread](https://www.ispreview.co.uk/talk/threads/5g-cpe-pro-unlocked-device.37118/page-4), [Huawei Support SIM-lock FAQ](https://consumer.huawei.com/au/support/content/en-gb00687082/)

Discussion: greyed-out field on your unit — which model and carrier, and does it show attempts remaining? No IMEI in public.

**Order a code privately:** Telegram **@RemotePro** or **serversupdep@gmail.com** — exact model + IMEI there, never in public. Price by DM only, confirmed before payment. Refund if no code can be sourced.
