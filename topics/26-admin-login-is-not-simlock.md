# Can't log in at 192.168.8.1? That is not a simlock

Three different "locks" get mixed up on Huawei/Brovi CPE routers (H122-373, H155-381, H158-381 and friends), and paying for the wrong fix wastes money — and sometimes unlock attempts. Current 192.168.8.1 login guides (checked this month) keep making the same separation.

## The three locks

1. **Wi-Fi password** — lets your phone/laptop join the router's Wi-Fi. It is on the label, and it does not open the settings page.
2. **Admin / login password** — opens the settings page at `192.168.8.1`, where Device Information, APN and the unlock prompt live. Huawei prints it on the nameplate on many CPE models; carrier-branded units may differ, so the label is the source of truth. Mixing this up with the Wi-Fi password is the most common failed-login cause, and repeated wrong tries can lock the login page for a few minutes — wait, then try again instead of guessing. Some firmware also allows only one admin session at a time, so an open session in another browser/app can block the next login.
3. **Simlock (network lock)** — the carrier restriction that rejects another carrier's SIM and asks for an 8-digit or 16-digit unlock code, with an attempts counter. This is the only one of the three an unlock code removes.

Sources: [192.168.8.1 login guide](https://router-networking.com/192-168-8-1/), [192.168.8.1 login, passwords and lockout](https://madankc.com.np/192-168-8-1-login/)

## Which one do you have?

- **Cannot join Wi-Fi at all** → Wi-Fi password / label problem. No code needed.
- **On the Wi-Fi, but 192.168.8.1 rejects the password, or says another session is active** → admin login problem. Check you are on this router's network (not mobile data/VPN), type `http://192.168.8.1` in the address bar, use the label login password, close other admin sessions, and wait out any lockout. A forgotten admin password is fixed by a factory reset to label values — note that a reset clears your settings, and it does **not** remove a simlock or restore unlock attempts.
- **Logged in fine, foreign SIM in, router asks for a 16-digit code with attempts remaining** → simlock. That is the code job: exact model, prompt type and attempts first, then a per-IMEI code.
- **Logged in, foreign SIM rejected, no code prompt anywhere** → do not buy a code yet; check whether the block is firmware-hidden prompt, band/location, or SIM-side first.

## Newer variants: H165-383 / H168-383

Tooling and guides updated this month now list the H165-383 / H168-383 family (CPE Pro 6 class) alongside H155 models for band/cell and settings work — but a settings tool supporting a model is not proof a simlock code can be sourced for that exact sub-variant. Same rule as H153-381/H155-385: send the exact model, carrier, prompt type and attempts remaining for a support check before paying anyone, and never assume a neighbouring model's code applies.

Source: [Supported routers — H168-383 / H165-383 reports](https://fengsui.iocky.com/en/docs/supported-devices/)

**Order a code privately:** Telegram **@RemotePro** or **serversupdep@gmail.com** — exact model + IMEI there, never in public. Price by DM only, confirmed before payment. Refund if no code can be sourced.

Discussion: which lock stopped you — Wi-Fi, admin login, or simlock prompt? Model + carrier + exact message, no IMEI or passwords in public.
