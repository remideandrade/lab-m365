# Projet 2 : Intune et gestion d'un poste Windows

**Où j'en suis :** pc-lab est joint à Entra ID et géré par Intune. Ma stratégie de conformité et mon profil de sécurité se sont bien appliqués. Le déploiement de VLC a échoué à cause de la région du Store : je cherche une alternative. 🚧

## L'objectif

Voir comment une entreprise gère ses PC sans domaine Active Directory : le poste se rattache au cloud (Entra ID), puis Intune lui applique des règles, des applications et un contrôle de conformité.

## Ce que j'ai fait

1. J'ai repris mon PC de test : une machine virtuelle Windows 11 sous Proxmox, volontairement **pas** jointe à mon domaine Active Directory (les deux mondes sont comparés dans le projet 3).
2. J'ai activé l'enrôlement automatique dans Entra, uniquement pour le groupe Support : un poste joint par Alice ou Chloé s'enrôle tout seul dans Intune.
3. J'ai préparé Alice (groupe Support). Elle a choisi son mot de passe et enregistré Microsoft Authenticator, car les règles de Microsoft imposent le MFA à tous les comptes. Je l'ai fait dans une fenêtre privée, avant de toucher au PC.
4. J'ai joint pc-lab à Entra ID : Paramètres, Comptes, Accès professionnel ou scolaire, « Joindre cet appareil à Microsoft Entra ID », puis connexion avec Alice.
5. J'ai créé une stratégie de conformité Windows pour le groupe Support : pare-feu, antivirus et logiciel anti-espion exigés.
6. J'ai déployé VLC (application du Microsoft Store, installation obligatoire) pour le groupe Support. 7-Zip, mon premier choix, n'existe pas dans ce catalogue.
7. J'ai créé un profil de sécurité avec le catalogue de paramètres : verrouillage de la session après 600 secondes d'inactivité, pour le groupe Support.
8. J'ai forcé une synchronisation depuis Intune.

## Ce qui est vérifié, et ce qui ne l'est pas encore

| Point | État |
|---|---|
| pc-lab visible dans Entra (joint à Entra, propriétaire Alice, géré par Intune) | ✅ vérifié |
| pc-lab visible dans Intune (« Géré par Intune », « Entreprise ») | ✅ vérifié |
| Synchronisation réussie côté Windows, avec la zone « Security » gérée par Intune | ✅ vérifié |
| Ma stratégie de conformité évalue le poste | ✅ vérifié : « Conforme », dernier contact le 2 décembre à 18:35 (capture 8) |
| Mon profil de verrouillage est appliqué | ✅ Intune indique « Réussite » le 2 décembre à 18:35 (capture 7) |
| La session se verrouille réellement après 600 secondes d'inactivité | ⏳ pas encore observé |
| VLC installé sur le poste | ❌ échec : « L'application n'est pas disponible dans la région du store po… » (capture 9) |
| Ma règle CA01 (rapport seul) cible bien Alice | ✅ vérifié avec l'outil « What If » (voir le [projet 1](../projet-1-entra-id-m365/)) |

Mes deux stratégies sont arrivées sur le poste le 2 décembre à 18:35, au moment où Alice y a ouvert une session. Il semble donc qu'une stratégie attribuée à un groupe d'utilisateurs n'atteigne le poste qu'une fois cet utilisateur connecté.

Un piège : avant ma stratégie, le poste s'affichait déjà « Conforme ». C'est normal : sans stratégie, Intune ne vérifie rien et considère l'appareil comme conforme. Ce n'était donc pas une preuve.

## Mes galères

- **Les portails en trois langues.** Mon compte, Entra et Intune ont chacun leur réglage de langue. Le centre d'administration Microsoft 365 est resté en anglais plusieurs heures, puis est passé en français tout seul. J'avais évité de me reconnecter pour le forcer : pas de compte de secours, et une reconnexion déclenche le MFA.
- **La traduction française d'Intune et d'Entra.** « Gestion des données de référence » désigne en fait le MDM (la gestion des appareils), et le choix s'appelle « Partiel » et non « Certains ». Il m'a fallu un moment pour trouver le bon réglage d'enrôlement.
- **Le catalogue du Store.** 7-Zip introuvable : j'ai pris VLC.
- **Le catalogue de paramètres est en anglais.** Je cherchais « inactivité », il fallait « inactivity ».
- **Une description erronée.** Ma stratégie de conformité parlait de mot de passe alors que je n'en exigeais pas : je l'ai corrigée avant de créer la stratégie.
- **Des écrans en retard.** La fiche de l'appareil affichait « Aucune stratégie de configuration d'appareil » alors que le rapport du profil indiquait « Réussite ». Je me fie désormais aux rapports de chaque stratégie.
- **VLC refusé par le Store.** L'installation a échoué avec un message sur la région du Store. Je n'ai lu que le début du message, tronqué par le portail : j'ai dû élargir la colonne pour le voir.

## Ce que j'ai appris

- Joindre un PC à Entra ID et l'enrôler dans Intune sont deux choses différentes. L'enrôlement automatique les enchaîne, pour les utilisateurs du groupe choisi.
- Une stratégie de **conformité** vérifie l'état du poste. Un profil de **configuration** impose un réglage. Ce ne sont pas les mêmes outils.
- Intune ne livre pas tout instantanément : une application ou un réglage peut mettre du temps à arriver.
- Une stratégie attribuée à un groupe d'**utilisateurs** semble n'arriver qu'une fois l'utilisateur connecté sur le poste. J'avais d'abord cru mon hypothèse réfutée à tort, parce que la fiche de l'appareil affichait des informations en retard.

## Ce qu'il me reste à faire

- Comprendre l'échec de VLC (la région du Store de Windows sur le poste ?) ou déployer une autre application.
- Observer le verrouillage après 10 minutes d'inactivité, avec une session ouverte au nom d'Alice.
- Relire les journaux de connexion d'Alice quand ils seront disponibles, pour voir ce que CA01 a réellement évalué.

## Captures d'écran

Le poste dans Entra :

![pc-lab dans Entra](captures/01-appareil-dans-entra.jpg)

Le poste dans Intune :

![pc-lab dans Intune](captures/02-appareil-dans-intune.jpg)

La stratégie de conformité :

![Stratégie de conformité](captures/03-strategie-de-conformite.jpg)

Le profil de sécurité (verrouillage automatique) :

![Profil de sécurité](captures/04-profil-de-securite.jpg)

L'application VLC :

![Application VLC](captures/05-application-vlc.jpg)

Côté Windows : le poste est bien géré par Intune et la synchronisation a réussi :

![pc-lab géré par Intune](captures/06-pc-lab-gere-par-intune.jpg)

Le profil de verrouillage appliqué sur le poste (« Réussite ») :

![Profil de sécurité appliqué](captures/07-profil-applique-reussite.jpg)

La stratégie de conformité qui évalue le poste (« Conforme ») :

![Conformité évaluée](captures/08-conformite-evaluee.jpg)

L'échec de VLC (région du Store) :

![Échec de VLC](captures/09-vlc-echec-region-du-store.jpg)
