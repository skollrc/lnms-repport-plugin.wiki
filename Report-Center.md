# Report Center & Archives HTML

L'onglet **Report Center** centralise tous les snapshots générés par les tâches ayant l'option **Auto-archive in Report Center** activée.

## Fonctionnalités de la visionneuse

* **Filtres rapides** : par fréquence (`daily`, `weekly`, `monthly`, `quarterly`, `custom`) et par tâche.
* **Consultation intégrée** : affichage direct du rapport complet en iframe avec ses graphes RRD embarqués en base64.
* **Print / PDF** : feuille de style `@media print` dédiée pour un export PDF propre depuis le navigateur.
* **Open Standalone** : ouverture du snapshot HTML pur dans un nouvel onglet.
* **Resend by Email** : ré-envoi d'une archive vers les destinataires d'origine ou une adresse personnalisée (conversion automatique des images base64 en pièces jointes CID compatibles Outlook/Gmail).

## Calcul des Deltas KPI

Chaque archive enregistre un fichier `.json` compagnon contenant les KPI clés (`devices_down`, `devices_warn`, `port_errors_count`, `bgp_down`, `ospf_zero_nbr`, `sla_global`). Lors de l'exécution suivante de la même tâche, la bannière KPI affiche automatiquement l'évolution par rapport au snapshot précédent (`=`, `+N`, `-N`).
