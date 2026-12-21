# Band lock, cell lock, location lock — none of them is a simlock

Three different "locks" get mixed up with a carrier simlock, and an unlock code fixes only one of them.

## 1. Band lock / cell lock (a setting you choose)

Band locking tells the modem which LTE/5G bands it may use instead of choosing automatically; cell/tower locking pins it to one tower. Tools for Huawei/Brovi routers (H155-381/382/383, H158-381, H122-373, H112-370/372 among them) can set bands, watch signal, and even show whether the modem is carrier-locked — but their own FAQ is plain: they cannot remove a carrier (network) lock; that needs an unlock code from the carrier or a per-IMEI code. A band is not a carrier, and band locking does not unlock a device, remove a contract restriction, or change which SIMs are accepted. It can also hurt: a manual band lock may block carrier aggregation and cut peak speed.

Sources: [Mawja band/cell locking for Huawei/Brovi routers](https://github.com/ds1s1s1/Mawja/blob/main/README.md), [What is LTE band locking?](https://laptopjudge.com/what-is-lte-band-locking/)

## 2. Location / tower lock (the SIM, not the router)

Some fixed-wireless offers lock the SIM to the address/tower given at sign-up. Move the router and the SIM gets blocked until support reassigns it to the new location. That is the carrier enforcing the plan on its side — no router unlock code changes it, and the router itself may already be fully unlocked.

Source: [Afrihost Pure Wireless 5G explained](https://help.afrihost.com/entry/pure-wireless-5g-explained/)

## 3. Approved-device blocking (also the SIM)

The same class of offer only allows network-approved router models — current lists name Brovi H155-381, H155-382, H352-381 and Huawei H155-386 among others. Put that SIM in an unapproved router and the SIM is blocked and needs support to unblock it, even if the router is unlocked. Note the H155-386 variant appearing on approved lists: exact sub-variant matters, and support for a code should be confirmed for your exact model before paying anyone.

Source: [Afrihost — can I use the SIM in another device?](https://help.afrihost.com/entry/can-i-use-the-included-sim-card-in-another-device/)

## Which lock do you actually have?

- Foreign SIM in → router asks for a 16-digit code with attempts remaining: that is a **simlock**. A per-IMEI code is the fix; check attempts before entering anything.
- Router accepts the SIM but camps on a slow band/tower: that is **band/cell selection**, a settings problem.
- SIM worked at home, blocked after moving house or swapping router model, with no code prompt: that is likely **location or approved-device blocking** on the carrier side — contact that carrier; a code will not help.
- No prompt and "Invalid SIM": see [topic 21](21-no-unlock-prompt-invalid-sim.md) before paying for any code.

**Order a code privately (simlock only):** Telegram **@RemotePro** or **serversupdep@gmail.com** — exact model + IMEI there, never in public. Price by DM only, confirmed before payment. Refund if no code can be sourced.

Discussion: which of these has bitten you — code prompt, wrong band, or a SIM blocked after moving? Model + carrier + exact message, no IMEI in public.
