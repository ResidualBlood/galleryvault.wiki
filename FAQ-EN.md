# FAQ

## Settings keeps showing "Generating thumbnails…"?

It now shows the **live status** (generating / finished / hint text), read from
`/api/thumbs/status`. If thumbnails really are stuck, check the thumbnail task
on the Logs page (`#/logs`), or trigger it again with *Generate now*.

## Why aren't some tags translated?

Translations come from
[EhTagTranslation/Database](https://github.com/EhTagTranslation/Database)
(fetched automatically). Tags not covered by that database (mostly obscure
artists / original titles) stay as-is; multi-value tags (`A | B`) only show the
translated part and untranslated aliases are hidden. You can refresh manually
via *Update translations now* on the Logs page.

## After removing a library directory, do its galleries disappear?

A scan only soft-deletes (`expunged`) galleries that are still under a scanned
root but weren't seen this pass. Removing a directory from Settings alone does
not affect existing galleries; adding the directory back and rescanning
restores them. To avoid false expunges, remove the path from *Library roots*
before removing the directory.

## Downloads don't use concurrency / are slow?

- `download_concurrency` in Settings controls how many galleries download at
  once.
- The backend enforces a **global ExHentai concurrency cap**
  (`exhentai_max_concurrency`, default 6) to avoid triggering anti-bot; on
  rate limits (429/509) it backs off and retries.

## All devices logged out after I changed the password?

Yes, by design: changing the password **revokes every logged-in session**, so
each device has to log in again.

## Can't log in / password error?

- The default password is `p1a2s3s4` for first login — change it afterwards.
- If you turned off *Require login* in Settings, auth is bypassed (direct
  access, no password needed).

## I lost my key?

See [Encryption → Recovering from a lost key](Encryption-EN).

## How do I change the port / bind a domain?

Edit the `ports` mapping in `docker-compose.yml` (e.g. `8000:80` →
`8080:80`) and run `docker compose up -d`. Domain binding is handled by nginx /
a reverse proxy — see [Deployment → Security hardening](Deployment-EN).

## Favorites aren't auto-downloading?

All three must hold: the **download favorites** master switch in Settings is on
+ the folder is **enabled** on the Favorites page + the mode is "incremental"
or "force download". See [Usage → Favorites](Usage-EN).
