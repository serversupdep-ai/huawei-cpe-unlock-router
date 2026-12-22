# Factory reset will not unlock your router — and will not restore attempts

"Just reset it" is the most common bad advice under Huawei/Brovi CPE unlock questions, and it fails in both directions.

## What a factory reset actually does

Huawei's own CPE reset guide is clear about the scope: a factory reset clears the configuration parameters of the CPE — Wi-Fi name/password, APN profiles, admin settings — and you have to reconfigure it afterwards. Nothing in that process touches the carrier simlock, which lives below user settings. Resetting a locked H122, H155 or H158 gives you a locked router with default Wi-Fi settings.

Source: [Huawei Support — restoring your CPE to factory settings](https://consumer.huawei.com/en/support/content/en-us00761390/)

## What it does not do

- **It does not remove a carrier lock.** The lock is tied to the device and enforced below the settings layer; wiping settings leaves it exactly as it was. "Master codes", secret menus and resets do not legitimately unlock modern devices.
- **It does not restore unlock attempts.** If wrong codes (free calculators, guessed codes, the wrong code type) burned your counter down, a reset does not refill it. Huawei's SIM-lock FAQ: generally a maximum of 10 attempts, varying by custom version, and once the maximum is reached the device cannot be unlocked by code.
- **It does not re-lock an unlocked router either.** Once a correct per-IMEI code is entered, the unlock is permanent — it survives factory resets and firmware updates. So if you unlocked successfully, resetting later for a clean setup is safe; you will not need the code again.

Sources: [Does a factory reset remove a carrier lock?](https://unloky.com/unlock-guide/does-a-factory-reset-remove-a-carrier-lock), [Huawei Support — SIM lock FAQs](https://consumer.huawei.com/au/support/content/en-gb00687082/), [How to check if your router is network locked](https://techunlockhub.com/how-to-check-if-your-router-or-mifi-is-network-locked-complete-guide/)

## The one reset-adjacent trap

After a reset, the router may come back asking for the default admin/Wi-Fi password from the label, and with a foreign SIM in it will still show the 16-digit unlock prompt. That prompt is not a reset problem and the label password is not the unlock code — entering it on the simlock prompt burns an attempt. Read the prompt wording first (see [topic 18](18-wrong-code-type-nck-sp-pin.md)).

## Before you reset a locked router

1. Foreign SIM in, open `192.168.8.1`, note the exact prompt: digits requested + attempts remaining.
2. If attempts are low or zero, stop — no reset, calculator or firmware reinstall refills the counter.
3. If attempts remain, the fix is a per-IMEI code for your exact model, entered once. Price and delivery confirmed before payment.

**Order a code privately:** Telegram **@RemotePro** or **serversupdep@gmail.com** — exact model + IMEI there, never in public. Price by DM only, confirmed before payment. Refund if no code can be sourced.

Discussion: did anyone ever tell you a factory reset would unlock your router — or restore your attempts? Model + carrier + attempts remaining, no IMEI in public.
