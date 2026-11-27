## 0.5.0
- Interface Ingress responsive avec pages Synthèse, Comptes ENGIE, MQTT, Synchronisations, Journal et Graphiques.
- Historique persistant des 250 dernières synchronisations et publications MQTT.
- Test réel de connexion au broker depuis l’interface, sans journaliser les identifiants.
- Endpoint /api/status sans secret pour le diagnostic local via Ingress.
- Migration tolérante des anciennes configurations et conservation des archives par contrat.
- Suite portée à 11 tests automatisés.

## 0.4.0
- Authentification ENGIE mobile et MFA à code ; renouvellement automatique des jetons et découverte des contrats.
- Mode session web de secours, conservation des coûts TTC exacts, graphiques et API par contrat.
- Pipeline publication du catalogue après Docker si ENGIE_CATALOG_TOKEN configuré.
- Compatibilité des jetons mobiles avec les endpoints web, MFA réel et MQTT à valider sur HA.

## 0.1.0
- Première base Docker et interface Ingress, comptes et archives séparés, MQTT pour le compte actif, synchronisation planifiée.
- Session web ENGIE à renouveler manuellement. MFA intégré non disponible dans cette version.

