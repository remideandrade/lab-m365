# Projet 2 : Intune et gestion d'un poste Windows

**Où j'en suis :** mon PC de test (pc-lab) est joint à Entra ID et géré par Intune. J'ai créé une stratégie de conformité, un profil de sécurité et un déploiement d'application. Il me reste à vérifier leurs effets sur le poste. 🚧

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
| VLC installé sur le poste | ⏳ en cours : Intune affiche « Applications gérées : En cours : 1 », mais VLC n'est pas encore sur le poste, même après un redémarrage |
| Verrouillage après 600 secondes réellement appliqué | ⏳ non : le profil n'est pas arrivé sur le poste (Intune indique « Aucune stratégie de configuration d'appareil ») |
| Ma règle CA01 (rapport seul) cible bien Alice | ✅ vérifié avec l'outil « What If » (voir le [projet 1](../projet-1-entra-id-m365/)) |
| État de conformité calculé avec ma stratégie | ⏳ non : le poste n'est évalué que par la stratégie par défaut d'Intune, pas par la mienne |

Un piège : avant ma stratégie, le poste s'affichait déjà « Conforme ». C'est normal : sans stratégie, Intune ne vérifie rien et considère l'appareil comme conforme. Ce n'était donc pas une preuve.

## Mes galères

- **Les portails en trois langues.** Mon compte, Entra et Intune ont chacun leur réglage de langue. Le centre d'administration Microsoft 365 est resté en anglais plusieurs heures, puis est passé en français tout seul. J'avais évité de me reconnecter pour le forcer : pas de compte de secours, et une reconnexion déclenche le MFA.
- **La traduction française d'Intune et d'Entra.** « Gestion des données de référence » désigne en fait le MDM (la gestion des appareils), et le choix s'appelle « Partiel » et non « Certains ». Il m'a fallu un moment pour trouver le bon réglage d'enrôlement.
- **Le catalogue du Store.** 7-Zip introuvable : j'ai pris VLC.
- **Le catalogue de paramètres est en anglais.** Je cherchais « inactivité », il fallait « inactivity ».
- **Une description erronée.** Ma stratégie de conformité parlait de mot de passe alors que je n'en exigeais pas : je l'ai corrigée avant de créer la stratégie.

## Ce que j'ai appris

- Joindre un PC à Entra ID et l'enrôler dans Intune sont deux choses différentes. L'enrôlement automatique les enchaîne, pour les utilisateurs du groupe choisi.
- Une stratégie de **conformité** vérifie l'état du poste. Un profil de **configuration** impose un réglage. Ce ne sont pas les mêmes outils.
- Intune ne livre pas tout instantanément : une application ou un réglage peut mettre du temps à arriver.
- Une première hypothèse s'est révélée fausse : j'avais pensé que mes stratégies, attribuées à un groupe d'**utilisateurs**, attendaient que cet utilisateur ouvre une session sur le poste. Alice s'est connectée, et rien n'est arrivé. La cause reste à trouver.

## Ce qu'il me reste à faire

- Comprendre pourquoi mes stratégies n'arrivent pas : même avec une session ouverte au nom d'Alice et une synchronisation réussie, Intune répond « Aucune mise à jour de stratégie ».
- Essayer de les attribuer aussi à l'appareil (« Tous les appareils », acceptable dans un lab d'un seul poste), puis resynchroniser et revérifier VLC, le verrouillage et la conformité.
- Vérifier que ma stratégie de conformité évalue bien le poste.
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
