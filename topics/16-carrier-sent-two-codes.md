# Carrier sent two codes — and the first one was invalid

A pattern reported by Huawei 5G CPE Pro 2 (H122-373) owners on carrier forums: after a long escalation, the carrier finally sends **two** 16-digit codes, the first one is rejected as invalid, and the second one works. Owners understandably panic — every wrong entry burns one of a limited number of unlock attempts (often 10 total), and staff who told them "your device is not locked" rarely explain the two-code part.

## What to do if this happens to you

1. **Stop after the first invalid code.** Check how many attempts remain on the unlock prompt before entering anything else. Do not re-type the same code hoping it works the second time.
2. **Re-check the basics once:** foreign SIM inserted, logged in as admin at `192.168.8.1`, code copied exactly (16 characters, no spaces, watch 0/O and 1/I look-alikes).
3. **Ask the carrier which code is which, in writing.** If they sent two codes, get them to confirm the order and that the second is the network unlock code for your exact IMEI — not a SIM PIN or 8-digit PUK, which are different things.
4. **Never guess or use a free calculator to "fix" it.** A guessed 16-digit V5 code will not match your IMEI and only burns attempts. If attempts reach 0, even a correct code may have nowhere to go.

## Second-hand unit, carrier won't help?

Carrier forums also show second-hand buyers refused because they are not the original account holder, even with proof of purchase. A per-IMEI simlock code does not need the original account — it needs the exact model, the IMEI, and attempts remaining. It cannot unblock a device reported lost or stolen.

## Order a code privately

Telegram **@RemotePro** or **serversupdep@gmail.com** — send exact model + IMEI there, never in public. Also tell us: carrier, prompt type (8 or 16 digits), and attempts remaining. Price by DM only, confirmed before payment. Refund if no code can be sourced.

Sources: [Three Community — unlock code thread](https://community.three.co.uk/t5/forums/forumtopicprintpage/board-id/account/message-id/10171/print-single-message/false/page/1), [Three Community — ownership/second-hand discussion](https://community.three.co.uk/t5/Account-and-services/Unlock-code/m-p/41402), [ISPreview — Three 5G CPE Pro 2 unlock](https://www.ispreview.co.uk/talk/threads/three-5g-cpe-pro-2-unlock-any-ideas.37793/).
