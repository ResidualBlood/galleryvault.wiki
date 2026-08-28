# GalleryVault (English)

GalleryVault is a private, self-hosted library manager for local gallery
archives. It indexes Ehviewer exports, CBZ/CBR archives and plain image folders
into a searchable web library, and can optionally sync tags and metadata from
ExHentai, download galleries, monitor favorite folders, and translate every tag.
The interface is available in English and Chinese (中文).

> The wiki pages below are currently written in Chinese; this page gives an
> English overview and points to the right page for each topic.

## Quick start

```bash
mkdir galleryvault && cd galleryvault
curl -fsSL https://raw.githubusercontent.com/ResidualBlood/galleryvault/main/docker-compose.yml -o docker-compose.yml
docker compose up -d
```

Open **http://<host>:8000**, log in with the default password **`p1a2s3s4`**
and change it in *Settings*. Configure your ExHentai cookies, run
*Favorites → Check all folders* once, put your galleries in `./library` and hit
*Scan library*.

### Recommended workflow

1. **Log in to ExHentai**: Settings → ExHentai, fill in `ipb_member_id` /
   `ipb_pass_hash` / `igneous` and verify with *Test login* (cookies are stored
   encrypted, never in the compose file).
2. **Read your favorites**: run *Sync folder names* then *Check all folders* on
   the Favorites page — metadata (title, tags, cover, size) is cached and the
   favorite set recorded.
3. **Scan the library**: put existing galleries under a library root and hit
   *Scan library*; the metadata cache from step 2 is reused.
4. **Deduplicate**: group versions of the same work with *Manage favorites →
   Scan for duplicates*; clean up same-gid copies across scan roots on the
   *Duplicate copies* page.
5. **Enable auto-download**: turn on the **download favorites** master switch,
   tick the folders to watch with *incremental* mode and an interval (e.g. 10
   minutes); newly favorited galleries download automatically.
6. **Backfill existing favorites (optional)**: to pull down favorites you do
   not have locally, switch the folder to *force* once and run *Check now*
   (already-local galleries are skipped), then switch back to *incremental*.

## Feature highlights

- **Local gallery library** — scan Ehviewer exports, CBZ/CBR archives and image
  folders into a persistent PostgreSQL index.
- **Tags & translation** — namespaced tag cloud, instant autocomplete, and
  EhTagTranslation-based translations (Chinese input reverse-matches).
- **ExHentai integration** — metadata/category/tags via your own cookies, HTTP
  or SOCKS5 proxy.
- **Download manager** — concurrent page downloads, live progress, resumable
  retries, `max_pages`, cancel and bulk retry.
- **Favorites monitor** — watches the ten ExHentai favorite folders,
  auto-downloads missing galleries, metadata cache reused by scans, duplicate
  scan with ignore/restore.
- **Reader & history** — streaming paging, keyboard/space/click, auto-advance,
  saved reading position.
- **Telegram notifications** (download digest by default), activity log page,
  optional at-rest encryption
  (`ENCRYPTION_KEY`, AES-256-GCM), non-root runtime, rate limiting.

## Where to go next

| Topic | Page |
|-------|------|
| Deployment, volumes, scan-only libraries, TLS | [Deployment](Deployment-EN) |
| Using the UI (browse, reader, tags, downloads, favorites, settings) | [Usage](Usage-EN) |
| Backup & restore | [Backup](Backup-EN) |
| At-rest encryption & lost-key recovery | [Encryption](Encryption-EN) |
| REST API reference | [API](API) · browsable [openapi.json](openapi.json) |
| Development notes | [Development](Development) |
| Troubleshooting | [FAQ](FAQ-EN) |
| UI screenshots (EN & 中文) | [Screenshots](Screenshots-EN) |

> Pages in Chinese: [首页](Home) · [部署](Deployment) · [使用指南](Usage) ·
> [备份与恢复](Backup) · [静态加密](Encryption) · [常见问题](FAQ) ·
> [界面截图](Screenshots)

## License

[MIT](https://github.com/ResidualBlood/galleryvault/blob/main/LICENSE).
