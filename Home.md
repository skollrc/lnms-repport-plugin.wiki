# LibreNMS Infrastructure & SLA Reporter (`TrafficReporter` v4)

**TrafficReporter** est un plugin natif pour LibreNMS transformant le reporting trafic en un véritable **centre de reporting Infrastructure, SLA, Réseau et Santé matérielle** avec archivage HTML intégré.

## Fonctionnalités principales

* **Report Center (Archives HTML)** : snapshots autonomes (graphes RRD encodés en base64 + CSS `@media print` pour export PDF), métadonnées KPI JSON, visionneuse intégrée et renvoi par mail en 1 clic.
* **Bannière KPI + Delta ($\Delta$)** : comparaison automatique des indicateurs clés par rapport à l'exécution précédente de la même tâche.
* **4 Templates de fréquence** : `Daily Ops`, `Weekly Net/Sec`, `Monthly SLA/Cap` et `Quarterly Executive`.
* **7 Briques modulaires** : SLA/Disponibilité, État du parc & Reboots, Erreurs/Saturation de ports physiques & LAG, Routage (BGP/OSPF/OSPFv3/VRFs), Wi-Fi & Applications Linux, Santé matérielle/Stockage/Optique SFP, Énergie/UPS/PDU.
* **Graphes dynamiques épinglés** : ports (`port_bits`, `port_errors`, etc.) et graphes d'équipements découverts dynamiquement depuis LibreNMS (`device_panos_sessions`, `device_wireless_clients`, etc.).
* **Filtres d'hygiène de production** : exclusion par regex, seuil d'équipements hors-ligne de longue durée (*stale down*) et raccourcissement du suffixe de domaine.

## Démarrage rapide

Consultez [[Installation & Upgrade|Installation]] pour déployer le plugin, puis [[Configuration & Templates|Configuration]] pour paramétrer vos premiers rapports.
