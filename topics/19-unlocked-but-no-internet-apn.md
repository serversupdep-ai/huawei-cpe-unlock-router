# Unlocked but no internet? Check the APN before blaming the code

A common forum pattern on Huawei CPE Pro units (H112-370/372 and friends): the unlock code was accepted, the new carrier's SIM is recognised, Wi-Fi connects — but there is no internet, or some apps/calls never connect. Owners then assume the unlock failed. Usually it did not.

## Simlock and APN are two different gates

- **Simlock** decides whether the router accepts another carrier's SIM at all. If it still asks for an 8- or 16-digit network unlock code, that gate is still closed.
- **APN profile** decides how the router talks to the new carrier's data network once the SIM is accepted. A leftover profile from the original carrier, a missing profile, or the wrong IP type (IPv4 vs IPv6 vs both) can leave you with signal and Wi-Fi but no working data.

Unlocking does not rewrite the APN, and it does not change the bands the hardware supports.

## Checklist after a successful unlock

1. Foreign SIM in, open `192.168.8.1`, log in as admin. No unlock-code prompt = simlock gate is open.
2. Check the router shows the new carrier's name and signal. No signal at all can be a band/coverage issue, not a code issue.
3. Open the mobile network / profile (APN) settings. Add a **new** profile with the new carrier's exact APN values, save it, and make sure that profile is the one selected — some carriers warn that a profile name already showing is not enough, you must add and select your own.
4. If data connects but some services fail (video calls, consoles, mesh routers behind the CPE), ask the carrier whether the profile should be IPv4-only or IPv4/IPv6. Forum owners of EE/Vodafone H112 units fixed exactly this class of problem by switching the APN IP type; on some firmware that field is hidden in the normal menu, so check with the carrier before assuming the router is faulty.
5. Restart the router after changing the profile, then test with one device directly before blaming a mesh system or console behind it.

## What not to do

- Do not re-enter the unlock code "to fix" an APN problem. Once accepted, the unlock is done; extra code entries only risk attempts on other prompts.
- Do not factory-reset repeatedly hoping the APN appears — carrier-custom firmware may restore the original carrier's profile.
- Do not post your IMEI, serial, or admin password in a forum thread while troubleshooting.

## Still seeing a code prompt?

Then it is not an APN problem yet. Note the exact model, original carrier, prompt wording, digits requested (8 or 16), and attempts remaining.

**Order a code privately:** Telegram **@RemotePro** or **serversupdep@gmail.com** — exact model + IMEI there, never in public. Price by DM only, confirmed before payment. Refund if no code can be sourced.

Sources (summarised in our own words): [EE Community — Huawei CPE Pro H112 APN/IP-type discussion](https://community.ee.co.uk/t5/Mobile-Broadband/Huawei-CPE-Pro-from-the-5GEE-Home-Router/m-p/979386?nobounce), [rain Huawei APN/router guide summary](https://routersnetwork.net/isp/rain/), [Huawei support — APN reset basics](https://consumer.huawei.com/za/support/content/en-us00773633/).
