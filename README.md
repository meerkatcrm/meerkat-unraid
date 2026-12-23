# Unraid Community Applications templates

Community Applications templates maintained by [fbuchner](https://github.com/fbuchner).

## Apps

| App | Template | Source |
| --- | --- | --- |
| Meerkat CRM | [`templates/meerkat-crm.xml`](templates/meerkat-crm.xml) | [meerkatcrm/meerkat-crm](https://github.com/meerkatcrm/meerkat-crm) |

## Meerkat CRM

A self-hosted personal CRM — contacts, circles, relationships, notes, activities and
reminders, plus a built-in CardDAV server for two-way sync with your phone. Data lives
in a single SQLite database in your appdata share.

Image: `ghcr.io/meerkatcrm/meerkat-crm:latest` (linux/amd64 and linux/arm64).

### Before you start

Generate a JWT secret of at least 32 characters and paste it into the **JWT Secret Key**
field — the container will not start without one:

```bash
openssl rand -base64 48
```

### After install

Open the WebUI (default `http://<tower-ip>:7300`) and register the first account. Once
your accounts exist, set **Disable Registration** to `true` to stop further sign-ups.

If you put Meerkat behind a reverse proxy, set **Frontend URL** to the exact public URL
(e.g. `https://crm.example.com`) and **Cookie Secure** to `true`.

### Backups

Back up both mapped paths:

- `/mnt/user/appdata/meerkat-crm/data` — SQLite database
- `/mnt/user/appdata/meerkat-crm/photos` — contact photos

## Support

Open an issue on [meerkatcrm/meerkat-crm](https://github.com/meerkatcrm/meerkat-crm/issues).

## License

Templates in this repository are MIT licensed. See [LICENSE](LICENSE).
