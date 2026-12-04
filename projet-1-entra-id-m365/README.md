# Projet 1 : Entra ID et Microsoft 365

> Identités, groupes, licences, MFA et accès conditionnel sur un tenant de test.

---

## Objectif

Monter l'annuaire cloud d'une petite entreprise fictive et en sécuriser l'accès : comptes, groupes, licences, authentification multifacteur, accès conditionnel.

## Réalisé

1. **Tenant** : essai Microsoft 365 Business Premium, qui inclut Entra ID (P1) et Intune.
2. **Comptes** : 8 utilisateurs de test et 1 compte d'administration, soit 9 comptes. Licence Business Premium attribuée à chacun, mots de passe générés à changer à la première connexion.
3. **Groupes de sécurité** : 7 groupes, avec leurs membres.

| Groupe | Membres |
|---|---|
| Support | Alice, Chloé |
| Direction | Bob |
| RH | Emma |
| Informatique | David |
| Finance | Farid |
| Commercial | Hugo |
| Marketing | Inès |

4. **MFA** : après la désactivation des paramètres de sécurité par défaut, Microsoft a créé 4 règles d'accès conditionnel (blocage de l'authentification héritée, MFA pour les administrateurs, pour tous les utilisateurs et pour la gestion Azure). Je les ai conservées : chaque utilisateur doit enregistrer le MFA à sa première connexion.
5. **Règle d'accès conditionnel `CA01`** : exige un appareil conforme pour le groupe Support, en mode **rapport seul** (elle est évaluée mais ne bloque personne).
6. **Réinitialisation de mot de passe en libre-service** : activée pour le groupe Support.

## Vérifié

- Les 9 comptes et les 7 groupes sont visibles dans Entra (captures 1 et 2).
- La liste des règles d'accès conditionnel montre les 4 règles de Microsoft « Activé » et `CA01` en « Rapport seul » (capture 3).
- Le portail confirme l'enregistrement de la réinitialisation de mot de passe en libre-service (capture 4).
- Simulation « What If » pour Alice (Windows, navigateur) : `CA01` s'applique et exige un appareil conforme (capture 5).

## Difficultés rencontrées

- L'offre d'essai proposée au départ (Standard avec Copilot) n'inclut ni Intune ni l'accès conditionnel : passage à Business Premium.
- Le MFA s'est imposé sans que je l'aie demandé, à cause des règles créées par Microsoft.
- Les portails ont chacun leur réglage de langue.

## Ce que j'en retiens

- Un groupe de sécurité sert de pivot : licences, accès conditionnel et réinitialisation de mot de passe s'attribuent par groupe.
- Le mode « rapport seul » permet de tester une règle d'accès conditionnel sans risquer de verrouiller des utilisateurs.

## Captures d'écran

**Utilisateurs**

![Utilisateurs dans Entra](captures/01-utilisateurs-actifs.jpg)

**Groupes**

![Groupes dans Entra](captures/02-groupes-de-securite.jpg)

**Règles d'accès conditionnel**

![Règles d'accès conditionnel](captures/03-regles-acces-conditionnel.jpg)

**Réinitialisation de mot de passe en libre-service**

![Réinitialisation de mot de passe en libre-service](captures/04-reinitialisation-mot-de-passe.jpg)

**Simulation « What If » de CA01**

![Simulation What If de CA01](captures/05-simulation-what-if-ca01.jpg)
