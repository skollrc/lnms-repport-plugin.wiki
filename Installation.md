# Installation & Upgrade

## Install from Packagist (Recommended)

Run as the `librenms` user on your LibreNMS server:

```bash
sudo -H -u librenms /opt/librenms/lnms plugin:add skollrc/lnms-repport-plugin
sudo -H -u librenms /opt/librenms/lnms plugin:enable lnms-repport-plugin
```

## Updating to a New Release

```bash
sudo -H -u librenms /opt/librenms/lnms plugin:add skollrc/lnms-repport-plugin
sudo -H -u librenms /opt/librenms/lnms view:clear
```

## Migrating from Legacy Local Plugin (`TrafficReporter` v4)

```bash
sudo -H -u librenms /opt/librenms/lnms plugin:disable TrafficReporter
sudo rm -rf /opt/librenms/app/Plugins/TrafficReporter
sudo cp -a /opt/librenms/storage/app/traffic-reporter /opt/librenms/storage/app/lnms-repport-plugin
sudo chown -R librenms:librenms /opt/librenms/storage/app/lnms-repport-plugin
sudo -H -u librenms /opt/librenms/lnms plugin:add skollrc/lnms-repport-plugin
sudo -H -u librenms /opt/librenms/lnms plugin:enable lnms-repport-plugin
```

## Persistent Storage Layout

All runtime state is stored outside `vendor/` and survives LibreNMS and plugin updates:

| Path | Purpose |
| :--- | :--- |
| `/opt/librenms/storage/app/lnms-repport-plugin/config.json` | Global settings (encrypted API token & SMTP credentials) |
| `/opt/librenms/storage/app/lnms-repport-plugin/tasks/*.json` | Scheduled task definitions |
| `/opt/librenms/storage/app/lnms-repport-plugin/archives/*.{html,json}` | Archived HTML snapshots & KPI metadata |
| `/opt/librenms/storage/app/lnms-repport-plugin/run.log` | Execution log |
