# Glossaire

Les mots que j'utilise dans ce lab, expliqués comme je me les explique à moi-même.

| Terme | En clair |
|---|---|
| **Tenant** | Ma « société » dans le cloud Microsoft : un espace qui contient mes utilisateurs, mes groupes et mes réglages. |
| **Microsoft 365 Business Premium** | L'abonnement d'essai que j'utilise. Il contient Entra ID (niveau P1) et Intune. |
| **Entra ID** | L'annuaire d'identités dans le cloud : qui existe, dans quels groupes, avec quels droits. Anciennement Azure Active Directory. |
| **Active Directory (AD)** | L'annuaire d'identités **sur site**, sur un serveur Windows. Le cousin historique d'Entra ID. |
| **Groupe de sécurité** | Un ensemble d'utilisateurs auquel on attribue des droits ou des règles d'un seul coup. |
| **Licence** | Le droit d'utiliser un service. Sans licence, un utilisateur n'a pas accès aux outils Microsoft 365. |
| **MFA (authentification multifacteur)** | Un second contrôle en plus du mot de passe, par exemple une validation sur le téléphone avec Microsoft Authenticator. |
| **Accès conditionnel** | Des règles du type « si cet utilisateur se connecte dans telle situation, alors exiger telle chose ». |
| **Rapport seul** | Un mode d'une règle d'accès conditionnel : elle est évaluée et notée dans les journaux, mais ne bloque personne. Idéal pour tester sans risque. |
| **Réinitialisation de mot de passe en libre-service** | L'utilisateur change lui-même son mot de passe après s'être identifié par une autre voie, sans appeler l'administrateur. |
| **Jonction à Entra ID** | Le PC devient un appareil connu de l'annuaire cloud, comme un badge d'entrée. |
| **Intune** | L'outil qui gère les appareils à distance : règles, applications, contrôles. |
| **MDM / GPM** | La gestion des appareils mobiles (« Mobile Device Management »). Dans les portails français, on le voit parfois traduit par « GPM » ou « Gestion des données de référence ». |
| **Enrôlement** | Le moment où un appareil s'inscrit dans Intune pour être géré. Avec l'enrôlement automatique, il suit tout seul la jonction à Entra ID. |
| **Stratégie de conformité** | Une liste de conditions que le poste doit remplir (pare-feu actif, antivirus actif…). Intune note le poste conforme ou non conforme. Elle **vérifie**, elle n'impose rien. |
| **Profil de configuration** | Un réglage que l'on **impose** au poste, par exemple verrouiller la session après 10 minutes d'inactivité. |
| **Catalogue de paramètres** | La grande bibliothèque de réglages Windows qu'on peut choisir dans Intune pour construire un profil. |
| **GPO (stratégie de groupe)** | Le moyen historique d'imposer des réglages aux postes joints à un domaine Active Directory. L'équivalent, côté cloud, ce sont les profils de configuration Intune. |
| **Compte de secours (« break-glass »)** | Un compte administrateur réservé aux urgences, pour ne pas se retrouver enfermé dehors. Je n'en ai pas dans ce lab, c'est un choix assumé pour un lab jetable, pas une bonne pratique en entreprise. |
