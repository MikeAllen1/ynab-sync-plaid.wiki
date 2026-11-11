# YNAB Sync (Plaid → YNAB)

Import your bank activity into YNAB through Plaid, from a free Cloudflare Worker you run yourself: pending
charges show up right away, and the same row turns cleared when the charge posts.

<img alt="The dashboard" src="https://github.com/MikeAllen1/ynab-sync-plaid/raw/main/docs/images/dashboard-light.png" width="760">

## Set it up

1. [[Plaid|1-Plaid]]: account, keys, redirect address
2. [[YNAB|2-YNAB]]: token and budget id
3. [[Cloudflare|3-Cloudflare]]: account, tools, storage
4. [[The worker|4-The-Worker]]: configure, deploy, link banks, first sync
5. [[Everyday use and troubleshooting|5-Everyday-Use-and-Troubleshooting]]

Start with the [[Setup guide|Setup-Guide]] for the checklist of values you'll collect along the way.

## Understand it

- [[FAQ]]: cost, safety, Direct Import, limits
- [[How it works: the life of a charge|How-It-Works]]
- [[Known limitations|Known-Limitations]]
- [[How the code is organized|Architecture]]

## Project

[README](https://github.com/MikeAllen1/ynab-sync-plaid/blob/main/README.md) · [Changelog](https://github.com/MikeAllen1/ynab-sync-plaid/blob/main/CHANGELOG.md) · [Contributing](https://github.com/MikeAllen1/ynab-sync-plaid/blob/main/CONTRIBUTING.md) ·
[Security](https://github.com/MikeAllen1/ynab-sync-plaid/blob/main/SECURITY.md) · [Issues](https://github.com/MikeAllen1/ynab-sync-plaid/issues)
