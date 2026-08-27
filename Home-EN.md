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
