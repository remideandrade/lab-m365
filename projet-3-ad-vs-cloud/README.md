# Projet 3 : Active Directory sur site ou Entra ID et Intune dans le cloud ?

**Où j'en suis :** la partie sur site est montée, avec ses captures d'écran, et le comparatif est rédigé. La partie cloud (projets 1 et 2) viendra le compléter.

## L'idée en deux phrases

Pendant longtemps, gérer les utilisateurs et les postes d'une entreprise voulait dire un serveur Active Directory dans un local technique, et des GPO pour régler les postes. Aujourd'hui, une grande partie de ce travail se fait dans le cloud avec Entra ID et Intune, et dans la vraie vie on rencontre souvent les deux en même temps.

## Le comparatif

| Sujet | Active Directory + GPO (sur site) | Entra ID + Intune (cloud) |
|---|---|---|
| Où ça tourne | Sur des serveurs que j'installe, mets à jour et sauvegarde moi-même | Dans un service géré par Microsoft : pas de serveur d'identité à maintenir |
| Les comptes | Un annuaire (le domaine) : utilisateurs, groupes, unités d'organisation | Un annuaire dans le cloud : utilisateurs et groupes, mais pas d'unités d'organisation au sens classique |
| La connexion | Kerberos et NTLM, depuis le réseau de l'entreprise (ou via un VPN) | Authentification moderne (OAuth 2.0, OpenID Connect, SAML), utilisable depuis internet |
| Le MFA | Pas natif : il faut ajouter une brique en plus | Intégré (Microsoft Authenticator, clés de sécurité...) |
| Rattacher un poste | Jonction au domaine | Jonction à Entra ID : le poste n'a pas besoin d'un domaine local |
| Régler les postes | GPO, appliquées quand le poste voit le contrôleur de domaine | Stratégies et profils Intune, appliqués par internet |
| Installer des logiciels | GPO, scripts, ou un outil comme Configuration Manager | Applications déployées par Intune (Win32, Microsoft Store...) |
| Vérifier qu'un poste est « en règle » | Possible avec des outils ou des scripts en plus | Stratégies de conformité (chiffrement, mot de passe, version...) |
| Bloquer l'accès selon le contexte | Pas natif | Accès conditionnel (selon l'utilisateur, l'appareil, le lieu...) |
| Travailler hors du bureau | Il faut un VPN pour que l'authentification et les GPO fonctionnent bien | Fonctionne naturellement depuis n'importe où, avec internet |
| Les outils au quotidien | Console de gestion des stratégies de groupe, « Utilisateurs et ordinateurs Active Directory », `gpresult` | Centres d'administration Entra et Intune, journaux de connexion |
| Les limites | Plus lourd à maintenir, moins adapté aux postes qui ne passent jamais par le bureau | Tous les réglages GPO n'ont pas d'équivalent exact, et il faut des licences par utilisateur |

Et les deux ensemble ? C'est possible : on parle d'environnement « hybride ». Les comptes vivent sur site et sont synchronisés vers le cloud (avec Entra Connect), ce qui permet de faire la transition sans tout casser d'un coup.

## Ce que j'ai monté côté sur site

Sur une machine virtuelle Windows Server 2025 (version d'évaluation) :

1. Une adresse IP fixe (un contrôleur de domaine ne doit pas changer d'adresse) et un nom de machine explicite, `dc-lab`
2. Le rôle « Services de domaine Active Directory »
3. Un nouveau domaine, `lab.local`
4. Une unité d'organisation `Lab`, avec deux groupes (`Support` et `Direction`) et deux utilisateurs de test (`alice` dans `Support`, `bob` dans `Direction`)
5. Une GPO qui interdit l'accès au panneau de configuration, liée à l'unité `Lab`
6. Une politique de mot de passe plus stricte : 12 caractères minimum, complexité obligatoire

Presque tout a été fait en PowerShell. Voici les commandes, que je peux relire et expliquer ligne par ligne :

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
Install-ADDSForest -DomainName lab.local -DomainNetbiosName LAB -InstallDns -SafeModeAdministratorPassword (Read-Host -AsSecureString "Mot de passe de restauration") -Force
New-ADOrganizationalUnit -Name Lab -Path "DC=lab,DC=local"
New-ADGroup -Name Support -GroupScope Global -Path "OU=Lab,DC=lab,DC=local"
New-ADGroup -Name Direction -GroupScope Global -Path "OU=Lab,DC=lab,DC=local"
New-GPO -Name GPO-Restrictions-Lab
Set-GPRegistryValue -Name GPO-Restrictions-Lab -Key "HKCU\Software\Microsoft\Windows\CurrentVersion\Policies\Explorer" -ValueName NoControlPanel -Type DWord -Value 1
New-GPLink -Name GPO-Restrictions-Lab -Target "OU=Lab,DC=lab,DC=local"
Set-ADDefaultDomainPasswordPolicy -Identity lab.local -MinPasswordLength 12 -ComplexityEnabled $true
```

Les mots de passe sont saisis à la main quand une commande les demande : ils ne sont écrits dans aucun script, ni ici.

## Captures d'écran

Voilà ce que ça donne à l'écran, sur le serveur `dc-lab`.

**Les services Active Directory tournent et le domaine existe.** Les cinq services du contrôleur de domaine sont démarrés, et le domaine `lab.local` est au niveau fonctionnel Windows Server 2025.

![Services Active Directory et informations du domaine](captures/01-services-ad-et-domaine.jpg)

**L'unité d'organisation Lab.** Deux utilisateurs de test (Alice côté Support, Bob côté Direction) et les deux groupes de sécurité.

![Utilisateurs et groupes de l'unité Lab](captures/02-utilisateurs-et-groupes.jpg)

**La GPO est liée à l'unité Lab.** Le lien est activé, et la stratégie s'applique aux utilisateurs authentifiés.

![GPO-Restrictions-Lab liée à l'unité Lab](captures/03-gpo-liee-a-lab.jpg)

**Ce que fait la GPO.** Elle interdit l'accès au panneau de configuration et aux Paramètres de Windows pour les utilisateurs de l'unité.

![Paramètres de la GPO](captures/04-gpo-parametres.jpg)

**La politique de mot de passe du domaine.** 12 caractères minimum, complexité obligatoire, expiration au bout de 42 jours.

![Politique de mot de passe du domaine](captures/05-politique-mot-de-passe.jpg)

## Ce qui m'a fait réfléchir

- **Le clavier.** Mon clavier est un suisse romand (QWERTZ), mais la console de la machine virtuelle et Windows attendaient de l'AZERTY français. Résultat : ce que je tapais n'était pas ce qui arrivait dans la machine, mots de passe compris. La leçon : toujours tester le clavier dans le Bloc-notes avant de saisir quoi que ce soit d'important.
- **L'ordre des opérations.** Il faut renommer la machine, la redémarrer, et seulement ensuite la promouvoir en contrôleur de domaine.
- **L'adresse IP.** Un contrôleur de domaine doit avoir une adresse fixe, choisie en dehors de la plage que distribue la box, pour qu'aucun autre appareil ne la prenne.
- **La licence d'évaluation.** Windows Server en version d'évaluation doit être activé, sinon il s'arrête tout seul au bout de quelques jours. J'ai vérifié l'état de la licence avec une commande plutôt que de l'espérer.

## Si on me demande de l'expliquer à voix haute

> Active Directory, c'est l'annuaire de l'entreprise hébergé sur nos propres serveurs, et on règle les postes avec des GPO. Entra ID et Intune font le même genre de travail dans le cloud : les comptes sont gérés par Microsoft, et on règle et contrôle les postes par internet, où qu'ils soient. Dans la vraie vie, beaucoup d'entreprises ont les deux en même temps, et savoir passer de l'un à l'autre fait partie du métier.

## La suite

Je passe maintenant aux projets 1 et 2 côté cloud, pour pouvoir comparer sur du concret.
