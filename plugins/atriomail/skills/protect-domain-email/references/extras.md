# Email protection extras

Each of these is optional. The ground rules in SKILL.md apply: price and yes before anything
billed, and a yes before anything that can stop mail.

## Too many SPF lookups: the sender list

An SPF record may cause at most 10 DNS lookups. Past that, receiving providers treat SPF as
failed. The sender list publishes a shorter list of the domain's senders and keeps it current.
It is a paid service, billed monthly.

1. `get_email_protection` with `section` `spf_flattening`: the current lookups and state.
2. `preview_sender_list`: the SPF record now, the shorter one, the lookups, the monthly price,
   and `dkim_warning` when the domain's email signature is not proven yet. Nothing is saved or
   billed. Show it, with the price, and wait for a yes.
3. `enable_sender_list` with the preview's `preview_hash`, `accept_price_cents` at the
   preview's price, and `dkim_confirmed`: `true` only if the preview showed a `dkim_warning`
   and the user chose to go on anyway. A record changed since the preview is not switched on
   (`stale_preview`): preview again.
4. Put the domain's SPF record in place:
   - Connected DNS account: `preview_sender_list_record` with `record` `ours`, then
     `write_sender_list_record` with its `expected_hash`, on the user's yes. A wrong SPF
     record makes other providers refuse the domain's mail, so show the record first.
   - Otherwise: `send_sender_list_steps` (`send_to` `me` or `owner`), or give the record to
     add by hand.
5. `check_sender_list`: once the published record names the sender list, it starts
   (`activated`), and from then it is billed.

Its own name: `set_sender_list_name` gives it a name under the domain, such as
`spf.client.com`, used once that name points at Atriomail's in the domain's DNS.
`clear_sender_list_name` goes back to Atriomail's name.

Stopping: `disable_sender_list` (with the domain in `confirm_name`) ends billing now, with no
refund for the month. The list is then never refreshed, so the SPF record goes stale until the
previous record is published again: `preview_sender_list_record` with `record` `previous`
shows it, and `write_sender_list_record` writes it at a connected DNS account.
`reenable_sender_list` switches a stopped list on again at the current price.

## MTA-STS: secure delivery to the domain

MTA-STS tells other providers to deliver to the domain only over a secure connection.

1. `set_up_mta_sts`: a hosted policy in testing. Other providers report failed secure
   connections but still deliver.
2. The DNS names it needs: `preview_mta_sts_records` shows what would be written at a
   connected DNS account, then `add_mta_sts_records` with its `expected_hash` writes them on
   the user's yes. An existing secure delivery setting is replaced only when its `replace_hash`
   is sent: ask first. Without a connected DNS account, give the names from
   `get_email_protection`, section `mta_sts`, to add by hand.
3. Leave it in testing until its readiness is ready (`get_email_protection`, section
   `mta_sts`). Then, on the user's yes, `enforce_mta_sts` with the domain in `confirm_name`.
   From then, mail that cannot be delivered securely does not arrive.
4. Back to testing: `set_mta_sts_testing`. To retire it: `turn_off_mta_sts` serves the policy
   as none for two days, then removes it; the DNS names can be taken out after that.

## The brand's logo next to its email (BIMI)

Providers that support it show the logo only for domains with a strict DMARC policy
(quarantine or reject) in force: do the policy first.

1. Logo and certificate files are uploaded in the Atriomail panel. `get_logo_files` lists the
   ones kept online for the domain, with their addresses. A certificate kept elsewhere is the
   https address its issuer gave.
2. `preview_logo_record` with `logo_url` (and `certificate_url` if there is one) shows the
   logo setting that would be written at the connected DNS account.
3. `add_logo_record` with the same addresses and its `expected_hash`, on the user's yes. It is
   added only where there is none: an existing setting is never changed.

`remove_logo_file` takes a file offline for good, which stops a logo setting naming it from
working: it needs the domain in `confirm_name` and a clear yes.

## Reports and alerts

- **Monthly client report:** on the user's yes, `set_client_report` with `enabled`, and
  `send_to` `owner` (the customer the domain belongs to) or `me`. It keeps sending every month
  until switched off. A domain of the account itself has no customer to
  send it to.
- **A PDF report now:** `create_protection_report_link` with `period` `last_30_days` or a
  finished month such as `2026-10`. The domain must be monitored. The link works for 15 minutes without signing in, so anyone
  who has it can download the report: hand it only to the user.
- **The user's own alerts:** `get_protection_alerts` and `set_protection_alerts` for the
  weekly summary and the alert when a domain's senders change.
