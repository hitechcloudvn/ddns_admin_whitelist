<p align="center"><img src="images/banner-en.png" alt="DDNS Admin Whitelist"></p>

# DDNS Admin Whitelist: showcase

**English** · [Tiếng Việt](SHOWCASE.vi.md) · [Back to README](../../README.md)

WHMCS addon that keeps the admin login allowlist in step with a changing home or office IP.

Download: [PowerPoint](ddns_admin_whitelist-en.pptx) · [PDF](ddns_admin_whitelist-en.pdf)

## A moving IP and a strict allowlist

| Before | With this project |
| --- | --- |
| A new address locks staff out of admin | The entry follows the DDNS hostname |
| A script rewrites the whole allowlist | Only entries tagged by the module are touched |
| A DNS error empties the list | The last known address stays in place |

## What the addon takes care of

<img src="images/features-en.png" alt="Hostname lookup; Tagged entries; No duplicates; Lifts bans; On schedule; Activity log">

## One check

<img src="images/flow-en.png" alt="Cron → Look up → Compare → Update">

## Files

| Part | What it does |
| --- | --- |
| ddns_admin_whitelist.php | Addon: settings, screen and update logic |
| hooks.php | Runs the check after the WHMCS cron |
| lang/ | English and Vietnamese interface |
| docs/en, docs/vi | Installation and usage guides |

## Set up

1. Copy the module to modules/addons/ and activate it
2. Add a hostname and click Add & Check Now
3. Confirm the address in the WHMCS allowlist
4. Watch the log after the next cron run

```bash
# unpack a release into the WHMCS root
cp -r ddns_admin_whitelist <whmcs>/modules/addons/

# WHMCS Admin, System, Addon Modules: activate it
# add home.example.net, then click Add & Check Now

# the WHMCS cron does the rest
*/5 * * * * php -q <whmcs>/crons/cron.php
```

## Limits

- **IPv4 only.** AAAA records are not used
- **Not instant.** A new address takes effect after the next check, up to 30 minutes
- **Trust in DNS.** Whoever controls the hostname can add an address to the allowlist
- **Not open source.** Internal, non-commercial use only without a separate licence

## Deck preview

[<img src="images/deck-en.png" alt="Deck preview">](ddns_admin_whitelist-en.pdf)
