# Mon lab Microsoft 365, Entra ID et Intune

Salut, moi c'est Rémi 👋

Je viens du monde TSSR (technicien systèmes, réseaux et cybersécurité) et je vise un poste en administration systèmes et réseaux, avec une spécialisation en cybersécurité. Ce dépôt, c'est mon terrain d'entraînement : un petit lab monté chez moi, sur mon homelab Proxmox, pour comprendre comment on gère les utilisateurs et les postes de travail aujourd'hui, sur site comme dans le cloud.

Je ne cherche pas à faire joli. Je veux montrer ce que j'ai fait, comment je l'ai fait, et surtout ce qui m'a bloqué, parce que c'est là qu'on apprend le plus.

## Le lab en deux mots

Tout tourne sur un serveur Proxmox à la maison, avec deux machines virtuelles :

| Machine | Rôle | Ce que j'y fais |
|---|---|---|
| `dc-lab` | Windows Server 2025 (version d'évaluation) | Un petit Active Directory sur site : domaine, utilisateurs, groupes, GPO |
| `pc-lab` | Windows 11 Pro | Le poste d'un utilisateur : joint au cloud (Entra ID) et géré avec Intune |

Les deux machines sont isolées dans mon réseau perso, avec des comptes de test. Il n'y a rien de réel dedans.

## Vue d'ensemble

```mermaid
flowchart LR
  subgraph Maison["Homelab Proxmox (chez moi)"]
    DC["dc-lab<br/>Windows Server 2025<br/>Active Directory lab.local"]
    PC["pc-lab<br/>Windows 11 Pro<br/>joint à Entra ID"]
  end
  subgraph Cloud["Microsoft 365 (essai Business Premium)"]
    ENTRA["Entra ID<br/>utilisateurs, groupes, MFA,<br/>accès conditionnel"]
    INTUNE["Intune<br/>conformité, applications,<br/>profils de sécurité"]
  end
  PC -- "jonction (compte Alice)" --> ENTRA
  ENTRA -- "enrôlement automatique" --> INTUNE
  INTUNE -- "stratégies et applications" --> PC
  DC -.- |"séparé volontairement : comparatif du projet 3"| ENTRA
```

Le domaine Active Directory et le cloud ne sont **pas** reliés : je les garde séparés exprès pour pouvoir les comparer (projet 3).

## Les trois projets

| # | Projet | Où j'en suis |
|---|---|---|
| 1 | [Entra ID et Microsoft 365](projet-1-entra-id-m365/) : utilisateurs, groupes, licences, MFA, accès conditionnel | Fait. 9 comptes, 7 groupes, licences, règle d'accès conditionnel en rapport seul (simulée avec « What If »), réinitialisation de mot de passe activée. Il me reste à la tester avec un vrai utilisateur. |
| 2 | [Intune](projet-2-intune/) : enrôler un poste, conformité, déploiement d'une appli, paramètre de sécurité | Le poste est joint à Entra ID et géré par Intune ; ma stratégie de conformité et mon profil de sécurité se sont appliqués. Le déploiement de VLC a échoué (région du Store) : je cherche une alternative. |
| 3 | [Active Directory sur site contre Entra ID et Intune](projet-3-ad-vs-cloud/) : un comparatif que je sais expliquer à voix haute | La partie sur site est montée, le comparatif est rédigé. |

Chaque projet a son dossier et son petit rapport : l'objectif, les étapes, ce qui est vérifié et ce qui ne l'est pas encore, les galères, ce que j'en retiens, et des captures d'écran (sans données sensibles).

## Ce que ce lab me fait travailler

| Compétence | Où |
|---|---|
| Gérer des identités : utilisateurs, groupes de sécurité, licences | Projet 1 |
| MFA, accès conditionnel, réinitialisation de mot de passe en libre-service | Projet 1 |
| Gérer un parc de postes : jonction, enrôlement, conformité, applications, profils | Projet 2 |
| Active Directory, GPO, politique de mot de passe | Projet 3 |
| Documenter honnêtement : ce qui marche, ce qui reste à vérifier, ce qui a coincé | Tous |

## Pour aller plus loin

- [Glossaire](docs/glossaire.md) : les termes du lab expliqués simplement.
- [Ce qui a coincé](docs/depannage.md) : les galères rencontrées et comment je les ai contournées.

## Comment je travaille

Je prends des notes au fur et à mesure et je garde mes erreurs dans les rapports, parce qu'un lab où tout marche du premier coup n'apprend pas grand-chose. Je me fais aussi accompagner par un assistant IA pour avancer et vérifier certaines manips. Ce qui compte pour moi, c'est de comprendre chaque étape assez bien pour la refaire et l'expliquer sans aide.

## Me retrouver

Le plus simple, c'est LinkedIn (lien à ajouter). Si vous êtes recruteur ou recruteuse et que vous voulez que je vous explique un de ces projets de vive voix, avec grand plaisir !
