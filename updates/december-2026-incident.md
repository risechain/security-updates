# RISE security incident: December 2026

**Last updated:** 28 December 2026, 14:00 UTC

No user funds were lost. Trading and deposits are open. Withdrawals are paused and scheduled to resume at 05:00 UTC on 29 December, pending final checks.

## Current status

| Service | Status |
| --- | --- |
| Trading | Live. It will pause for about 30 minutes of maintenance from 03:00 UTC on 29 December, including the API. |
| Deposits | Open |
| Withdrawals | Paused. Scheduled to resume at 05:00 UTC on 29 December, pending final checks. |

If your deposit hasn't been credited, please open a support ticket on Discord or at [rise.trade](https://rise.trade).

**Beware of scams.** We will never DM you or ask you to connect a wallet, claim or migrate funds.

## Updates

Newest first.

### Security update

*28 December 2026, 12:18 UTC*

For those just joining now, **funds are safe**. A security incident was contained and we're taking steps towards re-opening withdrawals. Here is an update:

On Saturday evening at 19:11 UTC our security monitoring flagged unusual activity by a third party. We quickly spun up a war room and began addressing the issue. Shortly after, the attacker attempted to mint assets on RISE by proposing invalid blocks. Our security layers blocked their attack and we quickly revoked access and began rotating keys.

How were they able to gain access? We later discovered the attacker used a vulnerability in our third-party explorer which allowed them to call shell commands on the explorer machine. They were then able to access credentials on that machine.

The attempted attack was sophisticated, we intend on releasing a comprehensive responsible disclosure and mitigations in the coming days.

The secondary audit is ongoing. While deposits have resumed, withdrawals will continue to remain paused pending final internal checks and are scheduled to resume at 05:00 UTC, 29 December 2026.

Thank you for your patience. We'll get these withdrawals opened soon! As a reminder, beware of scams, we will never DM you or ask you to connect a wallet, claim or migrate funds.

---

### Deposits are open

*28 December 2026, 05:26 UTC*

Deposits are now open. All pending deposits have been processed. No action is needed from you.

Withdrawals remain paused while we continue to conduct a secondary audit.

If your pending deposit hasn't been credited, please open a support ticket on Discord or directly in rise.trade.

Beware of scams. We will never DM you or ask you to connect a wallet, claim or migrate funds.

Thank you again for your patience.

---

### Bridging paused as a precaution

*27 December 2026, 11:51 UTC*

Earlier today, our security monitoring systems alerted us to unusual activity involving internal credentials. As a precaution, we paused all bridging as soon as we caught it and began rotating keys.

The full key rotation is now complete and we've audited our systems. User **funds are safe** and the incident is contained. No action is needed from users.

As a precaution, we're keeping withdrawals paused for another 24 hours while we run a secondary audit. Deposits will be enabled shortly. We'll post updates here.

We know bridge delays are frustrating so I thank you for your patience.

---

See our [official channels](../README.md#official-channels).
