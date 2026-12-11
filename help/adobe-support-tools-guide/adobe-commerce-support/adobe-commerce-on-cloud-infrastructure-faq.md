---
title: FAQ sur Adobe Commerce sur les infrastructures cloud
description: Trouvez des réponses aux questions courantes à propos d’Adobe Commerce sur les infrastructures cloud, y compris les mises à niveau de service, la maintenance, les sauvegardes, la mise à l’échelle et l’assistance.
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: dd7253dcf6809b75380f20a86c8ef5a279f77944
workflow-type: tm+mt
source-wordcount: '4507'
ht-degree: 1%
---

## FAQ sur Adobe Commerce sur les infrastructures cloud

Trouvez des réponses aux questions courantes sur les mises à niveau de service, la maintenance, la capacité et la connectivité pour Adobe Commerce sur les infrastructures cloud. Les exigences et les temps d’arrêt potentiels varient selon le projet, l’environnement et la modification demandée. Confirmez toute fenêtre de maintenance requise et les étapes suivantes auprès de l’assistance Adobe Commerce avant d’apporter des modifications.

### &#x200B;1. Demande et planification des modifications

#### Comment puis-je demander une installation ou une mise à niveau du service ?

Pour l’évaluation et la production Pro, envoyez un ticket d’assistance Adobe Commerce avec :

- Votre projet et votre environnement
- Le service à modifier, tel que MariaDB, Redis/Valkey, OpenSearch ou RabbitMQ, et la version demandée.
- Fichiers de configuration de projet mis à jour.
- Pour la production, fenêtre de maintenance préférée en UTC.

Adobe gère les modifications côté infrastructure. Votre équipe doit mettre à jour `.magento/services.yaml` et `.magento.app.yaml` selon les besoins, puis déployer la configuration du projet pour que la modification prenne effet.

Voir [Configurer les services](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/configure/service/services-yaml).

#### Puis-je planifier un changement de service Pro Staging à l&#39;avance ?

Non. Les modifications de l’évaluation pro sont gérées à la demande, et non planifiées à l’avance comme pour la production.

#### Combien de temps de préavis faut-il pour une mise à niveau du service Pro Production ?

Donnez à l’infrastructure Adobe un préavis d’au moins 48 heures ouvrables.

- Demandez la fenêtre de maintenance souhaitée en UTC.
- Attendez la confirmation finale de l’assistance Adobe avant de prendre en compte la modification planifiée.
- Adobe recommande le mode de maintenance pendant la modification.

Voir [Bonnes pratiques relatives aux services de mise à jour](https://experienceleague.adobe.com/fr/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services).

### &#x200B;2. Mises à niveau des services et responsabilités au niveau des applications

#### Que met à niveau Adobe et qu’effectue la mise à niveau de mon équipe ?

Adobe met à niveau les services d’infrastructure tels que MariaDB, Valkey/Redis, OpenSearch et RabbitMQ dans Pro Staging et Production. Pour les mises à niveau de version de service, mettez également à jour `.magento/services.yaml` avec les versions cibles. Sur les environnements d&#39;évaluation et de production Pro, la modification de ce fichier seule n&#39;applique pas le changement de version du service. Voir l’exemple [.magento/services.yaml](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml). Votre équipe gère la version PHP via `.magento.app.yaml` et les dépendances du compositeur via `composer.json` et `composer.lock`, y compris les mises à jour des dépendances. Votre équipe est également chargée de mettre à niveau l’application et les extensions Commerce, et de déployer les modifications de configuration requises pour l’application et le projet.

Avant de mettre à niveau un service en production, testez la mise à niveau dans un environnement hors production, tel que Pro Staging.

#### Plusieurs services peuvent-ils être mis à niveau en même temps ?

Oui. Plusieurs services, tels que MariaDB, Redis/Valkey, OpenSearch et RabbitMQ, peuvent être mis à niveau dans une fenêtre de maintenance de production.

- L’ordre dépend de la compatibilité des versions.
- Certaines mises à niveau de base de données nécessitent d’abord une mise à niveau du système d’exploitation.
- Testez la modification combinée dans Pro Staging, puis confirmez le plan de production et la fenêtre de maintenance avec l’assistance Adobe.

Voir [Mettre à niveau Commerce version](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

#### Puis-je moi-même mettre à niveau les services dans Pro Integration ?

Oui. Les mises à niveau de service dans Pro Integration sont en libre-service.

1. Mettez à jour les versions de service dans `.magento/services.yaml`.
1. Apportez les modifications requises à `.magento.app.yaml`.
1. Validez et déployez les modifications dans cet environnement d’intégration.

Utilisez des versions de service compatibles avec votre version d’Adobe Commerce.

#### Une mise à niveau de RabbitMQ préservera-t-elle les messages mis en file d’attente ?

Non. Les messages en attente ne sont pas garantis pour survivre à une mise à niveau de RabbitMQ, et les files d’attente elles-mêmes peuvent devoir être recréées. Avant la mise à niveau, laissez les consommateurs terminer le traitement afin que les files d’attente soient vides, puis activez le mode de maintenance et arrêtez cron afin qu’aucun nouveau message ne soit ajouté. Après la mise à niveau, redéployez l’environnement pour recréer les files d’attente, puis confirmez que vos clients exécutent et traitent à nouveau les messages.

#### Une mise à niveau OpenSearch conserve-t-elle les données de recherche ?

Les données de vos produits et catalogues sont sécurisées, car elles sont stockées dans la base de données Commerce, et non dans OpenSearch. Toutefois, les index de recherche ne sont pas transférés de manière fiable et doivent être recréés avec une réindexation complète après la mise à niveau. Tant que la réindexation n’est pas terminée, il se peut que des produits manquent dans les résultats de recherche et de catégorie. Planifiez donc la mise à niveau et la réindexation pendant les heures creuses. Le temps de réindexation dépend de la taille du catalogue, de quelques minutes pour les petits catalogues à quelques heures pour les grands.

Voir [Configuration du service OpenSearch](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/configure/service/opensearch).

#### Mes sessions et mon cache seront-ils conservés lors du passage de Redis à Valkey ?

Non. Traitez le commutateur comme s’il créait un nouveau cache. La conservation des données de cache et de session existantes n’est pas garantie, et les utilisateurs sont déconnectés après la migration. Planifiez la modification pour une fenêtre à faible trafic.

Voir [Configuration du service Valkey](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/configure/service/valkey).

### &#x200B;3. Préparation des temps d’arrêt et des mises à niveau

#### Aucun temps d’arrêt n’est-il garanti ?

Non. Adobe ne garantit pas un temps d’arrêt nul pour les mises à niveau du service. Planifiez une période de maintenance qui laisse du temps pour la modification, le déploiement, la réindexation et la validation nécessaires.

#### Qui doit être disponible lors d’une mise à niveau de production ?

Un ingénieur de votre équipe ou de votre partenaire d’implémentation doit rester en ligne et disponible tout au long de la fenêtre de mise à niveau de production planifiée afin de se coordonner avec l’assistance Adobe, activer le mode de maintenance et le déploiement selon les besoins, et valider les workflows opérationnels et d’application critiques. La planification pendant une période de faible trafic ou l’activation du mode de maintenance ne remplace pas cette exigence.

Voir la disponibilité du client [pendant les mises à niveau](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades).

#### Le storefront et l’administrateur resteront-ils disponibles ?

Pour les modifications de service planifiées, activez le mode de maintenance avant le début du travail, en coordination avec l’assistance Adobe. Lorsque le mode de maintenance est activé, les clients ne peuvent pas accéder au storefront. L’accès administrateur peut également être affecté par les redémarrages ou les déploiements de services. Confirmez l’impact attendu avec l’assistance d’Adobe. Après la modification, validez le storefront, l’administrateur et les workflows critiques avant de désactiver le mode de maintenance.

#### Combien de temps dure une mise à niveau du service ?

Il n’existe aucune durée de mise à niveau garantie. Les estimations suivantes peuvent vous aider à planifier :

- **Sauvegarde de la base de données :** environ 30 minutes à 1,5 heure, selon la taille de la base de données.
- **Une mise à niveau du service de production, telle que MariaDB :** environ 1 à 1,5 heure en mode de maintenance.
- **Un changement de service combiné impliquant MariaDB, Redis/Valkey, OpenSearch et RabbitMQ :** peut prendre plusieurs heures dans une fenêtre de maintenance. Votre équipe gère les modifications de version PHP, les mises à jour des dépendances du compositeur, les mises à niveau des applications et des extensions Commerce, ainsi que les modifications de configuration de projet requises, en coordonnant le déploiement avec les modifications de service.
- **Une mise à niveau du système d’exploitation, si nécessaire :** environ 1 heure par nœud. Le mode de maintenance peut devoir démarrer 2 à 3 heures plus tôt.

Ce sont des estimations, pas des garanties. Utilisez le timing de la mise à niveau d’évaluation pour planifier la production. Les mises à niveau du service de production nécessitent un préavis ; consultez les [exigences de planification](#how-much-notice-is-needed-for-a-pro-production-service-upgrade) ci-dessus.

#### Que dois-je faire après une mise à niveau du service ?

Assurez-vous que `.magento/services.yaml` reflète les versions de service mises à niveau et que `.magento.app.yaml` contient les modifications de relation ou de configuration d’application requises. Si vous avez déjà mis à jour ces fichiers pour la demande de mise à niveau, vérifiez qu’ils correspondent à la modification terminée.

Déployez l’environnement une fois qu’Adobe a terminé la modification de service, même si la version de l’application Commerce n’a pas été modifiée. Pour OpenSearch, planifiez une réindexation complète. Pour RabbitMQ, redéployez pour réinitialiser les files d’attente de messages. Ensuite, demandez à votre équipe de tester le storefront, l’administrateur et les workflows des applications critiques avant de considérer la mise à niveau comme terminée.

Voir [Mettre à niveau Commerce version](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version).

### &#x200B;4. Maintenance du système d’exploitation

Cette section décrit le processus de maintenance du système d’exploitation de l’infrastructure cloud standard. Les clients AMS suivent un processus différent, en vigueur depuis mai 2026. Certains projets Ultimate peuvent suivre le processus AMS par exception. Il s’agit d’un projet spécifique qui ne doit pas être supposé. Confirmez le processus, le planning et la chronologie de notification applicables à votre projet auprès de l’assistance Adobe Commerce.

#### Comment les mises à niveau des systèmes d’exploitation sont-elles gérées ?

Dans le cadre du processus standard, Adobe effectue des mises à jour de routine du système d’exploitation, des packages dépendants du système d’exploitation, des services mineurs et des mises à jour de sécurité. Le calendrier et le préavis dépendent du processus et de l’environnement applicables. L’assistance Adobe confirme la fenêtre de maintenance de votre projet.

- Les mises à niveau d’évaluation et de production sont planifiées séparément.
- La durée de la mise à niveau dépend du processus applicable, de la configuration du projet et de la taille du cluster. L’assistance Adobe confirmera l’estimation pour votre projet.
- La durée totale dépend de la taille de votre cluster.

#### Vais-je être averti d’une mise à niveau du système d’exploitation ?

Le propriétaire du compte Cloud reçoit une notification préalable par e-mail. Le délai de notification applicable dépend de l’offre et de l’environnement. Confirmez l’avis attendu et les communications d’achèvement auprès de l’assistance Adobe.

#### Puis-je ignorer ou replanifier une mise à niveau du système d’exploitation ?

Un entretien de routine est nécessaire. Si la date proposée présente un conflit, contactez l’assistance Adobe pour déterminer si un planning différent est disponible ; les options dépendent du processus applicable et ne sont pas garanties.

#### Quels packages sont mis à jour ?

Pour des raisons de sécurité, Adobe ne partage pas les détails spécifiques du package. Toutes les mises à jour sont validées par rapport à la configuration requise pour Adobe Commerce.

Consultez la section [Configuration requise](https://experienceleague.adobe.com/fr/docs/commerce-operations/installation-guide/system-requirements).

### &#x200B;5. Sauvegardes et récupération

#### Une mise à niveau de service peut-elle être restaurée à la demande ?

Une rétrogradation ou une restauration n’est pas standard et est considérée comme un dernier recours. Adobe vérifie que cela est techniquement réalisable et approprié après avoir évalué les risques et le plan de récupération ; soumettez un ticket d’assistance pour discuter des options. Un service de base de données rétrogradé démarre vide. Votre équipe doit donc restaurer les données à partir d&#39;une sauvegarde ou d&#39;un vidage de base de données créé par le client. Avant la mise à niveau, créez et validez vos sauvegardes de base de données et de code, et activez le mode de maintenance en coordination avec l’assistance Adobe.

Voir [Sauvegarde (instantané) sur le cloud : FAQ](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade).

#### Comment créer une sauvegarde manuelle ?

Pour l’intégration Starter et Pro, créez une sauvegarde manuelle à partir de la console Cloud ou un instantané à partir de l’interface de ligne de commande Cloud. Vous devez disposer d’un [rôle d’administrateur](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/project/user-access) pour l’environnement. Une sauvegarde manuelle peut être restaurée en sept jours.

Pour Pro Staging et Production, créez une image mémoire de la base de données lorsque vous avez besoin d&#39;une sauvegarde manuelle distincte de la base de données. Votre équipe est chargée de créer et de restaurer les images mémoire des bases de données. Adobe/Platform n’effectue pas ces opérations de vidage/restauration gérées par le client. Voir [Sauvegarder la base de données](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

Vous pouvez également sauvegarder le code directement sur les clusters d’évaluation et de production Pro. La commande ci-dessous crée une archive compressée sous `var/support` à partir des chemins d’accès aux applications et projets répertoriés, tout en excluant `pub/media`. Il ne sauvegarde pas la base de données ; créez un vidage de base de données distinct si nécessaire. Examinez les chemins et exclusions inclus pour votre projet avant de vous fier à l’archive. Exécutez la commande dans le terminal, en l’ajustant pour les dossiers ou chemins que vous souhaitez inclure ou exclure :

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

Voir [Gestion des sauvegardes](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/storage/snapshots).

#### Comment puis-je demander une restauration à partir d’une sauvegarde automatique ?

Lorsqu’une sauvegarde après sinistre est disponible pour Pro Staging ou Production, ouvrez un dossier d’assistance Adobe Commerce pour demander une récupération. Incluez l’identifiant du projet, l’environnement, la date et l’heure de la sauvegarde demandée en UTC et le motif de la récupération. L’assistance Adobe examinera la demande, confirmera les détails de sauvegarde disponibles et coordonnera la récupération. Ces sauvegardes de reprise après sinistre ne remplacent pas votre propre sauvegarde validée avant la mise à niveau.

#### Combien de temps faut-il pour sauvegarder ou restaurer une base de données ?

Le temps nécessaire à un vidage de base de données dépend de la taille et de l’environnement de la base de données. Planifiez les vidages de production pendant les heures creuses et patientez suffisamment longtemps avant de terminer. Lors d’une image mémoire, l’application est placée en mode de maintenance, les consommateurs de la file d’attente s’arrêtent et les tâches cron sont désactivées. Prévoyez de maintenir ces fonctions en pause jusqu’à la fin de l’image mémoire.

Pour les restaurations d’instantanés manuelles éligibles, Experience League donne des exemples allant d’environ une heure pour une base de données de 60 Go à cinq heures pour une base de données de plus de 200 Go. Il s’agit d’estimations de restauration, et non de garanties, et la restauration instantanée manuelle n’est pas disponible pour l’évaluation ou la production pro.

Voir [Sauvegarder la base de données](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/storage/database-dump).

### &#x200B;6. Capacité, stockage et mise à l’échelle automatique

#### Mon environnement d’intégration est lent. Puis-je augmenter sa capacité ?

Si vous utilisez un environnement d’intégration Pro de taille standard, vous pouvez demander une mise à niveau vers l’intégration améliorée via la prise en charge d’Adobe Commerce.

L’intégration améliorée fournit davantage de ressources, mais elle peut ne pas résoudre tous les problèmes de performances. L’avantage dépend des besoins en ressources de votre application. Pour connaître les pratiques de performances de l’environnement d’intégration, consultez les [conseils sur l’environnement d’intégration](https://experienceleague.adobe.com/fr/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment).

Consultez la [demande d’amélioration de l’environnement d’intégration](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-27242).

#### Qu’est-ce qu’un upsize pour l’évaluation et la production Pro ?

Le processus de mise à niveau décrit ici s’applique à la capacité des clusters d’évaluation et de production Pro. Pour l’intégration Pro, utilisez la demande d’intégration améliorée décrite ci-dessus. Une upsize augmente la taille du processeur virtuel et d’un cluster existant ; elle n’ajoute pas de nœuds. Les mises à niveau plus importantes nécessitent une approbation supplémentaire avant qu’Adobe puisse effectuer la modification, ce qui peut ajouter du temps. Il est donc préférable d’envoyer la demande le plus tôt possible.

#### Comment puis-je demander une augmentation temporaire du processeur virtuel ?

Envoyez un ticket d’assistance avec :

- L&#39;environnement.
- La taille cible, si elle est connue.
- Date et heure de début et de fin en UTC.

Adobe planifie à la fois l’augmentation et le retour à la taille d’origine, et vous demande de confirmer.

#### Comment se préparer à un pic de trafic saisonnier ou de vacances ?

Demandez une capacité supplémentaire bien avant l’événement. Envoyez un ticket d’assistance avec la capacité cible demandée en taille de processeur virtuel ou de cluster, l’environnement, ainsi que les dates et heures de début et de fin demandées en UTC. Incluez le trafic et les détails de l’événement prévus pour aider Adobe à évaluer la demande. Adobe coordonne et applique l&#39;augmentation temporaire, puis planifie le retour à la capacité d&#39;origine. L’augmentation utilise votre capacité excédentaire sous licence.

Une augmentation de capacité planifiée est traitée comme une requête P2, et non comme une requête P1. Si vous devez prolonger l’augmentation, demandez une date de fin ultérieure avant que la date de fin existante ne soit atteinte.

#### Comment activer la mise à l’échelle automatique ?

La disponibilité dépend de votre architecture :

- **La mise à l&#39;échelle automatique horizontale** ajoute ou supprime des nœuds web. Elle nécessite une architecture évolutive, disponible pour les clusters Pro 48 ou supérieurs.
- **La mise à l&#39;échelle automatique verticale** redimensionne les nœuds existants. Il est disponible sur Pro standard et Scaled Architecture.

Pour demander l’activation, envoyez un ticket d’assistance avec la raison de contact **Demande de modification de l’infrastructure**. Adobe active la mise à l’échelle automatique lors de l’évaluation d’abord pour les tests de chargement, puis lors de la production à une date et une heure convenues.

Une fois la mise à l’échelle automatique activée, le trafic sortant provient des adresses IP du nœud de service. Mettez à jour les listes autorisées tierces en conséquence. Continuez à demander de la capacité avant les événements à trafic élevé prévus.

Voir [Architecture mise à l’échelle](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture) et [Mise à l’échelle automatique](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/architecture/autoscaling).

#### Combien de temps faut-il pour activer la mise à l’échelle automatique horizontale et qu’est-ce qui déclenche la mise à l’échelle ?

La mise à l&#39;échelle automatique horizontale nécessite une architecture évolutive, disponible pour les clusters Pro 48 ou supérieurs. Demandez l’activation via l’assistance Adobe Commerce.

L’activation prend généralement 1 à 2 jours ouvrables. Adobe l’active d’abord lors de l’évaluation pour les tests de chargement, puis coordonne l’activation de la production avec vous.

Une fois activé :

- **Nœuds ajoutés :** processeurs/cœurs sur tous les nœuds web actifs ont une capacité de 75 % pendant 1 minute et le trafic augmente de 20 % pendant 5 minutes consécutives.
- **Nœuds supprimés :** processeurs/cœurs sur tous les nœuds web actifs sont chargés à 60 % pendant 20 minutes. Les nœuds sont supprimés dans l’ordre dans lequel ils ont été ajoutés.

Les nouveaux nœuds ne sont pas disponibles immédiatement après le déclenchement d’un événement de mise à l’échelle. Pour les pics de trafic prévus, demandez de la capacité en amont de l’événement plutôt que de recourir à la mise à l’échelle automatique pour réagir.

#### Comment augmenter le stockage sur disque ou dans la base de données ?

Le processus de demande dépend de l’environnement :

- **Pro Staging and Production :** envoyez un ticket d’assistance avec l’environnement, le service (par exemple, MySQL) et l’espace de stockage supplémentaire nécessaire.
- **Intégration et démarrage : l’allocation de disque** est gérée dans la configuration de votre projet.

Vérifiez d’abord votre stockage sous contrat :

- **Dans votre allocation sous contrat :** aucune autre approbation n&#39;est nécessaire.
- **Au-delà de l&#39;allocation prévue dans votre contrat :** des frais supplémentaires s&#39;appliquent et votre équipe de compte doit vous aider à approuver l&#39;augmentation.

Les augmentations de disque successives peuvent faire l’objet d’une période de recharge d’AWS. Confirmez le minutage auprès de l’assistance Adobe avant de demander une autre augmentation.

Voir [Gérer l&#39;espace disque](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space).

### &#x200B;7. Domaines et certificats

#### Comment ajouter un domaine ?

Envoyez un ticket d’assistance avec vos noms de domaine et votre environnement. Pour l’exploitation, acceptez la date, l’heure et le fuseau horaire, et indiquez si l’ancien domaine doit rester actif pour la restauration.

Une fois qu’Adobe a ajouté le domaine, configurez le DNS avec le type d’enregistrement requis pour chaque nom d’hôte. Vous n’avez pas besoin des deux types d’enregistrements pour le même nom d’hôte :

- **Sous-domaine, tel que `www.example.com` :** utilisez un enregistrement CNAME pointant vers `prod.magentocloud.map.fastly.net`.
- **Domaine apex ou racine, tel que `example.com` :** utilisez les enregistrements A pointant vers `151.101.1.124`, `151.101.65.124`, `151.101.129.124` et `151.101.193.124`.

Si vous configurez le domaine apex et un sous-domaine, configurez l’enregistrement approprié pour chacun d’eux. Si votre zone DNS a une politique de CAA restrictive, elle doit autoriser Let’s Encrypt à émettre le certificat.

Voir la liste de contrôle de [Launch](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/launch/checklist).

#### Combien de temps dure la configuration des certificats SSL ?

Adobe fournit un certificat Let’s Encrypt validé par le domaine pour les environnements d’évaluation, de production et de démarrage de production Pro. La validation du domaine et la configuration des certificats peuvent prendre jusqu’à 12 heures après la mise en place des enregistrements DNS requis. Adobe recommande d’effectuer les mises à jour DNS plusieurs jours avant le lancement.

Pour un domaine de production qui n’est pas encore actif, demandez des enregistrements CNAME de test ACME à l’assistance Adobe et ajoutez-les au DNS à l’avance. Cela permet à Adobe de valider la propriété du domaine et de préparer le certificat avant d’acheminer le trafic en direct vers le domaine de production. Coordonnez la modification DNS finale et le timing de lancement avec la prise en charge, et confirmez que les certificats sont prêts avant de diriger le trafic de production.

Si la validation du certificat échoue, vérifiez que les enregistrements DNS correspondent aux valeurs fournies par Adobe. Si votre zone DNS a une politique de chiffrement de l’accès client restrictive, vérifiez qu’elle autorise le chiffrement Let’s.

Voir la FAQ sur les [certificats SSL (TLS)](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq).

#### Puis-je utiliser mon propre certificat SSL ?

Oui. Obtenez le certificat auprès de votre fournisseur SSL à l’aide d’une demande de signature de certificat pour votre domaine.

Chargez les fichiers de certificat par SFTP dans un dossier de serveur non accessible sur le Web, tel que `var/ssl`, et indiquez le chemin d’accès au fichier dans un ticket d’assistance.

Ne joignez pas de fichiers de certificat au ticket. Les fichiers joints à un ticket sont considérés comme compromis.

- **Installation :** généralement dans un délai d&#39;environ un jour ouvrable, sans temps d&#39;arrêt prévu.
- **Renouvellement :** renouvelez-le plus de 30 jours avant l’expiration. Dans le cas contraire, l’automatisation d’Adobe remplace le certificat personnalisé par un certificat Chiffrement.
- **Certificats génériques :** pris en charge uniquement en tant que certificats personnalisés.

Voir [Informations d’expiration de certificat SSL personnalisé](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information).

### &#x200B;8. Accès et connectivité

#### Puis-je obtenir un utilisateur de base de données en lecture seule ?

Oui, pour l’évaluation et la production pro. Envoyez un ticket d’assistance avec l’environnement et l’utilisation prévue.

#### Où puis-je trouver mes adresses IP sortantes pour une liste autorisée tierce ?

Cela dépend de l&#39;environnement. Pour l’intégration, utilisez les adresses IP régionales publiées sur [les adresses IP régionales](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses). Pour Pro Staging et Production, le trafic sortant peut utiliser des adresses de nœud ou une sortie basée sur NAT via des nœuds principaux ou de service, selon l&#39;architecture du projet. Demandez à l’assistance Adobe de confirmer les adresses IP sortantes applicables à votre environnement avant de mettre à jour les places sur la liste autorisée tiers. Si la mise à l’échelle automatique est activée, vérifiez si les adresses IP du nœud de service sont également requises. Si vous avez besoin d’aide, ouvrez un dossier d’assistance.

#### Pourquoi est-ce que j’obtiens des erreurs 403 dans l’administrateur ?

Une réponse 403 Interdit signifie que la demande a été comprise mais que l’accès a été refusé. Le statut seul n’identifie pas la couche qui a refusé la requête. Les sources possibles incluent l’application, les contrôles d’authentification ou d’autorisation, les règles CDN/WAF ou une autre couche de plateforme. Ne pas traiter le statut seul comme une preuve d&#39;un problème de liste de contrôle d&#39;accès Fastly. Si la cause n’est pas claire, envoyez un cas d’assistance avec l’environnement, l’URL affectée, l’heure de la requête et toute requête ou ID de corrélation.

#### Comment configurer AWS PrivateLink ?

Envoyez un ticket d’assistance avec votre ID de projet, l’ID de compte AWS, le nom du service de point d’entrée et les ports dont vous avez besoin (par exemple, 3306 pour MySQL). Adobe et votre équipe terminent chacun un côté de la connexion, puis vous acceptez la connexion en attente. La configuration prend généralement quelques jours ouvrables. Pour les conditions préalables et les détails de configuration, voir [Service PrivateLink](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/privatelink-service).

#### Comment puis-je obtenir un accès à New Relic ?

Le propriétaire du compte New Relic de votre projet accorde l’accès. L’ajout d’au projet cloud ne fournit pas automatiquement un accès à New Relic.

Demandez au propriétaire du compte de vous ajouter sous **Administration** > **Gestion des utilisateurs** dans New Relic.

- **Comptes multiples :** utilisez le sélecteur de comptes pour sélectionner le compte approprié. Voir [Plusieurs comptes trouvés lors de la connexion](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in).
- **Nerdlet introuvable :** l&#39;application n&#39;est peut-être pas activée ou votre utilisateur dispose uniquement d&#39;un accès de base.
- **Le projet n’est pas configuré ou le propriétaire du compte ne peut pas y accéder :** contactez votre conseiller technique client Adobe (CTA) ou envoyez un ticket d’assistance pour obtenir de l’aide sur la configuration.

Voir [Impossible d’accéder à New Relic sur le projet Adobe Commerce Cloud](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account).

#### Puis-je obtenir un accès sudo ou root, ou les mots de passe du serveur ?

Non. Les environnements cloud sont des infrastructures gérées et l’accès est limité aux autorisations de l’utilisateur de votre projet. Si une tâche semble avoir besoin d’un accès élevé, envoyez un ticket d’assistance pour la décrire. Adobe vous conseillera sur l’approche prise en charge.

#### Un tiers sans utilisateur de projet peut-il obtenir un accès SSH ?

Non. L’accès SSH nécessite un utilisateur ou une utilisatrice de projet ayant un rôle dans l’environnement. Si un fournisseur doit uniquement transférer des fichiers, utilisez sFTP.

Voir [Connexions sécurisées](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/develop/secure-connections).

#### Pourquoi ne puis-je pas me connecter via SSH ?

Vérifiez que l’utilisateur est ajouté au projet avec un rôle dans cet environnement et que l’authentification multifacteur est configurée. Si vous venez d’ajouter la clé SSH ou l’utilisateur, redéployez l’environnement.

Voir [Accès SSH refusé après l&#39;ajout d&#39;un utilisateur ou d&#39;une clé SSH](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-34043).

### &#x200B;9. E-mail (SendGrid)

#### Comment configurer l’envoi d’e-mails pour mon domaine ?

Envoyez un ticket d’assistance avec le domaine d’envoi et l’adresse « De ». Pour l’évaluation et la production Pro, Adobe fournit des enregistrements DNS (DKIM et SPF) à ajouter. Chaque environnement a besoin de ses propres enregistrements.

#### Les e-mails n’arrivent pas. Que dois-je vérifier ?

Pour l’intégration et le démarrage de l’évaluation, utilisez le paramètre **Activer les e-mails sortants** de la console cloud : ouvrez votre projet, accédez à **Environnements**, sélectionnez l’environnement, ouvrez **Configurer l’environnement** et cochez le bouton (bascule). Ce paramètre ne contrôle pas l’évaluation ou la production Pro, où les e-mails sortants sont activés par défaut ; il se peut que la console cloud ne reflète pas son statut réel. Si vous avez besoin de confirmer le statut Pro, contactez l’assistance Adobe Commerce. Voir [Configurer les e-mails sortants](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/project/outgoing-emails). Vérifiez que l’adresse de l’expéditeur utilise un domaine que vous possédez et que les enregistrements DNS du domaine de l’expéditeur sont correctement configurés. Pour Pro Staging et Production, vérifiez que tous les enregistrements d&#39;authentification SendGrid fournis par le support sont publiés dans le DNS.

Depuis l’environnement , envoyez un message de test contrôlé à une adresse que vous pouvez vérifier, puis consultez la boîte de réception et le dossier des courriers indésirables :

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

Sur les environnements Pro, inspectez `/var/log/mail.log` pour détecter les erreurs de diffusion, y compris les messages qui indiquent explicitement que le nombre maximal de crédits SendGrid a été dépassé. Un envoi réussi de l’application ne confirme pas en soi la diffusion dans la boîte de réception.

Si le problème persiste, envoyez un ticket d’assistance avec l’environnement, l’adresse du destinataire concerné, l’objet du message et l’heure approximative d’envoi. L’assistance peut consulter les journaux d’activité SendGrid des 30 derniers jours.

Voir [Service de messagerie SendGrid](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/project/sendgrid) et [Configurer les e-mails sortants](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/project/outgoing-emails).

#### Puis-je obtenir les journaux d’e-mails des 30 derniers jours ?

Oui. Envoyez un ticket d’assistance avec l’environnement et la période. L’assistance Adobe extrait les journaux d’e-mails et les partage avec vous.

#### Mes crédits SendGrid peuvent-ils être réinitialisés ou augmentés ?

**Intégration et évaluation**

Le seuil mensuel publié est de 12 000 e-mails pour les branches Intégration et Évaluation. Les crédits se renouvellent automatiquement le premier jour de chaque mois. Les crédits d’évaluation ne peuvent pas être augmentés.

**Production**

La production n’a pas de limite mensuelle stricte tandis que la réputation de l’expéditeur reste à 95 % ou plus. L’allocation quotidienne par défaut est de 12 000 e-mails et peut augmenter en fonction du volume d’envoi récent. Si les e-mails de production sont rejetés en raison d’un dépassement des crédits, envoyez un ticket d’assistance avec l’erreur `/var/log/mail.log` et demandez une augmentation. L&#39;approbation dépend de la réputation de l&#39;expéditeur et de la résolution de la cause du dépassement de crédit.

**Taille du message :** messages sont limités à 30 Mo au total. Conservez les pièces jointes de moins de 10 Mo.

Voir [Les e-mails ne sont pas envoyés lorsque les crédits SendGrid sont dépassés](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-25701), [La limitation de fichier SendGrid](https://experienceleague.adobe.com/fr/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation) et [Les e-mails sont envoyés vers du spam](https://experienceleague.adobe.com/fr/docs/experience-cloud-kcs/kbarticles/ka-27596).

### &#x200B;10. Informations d’identification et déploiements

#### Comment faire pivoter un mot de passe de base de données ou un jeton API Fastly ?

**Rotation prévue**

Demandez la modification au moins 48 heures à l’avance et indiquez une heure préférée en UTC. À l’heure convenue, votre équipe prépare l’environnement pour la maintenance et confirme qu’elle est prête pour le dossier. Une fois qu’Adobe a fait pivoter les informations d’identification, effectuez le déploiement requis et les mises à jour de la configuration Fastly Admin.

**Compromis suspecté**

Avertissez immédiatement l’assistance Adobe et marquez le dossier comme urgent. Adobe fera pivoter les informations d’identification dès que possible sans le préavis de 48 heures prévu.

#### Mon déploiement est bloqué ou le site est en mode de maintenance. Que dois-je faire ?

Un déploiement toujours en cours d’exécution peut bloquer un nouveau déploiement et la mention « En attente de la fin d’autres activités » peut s’afficher. Vérifiez le journal de déploiement et l’activité actuelle dans la console cloud. Si l’activité ne peut pas être annulée via la console cloud, envoyez un ticket d’assistance avec l’identifiant de l’activité et les détails d’erreur pertinents. Si le déploiement reste bloqué ou si l’environnement signale une maintenance planifiée, contactez l’assistance pour obtenir des conseils. Plusieurs problèmes peuvent entraîner le blocage d’un déploiement. Par conséquent, utilisez le journal de déploiement et les détails de l’activité pour orienter le diagnostic plutôt que d’assumer un module spécifique ou un état de maintenance.

#### Comment désactiver les tâches cron ?

Exécutez les opérations suivantes avant d’effectuer des tâches de maintenance telles que la réindexation :

```bash
vendor/bin/ece-tools cron:disable
```

Lorsque vous avez terminé, exécutez :

```bash
vendor/bin/ece-tools cron:enable
```

Voir la propriété [Crons](https://experienceleague.adobe.com/fr/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property).

### &#x200B;11. Obtention d’une assistance

#### Comment rouvrir un dossier clos ?

Dans les 14 jours suivant la clôture, répondre sur l&#39;affaire.

#### Quand un dossier peut-il être clos ?

L’assistance peut clore un cas après des tentatives de suivi si vous ne répondez pas dans le délai communiqué. Le calendrier dépend du contexte de l’affaire et des étapes suivantes que vous avez convenues. Ce processus est distinct du processus de clôture automatique des dossiers ; le calendrier dépend du processus de dossier applicable ; ne supposez donc pas un délai de clôture universel de trois jours ouvrables.

#### Comment puis-je être averti d’une maintenance planifiée ?

Abonnez-vous aux notifications proactives à l’adresse [status.adobe.com](https://status.adobe.com/fr-fr/help/proactivesubscriptions) et sélectionnez Adobe Commerce.
