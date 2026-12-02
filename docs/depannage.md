# Ce qui a coincé, et comment je m'en suis sorti

Un lab où tout marche du premier coup n'apprend pas grand-chose. Voici les petits blocages que j'ai rencontrés, classés par sujet.

## Abonnement et compte

| Problème | Ce qui se passait | Ce que j'ai fait |
|---|---|---|
| Mauvaise offre d'essai | La première offre proposée (Standard avec Copilot) n'inclut ni Intune ni l'accès conditionnel. | J'ai pris Business Premium, qui contient les deux. |
| Facturation | L'essai demande une carte et se transforme en abonnement payant. | J'ai coupé la facturation périodique dès le premier jour : l'abonnement reste utilisable jusqu'à la fin de l'essai, sans débit. |
| MFA inattendu | Après avoir désactivé les paramètres de sécurité par défaut, Microsoft a créé 4 règles d'accès conditionnel qui imposent le MFA. | J'ai choisi de les garder. Conséquence : chaque utilisateur doit enregistrer le MFA à sa première connexion. |

## Les portails

| Problème | Ce qui se passait | Ce que j'ai fait |
|---|---|---|
| Portails dans trois langues | Mon compte, Entra et Intune ont chacun leur réglage de langue, et ne se suivent pas. | Je les ai réglés un par un. Le centre d'administration Microsoft 365 est resté en anglais plusieurs heures avant de passer en français tout seul. |
| Traductions étranges | « Gestion des données de référence » désigne en réalité le MDM, et le choix s'appelle « Partiel » et non « Certains ». | J'ai appris à repérer le réglage par sa position et par son effet, pas seulement par son nom. |
| Catalogue de paramètres Intune | Ma recherche en français ne trouvait rien. | Les paramètres du catalogue sont cherchés par leur nom anglais (« inactivity limit » plutôt qu'« inactivité »). |

## Intune

| Problème | Ce qui se passait | Ce que j'ai fait |
|---|---|---|
| « Conforme » sans stratégie | Mon poste s'affichait conforme avant même que j'aie créé une stratégie de conformité. | J'ai compris que sans stratégie, Intune ne vérifie rien et marque l'appareil conforme. Je ne m'en sers donc pas comme preuve. |
| Application introuvable | 7-Zip n'existe pas dans le catalogue du Microsoft Store de Intune. | J'ai déployé VLC à la place. |
| Application pas encore installée | Intune ne livre pas tout de suite. | J'ai forcé une synchronisation, puis je vérifie plus tard au lieu de déclarer la réussite trop tôt. |
| Journaux de connexion vides | Les connexions d'Alice n'apparaissaient pas encore dans les journaux, une demi-heure après. | J'ai utilisé l'outil « What If » de l'accès conditionnel, qui simule ce que la règle ferait pour un utilisateur donné. |

## Le poste de test

| Problème | Ce qui se passait | Ce que j'ai fait |
|---|---|---|
| Clavier suisse dans la console web | Un mauvais clavier fausse les mots de passe tapés dans la machine virtuelle. | J'ai testé le clavier dans une zone de texte avant de taper le moindre mot de passe, et j'ai choisi des mots de passe sans caractères sensibles à la disposition du clavier. |
| MFA à la première connexion | Le premier compte à se connecter doit enregistrer Microsoft Authenticator. | J'ai fait cette première connexion dans une fenêtre privée, avant de joindre le PC, pour que la jonction se passe sans surprise. |
