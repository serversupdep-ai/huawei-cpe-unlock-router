# B535-932: admin access is not openline — check the prompt first

Globe at Home B535-932 threads keep mixing three different requests into one word, "unlock": (1) full admin access to menus, (2) band locking, and (3) removing the carrier simlock so another network's SIM works (openline). They are not the same job, and paying for one does not give you the others.

Forum replies also show support depends on the exact software / configuration version on the unit — some versions are answered "not supported" for admin access, while owners report the carrier itself sometimes issuing an openline code after escalation. That is why model name alone is never enough.

## Before paying anyone, check

1. **Foreign SIM in, open `192.168.8.1`, log in.** Does it ask for an unlock code? How many digits, and how many attempts remain? That prompt is the simlock question.
2. **No code prompt, but menus are missing?** That is an admin-access / firmware-menu question, not a simlock code. A simlock code will not add hidden menus or band-lock options.
3. **Note your exact versions privately:** device name, software version, Web UI version and configuration file version from Device Information. Sellers who ask for these are checking support — sellers who don't, are guessing.
4. **Never post your IMEI, serial number or admin password in a public thread** to get help. Public B535-932 threads are full of them; anyone can copy them. Send identifiers privately only to whoever you actually order from.
5. **Attempts are finite.** Huawei's SIM-lock FAQ notes generally a maximum of 10 code-entry attempts (varying by custom version), with a remaining-attempts prompt, after which the device can no longer be unlocked by code. Old v1/v2/v3 calculators still ranking in search do not produce codes for current locked CPE prompts — a wrong guess only burns attempts.

We do not offer firmware flashing, IMEI changing, or help with lost/stolen/blocked devices. If your unit asks for a code and attempts remain, a per-IMEI simlock code is the clean route.

## Order a code privately

Telegram **@RemotePro** or **serversupdep@gmail.com** — send exact model + IMEI there, never in public. Also tell us: carrier, prompt type (8 or 16 digits), attempts remaining, and software version. Price by DM only, confirmed before payment. Refund if no code can be sourced.

Sources: [PHCorner — B535-932 admin access thread](https://phcorner.org/threads/2124857/page-3), [PHCorner — B535-932 admin and unlock code](https://phcorner.org/threads/1572975/), [Huawei Support — SIM lock FAQs](https://consumer.huawei.com/my/support/content/en-gb00687082/).
