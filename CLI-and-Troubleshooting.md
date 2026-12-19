# CLI, Cron & Troubleshooting

## Cron Schedule

Create `/etc/cron.d/librenms-lnms-repport-plugin`:

```cron
* * * * * librenms /opt/librenms/lnms lnms-repport-plugin:run >> /opt/librenms/storage/app/lnms-repport-plugin/cron.log 2>&1
```

## Manual Artisan CLI Execution

Run as the `librenms` user:

```bash
# Run due tasks only (cron mode)
sudo -H -u librenms /opt/librenms/lnms lnms-repport-plugin:run

# Force all tasks (or a single task)
sudo -H -u librenms /opt/librenms/lnms lnms-repport-plugin:run --force
sudo -H -u librenms /opt/librenms/lnms lnms-repport-plugin:run --force --task=daily

# Archive snapshots in Report Center without sending email
sudo -H -u librenms /opt/librenms/lnms lnms-repport-plugin:run --force --archive-only
```

## Troubleshooting

- **Stale routes or views after upgrade**: clear Laravel caches and reload PHP-FPM:
  ```bash
  sudo -H -u librenms php /opt/librenms/artisan route:clear
  sudo -H -u librenms php /opt/librenms/artisan view:clear
  systemctl list-units --type=service --state=running --no-legend '*fpm*' | awk '{print $1}' | xargs -r sudo systemctl reload
  ```
- **Logs**:
  - Plugin log: `/opt/librenms/storage/app/lnms-repport-plugin/run.log`
  - LibreNMS log: `/opt/librenms/logs/librenms.log`
- **File ownership**:
  ```bash
  sudo chown -R librenms:librenms /opt/librenms/storage/app/lnms-repport-plugin
  ```
