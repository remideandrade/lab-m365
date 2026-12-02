# Projet 1 : Entra ID et Microsoft 365

**Où j'en suis :** les utilisateurs, les groupes et les licences sont en place. La règle d'accès conditionnel en rapport seul est créée et simulée avec « What If ». La réinitialisation de mot de passe en libre-service est activée pour le groupe Support. Il ne me reste qu'à la tester avec un vrai utilisateur. 🚧

## L'objectif

Comprendre comment on gère les identités d'une petite entreprise dans le cloud Microsoft : qui a un compte, qui a le droit de faire quoi, et comment on protège tout ça.

## Ce que j'ai fait

1. J'ai lancé l'essai gratuit de Microsoft 365 Business Premium (c'est lui qui contient Entra ID P1 et Intune) et j'ai coupé la facturation périodique dès le premier jour : l'essai se termine le 31 décembre 2026, sans aucun débit.
2. J'ai créé 8 utilisateurs de test pour imiter une petite entreprise : un par service, plus un deuxième au support.
3. J'ai créé 7 groupes de sécurité et j'y ai mis chacun à sa place.
4. Chaque utilisateur a une licence Business Premium, attribuée dès sa création.
5. Les mots de passe sont générés automatiquement et à changer à la première connexion : ils ne sont écrits nulle part.
6. J'ai créé une règle d'accès conditionnel à moi, CA01, en mode « rapport seul » pour ne bloquer personne : elle exigerait un appareil conforme pour le groupe Support. Elle fera le lien avec le projet 2 (Intune).
7. J'ai activé la réinitialisation de mot de passe en libre-service pour le groupe Support : Alice et Chloé pourront changer elles-mêmes leur mot de passe sans appeler l'administrateur.
8. J'ai simulé ma règle CA01 avec l'outil « What If » d'Entra, pour Alice (Windows, navigateur) : la règle s'appliquerait bien et exigerait un appareil conforme, mais en rapport seul elle ne bloque rien. Je n'ai pas pu lire ce que la règle a réellement évalué dans les journaux de connexion : les connexions d'Alice n'y étaient pas encore apparues.

| Service (groupe) | Utilisateurs |
|---|---|
| Support | Alice, Chloé |
| Direction | Bob |
| RH | Emma |
| Informatique | David |
| Finance | Farid |
| Commercial | Hugo |
| Marketing | Inès |

## Ce que j'ai observé sur la sécurité

Pour pouvoir utiliser l'accès conditionnel, il faut désactiver les « paramètres de sécurité par défaut » de Microsoft. Juste après, quatre règles gérées par Microsoft sont apparues, déjà activées : blocage de l'authentification héritée, MFA pour les administrateurs, MFA pour tous les utilisateurs et MFA pour la gestion d'Azure. Je les ai laissées activées, donc le MFA reste imposé à tout le monde, y compris à mes comptes de test.

## Ce qui reste à faire

- Tester la réinitialisation de mot de passe avec Alice ou Chloé (elles devront d'abord enregistrer leurs méthodes de vérification).

## Résultat

Un petit annuaire cloud qui ressemble à une vraie entreprise : 9 comptes (mes 8 utilisateurs de test et mon compte d'administration), 7 groupes, des licences attribuées, une règle d'accès conditionnel en rapport seul et la réinitialisation de mot de passe en libre-service pour le support.

## Mes galères

- **Le mauvais produit à l'inscription.** La page proposait « Business Standard avec Copilot ». Piège : Business Standard n'a ni Intune ni accès conditionnel, et Copilot est un ajout payant. Il faut choisir Business Premium.
- **Le MFA que je n'avais pas prévu.** En désactivant les paramètres par défaut, je pensais ne plus avoir de MFA obligatoire. En réalité Microsoft le remplace par ses propres règles, ce qui est plutôt une bonne nouvelle.
- **La facturation.** Pour ne pas être débité à la fin de l'essai, il faut désactiver la facturation périodique, pas seulement y penser.

## Ce que j'en retiens

Une licence ne se choisit pas au hasard : c'est elle qui décide de ce qu'on peut faire (ici, Premium pour l'accès conditionnel et Intune). Et quand on retire une protection de base, Microsoft la remplace souvent par des règles plus fines : mieux vaut lire ce qui apparaît avant de se croire sans protection.

## Captures d'écran

La liste des utilisateurs dans Entra : mes 9 comptes, tous avec leur licence Business Premium :

![Utilisateurs actifs du lab](captures/01-utilisateurs-actifs.jpg)

Les groupes dans Entra : les 7 de type « Sécurité » sont ceux de mon lab, les trois autres sont créés par défaut par Microsoft 365 :

![Groupes de sécurité du lab](captures/02-groupes-de-securite.jpg)

Les règles d'accès conditionnel : les 4 règles de Microsoft, activées, et la mienne (CA01) en « rapport seul » :

![Règles d'accès conditionnel du lab](captures/03-regles-acces-conditionnel.jpg)

La réinitialisation de mot de passe en libre-service, activée pour le groupe Support :

![Réinitialisation de mot de passe en libre-service](captures/04-reinitialisation-mot-de-passe.jpg)

La simulation « What If » : pour Alice, ma règle CA01 (en rapport seul) s'appliquerait :

![Simulation What If de CA01](captures/05-simulation-what-if-ca01.jpg)
