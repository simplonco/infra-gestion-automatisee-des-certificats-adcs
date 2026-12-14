---
title: "Gestion automatisée des certificats ADCS"
description: "Automatiser la délivrance des certificats utilisateurs avec ADCS : créer et publier un modèle de certificat personnalisé, puis le déployer par GPO dans un domaine Active Directory."
show_toc: true
---

## 😎 Introduction

Tu as vu précédemment (dans la ressource **[Déployer une autorité de certification Windows](https://simplonco.github.io/infra-deployer-une-autorite-de-certification-windows/)**) qu’il est possible de **demander manuellement un certificat** à l’aide du composant enfichable **Certificats** (`certmgr.msc`), depuis un poste Windows intégré au domaine et avec un compte utilisateur Active Directory.

Cette possibilité repose sur le fait que nous avons mis en place une **infrastructure PKI de type entreprise**, intégrée à **Active Directory** grâce au rôle **ADCS** (Active Directory Certificate Services) sous Windows Server.

Bien que cette méthode manuelle fonctionne bien dans certains cas — par exemple pour un administrateur souhaitant obtenir un certificat spécifique — elle **devient rapidement limitée et peu adaptée** dès que le **nombre de certificats à gérer augmente**. Pour un utilisateur non technique, le processus peut même paraître complexe, voire incompréhensible.

C’est ici que la **gestion automatisée des certificats** prend tout son sens.

Grâce à l’AC d’entreprise, il est possible de **déployer automatiquement et de manière totalement transparente** des certificats aux utilisateurs et aux machines du domaine.

![](images/gestion-automatisee-certificats.png)

## 🎯 Objectifs

Dans cette ressource, tu vas apprendre à :

- ✅ Comprendre le fonctionnement de la **délivrance automatique** des certificats dans un domaine
- ✅ **Configurer un modèle de certificat** pour un usage spécifique (ex. : authentification utilisateur)
- ✅ **Mettre en place une GPO** pour déployer ce certificat sans action manuelle côté utilisateur
- ✅ **Vérifier le bon fonctionnement** de cette distribution sur une machine cliente

## Pré-requis

Avoir validé la ressource suivante, afin de disposer de l'environnement nécessaire :

[Voir la ressource "Déployer une autorité de certification Windows"](https://simplonco.github.io/infra-deployer-une-autorite-de-certification-windows/)

## 🏁 C'est parti

### 🧭 Contexte de départ

Avant d’entrer dans le vif du sujet, prenons un instant pour faire le point sur l’état d’avancement de notre infrastructure PKI, telle qu’elle a été mise en place dans la ressource précédente : **Déployer une autorité de certification Windows**.

Tu disposes actuellement des machines suivantes :

- **SRV-AD-CERT** : un serveur Windows Server qui joue deux rôles essentiels :
  - **Contrôleur de domaine Active Directory** pour le domaine `wilder.lab` (via le rôle ADDS),
  - **Autorité de Certification d’entreprise** intégrée à Active Directory (via le rôle ADCS).
- **W11** : une machine cliente Windows 11, **membre du domaine `wilder.lab`**, sur laquelle les opérations côté utilisateur sont réalisées.

Tu as aussi réalisé les étapes fondamentales pour poser les bases de ta PKI :

- **Installation du rôle ADCS** (Services de certificats Active Directory) sur `SRV-AD-CERT`.
- **Configuration du rôle** : définition du type d’autorité (racine), du nom (`WilderRootCA`) et de la durée de validité des certificats.
- **Publication d’une première CRL (liste de révocation)** pour activer la gestion des certificats révoqués.
- **Vérification côté client** (`W11`) de la présence du certificat racine `WilderRootCA`.
- **Inscription d’un certificat utilisateur** pour le compte de l’utilisateur `wilder`, suivi d’une vérification de son contenu et de sa validité.

> Tu as donc une **autorité de certification fonctionnelle**, une **chaîne de confiance établie** dans le domaine, et un premier certificat délivré manuellement.
>
> Il est maintenant temps d’aller plus loin en apprenant à **automatiser la distribution des certificats**, afin de rendre ta PKI réellement opérationnelle à l’échelle d’une organisation.

## 🌐 Automatiser la gestion des certificats

L'automatisation de la gestion des certificats repose sur deux piliers essentiels :

- 🎯 **Les modèles de certificats**, qui définissent les paramètres de délivrance (usage, durée de validité, exportabilité...) et les **groupes cibles** (utilisateurs ou ordinateurs) auxquels ils doivent être attribués.
- 🛠️ **Les stratégies de groupe (GPO)**, qui assurent la **distribution automatique** des certificats aux entités concernées du domaine.

Cette approche permet également de **renouveler automatiquement** les certificats avant leur expiration, et de **remplacer facilement** un certificat basé sur un ancien modèle par un nouveau, plus adapté ou sécurisé.

### ❓ Peut-on tout automatiser ?

La **gestion automatisée des certificats** s’applique principalement aux **utilisateurs, ordinateurs et services Windows intégrés au domaine Active Directory**.

Dans ce contexte, la délivrance, le renouvellement et parfois la révocation des certificats peuvent être entièrement automatisés via les **modèles de certificats** et les **stratégies de groupe (GPO)**.

C’est une solution idéale pour sécuriser des usages internes comme :

- L’authentification des utilisateurs (connexion, Wi-Fi 802.1X, S/MIME)
- Les services d’entreprise (IIS, RDS, LDAP)
- Les machines jointes au domaine (VPN, IPSec)

En revanche, pour des équipements **extérieurs au domaine**, comme un **serveur web Linux**, il n’est pas possible de bénéficier de cette automatisation.

La demande de certificat se fera alors **de manière manuelle**, via une CSR (Certificate Signing Request), que tu pourras signer avec l’AC Windows en t’appuyant sur un **modèle de certificat personnalisé**.

👉 Cette ressource se concentre donc sur la **gestion automatisée** dans un environnement **Windows/Active Directory**.

Tu apprendras dans une **ressource suivante** à gérer les certificats pour des machines non jointes au domaine, comme un **serveur web Linux**.
{:.alert-info}

## 🎛️ Modèles de certificats

### ❔ À quoi sert un modèle de certificat ?

Un **modèle de certificat** est une sorte de **gabarit prédéfini** qui permet à l’autorité de certification (AC) de savoir **comment générer un certificat** pour un usage donné : quoi y mettre, combien de temps il est valide, qui peut le demander, et comment il doit être utilisé.

Dans le cadre d’une **PKI d’entreprise**, ces modèles permettent de **standardiser et sécuriser** la génération de certificats pour différents cas d’usage (poste utilisateur, serveur web, VPN, authentification, S/MIME...).

Lorsqu’un utilisateur ou un ordinateur demande un certificat, celui-ci est délivré en se basant sur un modèle existant, dont il **hérite automatiquement toutes les propriétés**.

Tu peux lire cette documentation de Microsoft sur les modèles de certificats.

[https://learn.microsoft.com/fr-fr/windows-server/identity/ad-cs/certificate-template-concepts](https://learn.microsoft.com/fr-fr/windows-server/identity/ad-cs/certificate-template-concepts)
{:.alert-info}

### 📊 Que définit un modèle de certificat ?

Un modèle de certificat contient un ensemble de paramètres techniques qui vont déterminer :

- 🔐 **L’usage du certificat** : authentification (utilisateur ou machine), signature numérique, chiffrement des données, S/MIME, VPN, etc.
- ⏳ **Sa durée de validité** : par exemple 1 an pour un certificat utilisateur, 5 ans pour un certificat de serveur.
- 🔒 **La gestion de la clé privée** : exportable ou non, protégée par mot de passe, génération locale ou centralisée.
- 🧾 **Les champs X.509 utilisés** : Nom du sujet, extensions, usages de la clé, nom alternatif du sujet (SAN), etc.
- 👥 **Les autorisations d’inscription** : quels groupes ou utilisateurs peuvent s’en servir.
- 📤 **Le mode de délivrance** : manuel, automatique ou sur approbation.

---

### 📦 Modèles par défaut

Dès que tu installes une **autorité de certification d’entreprise émettrice**, plusieurs **modèles de certificats standards** sont disponibles par défaut.

Ils couvrent les usages les plus courants, tels que :

|Modèle par défaut|Usage prévu|Type de certificat|
|---|---|---|
|**Utilisateur**|Authentification, signature, chiffrement mail|Utilisateur|
|**Ordinateur**|Authentification machine, communication réseau|Ordinateur|
|**Serveur Web**|HTTPS pour serveurs IIS ou autres serveurs SSL|Serveur|
|**Smart Card Logon**|Authentification forte avec carte à puce|Utilisateur|
|**EFS**|Chiffrement de fichiers via EFS|Utilisateur|

![](images/modeles-de-certificats-par-defaut.png)

Si un utilisateur ou un ordinateur dispose des **autorisations nécessaires** sur l’un de ces modèles, il peut inscrire un certificat sans configuration supplémentaire.

### 📰 Personnalisation et publication d’un modèle de certificat

Pour permettre le **déploiement automatique** d’un certificat spécifique dans ton domaine, il est recommandé de ne pas utiliser directement les modèles par défaut, mais plutôt de **dupliquer** un modèle existant et de le **personnaliser selon les besoins** de ton organisation.

Cela permet de :

- Ne pas altérer les modèles d’origine
- Créer une version adaptée à ton cas d’usage (authentification utilisateur, durée de validité, options de la clé...). Dans une entreprise mature, ces éléments seront définis dans la PSSI.
- Gérer plus facilement les mises à jour ou remplacements ultérieurs

## 🛠️ Partie pratique

### 🏢 Contexte : sécurisation des connexions internes des collaborateurs

L’entreprise **Wilder** souhaite renforcer la sécurité de son **réseau interne**.  
L’un des objectifs du service informatique est de mettre en place une **authentification forte des utilisateurs** pour certains services internes, comme l’accès au réseau Wi-Fi (via 802.1X), au VPN, ou à certaines applications sensibles.

Pour cela, il a été décidé de **déployer automatiquement un certificat utilisateur** à tous les collaborateurs du domaine `wilder.lab`.

Ce certificat pourra ensuite être utilisé :

- Pour l’**authentification réseau**
- Pour **signer numériquement** des communications internes
- Et potentiellement pour **chiffrer des e-mails** (S/MIME)

> 🎯 Le but de cette partie pratique est donc de créer un **modèle de certificat personnalisé** destiné aux utilisateurs du domaine, puis de le rendre disponible via l’AC pour permettre son **déploiement automatique par GPO**.

---

### 🔧 Créer le modèle de certificat personnalisé

**Depuis le serveur `SRV-AD-CERT` :**

✨ Ouvre la console **Autorité de certification**, fais un **clic droit** sur le dossier **Modèles de certificats**, sélectionne **Gérer**, cela ouvre la console `certtmpl.msc`

![](images/console-ac-gerer-modeles.png)  
![](images/console-certtmpl.png)

✨ Fais un **clic droit** sur le modèle **Utilisateur**, puis sélectionne **Dupliquer le modèle**

> Dans cette partie sur les **propriétés du nouveau modèle**, on va s'attarder un peu sur plusieurs éléments de configuration de notre modèle.  
> Ces éléments sont plutôt complexes et sont à adapter au type de certificat à publier.

✨ Onglet **Compatibilité** : Cet onglet **détermine quelles options seront disponibles** lors de la configuration du modèle, en fonction de la **version minimale de Windows** pour :

- l’**Autorité de Certification** (serveur AC),
- les **clients** (destinataires du certificat).

Les **paramètres de compatibilité** conditionnent :

- Les **algorithmes de chiffrement disponibles**,
- Le **niveau de sécurité** proposé (taille de clé, algorithme de hachage, etc.),
- Et **l’apparition ou non de certaines options** dans les autres onglets.

En gros, tu définis ici les **versions minimales** de Windows que devront utiliser :

1. Ton **AC** (autorité de certification),
2. Tes **clients** (utilisateurs ou machines qui recevront les certificats issus de ce modèle).

Si tu choisis une version trop ancienne, tu limites la sécurité et les options disponibles.  
Si tu choisis une version trop récente, certains anciens équipements (Windows 7, anciens serveurs...) pourraient être incompatibles.
{:.alert-info}

![](images/onglet-compatibilite.png)

✨ Onglet **Général** : permet d'identifier le modèle et définir les paramètres de **validité** et de **publication** du certificat.

- **Nom complet du modèle** :
  - Ce champ correspond au **nom convivial** du modèle tel qu’il s’affichera dans la console ou dans les interfaces utilisateurs
  - Il doit être **compréhensible**, clair et facilement reconnaissable.
- **Nom du modèle** :
  - C’est le **nom système** du modèle, utilisé par l’AC.
  - Il ne doit **pas contenir d’espaces ni de caractères spéciaux**.
  - Ce nom doit rester unique dans l’environnement Active Directory.
- **Période de validité** :
  - Définit la **durée de vie du certificat** après sa délivrance.
  - Dépend de la politique de sécurité de ton entreprise (PSSI).
- **Période de renouvellement** :
  - Spécifie à partir de quand le certificat peut être renouvelé avant sa date d’expiration.
- **Publier le certificat dans Active Directory** :
  - Coche cette case si tu veux que les certificats générés soient **associés aux objets AD** (utilisateurs, ordinateurs).
  - Cela permet à d’autres services de retrouver et d’utiliser ces certificats via LDAP (ex : pour S/MIME ou EFS).
  - Ne pas utiliser la réinscription automatique… : Permet d’éviter que l’utilisateur renouvelle automatiquement un certificat si une version précédente est toujours présente dans AD.

![](images/onglet-general.png)

✨ Onglet **Traitement de la demande** : Cet onglet détermine **comment le certificat est inscrit, comment la clé privée est gérée**, et **s’il faut une interaction utilisateur** lors de la délivrance.

- **Objet** :
  - Définit les usages autorisés par le certificat.
  - Ici : `Signature et chiffrement`, ce qui signifie que ce certificat pourra :
    - Signer numériquement des données (ex. : authentification)
    - Chiffrer des données (ex. : e-mails, contenu réseau)
- **Supprimer les certificats expirés ou révoqués (ne pas archiver)** :
  - Cette option n’est **pas activée par défaut**. Elle supprime automatiquement les anciens certificats du magasin local si leur validité est expirée ou s’ils sont révoqués.
  - **Recommandé uniquement** si tu veux éviter d’accumuler de vieux certificats inutiles.
- **Inclure des algorithmes symétriques autorisés par le sujet** :
  - Permet au sujet (le client) de **suggérer des algorithmes symétriques** (ex : AES) lors de la création du certificat.
  - **Coché par défaut**, généralement sans problème.
- **Archiver la clé privée de chiffrement du sujet** :
  - Permet à l’AC de **conserver une copie sécurisée** de la clé privée (dans AD DS).
  - **À ne pas activer** sauf en environnement avec **récupération de données sensible**, car cela augmente la responsabilité de l’administrateur PKI.
- **Autoriser l’exportation de la clé privée** :
  - Permet à l’utilisateur de **copier la clé privée** sur un autre support.
  - **Coché ici**, ce qui est utile :
    - Pour tests
    - Pour migration vers une autre machine
  - **Attention : cela diminue légèrement la sécurité**, car la clé peut circuler.
  - Pour un environnement de production strict, cette case peut être **décochée** selon la PSSI.
- **Renouveler avec la même clé** :
  - Tente de réutiliser la même clé privée lors du renouvellement du certificat.
  - **Option utile** si tu veux éviter de régénérer les clés à chaque fois (continuité d'identité).
- **Interaction utilisateur à l’inscription ou à l’usage du certificat** :
  - **Inscrire le sujet sans exiger d’entrée** : Déploiement **totalement silencieux**, sans interaction. Parfait pour GPO
  - Demander à l’utilisateur à l’inscription : Affiche une boîte de dialogue à l’utilisateur (pas automatisé)
  - Demander + exiger interaction à l’usage : Nécessite une validation de l’utilisateur à chaque usage de la clé privée

![](images/onglet-traitement-de-la-demande.png)

✨ Onglet **Chiffrement** : Cet onglet détermine les **algorithmes cryptographiques** et les **fournisseurs de services de chiffrement (CSP)** que le certificat utilisera pour générer et gérer ses clés.

- **Catégorie de fournisseur** :
  - Cette option définit **le type de fournisseur cryptographique** utilisé pour générer les clés.
  - Deux choix principaux :
    - **Services de chiffrement hérités** (`Legacy CSP`) — plus compatibles, mais moins modernes.
    - **Services de chiffrement** (`Key Storage Provider` ou KSP) — Plus moderne que les CSP hérités, les KSP sont compatibles avec :
      - Les algorithmes récents (RSA, ECDSA, AES…)
      - Les TPM (Trusted Platform Module)
      - Les clés stockées en HSM ou sur carte à puce
- **Nom de l’algorithme** :
  - `RSA` (clé asymétrique classique, très répandue)
  - `ECDH_P256`, `ECDH_P384`, `ECDH_P521` (clés elliptic curves pour ECDSA - ECDH = (Elliptic Curve Diffie-Hellman))
- **Fournisseurs de chiffrement autorisés** :
  - `Les demandes peuvent utiliser un fournisseur disponible sur l’ordinateur du sujet`  
    → **Souple**, mais moins prévisible.
  - `Les demandes doivent utiliser l’un des fournisseurs suivants`  
    → ✅ **Plus strict**, plus sécurisé (choix par défaut ici).
- **Hachage de la demande** :
  - Lorsque tu demandes un certificat, tu génères une **CSR (Certificate Signing Request)** qui contient :
    - La **clé publique** générée,
    - Des **informations sur le sujet** (CN, UPN, etc.),
    - Et une **signature numérique** qui prouve que tu détiens bien la **clé privée associée**.
  - Cette signature repose sur un **algorithme de hachage**
- **Utiliser un autre format de signature** :
  - Laisse décoché, sauf cas très spécifique (interopérabilité exotique, carte à puce ancienne, etc.).

![](images/onglet-chiffrement.png)

✨ Onglet **Nom du sujet** : C’est lui qui détermine **comment les champs d’identification du certificat (Subject, SAN)** vont être remplis à partir des informations du compte utilisateur (ou ordinateur) dans l’AD.

Tu peux lire ce billet pour comprendre ce que sont les certificats SAN :

[https://www.digicert.com/fr/faq/public-trust-and-certificates/what-is-a-multi-domain-san-certificate](https://www.digicert.com/fr/faq/public-trust-and-certificates/what-is-a-multi-domain-san-certificate)
{:.alert-info}

Le certificat doit inclure l’**identité du sujet (Subject)** : qui est certifié, avec quels alias ou adresses, etc. Cela correspond à des champs comme :

- `CN` : Common Name
- `UPN` : User Principal Name (login)
- `Email` : adresse mail
- `DNS` : nom DNS (pour les machines ou services)

Dans le cas d’un **déploiement automatique via GPO**, l’objectif est que l’AC **construise automatiquement ces champs** à partir des attributs du compte AD, **sans interaction manuelle**.

- **Construire à partir de ces informations Active Directory** :
  - Cette option permet de **générer automatiquement le sujet** du certificat à partir des attributs du compte dans l’AD.
- **Format du nom du sujet** :
  - `Nom unique` signifie que le **CN** (Common Name) du certificat sera automatiquement généré à partir du champ **displayName** de l’utilisateur.
- **Inclure le nom de compte de messagerie** :
  - Active l’ajout du **login AD** (`sAMAccountName`) dans le champ `CN` du certificat.
  - Cela permet d’identifier précisément la personne ou le compte utilisateur.
- **Inclure cette information dans le nom de substitution du sujet** : Ces options ajoutent d’autres identifiants dans les champs `Subject Alternative Name`, ce qui est essentiel pour :
  - L’authentification (UPN)
  - L’email sécurisé (adresse de messagerie)
  - La compatibilité avec certains protocoles

![](images/onglet-nom-du-sujet.png)

✨ Onglet **Sécurité** : Cet onglet fonctionne comme une ACL (Access Control List) classique : tu y définis **les droits d’accès au modèle** de certificat pour :

- Des **groupes** (ex. : Domain Users, Admins du domaine),
- Des **comptes utilisateurs ou machines**.

Sans les bonnes autorisations ici, **même si le modèle est publié**, les utilisateurs ne pourront **pas s’y inscrire**, ni **recevoir leur certificat automatiquement**.

Voici les autorisations disponibles :

|Autorisation|Utilité|
|---|---|
|**Lecture**|Permet de voir le modèle, obligatoire pour toute action|
|**Écriture**|Permet de modifier le modèle (réservé aux admins AC)|
|**Inscrire**|Permet de **faire une demande manuelle** (via certmgr.msc, certreq...)|
|**Inscription automatique**|Permet à un compte de **recevoir automatiquement** un certificat via GPO|
|**Contrôle total**|Combine toutes les permissions ci-dessus|

Par défaut et pour le modèle de certificat sur lequel est basé notre modèle personnalisé, les droits sont les suivants :

|                                 | Contrôle total | Lecture | Écriture | Inscrire | Inscription automatique |
| ------------------------------- | -------------- | ------- | -------- | -------- | ----------------------- |
| Utilisateurs authentifiés       |                | X       |          |          |                         |
| Administrateur                  |                | X       | X        |          |                         |
| Admins du domaine               |                | X       | X        | X        |                         |
| Utilisateurs du domaine         |                |         |          | X        |                         |
| Administrateurs de l'entreprise |                | X       | X        | X        |                         |

> On peut donc rajouter le droit "Inscription automatique" pour les utilisateurs du domaine, étant donné que ce que l'on cherche à faire, c'est automatiser le déploiement de certificat via GPO pour les utilisateurs.

![](images/onglet-securite-inscription-automatique.png)

Les utilisateurs obtiennent l’autorisation "Lecture" par le groupe Utilisateurs authentifiés qui dispose de cette autorisation par défaut.

---

✨ Enregistre et ferme la console `certtmpl.msc`

Ton modèle personnalisé est maintenant prêt. À chaque fois que tu modifieras ce modèle, le champ `Version` s'incrémentera, ce qui te permet de suivre les versions...

![](images/modele-personnalise-version.png)

---

### 👥 Publie le modèle sur l’AC

- Dans la console **Autorité de certification**, fais un **clic droit** sur **Modèles de certificats** > **Nouveau** > **Modèle de certificat à délivrer**
- Sélectionne `Wilder - Certificat Utilisateur Entreprise`, puis clique sur **OK**

Ton modèle est maintenant **disponible** sur l’AC et peut être utilisé pour le déploiement.

## 📑 Déploiement de certificat par stratégie de groupe

Maintenant que tu as :

- Créé un modèle de certificat personnalisé (`Wilder - Certificat Utilisateur Entreprise`)
- Publié ce modèle sur ton autorité de certification d’entreprise
- Configuré les droits d’accès pour autoriser les utilisateurs du domaine à l’inscription automatique,

… tu vas pouvoir **déployer ce certificat automatiquement** à tous les utilisateurs concernés **via une stratégie de groupe**.

Ce mécanisme s’appuie sur **Active Directory** et permet une distribution **silencieuse et standardisée** du certificat à tous les utilisateurs ciblés.

### 🎯 Objectif de cette étape

Attribuer automatiquement un certificat issu du modèle `Wilder - Certificat Utilisateur Entreprise` à tous les utilisateurs du domaine `wilder.lab`, dès leur prochaine ouverture de session.

### ☝️ Prérequis important : adresse mail dans l’objet utilisateur

Le modèle de certificat que tu viens de créer **utilise les attributs du compte Active Directory** pour construire automatiquement le sujet (`Subject`) du certificat, ainsi que son champ `Subject Alternative Name (SAN)`.

👉 **L’adresse de messagerie électronique** fait partie de ces attributs attendus, notamment pour :

- **Renseigner le champ `E-mail`** du certificat
- Permettre des usages comme le **chiffrement de mails (S/MIME)** ou l’**authentification forte**
- Assurer la **conformité du modèle avec le format attendu lors de l’inscription**

Si l’attribut "adresse de messagerie" n’est **pas renseigné dans le compte utilisateur**, la demande de certificat **échouera** ou le certificat sera incomplet.
{:.alert-warning}

Tu peux modifier cette information via la console **Utilisateurs et ordinateurs Active Directory** :

- Ouvre les **propriétés** du compte utilisateur (`wilder`, par exemple)
- Va dans l’onglet **Général**
- Renseigne l’adresse mail (ex : `wilder@wilder.lab`)

### 🧭 Étapes à suivre

✨ Lance `gpmc.msc` sur ton serveur

✨ Crée une OU qui contiendra les utilisateurs du domaine et crée deux comptes (`wilder02`, `wilder03` par exemple)

`Wilder02` disposera d'une adresse mail renseignée dans le champ **Adresse de messagerie**, pour faire simple `wilder02@wilder.lab`

`Wilder03` en revanche, ne dispose pas d'adresse mail renseignée.

✨ Crée une GPO sur cette OU et nomme-la `Déploiement Certificat Utilisateur`

✨ Modifie ta GPO et développe :  
`Configuration utilisateur > Stratégie > Paramètres Windows > Paramètres de sécurité > Stratégies de clé publique`

✨ Fais un clic droit sur **Client des services de certificat - inscription automatique** et sélectionne **Propriétés**

✨ Développe la liste **Modèle de configuration** et sélectionne **Activé**

✨ Coche la case **Renouveler les certificats expirés**, **mettre à jour les certificats en attente** et **supprimer les certificats révoqués**

✨ Coche la case **Mettre à jour les certificats qui utilisent les modèles de certificats**

✨ Coche la case **Afficher des notifications à l’utilisateur pour les certificats qui arrivent à expiration dans les emplacements Mon magasin de l’utilisateur et de l’ordinateur**

✨ Puis clique sur le bouton OK.

![](images/gpo-inscription-automatique.png)

✨ Clic droit > **Nouveau** > **Modèle de certificat à inscrire**, Sélectionne `Wilder - Certificat Utilisateur Entreprise` et valide

---

### ⚙️ Forcer l’application de la GPO côté client

✨ Sur une machine cliente intégrée au domaine, connecte-toi avec le compte `wilder02`

✨ Ouvre la console **Certificats** (`certmgr.msc`) et développe **Certificats > Personnel > Certificats**

Tu devrais y voir un certificat valide délivré par `WilderRootCA`

![](images/certmgr-certificat-wilder02.png)

✨ Si le certificat n'y est pas (et même pas le conteneur **Personnel**), force l'application de la GPO (commande `gpupdate /force` dans une invite de commande) et actualise la console `certmgr.msc`.

Par contre, pour un utilisateur ne disposant pas d'adresse mail renseignée dans ses propriétés de compte, comme `wilder03`, tu peux refaire cette manipulation en te connectant sur sa session, en forçant la GPO puis en actualisant la console `certmgr.msc`, le certificat personnel ne sera pas présent.

![](images/wilder03-sans-adresse-mail.png)  
![](images/certmgr-sans-certificat-wilder03.png)

✨ Renseigne son adresse mail dans les propriétés de son compte à partir de la console **Utilisateurs et ordinateurs Active Directory**, retourne sur sa session, force l'application de la GPO et actualise la console `certmgr.msc` et le certificat utilisateur sera déployé automatiquement.

![](images/certmgr-certificat-wilder03.png)

## ✅ Résultats

Tous les utilisateurs ciblés par la GPO et disposant d’une **adresse mail renseignée dans leur objet AD** recevront automatiquement un certificat personnel basé sur ton modèle de certificat :

- Valide 1 an
- Avec les champs CN, UPN, et e-mail renseignés automatiquement
- Prêt à être utilisé pour l’authentification, la signature, ou le chiffrement

Double clique sur le certificat délivré pour retrouver ces informations, dans l'onglet **Détails** :  
![](images/details-certificat-delivre.png)

## 🧾 Résumé

Dans cette ressource, tu as découvert **comment automatiser l’attribution de certificats utilisateurs** dans un environnement Windows Server, en t’appuyant sur une **autorité de certification d’entreprise (ADCS)** intégrée à **Active Directory**.

Grâce à l’intégration native entre ADCS et AD, il est possible de **générer, distribuer et renouveler automatiquement des certificats**, sans intervention manuelle, en combinant :

- **Un modèle de certificat personnalisé**, configuré selon les besoins de l’entreprise
- **Des autorisations** pour contrôler qui peut s’inscrire automatiquement
- Une **stratégie de groupe** pour déployer silencieusement le certificat sur les postes utilisateurs

Voici les notions principales à retenir :

### ✅ Ce que tu dois retenir

- Les **modèles de certificats** définissent les règles de génération, de contenu et de validité des certificats émis.
- Il est possible de **créer un modèle personnalisé** à partir d’un modèle existant (ex. : Utilisateur) pour l’adapter à un usage spécifique.
- L’**inscription automatique** permet aux utilisateurs de recevoir leur certificat **sans action de leur part**, à condition que :
  - Le modèle soit **publié sur l’AC**
  - Le compte utilisateur dispose des **droits "Inscrire" et "Inscription automatique"** sur ce modèle
  - Une **adresse e-mail soit renseignée** dans l’objet AD de l’utilisateur
  - Une **GPO de déploiement** soit appliquée à l’OU cible
- L’onglet **Nom du sujet** est essentiel pour automatiser l’attribution des bons identifiants dans le certificat (UPN, e-mail, CN…).
- Le choix d’un fournisseur de chiffrement moderne (KSP) et d’un algorithme sécurisé (comme **ECDH_P256** + **SHA256**) est fortement recommandé.
- L’ensemble du processus est **transparent pour l’utilisateur** et centralisé pour les administrateurs.
