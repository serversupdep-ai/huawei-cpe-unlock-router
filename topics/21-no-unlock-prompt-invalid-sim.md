# "Invalid SIM" but nowhere to enter a code — no unlock prompt at all

Some locked routers never show a code box. You insert a SIM from another carrier, the admin page says "Invalid SIM" or "SIM not supported", and there is no field, no counter, and no menu item for an unlock code. That is a different problem from a [greyed-out unlock field](14-greyed-out-unlock-field.md), and buying a code before you understand it can waste money: a correct code still needs somewhere to be entered.

## Why the prompt can be missing

- **Custom carrier firmware.** Guides that walk through locked-checks note that some devices are locked but never ask for a code because custom firmware removes or hides the prompt entirely. The lock is real; the entry point is not shown in that WebUI.
- **You are not logged in as admin, or you are looking in the wrong place.** On Huawei CPE routers the prompt usually appears after inserting a foreign SIM, rebooting, and logging in at `192.168.8.1` — sometimes under SIM / network settings rather than on the home page. Check there first, with the foreign SIM in.
- **Attempts already exhausted.** If previous wrong codes used up the counter, some devices stop offering the normal network-unlock prompt. Unlock services describe a separate "Enter Unblock Code" state on Huawei devices once attempts are consumed — that is not the same prompt, and a normal NCK may not be accepted there.
- **It is not a simlock at all.** A dead SIM, a PIN/PUK-locked SIM, no signal on supported bands, or a wrong APN can all look like "won't work with this SIM" without any network lock. Test the same SIM in a phone first.

## Checklist before paying anyone

1. Power off, insert a working SIM from a different carrier, power on, log in as admin at `192.168.8.1`.
2. Write down the exact message: "Enter unlock code", "Invalid SIM", "SIM not supported", "Enter Unblock Code", or just no service?
3. If a code field appears: how many digits does it ask for (8 or 16), and how many attempts remain? Do not type anything yet.
4. If no field appears anywhere in SIM/network settings, take a screenshot of the message and the device-information page (model + firmware — hide the IMEI/serial before sharing publicly).
5. Send exact model, original carrier, firmware version, and that exact message privately to whoever would supply the code, and get confirmation that your unit can actually accept a code before payment.

## What not to do

- Do not download "code writer", firmware-flashing, or counter-reset tools from forums to force a prompt to appear. That is outside simlock-by-code, can brick the router, and is a common malware route.
- Do not keep swapping SIMs and guessing PINs — a SIM PIN/PUK problem is separate from the network lock, and wrong PIN tries lock the SIM itself.
- Do not post your IMEI, serial, or admin password in a public thread asking for help. Model + carrier + exact message is enough in public.

## Order a code privately

If your router does show a code prompt with attempts remaining, send exact model + IMEI privately — never in public — to Telegram **@RemotePro** or **serversupdep@gmail.com**. Price by DM only, confirmed before payment. Refund if no code can be sourced. If there is no prompt at all, send the model, carrier, firmware, and exact message first so support can be checked before any payment.

Sources: [How to check if your router or MiFi is network locked](https://techunlockhub.com/how-to-check-if-your-router-or-mifi-is-network-locked-complete-guide/), [Unlock4Modems FAQ on customized firmware with no code prompt](https://unlock4modems.com/faq/), [Huawei hardlocked / unblock code notes](https://www.rytamltd.co.uk/page.php?id=47).
