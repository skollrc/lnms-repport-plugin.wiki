# Installation & Mise à jour

## Installation / Mise à jour en 1 commande

Exécutez sur le serveur LibreNMS (en `root` ou via `sudo`) :

~~~bash
curl -fsSL https://raw.githubusercontent.com/skollrc/lnms-repport-plugin/main/scripts/install.sh | sudo bash
~~~

## Permissions et activation du plugin

~~~bash
sudo chown -R librenms:librenms /opt/librenms/app/Plugins/TrafficReporter /opt/librenms/storage/app/traffic-reporter
sudo su - librenms -s /bin/bash -c "php /opt/librenms/lnms plugin:enable TrafficReporter"
sudo su - librenms -s /bin/bash -c "php /opt/librenms/lnms view:clear"
~~~

Si PHP-FPM est utilisé, rechargez le service pour vider l'OPcache (géré automatiquement par `install.sh` depuis la v4.0.1) :

~~~bash
systemctl list-units --type=service --state=running --no-legend '*fpm*' | awk '{print $1}' | xargs -r systemctl reload
~~~

## Emplacement des données persistantes

Toutes les données sont stockées hors du dossier du code plugin et sont conservées lors des mises à jour :

| Chemin | Contenu |
| :--- | :--- |
| `/opt/librenms/storage/app/traffic-reporter/config.json` | Configuration globale (token API & SMTP chiffrés) |
| `/opt/librenms/storage/app/traffic-reporter/tasks/*.json` | Définitions des tâches planifiées |
| `/opt/librenms/storage/app/traffic-reporter/archives/*.{html,json}` | Snapshots HTML archivés et métadonnées KPI |
| `/opt/librenms/storage/app/traffic-reporter/run.log` | Journal d'exécution |
