# Lab Microsoft 365 · Entra ID · Intune · Active Directory

**TSSR · Administration systèmes et réseaux · Cybersécurité**

🔗 [LinkedIn](https://www.linkedin.com/in/remi-de-andrade/)

---

## À propos

Lab personnel monté sur un homelab **Proxmox** pour comprendre comment sont gérés les identités et les postes de travail, sur site (Active Directory) et dans le cloud (Entra ID, Intune).

Chaque projet documente ce qui a été réalisé, ce qui a été vérifié et les difficultés rencontrées. Environnement de test uniquement : comptes fictifs, aucune donnée réelle.

---

## Infrastructure

```mermaid
flowchart LR
  subgraph Maison["Homelab Proxmox"]
    DC["dc-lab<br/>Windows Server 2025<br/>Active Directory lab.local"]
    PC["pc-lab<br/>Windows 11 Pro<br/>joint à Entra ID"]
  end
  subgraph Cloud["Microsoft 365 (essai Business Premium)"]
    ENTRA["Entra ID<br/>utilisateurs, groupes, MFA,<br/>accès conditionnel"]
    INTUNE["Intune<br/>conformité, profils<br/>de configuration"]
  end
  PC -- "jonction" --> ENTRA
  ENTRA -- "enrôlement automatique" --> INTUNE
  INTUNE -- "stratégies" --> PC
  DC -.- |"séparé volontairement"| ENTRA
```

Le domaine Active Directory et le cloud ne sont pas reliés : ils sont séparés volontairement pour pouvoir être comparés (projet 3).

---

## Compétences

| Domaine | Technologies |
|---|---|
| **Identité** | Microsoft Entra ID · utilisateurs · groupes de sécurité · licences |
| **Sécurité** | MFA · accès conditionnel (mode rapport seul, simulation « What If ») · réinitialisation de mot de passe en libre-service |
| **Gestion de postes** | Microsoft Intune · jonction à Entra ID · enrôlement automatique · stratégies de conformité · profils de configuration |
| **Sur site** | Windows Server 2025 · Active Directory · GPO · politique de mot de passe |
| **Virtualisation** | Proxmox VE |

---

## Projets

### 🔐 Projet 1 : Entra ID et Microsoft 365

> Identités, groupes, licences, MFA et accès conditionnel sur un tenant de test.

- 9 comptes, 7 groupes de sécurité, licences Business Premium
- MFA imposé par les règles gérées par Microsoft
- Règle d'accès conditionnel « appareil conforme » pour le groupe Support, en mode rapport seul, simulée avec « What If »
- Réinitialisation de mot de passe en libre-service activée pour le groupe Support

📁 [`projet-1-entra-id-m365`](projet-1-entra-id-m365/)

---

### 💻 Projet 2 : Intune

> Gestion d'un poste Windows 11 sans domaine Active Directory.

- Poste joint à Entra ID avec un compte de test, enrôlé automatiquement dans Intune
- Stratégie de conformité (pare-feu, antivirus, anti-espion) : poste évalué « Conforme »
- Profil de configuration (verrouillage après 600 secondes d'inactivité) : statut « Réussite »

📁 [`projet-2-intune`](projet-2-intune/)

---

### 🏢 Projet 3 : Active Directory sur site contre Entra ID et Intune

> Un comparatif des deux approches, appuyé sur un domaine monté en lab.

- Domaine `lab.local` : utilisateurs, groupes, GPO
- Politique de mot de passe
- Comparatif rédigé

📁 [`projet-3-ad-vs-cloud`](projet-3-ad-vs-cloud/)

---

## Documentation

- 📖 [Glossaire](docs/glossaire.md) : les termes du lab expliqués simplement
- 🛠️ [Ce qui a coincé](docs/depannage.md) : difficultés rencontrées et solutions

---

## Méthode

Notes prises au fil des manipulations, erreurs conservées dans les rapports. Je me fais accompagner par un assistant IA pour avancer et vérifier certaines manipulations ; chaque étape est refaite et comprise avant d'être documentée.
