---
title: Application du domaine pour l’authentification restreinte
description: Découvrez l’application des domaines dans Adobe Admin Console. Restreignez les domaines de messagerie d’organisation à votre fournisseur d’identité et empêchez la création personnelle d’Adobe ID.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T09:42:51.241Z'
TQID: 'https://experienceleague.adobe.com/KJXHYkAi-FAPea2M5Qdq-ketR53WBAnzT5--tbvzupE'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 7a975ad758a9385977470ea96d2ff3079e94cc16
workflow-type: tm+mt
source-wordcount: '380'
ht-degree: 0%
---

# Application du domaine pour l’authentification restreinte

L’application de domaine limite les adresses e-mail des organisations au système d’identités géré par l’organisation dans Adobe Admin Console. Grâce à l’application des domaines, les administrateurs peuvent empêcher les utilisateurs de créer des comptes Adobe ID personnels avec des e-mails professionnels, ce qui donne à l’entreprise plus de contrôle et de visibilité et réduit les risques de sécurité.

## Avantages de la restriction de domaines

L’application de domaine offre plusieurs avantages :

- **Bloquer la création de nouveaux comptes Adobe ID :** Restreindre les comptes personnels qui utilisent les e-mails de la société.
- **Créez un workflow de connexion cohérent :** envoyez toutes les connexions via le fournisseur d’identité de l’organisation.
- **Limiter les comptes et profils d&#39;utilisateurs :** Supprimer les comptes fantômes et les comptes en double.
- **Améliorez la collaboration entre les utilisateurs finaux :** conservez le partage de ressources dans l’environnement géré.
- **Bloquer l&#39;achat d&#39;un logiciel à usage personnel :** Interdire les achats non autorisés effectués avec les e-mails de l&#39;entreprise.

## Gestion de l’application des domaines

L’application des domaines est activée par défaut pour les répertoires d’entreprise et fédérés nouvellement créés. Les administrateurs peuvent utiliser l’application de domaine pour :

- Restreindre la création de comptes Adobe ID sur les domaines appartenant à l’organisation.
- Déplacez les utilisateurs Adobe ID existants vers des comptes Enterprise ID ou Federated ID, qui nécessitent une connexion sécurisée pour la licence et l’accès au stockage.
- Générer des rapports sur les utilisateurs qui possèdent des comptes Adobe ID sur des domaines appliqués.
- Exiger que les comptes Adobe ID existants changent pour une adresse e-mail personnelle

## Bonnes pratiques d’application des domaines

Configurez les domaines et les répertoires pour qu’ils correspondent aux exigences d’authentification et de sécurité de l’organisation.

**Lier des domaines à des répertoires :** Pour empêcher les utilisateurs d&#39;un domaine de créer des comptes ou d&#39;utiliser la messagerie d&#39;organisation à des fins personnelles, [liez le domaine à un répertoire pour lequel l&#39;application de domaine est activée](https://helpx.adobe.com/fr/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html).

**Transférer les domaines vers un autre répertoire :** Pour permettre l&#39;utilisation personnelle de l&#39;adresse e-mail de l&#39;organisation sur un ou plusieurs domaines, [transférez les domaines vers un répertoire cible](https://helpx.adobe.com/fr/business/enterprise/directories-domains-access/directories-and-domains/move-domains-across-directories.html), puis désactivez l&#39;application des domaines pour ce répertoire.

**Autoriser la création automatique de compte :** Pour permettre aux utilisateurs de créer un Federated ID avec une adresse e-mail uniquement, activez l’application de domaine et la [création automatique de compte](https://helpx.adobe.com/fr/business/enterprise/directories-domains-access/directories-and-domains/enable-automatic-account-creation.html).
