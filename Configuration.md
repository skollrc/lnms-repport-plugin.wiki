# Configuration & Templates de fréquence

L'interface d'administration est accessible dans LibreNMS via **Plugins → TrafficReporter** (`/plugin/TrafficReporter`).

## 1. Paramètres globaux (`Global Settings`)

* **LibreNMS Internal Base URL** : URL interne utilisée par le plugin pour récupérer les graphes PNG via l'API (ex. `http://127.0.0.1` ou `https://nms.domaine.tld`).
* **LibreNMS API Token** : jeton API créé dans LibreNMS (stocké chiffré dans `config.json`).
* **Mail Delivery Mode** :
  * `Use LibreNMS Global Mail Settings` *(recommandé)* : réutilise la configuration mail globale de LibreNMS.
  * `Localhost Relay` : envoi via `127.0.0.1:25` ou binaire `sendmail`.
  * `Custom External SMTP` : serveur SMTP externe dédié avec STARTTLS/SSL et authentification.

## 2. Templates de fréquence (1 clic)

Chaque tâche peut appliquer l'un des 4 profils prédéfinis sans écraser les destinataires ni les graphes déjà épinglés :

| Template | Objectif | Contenu type |
| :--- | :--- | :--- |
| **Daily Ops** | Exploitation quotidienne (*silence vert*) | Down récents, reboots `<24h`, erreurs de ports actives, exceptions BGP/OSPF, alertes matérielles/UPS |
| **Weekly Net/Sec** | Revue hebdomadaire réseau & sécurité | SLA 7j, saturation & erreurs de ports, exceptions routage, Wi-Fi/Apps, graphes WAN/Firewall/WLC |
| **Monthly SLA/Cap** | Capacité & SLA mensuel | SLA 30j, seuils CPU/RAM/Disque, vue complète routage & charge électrique UPS/PDU |
| **Quarterly Exec** | Synthèse trimestrielle direction | SLA consolidé 90j / 365j et tendances long terme |

## 3. Graphes épinglés

* **Pinned Port Graphs** : recherche d'interface par hostname, `ifName` ou `ifAlias` (`port_bits`, `port_errors`, `port_upkts`, `port_nupkts`).
* **Pinned Device Graphs** : recherche d'équipement puis découverte automatique des graphes disponibles dans MariaDB (`device_panos_sessions`, `device_wireless_clients`, `device_load`, `device_storage`, `device_temperature`, etc.).
