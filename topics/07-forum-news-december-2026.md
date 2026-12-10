# Forum news — December 2026

Pulled 10 December 2026 from internet forums, groups, and community posts about Huawei CPE unlock routers. Summarised in our own words, with sources linked — read the originals before acting on any claim there.

**Never post your IMEI in public.** If you want a code checked, send model + IMEI privately: Telegram **@RemotePro** or **serversupdep@gmail.com**. Price and delivery are confirmed before payment, with a refund if no code can be sourced.

## 1. B535-932 (Globe, Philippines) — "code or openline?" confusion is still active

A 1 December 2026 post in a modem buy-and-sell group asked for a legitimate unlock code for a Huawei B535-932. Commenters disagreed: several said this Globe unit is not unlocked by code and pushed paid remote/firmware "openline" services, while others warned about scammers and named trusted technicians. Older PHCorner threads show the same pattern for years: owners asking Globe for a code, being refused or left waiting, and asking whether a generator exists.

Discussion here:
- Does your B535-932 actually show a simlock/NCK prompt with a foreign SIM, and how many attempts are left?
- Carrier, exact variant, and firmware matter — "B535-932" alone does not tell us if a code will work.
- This repo is simlock-code discussion only. We do not do firmware flashing, remote openline, or IMEI changing.

Sources: [Facebook modem group post, 1 Dec 2026](https://www.facebook.com/groups/2238797186458894/permalink/3055771998094738/) · [PHCorner B535-932 threads](https://phcorner.org/tags/b535-932-2/page-3)

## 2. H155-381 / H155-380 — still the most-asked 5G CPE 5 models

Recent posts keep circling the same models: a 3 December 2026 post advertising an NCK code for an STC H155-381, an October 2026 thread about a du (UAE) H155-380 where commenters warned that carrier firmware restricts settings and that another carrier's SIM may need roaming/APN changes even after unlocking, and repeated group requests to unlock Vodafone/Zain/STC H155-381 units.

Discussion here:
- A simlock code removes the network lock. It does not change carrier firmware menus, APN defaults, or supported bands — check those before you buy a locked unit from another country.
- Which carrier is your H155 locked to, and does it prompt for a 16-digit code?

Sources: [STC H155-381 post, 3 Dec 2026](https://www.facebook.com/routersunlock/posts/pfbid02WyrG7D6u8bDJq6bjAtmAjBmUtFZywdSW8qGAXe77KDkp3eZkpeRo3ePkiY4eHN9Gl) · [H155-380 du thread, Oct 2026](https://www.facebook.com/groups/545676523854717/permalink/1645547113867647/)

## 3. H122-373 (Zain) — a clean code unlock, and why attempts matter

An October 2026 video post showed a Zain-branded Huawei 5G CPE Pro 2 (H122-373): the admin page at `192.168.8.1` showed the device locked with 10 attempts remaining, a 16-digit code was entered once, "Success" appeared, and the router then connected on a different network.

Discussion here:
- Check attempts remaining *before* ordering or entering anything. Wrong codes burn attempts, and a unit with 0 attempts left cannot be fixed by a correct code.
- Enter a code once, exactly as given, with the foreign SIM inserted. Do not guess, and do not reuse a code from a video — codes are per-IMEI.

Source: [H122-373 Zain unlock post, 25 Oct 2026](https://www.facebook.com/reel/1133734102404814/)

## 4. Price vs. a new unit — the trust debate

In a Halab Tech group thread about unlocking an H155-381 locked to WE, one commenter said the high protection means an official Huawei code (quoted there at $40), another said that is close to the price of another unit, and a third suggested the router would be worth more in Egypt. Other H155-381 threads show the same pattern: repeated paid offers, "how much?" replies, and complaints about sellers who do not reply or refund.

Discussion here:
- What is a working unlock worth against the price of an already-unlocked unit in your country?
- Whatever you pay, get model support, price, delivery time, and the refund rule confirmed *before* payment. That is the rule here: confirmed before payment, refund if no code can be sourced.

Source: [Halab Tech H155-381 thread](https://www.facebook.com/groups/officialhalabtech/permalink/2290987551429328/)

## 5. Free V5 calculators — still failing in 2026

A 2026 guide on V5 calculators explains why free tools keep producing "wrong code": old leaked salts no longer match current firmware, newer 5G chassis (H122-373, H155-381, H138-380, H312-371) use a different device-class parameter, many forum downloads bundle malware, and every wrong try costs one of only 3–10 attempts.

Discussion here:
- Did a free calculator burn attempts on your router? How many are left?
- If a tool asks you to download an .exe to get a "free" 16-digit code, treat that as a warning sign, not a solution.

Source: [Huawei V5 calculator guide, 2026](https://techunlockhub.com/huawei-v5-unlock-code-calculator/)

## 6. Second-hand locked units and carrier refusals

UK forum threads about Three-branded 5G CPE Pro 2 units describe a recurring trap: the carrier refuses to give a code to anyone who is not the original account holder, some units arrive with unlock attempts already exhausted, and buyers are left returning the router. XDA question titles show the same demand continuing for H155-381, H158-381 (V5 code), and H122-373 on Three UK.

Discussion here:
- Before buying a used CPE router: insert a foreign SIM, check it prompts for a code, and check attempts remaining.
- Exact model + carrier + attempts is the minimum information needed to say whether a code can help. Send the IMEI privately, never in a thread.

Sources: [ISPreview — Three 5G CPE Pro 2 unlock](https://www.ispreview.co.uk/talk/threads/three-5g-cpe-pro-2-unlock-any-ideas.37793/) · [ISPreview — Unlock Huawei 5G CPE Pro 2](https://www.ispreview.co.uk/talk/threads/unlock-huawei-5g-cpe-pro-2.37916/)

## 7. Newer variants appearing in searches — H153-381, H155-385

Unlock-service pages now mention variants that were not in the older lists, including H153-381 and an STC H155-385, alongside the known H155-380/381/382/383 and H158-381. A new suffix does not automatically mean the same code support.

Discussion here:
- Do you have an H153-381, H155-385, or another variant not listed in [topics/models/](models/README.md)? Post the exact model and carrier (no IMEI) so it can be discussed and checked.
- Supported 5G models here remain the 21 listed in the model topics until a new one is confirmed.

## How to join in

Open a GitHub Issue with the topic number, your exact model, carrier, what the router asks for (8 or 16 digits), and attempts remaining. No IMEI in public.

To order a code, send model + IMEI privately: Telegram **@RemotePro** or **serversupdep@gmail.com**. Price and delivery confirmed before payment; refund if no code can be sourced.
