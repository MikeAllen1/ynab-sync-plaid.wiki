# YNAB Sync (Plaid → YNAB)

Import your bank activity into YNAB through Plaid, from a free Cloudflare Worker you run yourself: pending
charges show up right away, and the same row turns cleared when the charge posts.

## Set it up

1. [[Plaid|1-Plaid]]: account, keys, redirect address
2. [[YNAB|2-YNAB]]: token and budget id
3. [[Cloudflare|3-Cloudflare]]: account, tools, storage
4. [[The worker|4-The-Worker]]: configure, deploy, link banks, first sync
5. [[Everyday use and troubleshooting|5-Everyday-Use-and-Troubleshooting]]

Start with the [[Setup guide|Setup-Guide]] for the checklist of values you'll collect along the way.

## More

- [[How the code is organized|Architecture]]
- [README](https://github.com/MikeAllen1/ynab-sync-plaid#readme) · [Issues](https://github.com/MikeAllen1/ynab-sync-plaid/issues)
