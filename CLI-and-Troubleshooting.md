# CLI, Cron & Dépannage

## Planification automatique (Cron)

Créez `/etc/cron.d/librenms-traffic-reporter` :

~~~cron
* * * * * librenms php /opt/librenms/app/Plugins/TrafficReporter/Console/run_scheduled.php >> /opt/librenms/storage/app/traffic-reporter/cron.log 2>&1
~~~

## Exécution manuelle en CLI

Toujours exécuter sous l'utilisateur `librenms` :

~~~bash
# Mode cron normal (exécute uniquement les tâches échues)
sudo su - librenms -s /bin/bash -c "php /opt/librenms/app/Plugins/TrafficReporter/Console/run_scheduled.php"

# Forcer toutes les tâches (ou une tâche précise)
sudo su - librenms -s /bin/bash -c "php /opt/librenms/app/Plugins/TrafficReporter/Console/run_scheduled.php --force"
sudo su - librenms -s /bin/bash -c "php /opt/librenms/app/Plugins/TrafficReporter/Console/run_scheduled.php --force --task=daily"

# Générer et archiver les snapshots dans le Report Center sans envoyer d'email
sudo su - librenms -s /bin/bash -c "php /opt/librenms/app/Plugins/TrafficReporter/Console/run_scheduled.php --force --archive-only"
~~~

## Dépannage rapide

* **Page blanche ou erreur `ViewException` après mise à jour** : videz le cache Blade et rechargez PHP-FPM :
  ~~~bash
  sudo su - librenms -s /bin/bash -c "php /opt/librenms/lnms view:clear"
  systemctl list-units --type=service --state=running --no-legend '*fpm*' | awk '{print $1}' | xargs -r systemctl reload
  ~~~
* **Vérifier les journaux** :
  * Journal du plugin : `/opt/librenms/storage/app/traffic-reporter/run.log`
  * Journal LibreNMS : `/opt/librenms/logs/librenms.log`
* **Problème de droits sur les archives ou tâches** :
  ~~~bash
  sudo chown -R librenms:librenms /opt/librenms/storage/app/traffic-reporter
  ~~~
