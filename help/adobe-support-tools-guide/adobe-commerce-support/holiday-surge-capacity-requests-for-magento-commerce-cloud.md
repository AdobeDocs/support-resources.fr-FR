---
title: Demandes de capacité de pointe pendant les fêtes pour Adobe Commerce sur notre infrastructure cloud
description: Pendant la haute saison des ventes de fin d’année (entre mi-novembre et mi-janvier environ), Adobe recommande à tous les commerçants Adobe Commerce hébergés sur notre infrastructure cloud de se préparer à un trafic accru.
feature: Support
feature-set: Commerce
role: Admin
exl-id: 560fae4d-77f0-4618-a3a5-f549daa74402
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: b6ddc8c65b50c952766729a742a87d71ce621c84
workflow-type: tm+mt
source-wordcount: '581'
ht-degree: 0%
---
# Demandes de capacité de pointe pendant les fêtes pour Adobe Commerce sur notre infrastructure cloud

Pendant la haute saison des ventes de fin d’année (entre mi-novembre et mi-janvier environ), Adobe recommande à tous les commerçants Adobe Commerce hébergés sur notre infrastructure cloud de se préparer à un trafic accru.

## Planifier et estimer le trafic

Nous recommandons à tous les commerçants Adobe Commerce de notre infrastructure cloud [d’utiliser cet ensemble de recommandations sur la manière d’estimer le trafic de haute saison](https://business.adobe.com/blog/how-to/the-5-ps-of-peak-season-performance-a-guide-to-preparing-your-infrastructure-for-high-traffic) pour la haute saison des ventes de vacances chaque année.

Une fois que vous avez terminé l’estimation recommandée, si votre équipe a identifié des dates pour lesquelles vous pensez avoir besoin de capacité supplémentaire, passez à l’étape suivante pour obtenir des informations sur la manière de demander une capacité de pointe.

## Afficher l&#39;historique de vos uptailles

Vous pouvez afficher l’historique des redimensionnements demandés en demandant les informations à votre **CSM (Customer Success Manager)**.
Les informations suivantes sont disponibles pour chaque demande de redimensionnement :

* **Date de début de la taille** : date de la demande de surdimensionnement.
* **Date de fin de la taille** : date à laquelle la taille précédente du cluster a été rétablie.
* **Taille du processeur virtuel** : taille du cluster après la mise à niveau.
* **Utilisation des jours** : pendant combien de jours le cluster est-il resté surdimensionné.
* **Période vCPU** : modification de la taille du vCPU en fonction du nombre de jours d&#39;utilisation (par exemple, la taille du vCPU de 192 par 25 jours est égale à 4 800).

## Demander une capacité de pointe

Les commerçants Adobe Commerce de notre infrastructure cloud qui prévoient un besoin de capacité supplémentaire pendant la période des fêtes doivent [soumettre un ticket d’assistance pour la capacité de pointe](https://experienceleague.adobe.com/docs/commerce-knowledge-base/kb/how-to/how-to-request-temporary-magento-upsize.html?lang=fr) via notre centre d’aide, en indiquant les dates et les besoins prévus en capacité dans le ticket. Notez qu’une capacité accrue nécessitera l’utilisation de votre capacité excédentaire sous licence.

>[!NOTE]
>
>Nous vous recommandons de soumettre ces billets au moins 48 heures ouvrables avant le moment où la capacité est nécessaire ; et nous vous recommandons également de placer les demandes pour la période Black Friday / Cyber Monday aussi longtemps à l&#39;avance que possible, car la capacité pendant cette période est limitée.

Vous avez besoin de plus de conseils sur la préparation du trafic en haute saison ? Les commerçants Adobe Commerce de notre infrastructure cloud peuvent contacter leur équipe de compte Adobe pour obtenir de l’aide, des conseils stratégiques et de planification afin de se préparer à une saison de pointe réussie. Nous vous recommandons également de consulter le [blog Adobe for Business](https://business.adobe.com/fr/blog/) pour obtenir des conseils stratégiques tout au long de l’année.

## Lecture connexe

Pour obtenir une liste de contrôle complète et intersolutions ainsi que les bonnes pratiques pour préparer vos systèmes et vos équipes à la saison de pointe, consultez le [Guide de préparation des vacances unifiées Adobe DX](https://experienceleague.adobe.com/fr/docs/support-resources/data-sheets/unified-holiday-readiness).

Ressources sur la révision de votre capacité :

* [calcul de l’allocation de CPU pour Adobe Commerce sur le cloud](https://experienceleague.adobe.com/docs/commerce-knowledge-base/kb/how-to/magento-commerce-cloud-cpu-allocation-calculation.html?lang=fr)
* [Vérifiez si une mise à niveau des instances de l’hôte est nécessaire pour Adobe Commerce sur le cloud](https://experienceleague.adobe.com/docs/commerce-knowledge-base/kb/how-to/magento-commerce-cloud-check-if-upsize-for-hosts-instances-is-needed.html?lang=fr)
* [Vérifiez la configuration CPU de l’hôte pour Adobe Commerce sur le cloud.](https://experienceleague.adobe.com/docs/commerce-knowledge-base/kb/how-to/magento-commerce-cloud-check-hosts-cpu-configuration.html?lang=fr)
* [Identifier et mesurer les pannes d’Adobe Commerce sur le cloud](https://experienceleague.adobe.com/docs/commerce-knowledge-base/kb/how-to/how-to-identify-outages.html?lang=fr)
