# Mon lab Microsoft 365, Entra ID et Intune

Salut, moi c'est Rémi 👋

Je viens du monde TSSR (technicien systèmes, réseaux et cybersécurité) et je vise un poste en administration systèmes et réseaux, avec une spécialisation en cybersécurité. Ce dépôt, c'est mon terrain d'entraînement : un petit lab monté chez moi, sur mon homelab Proxmox, pour comprendre comment on gère les utilisateurs et les postes de travail aujourd'hui, sur site comme dans le cloud.

Je ne cherche pas à faire joli. Je veux montrer ce que j'ai fait, comment je l'ai fait, et surtout ce qui m'a bloqué, parce que c'est là qu'on apprend le plus.

## Le lab en deux mots

Tout tourne sur un serveur Proxmox à la maison, avec deux machines virtuelles :

| Machine | Rôle | Ce que j'y fais |
|---|---|---|
| `dc-lab` | Windows Server 2025 (version d'évaluation) | Un petit Active Directory sur site : domaine, utilisateurs, groupes, GPO |
| `pc-lab` | Windows 11 Pro | Le poste d'un utilisateur : je le rattacherai au cloud (Entra ID) et je le gérerai avec Intune |

Les deux machines sont isolées dans mon réseau perso, avec des comptes de test. Il n'y a rien de réel dedans.

## Les trois projets

| # | Projet | Où j'en suis |
|---|---|---|
| 1 | [Entra ID et Microsoft 365](projet-1-entra-id-m365/) : utilisateurs, groupes, licences, MFA, accès conditionnel | À venir. Je lance l'essai gratuit de Microsoft 365 très bientôt |
| 2 | [Intune](projet-2-intune/) : enrôler un poste, conformité, déploiement d'une appli, paramètre de sécurité | À venir, juste après le projet 1 |
| 3 | [Active Directory sur site contre Entra ID et Intune](projet-3-ad-vs-cloud/) : un comparatif que je sais expliquer à voix haute | La partie sur site est montée, le comparatif est rédigé |

Chaque projet a son dossier et son petit rapport : l'objectif, les étapes, le résultat, les galères, ce que j'en retiens, et des captures d'écran (sans données sensibles).

## Comment je travaille

Je prends des notes au fur et à mesure et je garde mes erreurs dans les rapports, parce qu'un lab où tout marche du premier coup n'apprend pas grand-chose. Je me fais aussi accompagner par un assistant IA pour avancer et vérifier certaines manips. Ce qui compte pour moi, c'est de comprendre chaque étape assez bien pour la refaire et l'expliquer sans aide.

## Me retrouver

Le plus simple, c'est LinkedIn (lien à ajouter). Si vous êtes recruteur ou recruteuse et que vous voulez que je vous explique un de ces projets de vive voix, avec grand plaisir !
