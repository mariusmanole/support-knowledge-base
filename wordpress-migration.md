# Migrating a WordPress site

**Symptom:** the customer wants to move a WordPress site to a new server,
a new hosting account, or a new domain/folder, and keep everything working.

## The idea in one minute

A WordPress site has two parts: the **files** (WordPress core, themes,
plugins, uploads) and the **database** (posts, pages, settings, users).
A migration means copying both, then pointing the domain to the new place.

## Before you start

- Make a full backup of the files and the database, and keep it until the
  migration is confirmed
- Note the current PHP version, the database name and the list of plugins
- Check that the new server meets the requirements (PHP version, memory limit)
- Lower the TTL of the DNS records a few hours before, so the switch is faster

## Steps

1. **Back up** the files and export the database (for example with
   phpMyAdmin or `mysqldump`).
2. **Copy the files** to the new location (FTP, SFTP, or a backup/restore
   tool in the control panel).
3. **Create a new database and user** on the new server, then import the
   exported database.
4. **Update `wp-config.php`** with the new database name, user and password.
5. **If the domain or folder changes**, replace the old URL with the new one
   in the database. Use a tool that handles serialized data (for example
   WP-CLI `search-replace` or a plugin made for this). Do not use a plain
   text find-and-replace, because it can break serialized values.
6. **Check `.htaccess`** and permalinks. Re-save the permalinks in the
   WordPress admin if pages return 404.
7. **Test before the DNS switch.** Use a temporary URL or edit your local
   `hosts` file to see the new site while the domain still points to the old one.
8. **Switch DNS** (A record or nameservers) once everything works.
9. **Check SSL** on the new server and issue or install the certificate.

## Common problems and fixes

| Problem | Likely cause | What to check |
|---|---|---|
| "Error establishing a database connection" | Wrong credentials in wp-config.php | DB name, user, password, host |
| White screen | PHP error or incompatible plugin/theme | Error log, PHP version |
| Pages return 404 | Missing or wrong .htaccess | Re-save permalinks, check rewrite rules |
| Images missing or broken | Old URLs still in the database | Search-replace of the old URL |
| Redirects to the old site | Old URL in `siteurl`/`home` options | Settings or wp-config.php overrides |
| Mixed content warnings | Links still use http | Update URLs to https |
| Upload fails | Low PHP upload or memory limit | php.ini / .user.ini values |

## Tips

- Never delete the old site until the customer confirms the new one works
- Check email too: if the domain also receives email, make sure the MX and
  SPF records are not lost when DNS changes
- Write down every step and every change in the ticket
