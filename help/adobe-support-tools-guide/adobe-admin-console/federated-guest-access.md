---
title: Accès des invités fédérés
description: Découvrez l’accès des invités fédérés dans Adobe Admin Console. Intégrez des partenaires externes en tant qu’utilisateurs fédérés avec les mêmes contrôles SSO et de sécurité que les employés.
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T10:23:02.129Z'
TQID: 'https://experienceleague.adobe.com/IXPVSfoTTk-cBljyMDP0bkMvr9xWejDa7Id-Ixd92Lc'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
subfeature_v2:
  - id: d27b1945-f442-4607-91bd-537a0b16e687
    internal-label: Assets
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
source-git-commit: bd060635b1d1a3614baaac3b34f3aac019048872
workflow-type: tm+mt
source-wordcount: '1995'
ht-degree: 1%
---

# Accès des invités fédérés

Federated Guest Access permet aux administrateurs d’entreprise d’intégrer des agents externes, des fournisseurs et des consultants dans Adobe Admin Console avec les mêmes normes de sécurité et de connexion unique que celles qui s’appliquent aux employés internes.

>[ !Iimportant]
>
>L’accès des invités fédérés n’est disponible que pour les organisations qui ont acheté une formule d’abonnement pour entreprise directement auprès d’Adobe et qui disposent au moins d’un annuaire fédéré actif. Si l’organisation répond à ces critères, mais que la fonctionnalité est manquante dans Admin Console, contactez [l’assistance Adobe](https://adminconsole.adobe.com/support).

## Vue d’ensemble

Auparavant, la création d’un utilisateur Federated ID nécessitait la propriété du domaine d’e-mail. Cette exigence a bloqué l’intégration des utilisateurs sur des domaines externes, y compris les domaines de messagerie personnels qui ne peuvent pas être revendiqués et les domaines revendiqués par d’autres organisations.

Grâce à Federated guest access, les administrateurs peuvent ajouter un utilisateur ayant n’importe quelle adresse e-mail en tant qu’utilisateur fédéré de l’organisation. L’authentification unique est ensuite appliquée de la même manière pour les employés internes et les partenaires externes. Cette fonctionnalité prend en charge un ensemble limité de produits. Voir [Produits pris en charge](#supported-products).

## Produits pris en charge

Les invités fédérés ne peuvent se voir attribuer que les produits suivants :

- AEM Assets as a Cloud Service
- AEM Sites
- Adobe Express
- GenStudio
- Workfront

L&#39;affectation de tout autre produit à un invité fédéré [&#x200B; échoue sans utiliser de licence](https://helpx.adobe.com/fr/business/enterprise/products-entitlements/manage-products/assign-products.html). Pour proposer d’autres produits aux partenaires externes, utilisez une [méthode d’intégration alternative](https://helpx.adobe.com/fr/business/enterprise/users/users-and-groups/manage-users-individually.html) qui fournit les droits de licence appropriés.

## Avantages de l&#39;accès des invités fédérés

Federated guest access offre les avantages suivants :

- **Collaboration transparente.** Les partenaires externes ont accès aux outils d’Adobe sans friction.
- **Sécurité unifiée.** Les administrateurs appliquent des politiques d’authentification unique et cohérentes pour tous les utilisateurs.
- **Efficacité opérationnelle.** Les solutions de contournement pour les fournisseurs d’intégration ne sont plus nécessaires.
- **Accès contrôlé.** Les comptes invités fédérés restent isolés des comptes internes, de sorte que les droits et les ressources restent distincts.

## Scénarios commerciaux et cas d’utilisation

L’accès fédéré des invités convient aux organisations qui s’appuient sur une expertise externe, comme les équipes marketing travaillant avec des agences, les services informatiques embauchant des consultants et les entreprises collaborant entre elles.

Prenons le cas d’un entrepreneur de vendor.com qui rejoint une entreprise pour un court projet. Auparavant, l&#39;entreprise ne pouvait intégrer l&#39;entrepreneur que par l&#39;entremise d&#39;un compte fédéré existant contrôlé par l&#39;employeur de l&#39;entrepreneur. Avec Federated guest access, la société ajoute l&#39;entrepreneur en tant qu&#39;invité fédéré dans son propre répertoire. Le contractant se connecte via l&#39;authentification unique de la société pour utiliser des applications telles que Workfront ou AEM Assets, sans avoir besoin d&#39;une adresse e-mail sur le domaine de la société.

Le compte invité est indépendant du compte de l’employeur, avec des droits et des actifs distincts. L’entrepreneur peut basculer entre les deux comptes à l’aide du sélecteur de comptes. Chaque commutateur nécessite une déconnexion et une réauthentification avec la méthode de connexion de l’autre compte. Aucune organisation ne peut voir les comptes de l&#39;autre et l&#39;employeur n&#39;a pas besoin d&#39;apporter de modifications.

## Comptes invités fédérés

Un invité fédéré est une variante du type de compte Federated ID qui prend en charge les domaines de messagerie que l’entreprise ne possède pas ou ne revendique pas. Les administrateurs peuvent intégrer des partenaires externes à un annuaire fédéré et les authentifier via le fournisseur d’identité d’organisation (IdP).

Chaque compte invité fédéré est défini sur l’organisation qui l’a créé, avec ses propres droits, ressources et fédération. Il reste distinct de tout autre compte qui utilise la même adresse e-mail dans une autre organisation.

## Gestion des domaines

Les administrateurs ajoutent des domaines externes sur l’onglet **[!UICONTROL Domaines invités]** dans [Admin Console](https://adminconsole.adobe.com/). Les domaines invités n’exigent pas de preuve de propriété et il est possible d’ajouter des domaines pouvant ou non faire l’objet d’une réclamation. Les propriétaires des domaines revendiqués contrôlent si d’autres organisations peuvent utiliser leurs domaines en tant que domaines invités.

Par défaut, tous les domaines revendiqués autorisent l’utilisation des domaines invités. Lorsqu’un propriétaire de domaine bloque l’utilisation, les autres organisations ne peuvent pas ajouter le domaine en tant que domaine invité ou créer de nouveaux invités fédérés avec celui-ci. Les invités fédérés existants sur ce domaine ne peuvent pas se connecter tant que le propriétaire n&#39;a pas à nouveau autorisé l&#39;utilisation.

### Ajouter des domaines invités

Ajoutez un domaine invité à un annuaire fédéré afin que les utilisateurs de ce domaine puissent être intégrés en tant qu&#39;invités fédérés.

1. Connectez-vous à [Admin Console](https://adminconsole.adobe.com/) et accédez à **[!UICONTROL Paramètres]**.
1. Dans la liste **[!UICONTROL Répertoires]**, ouvrez le répertoire auquel ajouter des domaines invités.
1. Ouvrez l’onglet **[!UICONTROL Domaines invités]** et ajoutez les domaines.

### Vérifier l’utilisation du domaine invité

Les propriétaires de domaine peuvent voir quelles organisations utilisent leurs domaines revendiqués en tant que domaines invités. L’utilisation du domaine invité n’affecte pas la propriété du domaine ni les utilisateurs du propriétaire.

Pour identifier les organisations qui utilisent les domaines revendiqués en tant que domaines invités :

1. Connectez-vous à [Admin Console](https://adminconsole.adobe.com/) et accédez à **[!UICONTROL Paramètres]** > **[!UICONTROL Paramètres d’identité]**.
1. Ouvrez l’onglet **[!UICONTROL Domaines]**.
1. Select **[!UICONTROL Autres options (...)]**, puis sélectionnez **[!UICONTROL Télécharger le rapport Federated Guest Access]**.

### Bloquer ou autoriser l’utilisation du domaine invité

Pour empêcher ou autoriser toutes les organisations à utiliser un domaine revendiqué comme domaine invité, contactez [l’assistance Adobe](https://adminconsole.adobe.com/support). Adobe applique la modification par domaine.

Après un blocage, aucune organisation ne peut ajouter le domaine en tant que domaine invité. Les organisations qui ont déjà ajouté le domaine y perdent l’accès et les invités fédérés existants sur ce domaine ne peuvent pas se connecter.

## Sécurité et garanties

L&#39;IdP reste la source de vérité. Les partenaires externes doivent déjà disposer d’un compte dans l’IdP de l’organisation avant de pouvoir être intégrés en tant qu’invités fédérés, ce qui reflète la manière dont les employés sont intégrés en tant qu’utilisateurs Federated ID.

Avant la première connexion, chaque invité fédéré effectue une vérification unique. Adobe envoie un code de vérification à l’adresse e-mail du visiteur, qui l’examine et consent à rejoindre l’organisation invitante. Les invités qui n&#39;ont pas terminé le flux sont invités à le faire lors de leur première connexion.

## Expérience d’administrateur

L’intégration des invités fédérés reflète l’intégration des utilisateurs fédérés standard :

- **Configurer des domaines :** les administrateurs [configurent des domaines invités](https://helpx.adobe.com/fr/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html) dans Admin Console.
- **Ajouter des utilisateurs :** les invités fédérés sont ajoutés de la même manière que les utilisateurs fédérés standard.
- **Attribuer des produits :** les produits sont [attribués](https://helpx.adobe.com/fr/business/enterprise/products-entitlements/manage-products/assign-products.html) de la même manière, mais seuls [les produits pris en charge](#supported-products) peuvent être attribués. Les produits non pris en charge, tels que Photoshop, échouent sans consommer de licences.
- **Envoyer des invitations à collaborer :** Les e-mails d’invitation incluent le nom de l’organisation propriétaire de la ressource ou de l’instance, ce qui réduit la confusion lorsque les utilisateurs changent de profil ou de compte.

Pour faciliter la connexion de l’invité fédéré, pensez à fournir des liens de connexion spécifiques au répertoire. Retrouvez les liens de connexion dans l’Admin Console :

1. Connectez-vous à [Admin Console](https://adminconsole.adobe.com/) et accédez à **[!UICONTROL Paramètres]** > **[!UICONTROL Paramètres d’identité]**.
1. Ouvrez l’onglet **[!UICONTROL Domaines invités]**.
1. Copiez le lien de connexion à partager avec les invités fédérés.

Tout utilisateur de l’annuaire peut utiliser ces liens de connexion, qu’il s’agisse ou non d’un invité fédéré.

## Expérience de l’utilisateur final

Lors de la première connexion, les invités fédérés vérifient leur adresse e-mail et acceptent de rejoindre l’organisation invitante. Ensuite, ils se connectent par le biais de l’IdP de l’entreprise invitante, comme les employés, y compris par le biais d’une connexion initiée par IdP.

La saisie d’une adresse e-mail sur la page de connexion standard d’Adobe n’entraîne pas l’ouverture d’un compte invité fédéré. Utilisez plutôt une [connexion initiée par IdP](https://helpx.adobe.com/fr/business/enterprise/identity-sso/set-up-identity/idp-initiated-sso-login.html) ou un lien de connexion de l’administrateur.

Lorsqu’une adresse e-mail est liée à plusieurs comptes Adobe, le sélecteur de comptes les répertorie tous après la connexion. Contrairement au changement de profil, le changement de compte nécessite une réauthentification, car chaque compte possède sa propre méthode de fédération ou d’authentification.

## Hiérarchie Global Admin Console

Seules les organisations dont l’accès Federated Guest est activé peuvent ajouter des domaines invités. Un domaine invité ajouté par une organisation parent est visible par toutes les organisations enfants dans la hiérarchie. L’organisation propriétaire peut former des relations d’approbation avec d’autres organisations dans la hiérarchie pour utiliser le domaine comme tout autre domaine demandé.

Un seul répertoire dans la hiérarchie peut ajouter un domaine invité donné. Les organisations situées en dehors de la hiérarchie ne peuvent pas afficher ni utiliser ces domaines invités, même avec des relations d’approbation, et leurs utilisateurs sont ajoutés en tant qu’ID d’entreprise gérés par Adobe ou le propriétaire du domaine. Lorsqu’une même adresse e-mail est enregistrée dans plusieurs organisations, des comptes invités fédérés distincts sont créés, de sorte que les utilisateurs doivent basculer entre les comptes.

## Questions fréquentes

**Pourquoi l&#39;onglet Domaines invités n&#39;apparaît-il pas ?**

Si l&#39;onglet **[!UICONTROL Domaines invités]** ne s&#39;affiche pas, il se peut que votre organisation ne soit pas éligible à l&#39;accès des invités fédérés. Pour être éligible, vous devez disposer d’une formule d’abonnement pour entreprise achetée directement auprès d’Adobe et d’au moins un annuaire fédéré actif. Si vous répondez à ces critères mais que l’onglet ne s’affiche toujours pas, contactez [l’assistance Adobe](https://adminconsole.adobe.com/support) pour demander une activation.

**Je peux voir l&#39;onglet Domaines invités, mais je ne peux pas ajouter le domaine souhaité. Quelque chose ne va pas ?**

Le domaine externe que vous essayez d’ajouter peut échouer pendant le processus d’ajout du domaine invité pour plusieurs raisons, notamment :

* Le propriétaire du domaine a bloqué l’accès des invités à ce domaine.
* Le domaine a déjà été ajouté en tant que domaine invité dans un répertoire de votre organisation.
* Le domaine a déjà été ajouté en tant que domaine invité par une autre organisation de votre hiérarchie Global Admin Console.
* Le domaine n&#39;est pas valide ou est incomplet.

**Que se passe-t-il si j&#39;ai déjà ajouté des partenaires externes à mon organisation ?**

Si vous avez déjà intégré des partenaires externes à votre organisation, mettez à jour ces comptes plutôt que de créer de nouveaux comptes d’invités fédérés. Cela évite la perte de ressources ou de données.

Si vous avez ajouté des partenaires externes à l’aide de leurs adresses e-mail d’origine, vous devez mettre à jour leurs comptes d’authentification. Voir [Modifier le type d&#39;identité de l&#39;utilisateur](https://helpx.adobe.com/fr/business/enterprise/manage-users/switch-user-identity.html).

Si vous avez ajouté des partenaires externes as a Federated ID sous une adresse e-mail différente avec le domaine revendiqué, vous devez mettre à jour leurs adresses e-mail. Pour plus d&#39;informations, voir [Modifier les détails de l&#39;utilisateur](https://helpx.adobe.com/fr/business/enterprise/manage-users/user-management-strategies/bulk-upload-users.html).

**Pourquoi l&#39;affectation de produit échoue-t-elle pour mes invités fédérés ?**

Seuls [les produits pris en charge](#supported-products) peuvent être affectés aux invités fédérés. Toute autre affectation de produit entraîne un statut d&#39;approvisionnement **[!UICONTROL sans accès]** pour les invités fédérés.

Pour consulter le statut d’approvisionnement complet pour tous vos utilisateurs, téléchargez le rapport de statut de licence :

1. Connectez-vous à [Adobe Admin Console](https://adminconsole.adobe.com/) et accédez à **[!UICONTROL Utilisateurs]**.
1. Select **[!UICONTROL Plus d&#39;options (...)]**, puis sélectionnez **[!UICONTROL Rapport de statut de licence]**.

**Le propriétaire du domaine vient de révoquer l&#39;accès de mon domaine invité. Que va-t-il se passer ?**

* Lorsque le propriétaire du domaine bloque l’accès au domaine invité pour son domaine revendiqué, vous ne pouvez plus utiliser ce domaine invité pour l’accès Federated Guest.
* Vous ne pouvez pas ajouter de nouveaux invités fédérés avec ce domaine d’invité.
* Vos invités fédérés existants avec ce domaine d&#39;invité sont placés dans un statut d&#39;*invité fédéré révoqué*. En vertu de ce statut, les invités fédérés révoqués ne peuvent pas se connecter à leurs comptes. Tous les droits qui leur ont été précédemment attribués sont placés dans un statut d&#39;approvisionnement **[!UICONTROL sans accès]**.
* Lorsque le propriétaire du domaine restaure l’accès au domaine invité, les invités fédérés précédemment révoqués sont réactivés. Chaque invité fédéré peut se connecter une nouvelle fois et le statut de configuration des droits est mis à jour sur **[!UICONTROL terminé]**, ce qui permet de continuer à utiliser les produits affectés.

**Puis-je utiliser UMAPI pour gérer les invités fédérés ?**

Oui, toutes les fonctionnalités de gestion des utilisateurs existantes s’appliquent aux invités fédérés. Pour voir si un utilisateur est un invité fédéré, ajoutez `federatedGuestInfo=true` à votre requête et choisissez de récupérer ces détails supplémentaires.

**Je suis un invité fédéré, mais je ne peux pas me connecter à mon compte d&#39;invité fédéré.**

Avant de pouvoir vous connecter à votre compte invité fédéré, vous devez terminer le flux de vérification unique.

Vous ne pouvez pas accéder à un compte invité fédéré en saisissant directement votre adresse e-mail sur les pages de connexion Adobe standard. Utilisez plutôt l’une des méthodes suivantes :

* Via le portail ou l’intranet de l’IdP de l’entreprise (s’il est configuré par votre administrateur)
* En utilisant un lien de connexion fourni par votre administrateur
* Connectez-vous à un autre compte (professionnel/personnel) lié à votre adresse e-mail, puis utilisez le sélecteur de compte pour vous connecter à votre compte d’invité fédéré

**Je suis un propriétaire de domaine et je ne souhaite pas que d&#39;autres utilisateurs utilisent mon domaine revendiqué comme domaine invité.**

Contactez [L’Assistance Adobe](https://adminconsole.adobe.com/support). Adobe met à jour le paramètre pour votre compte et la modification est appliquée sur une base par domaine.
