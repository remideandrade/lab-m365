# Projet 2 : Intune

> Gestion d'un poste Windows 11 sans domaine Active Directory.

---

## Objectif

Voir comment une entreprise gère ses postes depuis le cloud : le poste est joint à Entra ID, puis Intune lui applique une stratégie de conformité et un profil de configuration.

## Réalisé

1. **Poste de test** : machine virtuelle Windows 11 Pro (`pc-lab`) sous Proxmox, volontairement hors du domaine Active Directory (comparé dans le projet 3).
2. **Enrôlement automatique** : dans Entra, portée MDM sur le groupe Support. Les postes joints par Alice ou Chloé s'enrôlent seuls dans Intune.
3. **Compte de test** : Alice (groupe Support) choisit son mot de passe et enregistre Microsoft Authenticator, car le MFA est imposé par les règles de Microsoft.
4. **Jonction à Entra ID** : Paramètres, Comptes, Accès professionnel ou scolaire, « Joindre cet appareil à Microsoft Entra ID », connexion avec Alice.
5. **Stratégie de conformité** `Conformité Windows - Support` : pare-feu, antivirus et logiciel anti-espion exigés, attribuée au groupe Support.
6. **Profil de configuration** `Sécurité Windows - Verrouillage automatique` (catalogue de paramètres) : limite d'inactivité de l'ordinateur à 600 secondes, attribué au groupe Support.
7. **Synchronisation** forcée depuis Intune.

## Vérifié

| Élément | Constat | Capture |
|---|---|---|
| Poste dans Entra | Joint à Microsoft Entra, propriétaire Alice Support, gestion des appareils : Microsoft Intune | 1 |
| Poste dans Intune | « Géré par Intune », propriété « Entreprise », « Conforme » | 2 |
| Synchronisation | « La synchronisation a réussi » ; la zone « Security » est gérée par Intune | 5 |
| Stratégie de conformité | Le poste est évalué « Conforme » (dernier contact le 2 décembre à 18:35) | 3 et 7 |
| Profil de configuration | Statut « Réussite » (le 2 décembre à 18:35) | 4 et 6 |

Les deux stratégies sont remontées le 2 décembre à 18:35, au moment où Alice a ouvert une session sur le poste.

Avant la création de ma stratégie, le poste s'affichait déjà « Conforme » : sans stratégie, Intune ne vérifie rien et considère l'appareil comme conforme. Seul le rapport de ma stratégie constitue une preuve.

## Difficultés rencontrées

- **Portails en plusieurs langues** : Mon compte, Entra et Intune ont chacun leur réglage de langue.
- **Traductions** : « Gestion des données de référence » désigne le MDM, et le choix s'appelle « Partiel » et non « Certains ».
- **Catalogue de paramètres** : les paramètres se cherchent par leur nom anglais (« inactivity limit »).
- **Informations en retard** : la fiche de l'appareil affichait « Aucune stratégie de configuration d'appareil » alors que le rapport du profil indiquait « Réussite ». Je me fie aux rapports de chaque stratégie.

## Ce que j'en retiens

- Joindre un poste à Entra ID et l'enrôler dans Intune sont deux étapes distinctes ; l'enrôlement automatique les enchaîne pour les utilisateurs du groupe choisi.
- Une stratégie de **conformité** vérifie l'état du poste. Un profil de **configuration** impose un réglage.
- Pour savoir si une stratégie s'est appliquée, le rapport propre à cette stratégie est plus fiable que la fiche de l'appareil.

## Captures d'écran

**1. Le poste dans Entra**

![pc-lab dans Entra](captures/01-appareil-dans-entra.jpg)

**2. Le poste dans Intune**

![pc-lab dans Intune](captures/02-appareil-dans-intune.jpg)

**3. La stratégie de conformité**

![Stratégie de conformité](captures/03-strategie-de-conformite.jpg)

**4. Le profil de configuration**

![Profil de configuration](captures/04-profil-de-securite.jpg)

**5. Côté Windows : poste géré par Intune, synchronisation réussie**

![pc-lab géré par Intune](captures/06-pc-lab-gere-par-intune.jpg)

**6. Le profil appliqué (« Réussite »)**

![Profil appliqué](captures/07-profil-applique-reussite.jpg)

**7. La conformité évaluée (« Conforme »)**

![Conformité évaluée](captures/08-conformite-evaluee.jpg)
