# Briques de rapport & Filtres de production

## Filtres d'hygiène de production

Configurables par tâche dans **General, Layout & Scope Filters** :

* **Exclude Host Regex** : expression régulière insensible à la casse pour écarter les équipements de labo/test (ex. `-lab|pa-440|test`).
* **Stale Down (d)** : nombre de jours au-delà duquel un équipement hors-ligne est classé en *Long-term / Stale Down* et exclu des calculs de SLA et des alertes actives (ex. `30`).
* **Strip Domain Suffix** : supprime un suffixe DNS dans les tableaux pour compacter l'affichage (ex. `.univ-paris3.fr`).

## Les 7 briques modulaires

1. **Availability & SLA** : disponibilité sur `24h`, `7d`, `30d`, `90d` (calculée depuis `device_outages`) et `365d`, ventilée par type/OS avec liste des pires équipements.
2. **Fleet Status & Reboots** : inventaire par type séparant équipements sains, reboots `<24h`, pannes récentes et pannes longue durée (*stale*).
3. **Interfaces (Erreurs & Saturation)** :
   * **Active Port Errors** : ports avec taux d'erreurs In/Out actif (`EPS`).
   * **High-Utilization Interfaces** : interfaces physiques et Port-Channels (`ethernetCsmacd`, `ieee8023adLag`, etc.) opérationnelles (`up`) dépassant le seuil configuré (loopbacks, SVI et pics aberrants `>120%` exclus).
4. **Routing Health** : sessions BGP (établies, down/idle, flappées `<24h`), instances OSPFv2/OSPFv3 et comptage des VRFs (mode *Exceptions Only* ou *Full Table*).
5. **Wireless Controllers & Linux Applications** : synthèses des contrôleurs Wi-Fi (APs, clients) et applications Linux supervisées.
6. **Compute, Storage, OOB Hardware & Optics** :
   * CPU / RAM (hors `Cached` / `Buffers`) / Disques (seuils configurables, anomalies MIB `>100%` filtrées).
   * États matériels via `state_translations` (`Warning`/`Critical` uniquement).
   * Optiques SFP `dBm` en dépassement réel de `sensor_limit` / `sensor_limit_low` (lanes inutilisées à `-40 dBm` ignorées).
7. **Power, UPS & PDU** : alertes réelles sur capteurs d'état ou dépassement de seuils, plus Top charge (%) et puissance (W) dédupliqué par équipement.
