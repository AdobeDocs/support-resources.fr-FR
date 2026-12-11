---
title: Présentation d’Admin Console
description: Comment les clients Adobe peuvent-ils utiliser Adobe Admin Console pour gérer les licences, les utilisateurs, le stockage, les packages, les paramètres et l’accès organisationnel dans l’ensemble de leur entreprise ?
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
exl-id: 34be803e-da0f-4968-bb54-171be200a875
product_v2:
  - id: f7bdf6be-dd3b-4d2d-ac52-0e62ed0d3102
    internal-label: Admin Console
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4ba265c36bd4ba6c7c563879834f2c59fdc58a4
workflow-type: tm+mt
source-wordcount: '2011'
ht-degree: 4%
---
# Présentation de Adobe Admin Console

S’applique aux entreprises et aux équipes.

Adobe Admin Console permet de gérer les droits Adobe pour l’ensemble de votre organisation dans un seul endroit. Vous pouvez l’utiliser pour gérer vos licences, utilisateurs et paiements. Allez ici pour [vous connecter à Admin Console](https://adminconsole.adobe.com). Pour en savoir plus, regardez la [vidéo](https://helpx.adobe.com/fr/enterprise/using/admin-console.html) suivante.

Chaque onglet d’Admin Console vous permet d’effectuer diverses tâches. Select le nom de l’onglet lié (le premier mot de chaque élément) pour accéder à cette section.

- [Aperçu](#overview) : affichez un résumé des licences achetées et des actions rapides pour configurer votre organisation.
- [Produits](#products) : attribuez des licences aux utilisateurs et aux groupes. En tant que client d’entreprise, vous pouvez gérer les profils de produit.
- [Utilisateurs](#users) : création, mise à jour et suppression de comptes d’utilisateurs, qui donnent aux utilisateurs finaux le droit d’accéder aux produits et services Adobe.
- [Packages](#packages) : téléchargez des packages préconfigurés ou créez-les pour les applications de bureau que vous prévoyez de déployer.
- [Compte](#account) : gérez les contrats et accords de votre entreprise avec Adobe.
- [Stockage](#storage) : gérez les dossiers d’utilisateurs individuels et les dossiers partagés et affichez le quota de stockage consommé par les utilisateurs.
- [Insights](#insights) : affichez, créez et téléchargez des rapports d’attribution de licence et suivez les modifications apportées dans Admin Console.
- [Paramètres](#settings) : demander des domaines, limiter l&#39;accès aux fonctionnalités de partage, ajouter des notes pour les utilisateurs finaux, définir des niveaux de protection par mot de passe.

Si vous ne parvenez pas à vous connecter à Admin Console, voir [Résoudre les problèmes de connexion au compte Adobe](https://helpx.adobe.com/fr/manage-account/kb/account-password-sign-help.html).

## [!UICONTROL Vue d’ensemble] {#overview}

L’onglet **[!UICONTROL Aperçu]** affiche efficacement une mine d’informations sur les licences de produit. Il indique le statut des licences de votre plan, c’est-à-dire le nombre de licences attribuées sur le total des licences disponibles. Des liens rapides sont également disponibles pour ajouter des utilisateurs et des administrateurs.

## Select de votre organisation

Un administrateur peut appartenir à plusieurs organisations. Si une société possède plusieurs filiales qui existent en tant qu’organisations distinctes, ou si chaque filiale a un contrat de licence distinct, le même administrateur peut être affecté à toutes les.

Si vous êtes administrateur de plusieurs organisations, vous pouvez basculer entre les organisations à l’aide du sélecteur d’organisations. L’organisation sélectionnée affiche une coche verte en regard du nom de l’organisation.

![Admin Console Select votre organisation](assets/admin-console-select-your-org.png "Sélecteur d’organisation")

Si l’organisation fait partie d’un Global Admin Console, une icône de hiérarchie s’affiche en regard de son nom. Vous voyez également le chemin d’accès de l’organisation et pouvez déterminer son emplacement dans la hiérarchie. Par exemple, dans la capture d’écran, l’administrateur est membre d’une organisation de niveau supérieur et les organisations enfants ont un chemin Global Admin Console tel que Organisation parent > Organisation enfant, où l’organisation enfant est imbriquée sous le parent. Dans ce contexte, chaque organisation du chemin est une Adobe Admin Console ; une organisation enfant est une Admin Console enfant de votre hiérarchie.

![admin console : sélectionnez l’organisation enfant](assets/admin-console-select-your-org-hierarchy.png "Placement de l’organisation dans la hiérarchie d’un Global Admin Console")

Si vous disposez d’une structure organisationnelle complexe qui comporte de nombreuses consoles d’administration ou si vous souhaitez diviser votre Admin Console principale en plusieurs consoles, vous pouvez [adopter le Global Admin Console](https://experienceleague.adobe.com/fr/docs/support-resources/adobe-support-tools-guide/adobe-admin-console/adopt-global-administration). Le Global Admin Console regroupe ces consoles d’administration Adobe dans une structure hiérarchique, telle qu’un organigramme hiérarchique. Les administrateurs globaux peuvent ainsi administrer les consoles enfants et leur attribuer des produits tandis que les administrateurs système continuent la gestion quotidienne dans chaque console. Par exemple, les sociétés multinationales, les consortiums d&#39;éducation, les grands districts scolaires et les grandes agences gouvernementales.

## [!UICONTROL Produits] {#products}

Qui peut consulter cet onglet : Administrateurs système, Administrateurs produit et Administrateurs de profil de produit.

**Entreprise**

La page **[!UICONTROL Produits]** dans [Admin Console](https://adminconsole.adobe.com) fournit des options pour gérer vos produits et profils de produit. Les profils de produit vous permettent d’activer l’ensemble ou un sous-ensemble des applications et services Adobe disponibles dans le plan et de personnaliser les paramètres associés à un produit ou à un plan donné. Vous pouvez ensuite affecter des administrateurs, appelés Administrateurs de produit, aux profils de produit. Ces administrateurs ajoutent des utilisateurs finaux aux profils de produits qu’ils gèrent.

Pour plus d’informations, consultez les éléments suivants :

- [Gestion des produits](https://helpx.adobe.com/fr/enterprise/using/manage-products.html)
- [Gestion des profils de produit](https://experienceleague.adobe.com/fr/docs/support-resources/adobe-support-tools-guide/adobe-admin-console/manage-product-profiles)

**Équipes**

La page **[!UICONTROL Produits]** dans [Admin Console](https://adminconsole.adobe.com) vous permet d’attribuer des licences de produit aux utilisateurs. Pour attribuer une licence de produit à un utilisateur ou à un groupe, sélectionnez le produit souhaité sur la page **[!UICONTROL Produits]** et cliquez sur **[!UICONTROL Ajouter un utilisateur]**.

Saisissez le nom ou l’adresse e-mail de l’utilisateur. Vous pouvez rechercher des utilisateurs existants ou ajouter un utilisateur en spécifiant une adresse e-mail valide et en renseignant les informations à l’écran. Cliquez sur **[!UICONTROL Enregistrer]**. Un e-mail est envoyé à l’utilisateur ou au groupe pour confirmer l’accès à l’application.

Pour plus d’informations, consultez les éléments suivants :

- [Attribuer ou annuler l’attribution de licences](https://helpx.adobe.com/fr/enterprise/using/assign-licenses-to-teams-users.html)
- [Ajout ou suppression de produits ou de licences](https://helpx.adobe.com/fr/enterprise/using/add-products-and-licenses.html)

## [!UICONTROL Utilisateurs] {#users}

La page **[!UICONTROL Utilisateurs]** de l’[Admin Console](https://adminconsole.adobe.com) vous permet de créer, rechercher, mettre à jour et supprimer des comptes d’utilisateur. Ces comptes utilisateur permettent aux utilisateurs finaux de votre entreprise d’accéder aux produits et services Adobe. Vous pouvez également utiliser des workflows de modification en bloc pour ajouter des utilisateurs ou modifier des détails d’utilisateur et des affectations de licence.

Pour plus d’informations, consultez les éléments suivants :

- [Gérer les utilisateurs et les utilisatrices](https://helpx.adobe.com/fr/enterprise/using/users.html)
- [Gestion des groupes d’utilisateurs](https://helpx.adobe.com/fr/enterprise/using/user-groups.html)

## [!UICONTROL Compte] {#account}

Qui peut consulter cet onglet : Administrateurs système et Administrateurs de contrats.

Les administrateurs système et les administrateurs de contrats peuvent gérer les contrats Adobe de leur organisation à partir de l’onglet **[!UICONTROL Compte]** dans Admin Console.

Selon votre formule d’abonnement (Entreprise, VIP, VIP Marketplace ou Équipes), vous pouvez :

- Affichez les détails clés du contrat, tels que l’ID du contrat, le statut, la date d’anniversaire/de fin, les applications et les licences.
- Modifiez le nom d’affichage de vos contrats pour une identification plus facile.
- Ajouter ou supprimer des administrateurs de contrat.
- Gérez les détails de paiement, les factures et les renouvellements.
- Affichez les coordonnées de votre gestionnaire de compte Adobe.

En savoir plus : [Gestion de votre compte](https://helpx.adobe.com/fr/enterprise/using/accounts.html).

## [!UICONTROL Insights] {#insights}

Qui peut consulter cet onglet : Administrateurs système.

### [!UICONTROL Journal D’Audit]

**[!UICONTROL Le journal d&#39;audit]** permet d&#39;assurer la conformité continue, de se prémunir contre tout accès inapproprié au système et d&#39;auditer les comportements suspects au sein de votre organisation.

En tant qu’administrateur système, vous disposez d’une visibilité complète des modifications apportées dans [Admin Console](https://adminconsole.adobe.com/). Vous pouvez effectuer une recherche dans le journal d’audit en fonction du type d’actions, de leur date et de leur auteur.

Ensuite, affichez et téléchargez ces rapports pour une analyse plus approfondie. En savoir plus : [Utilisez le journal d’audit pour suivre les affectations d’utilisateurs et les événements](https://helpx.adobe.com/fr/enterprise/using/audit-logs.html).

### [!UICONTROL Rapports d&#39;affectation]

Les rapports d’affectation de licence vous permettent de suivre les données d’affectation de licence de votre organisation et de planifier les déploiements de licences des utilisateurs. Les données d’attribution de licence ne prennent en charge que les licences utilisateur nommées pour les produits Creative Cloud et Document Cloud achetés dans le cadre du contrat de licence Enterprise Term.

En savoir plus : [Rapports d&#39;attribution de licence pour les produits Enterprise](https://helpx.adobe.com/fr/enterprise/using/assignment-reports.html).

## [!UICONTROL Stockage] {#storage}

Qui peut consulter cet onglet : Administrateurs système et Administrateurs de stockage (uniquement pour les clients migrés vers le [modèle de stockage en pool](https://helpx.adobe.com/fr/enterprise/using/manage-adobe-storage.html)).

La page **[!UICONTROL Stockage]** dans [Admin Console](https://adminconsole.adobe.com) vous donne une visibilité sur le stockage dans vos applications Creative Cloud. Les quotas de stockage sont flexibles pour les utilisateurs finaux, jusqu’à concurrence de la quantité de stockage achetée par l’entreprise.

Vous pouvez également consulter la quantité de quota utilisée par les utilisateurs individuels et le quota global consommé par tous les utilisateurs.

En savoir plus : [Gérer le stockage Adobe](https://helpx.adobe.com/fr/enterprise/using/manage-adobe-storage.html).

## [!UICONTROL Packages] {#packages}

Qui peut consulter cet onglet : Administrateurs système et Administrateurs de déploiement.

La page **[!UICONTROL Packages]** dans [Admin Console](https://adminconsole.adobe.com) fournit les fonctionnalités suivantes. Utilisez-les lorsque vous prévoyez de déployer des applications de bureau pour les utilisateurs finaux de votre entreprise.

- Téléchargez les packages préconfigurés à l’aide des [Modèles Adobe](https://helpx.adobe.com/fr/enterprise/using/package-templates.html).
- Créez des packages de licences [d’utilisateurs nommés](https://helpx.adobe.com/fr/enterprise/using/create-nul-packages.html) ou [d’appareils partagés](https://helpx.adobe.com/fr/enterprise/using/create-sdl-packages.html) personnalisés (pour les établissements d’enseignement) avec la configuration et les applications que vous souhaitez pour vos utilisateurs finaux.
- Activez les notifications par e-mail afin d’être averti lorsque de nouvelles versions de produit sont disponibles.
- Affichez les packages précédents que vous ou d’autres administrateurs de votre organisation avez créés. Affichez également les détails d’un package spécifique et suivez les mises à jour disponibles pour les applications du package.
- Téléchargez les outils informatiques tels que le [gestionnaire de mise à jour à distance](https://helpx.adobe.com/fr/enterprise/using/using-remote-update-manager.html) et l&#39;[outil de configuration du serveur de mise à jour Adobe](https://helpx.adobe.com/fr/enterprise/using/update-server-setup-tool.html).
- Téléchargez l’outil de ligne de commande Adobe Extension Manager pour [installer des extensions et des plug-ins](https://helpx.adobe.com/fr/enterprise/using/manage-extensions.html) à partir du format de conteneur de fichiers ZXP.

Pour plus d&#39;informations, voir [Conditionner des applications via Admin Console](https://helpx.adobe.com/fr/enterprise/using/package-apps-admin-console.html).

## [!UICONTROL Paramètres] {#settings}

Qui peut consulter cet onglet : Administrateurs système et Administrateurs de stockage.

Les administrateurs du stockage ne peuvent accéder qu’aux [paramètres des ressources](https://helpx.adobe.com/fr/enterprise/using/asset-settings.html) et [journaux de contenu](https://helpx.adobe.com/fr/enterprise/using/content-logs.html). Les administrateurs système peuvent afficher ou modifier les paramètres en fonction de leur plan.

>[!NOTE]
>
> Adobe ne fournit pas de fonctionnalité native permettant aux administrateurs de niveau supérieur de comparer les paramètres Admin Console actuels aux valeurs par défaut sécurisées recommandées d’Adobe. Les administrateurs peuvent consulter les conseils de configuration recommandés d’Adobe et valider la conformité à l’aide du fournisseur d’identité de leur entreprise, des outils de gestion des points d’entrée et des processus d’audit interne.

## Contacts de confidentialité et de sécurité

En cas d&#39;incident de sécurité impliquant nos solutions logicielles, des notifications sont envoyées aux responsables de la conformité appropriés. Pour garantir une notification rapide, en tant qu’administrateur système, vous devez indiquer qui sont vos responsables de la sécurité, de la protection des données et de la conformité. Pour plus d&#39;informations, voir [Contacts de confidentialité et de sécurité](https://helpx.adobe.com/fr/enterprise/using/security-contacts.html).

## [!UICONTROL Paramètres de la console]

À l&#39;aide des [paramètres de la console](https://helpx.adobe.com/fr/enterprise/using/console-settings.html), vous pouvez ajouter des notes personnalisées pour permettre à vos utilisateurs finaux de communiquer avec eux sur la manière d&#39;obtenir de l&#39;aide s&#39;ils rencontrent des problèmes ou s&#39;ils ont besoin d&#39;assistance.

Choisissez une langue de messagerie par défaut pour votre organisation. Celle-ci vous permettra de recevoir des e-mails concernant les statuts du compte, comme les modifications d’abonnement ou l’expiration de carte de crédit. Si vous avez acheté un abonnement aux équipes directement auprès d’Adobe, vous pouvez modifier le nom de votre équipe à partir des **[!UICONTROL Paramètres de la console]**.

## [!UICONTROL Journaux de contenu]

En tant qu’administrateur, vous pouvez télécharger des rapports détaillés sur la manière dont les utilisateurs finaux travaillent avec les ressources d’entreprise, telles que les dossiers, les fichiers et les bibliothèques. Ces rapports sont appelés [journaux de contenu](https://helpx.adobe.com/fr/enterprise/using/content-logs.html).

## Application des domaines

Les administrateurs système peuvent restreindre les domaines détenus par l’organisation afin d’empêcher les utilisateurs de créer et d’utiliser des comptes Adobe ID personnels. Cela limite l’utilisation des données personnelles, améliore la sécurité et permet le partage de ressources uniquement entre les utilisateurs de l’entreprise.

En savoir plus : [Application de domaine pour l&#39;authentification restreinte](https://helpx.adobe.com/fr/enterprise/using/restricting-domains.html).

## Identité

[Les types d’identité](https://helpx.adobe.com/fr/enterprise/using/identity.html) permettent aux organisations d’avoir différents niveaux de contrôle sur les comptes et les données des utilisateurs. Cela a un impact sur la manière dont votre organisation stocke et partage les ressources.

## [!UICONTROL Paramètres des ressources]

[Les paramètres de ressources](https://helpx.adobe.com/fr/enterprise/using/asset-settings.html) permettent à une organisation de contrôler la manière dont ses employés partagent ses ressources en dehors de l’organisation. Les paramètres des ressources sont utilisés avec d’autres systèmes d’application des politiques de l’entreprise (non fournis par Adobe) pour s’assurer que les ressources ne sont partagées qu’avec des personnes et des organisations externes appropriées.

## Paramètres d’authentification

[Les paramètres d&#39;authentification](https://helpx.adobe.com/fr/enterprise/using/authentication-settings.html) prennent en charge plusieurs niveaux de protection par mot de passe et stratégies pour garantir la sécurité. Vous pouvez spécifier un niveau de protection par mot de passe à appliquer à tous les utilisateurs de votre entreprise.

## Paramètres de chiffrement

[Les paramètres de chiffrement](https://helpx.adobe.com/fr/enterprise/using/encryption.html) génèrent des clés de chiffrement dédiées pour des couches supplémentaires de contrôle et de sécurité.

## Politiques de projet

En tant qu’administrateur système, vous pouvez contrôler qui dispose des autorisations pour créer et gérer des projets dans votre organisation. Par défaut, tous les utilisateurs ajoutés à Admin Console peuvent créer et gérer des projets.

En savoir plus : [Politiques de projet](https://helpx.adobe.com/fr/enterprise/using/projects-in-business-storage.html#project-policies).

## Support technique

Pour contacter l’assistance clientèle d’Adobe, accédez à la page Assistance dans l’[Admin Console](https://adminconsole.adobe.com/), qui vous permet d’effectuer les opérations suivantes :

- Gestion des dossiers d’assistance (Enterprise uniquement)
- Créer des cas (Enterprise uniquement)
- Communiquer avec des représentants de l’assistance clientèle d’Adobe
- Planification de sessions d’experts
- Parcourir les rubriques d&#39;aide et les forums populaires

Pour en savoir plus sur les options d’assistance, consultez [Sessions d’assistance et d’experts](https://helpx.adobe.com/fr/enterprise/using/support-and-expert-services.html).
