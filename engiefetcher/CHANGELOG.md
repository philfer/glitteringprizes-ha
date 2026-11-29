## 0.5.23

- Persistance locale en mode `0600` des cookies mobiles créés pendant le MFA,
  afin que la restauration du jeton conserve la session attendue par ENGIE.
- Recréation du cookie de session lorsqu’aucun cookie mobile sauvegardé n’existe
  et mise à jour du fichier après renouvellement du jeton.
- Protection anti-boucle : aucun nouveau SMS MFA n’est envoyé lorsqu’une session
  créée depuis moins de dix minutes est encore refusée.

## 0.5.22

- Envoi systématique du code postal requis par l’historique journalier ENGIE ;
  suppression des variantes désormais rejetées par HTTP 400.
- Détection explicite de `SEC_KO_EXPIRATION` après renouvellement du jeton.
- Réauthentification mobile automatique à partir des identifiants stockés dans
  `/data` et envoi du MFA SMS lorsque ENGIE l’exige. Aucun secret n’est ajouté
  aux journaux ni au dépôt.

## 0.5.21

- Journal technique local des requêtes et réponses ENGIE, consultable dans la
  page Journal avec le statut, la route et le corps de réponse masqué.
- Masquage récursif des jetons, cookies, e-mail, références client, contrats et
  longues valeurs d’identification avant toute écriture ; rotation du fichier
  local et aucune publication de ces données sur GitHub.
- Renouvellement forcé du jeton puis second essai lorsque les routes de contrôle
  répondent HTTP 401 ou 403.

## 0.5.20

- Alignement de l’identité réseau sur l’application Android ENGIE 10.31.1
  actuellement distribuée, tout en conservant le même parcours OAuth officiel.
- Diagnostic en lecture seule des routes contrat, relevé et historique mensuel
  après un refus journalier ; seuls les statuts HTTP sont affichés, jamais les
  réponses, identifiants, cookies ou jetons.

## 0.5.19

- Repli automatique de la fenêtre d’historique mobile ENGIE de 400 à 365, 90
  puis 31 jours lorsque le service refuse une période trop longue (HTTP 400).
- Conservation des dates et montants TTC exacts renvoyés par ENGIE ; aucune
  estimation n’est introduite par ce repli.

## 0.5.18
- Poursuite automatique vers les variantes de passerelle suivantes lorsqu'ENGIE refuse une forme d'appel par HTTP 400.
- Les erreurs serveur inattendues restent immédiatement visibles et aucune donnée approximative n'est produite.

## 0.5.17
- Compatibilité avec les variantes de passerelle ENGIE pour l'historique gaz quotidien.
- Essais sécurisés des identités d'appel Android et web, avec et sans filtre postal selon la politique appliquée au compte.
- Les relevés restent obligatoirement issus de l'historique quotidien ENGIE avec consommation, coût TTC et abonnement exacts ; aucune estimation n'est ajoutée.

## 0.5.16
- Ajout d’une connexion mobile MFA dédiée utilisant intégralement le flux OAuth Android officiel de `ha-engie-api`.
- Conservation séparée des sessions web et mobile, avec sélection explicite du canal utilisé pour la synchronisation.
- Les identifiants locaux déjà enregistrés sont réutilisés : seul le code MFA reste à saisir.

## 0.5.15
- Réutilisation du même MFA pour enregistrer, lorsque ENGIE l’autorise, les jetons mobiles renouvelables en plus de la session web.
- Bascule automatique du compte vers le mode mobile lorsque ces jetons ont été obtenus.
- Diagnostic d’authentification limité aux noms/domaines/chemins des cookies, sans aucune valeur ni jeton.

## 0.5.14
- Enregistrement persistant de l’e-mail et du mot de passe ENGIE dans le répertoire privé `/data` de l’application (fichier en mode `0600`).
- Réutilisation automatique des identifiants enregistrés lorsque le champ mot de passe est laissé vide.
- Le mot de passe n’est jamais renvoyé dans l’interface ni inscrit dans les journaux ; ajout d’une commande d’effacement dédiée.

## 0.5.13

- Sélection des cookies conforme au navigateur selon le domaine et le chemin de
  l'endpoint `/maconso-ws`.
- Exclusion des cookies limités au callback `/auth-ws`, qui pouvaient masquer la
  session destinée aux données de consommation.
- Gestion automatique du Cookie lors de l'appel `creation-cookie`.

## 0.5.12

- Reproduction exacte du double encodage du paramètre OAuth `state` effectué par
  le JavaScript officiel ENGIE.
- Correction du callback HTTP 400 observé après validation réussie du code MFA.

## 0.5.11

- Utilisation d'une identité navigateur cohérente sur toute la chaîne OAuth web
  ENGIE : autorisation, redirections, callback et création du cookie.
- Diagnostic par étape du passage MFA vers la session web, sans contenu de réponse
  ni secret dans l'interface ou les journaux.

## 0.5.10

- Diagnostic sûr de l'étape d'authentification primaire ENGIE : identifiants refusés,
  protection de sécurité, limitation temporaire ou indisponibilité du service.
- Le corps de réponse Okta et les secrets restent masqués ; seul le code HTTP utile
  au dépannage peut être affiché.

## 0.5.9

- Authentification directe avec le client OAuth web officiel ENGIE et son callback `auth-ws`.
- Le parcours e-mail/mot de passe/MFA crée maintenant une session `PARTICULIERS_WEB` persistante sans copie manuelle de cookie.
- Les cookies restent exclusivement dans `/data`, avec permissions restrictives, et ne sont jamais journalisés.
- Conservation du mode mobile comme diagnostic de compatibilité, sans estimation des coûts TTC.

## 0.5.8

- Validation immédiate de la session web contre l’endpoint ENGIE `gazJour` avant tout stockage local.
- Revalidation manuelle d’une session enregistrée, avec historique de test et sans journaliser les cookies.
- Normalisation stricte de l’en-tête Cookie et refus des commandes curl ou en-têtes complets.
- Diagnostic confirmé : les jetons OAuth mobiles seuls ne constituent pas une session web ENGIE.

## 0.5.7

- Appel des endpoints web exacts avec les cookies OAuth ENGIE, sans en-têtes mobiles incompatibles.
- Conservation du repli mobile et diagnostic distinct entre refus web et refus mobile.
- Les mots de passe, jetons, cookies et corps d’erreur ne sont jamais journalisés.

## 0.5.6

- Retour à l’identité Android 10.28.0 réellement documentée par `ha-engie-api` 0.2.1.
- Interrogation prioritaire de l’historique mobile, sans appel web préalable refusé.
- Second essai sûr avec l’identité d’appel `PARTICULIERS_ANDROID` utilisée par le cookie client ENGIE.
- Aucun calcul ni estimation du coût TTC : les composantes exactes restent obligatoires.

## 0.5.5

- Appel direct de l'endpoint mobile journalier afin de ne plus masquer les refus ENGIE.
- Validation stricte des champs de consommation, coût TTC, abonnement et date avant archivage.
- Diagnostics non sensibles distincts pour refus HTTP, historique vide et coût exact manquant.

## 0.5.4

- Limitation du premier chargement mobile à la fenêtre maximale de 400 jours acceptée par ENGIE.
- Conservation d'au moins 31 jours lors des synchronisations incrémentales.

## 0.5.3

- Validation réelle du MFA SMS et découverte du contrat gaz depuis Home Assistant.
- Repli automatique sur l'historique journalier mobile ENGIE lorsque les jetons mobiles sont refusés par les endpoints web.
- Conservation exclusive des coûts TTC et abonnements effectivement retournés par ENGIE ; synchronisation refusée si un coût requis manque.
- Dates originales ENGIE et températures mobiles conservées dans l'archive par contrat.

## 0.5.2

- Alignement de l'identité mobile sur l'application ENGIE Android 10.31.1.
- Diagnostic d'authentification précis sans exposer identifiants, jetons ou réponses ENGIE.
- Conservation du parcours MFA et des données persistantes lors de la mise à jour.

## 0.5.1

- Normalisation automatique des noms de comptes locaux (espaces, majuscules et accents).
- Messages de validation explicites dans l'interface Ingress.
- Validation réelle de la connexion à Mosquitto depuis Home Assistant.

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

