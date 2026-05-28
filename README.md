# LAB 2 : Rooting Android

## Step 1 : Configuration et activation du mode root sur l’AVD :

1. Initialiser le serveur ADB avec les privilèges root puis monter les partitions système en lecture et écriture.

<p align="center"> <img src="images/im1.png" width="700"> </p>

2. Vérification du mode root :

<p align="center"> <img src="images/im2.png" width="700"> </p>

<p align="center"> <img src="images/im4.png" width="500"> </p>

3. Observation des journaux système afin d’analyser les événements Android :

<p align="center"> <img src="images/im5.png" width="700"> </p>

<p align="center"> <img src="images/im6.png" width="700"> </p>

---

## Step 2 : Définition du périmètre de test (fiche synthétique)

Application utilisée : DIVA (Damn Insecure and Vulnerable App)

<p align="center"> <img src="images/im7.png" width="700"> </p>

Version installée sur l’AVD :

<p align="center"> <img src="images/im11.png" width="800"> </p>

Support : Émulateur Android – AVD Pixel_6

Objectif : Étudier le comportement du rooting Android et observer ses impacts sur la sécurité applicative.

Données utilisées : Données fictives utilisées uniquement dans un environnement de laboratoire.

Réseau : Réseau isolé sans interaction avec une infrastructure réelle.

---

## Step 3 : Démarrer un AVD propre

<p align="center"> <img src="images/im7.1.png" width="500"> </p>

<p align="center"> <img src="images/im7.2.png" width="400"> </p>

---

## Step 4 : Installer et lancer l'application

<p align="center"> <img src="images/im8.png" width="700"> </p>

<p align="center"> <img src="images/im9.png" width="700"> </p>

<p align="center"> <img src="images/im10.png" width="400"> </p>

---

## Step 5 : Définir 3 scénarios

# DIVA – Scénarios de test (ADB)

### 1. Scénario 1 — Ouvrir l’application DIVA (Écran principal)

**Objectif :** lancer l’application et afficher l’interface principale.

- Retour à l’écran d’accueil Android :

<p align="center"> <img src="images/s1.png" width="700"> </p>

- Exécution de l’application :

<p align="center"> <img src="images/s6-2.png" width="700"> </p>

- Affichage de l’écran principal contenant les différents modules :

<p align="center"> <img src="images/s7-2.png" width="300"> </p>

---

### 2. Scénario 2 — Rechercher un élément

**Objectif :** accéder à la fonction de recherche puis saisir un texte prédéfini.

<p align="center"> <img src="images/s9.png" width="500"> </p>

<p align="center"> <img src="images/s10.png" width="500"> </p>

- Ouvrir la barre de recherche :

<p align="center"> <img src="images/s11.png" width="500"> </p>

- Entrer le texte demandé :

<p align="center"> <img src="images/s12.png" width="300"> </p>

- Valider la saisie :

<p align="center"> <img src="images/s13.png" width="500"> </p>

<p align="center"> <img src="images/s14.png" width="300"> </p>

---

### 3. Scénario 3 — Ouvrir une fiche détail et revenir

**Objectif :** accéder à une section de l’application puis revenir à l’écran précédent.

- Sélection d’un élément dans l’application :

<p align="center"> <img src="images/s16.png" width="300"> </p>

- Retour arrière :

<p align="center"> <img src="images/s17.png" width="300"> </p>

- Le bouton “Back” permet de revenir correctement vers la liste principale.

---

## Step 6 : Synthèse des fondements de la sécurité Android

Android repose sur plusieurs mécanismes destinés à protéger le système et les applications. Chaque application fonctionne dans une sandbox afin de limiter les interactions directes avec les autres applications présentes sur l’appareil. Le système de permissions contrôle également l’accès aux ressources sensibles comme le stockage, la caméra ou le microphone. Android assure aussi l’intégrité du système afin d’empêcher les modifications non autorisées. L’activation du root peut contourner une partie de ces protections en donnant des privilèges élevés sur le système. La compréhension de ces mécanismes permet d’analyser plus efficacement les risques liés à la sécurité Android.

---

## Step 7 : Compréhension et vérification de Verified Boot

### Verified Boot — Principe et Vérification

Verified Boot est un mécanisme chargé de vérifier l’intégrité du système Android dès le démarrage de l’appareil. Son rôle est de confirmer que le système n’a pas été modifié avant son exécution. Ce mécanisme agit comme une vérification de confiance réalisée avant le chargement du système.

### Notion de Chain of Trust

La chaîne de confiance correspond à une suite de vérifications où chaque composant valide le suivant avant de lui transmettre l’exécution. Si une étape échoue, Android considère que l’intégrité globale du système n’est plus garantie.

### Pourquoi l’intégrité au démarrage est essentielle ?

Le processus de boot représente la base de confiance du système Android. Si cette étape est compromise, les protections chargées ensuite peuvent devenir inefficaces puisqu’elles reposent sur un système déjà altéré.

- Commande de vérification :

<p align="center"> <img src="images/s18.png" width="300"> </p>

### Orange : système modifié ou bootloader déverrouillé.

---

## Step 8 : Présentation d’Android Verified Boot (AVB)

### Android Verified Boot (AVB)

AVB représente l’évolution moderne de Verified Boot. Ce mécanisme effectue une vérification cryptographique des partitions Android afin de détecter toute modification non autorisée du système. AVB ajoute également une protection anti-rollback empêchant l’installation de versions vulnérables.

### Protection Anti-Rollback

La protection anti-rollback bloque l’installation de versions plus anciennes contenant des failles de sécurité connues. Cette fonctionnalité réduit les risques liés à l’exploitation de systèmes obsolètes et empêche également l’installation volontaire d’une version moins sécurisée du système.

---

## Step 9 : Explication du rooting

### Définition du Rooting

Le rooting consiste à obtenir les privilèges administrateur sur un appareil Android. Cette opération permet d’accéder à certaines zones du système normalement protégées. Le root modifie également le niveau de confiance du système en supprimant certaines restrictions natives. Dans un environnement de laboratoire, il facilite l’analyse du comportement interne des applications et du système Android. Cependant, son utilisation reste risquée en dehors d’un environnement contrôlé.

---

## Step 10 : Intérêt du Rooting en Laboratoire

Dans un environnement de test, le root permet d’accéder à des éléments du système normalement inaccessibles. Il facilite également l’analyse du comportement runtime des applications à un niveau plus avancé que les permissions classiques Android. Le rooting aide aussi à examiner le stockage local et les mécanismes de protection des données sensibles. Par exemple, il devient possible de vérifier si une application chiffre réellement ses données ou si elle dépend uniquement de l’isolation Android.

---

## Step 11 : Matrice de Risques

- Intégrité système réduite → risque d’obtenir des résultats d’analyse peu fiables.

- Surface d’attaque augmentée → un appareil rooté peut être davantage exposé aux vulnérabilités.

- Présence de données sensibles → possibilité de fuite d’informations si des données réelles sont utilisées.

- Instabilité système → certains tests peuvent devenir difficiles à reproduire correctement.

- Mélange comptes personnels / test → risque d’exposition de données privées.

- Nettoyage insuffisant après tests → persistance possible de données sensibles sur l’appareil.

- Réseau non isolé → impact potentiel sur d’autres systèmes connectés.

- Traçabilité insuffisante → difficulté à reproduire ou vérifier les expérimentations réalisées.

---

## Step 12 : Mesures Défensives

- Réseau isolé : utiliser un environnement réseau dédié afin d’éviter les communications non contrôlées.

- Données fictives uniquement : utiliser exclusivement des données de test afin d’éviter toute fuite d’informations réelles.

- Appareil / AVD dédié : réserver l’émulateur uniquement aux expérimentations de sécurité.

- Snapshots ou réinitialisation : effectuer un snapshot ou un wipe après les tests afin de supprimer les traces persistantes.

- Journal de configuration : conserver les informations de l’environnement afin d’assurer la reproductibilité des manipulations.

- Aucun compte personnel : éviter l’utilisation de comptes privés dans l’environnement de laboratoire.

- Contrôle des APK installées : installer uniquement des applications nécessaires et vérifiées.

- Horodatage et captures : conserver des preuves datées afin d’assurer la traçabilité des manipulations..









