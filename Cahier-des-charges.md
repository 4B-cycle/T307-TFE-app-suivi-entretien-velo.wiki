# Cahier des charges : Application de suivi d'entretien cycliste

## Description de la problématique

En compétition, l'optimisation du matériel est essentielle, mais les solutions actuelles ne sont pas assez précises. La gestion du matériel sur Strava ou Garmin reste très basique. Dès que l'on souhaite pousser l'entretien un peu plus loin. Comme suivre les cycles d'une chaîne traitée à la cire chaude, vérifier l'usure d'un maillon rapide ou surveiller l'état d'une transmission, il n'existe aucune solution vraiment adaptée.

Le projet consiste à développer une application web de suivi d'usure des composants du vélo. Le suivi kilométrique sera automatisé via l'API Strava afin d'éviter toute saisie manuelle. L'objectif est d'anticiper l'usure des composants et de planifier les opérations d'entretien (comme les bains de cire). C'est un point clé pour la performance : un composant trop usé diminue le rendement et accélère la dégradation du reste de la transmission. Des alertes de maintenance pourront être envoyées directement sur le compteur Garmin.

## Utilisateurs et rôles

* **Le Cycliste :** Utilisateur principal du système, il configure ses vélos, synchronise ses activités, et consulte l'état d'usure de son matériel.
* **Le Mécanicien (ou l'Entraîneur) :** Utilisateur secondaire. Il possède son propre compte sécurisé et dispose d'un tableau de bord multi-cyclistes. Les cyclistes doivent lui accorder un droit d'accès (système d'invitation) pour qu'il puisse consulter leur matériel, valider les gros entretiens et anticiper les commandes de pièces.

<figure>
<img width="800" height="500" alt="schéma use case" src="https://github.com/user-attachments/assets/10802b4e-dd02-4b42-b3f5-1129ea68333c" />
  <figcaption align="center"><em>Diagramme des cas d'utilisation</em></figcaption>
</figure>


## Fonctionnalités attendues

**1. Suivi de l'usure et gestion des équipements**
* Priorité : Indispensable (MVP) | Complexité : Moyenne
* Calcul de l'usure pour des pièces spécifiques : chaîne, cassette, pneus, maillon rapide.
* Création de "garages virtuels" pour interchanger facilement des composants (ex: roues carbone vs roues d'entraînement avec pneu et chambre à air de cette roue là). 
* *Critère d’acceptation :* L’utilisateur peut modifier la paire de roues active ; l'usure s'applique uniquement aux composants actuellement montés (pneu, cassette, chambre à air).

**2. Importation et synchronisation Strava**
* Priorité : Indispensable (MVP) | Complexité : Élevée
* Importation automatique du matériel existant et des nouvelles activités réalisées via l'API Strava.
* *Critère d’acceptation :* À la fin d'une sortie synchronisée sur Strava, les kilomètres s'ajoutent automatiquement aux composants spécifiques du vélo utilisé.

**3. Écosystème Garmin Connect IQ**
* Priorité : Secondaire (V2) | Complexité : Élevée
* Développement d'un widget/app Connect IQ pour afficher les alertes d'entretien directement sur le compteur.
* *Critère d’acceptation :* Le compteur Garmin affiche une alerte visuelle lorsqu'un composant atteint sa limite d'usure (ex: chaîne à re-cirer).

## Architecture des données

Pour garantir la sécurité et la cohérence du suivi, les données seront structurées dans une base de données relationnelle. Le schéma ci-dessous illustre la manière dont les utilisateurs, les vélos et les équipements sont interconnectés :

<figure>
<img alt="Schéma db" src="https://github.com/user-attachments/assets/87159322-9669-4b7e-8f5f-4914280f6fbc" />
  <figcaption align="center"><em>Schéma de la base de données</em></figcaption>
</figure>



## Contraintes existantes

* **Contraintes techniques :** Dépendance aux API externes (Strava, Garmin) nécessitant de gérer les limites de requêtes et les tokens d'authentification (OAuth).
* **Contraintes temporelles :** Le projet doit représenter une charge de travail d'environ 450 heures et s'aligner sur les échéances du département TI de l'EPHEC.

## Contraintes législatives et de sécurité

* **Sécurisation :** Les mots de passe et les tokens d'API (Strava) des utilisateurs seront chiffrés dans la base de données pour empêcher toute fuite d'accès.
* **RGPD :** Le traitement des données d'activités sportives requiert un consentement explicite. Les données ne seront pas partagées.
* *Critère d’acceptation :* L'authentification OAuth Strava est fonctionnelle et sécurisée.

## Organisation du travail

**Méthodologie**
Le projet suivra une méthodologie Agile avec un développement itératif. Un outil de versioning (Git/GitHub) sera utilisé dès la création du projet pour documenter l'évolution du code, conformément aux attentes. Le suivi des tâches sera géré via un tableau Kanban (GitHub Projects) pour une organisation flexible.

**Calendriers et itérations**

* **itération 1 :** Architecture de la base de données et développement de l'API.
* **itération 2 (MVP) :** Développement de l'interface web et implémentation de l'OAuth/Synchronisation Strava.
* **itération 3 :** Développement de l'application Garmin Connect IQ pour le compteur

**Produit Minimum Viable (MVP)**

Le MVP de l'application intégrera :
* Une base de données relationnelle opérationnelle.
* Une interface web sécurisée.
* La liaison avec un compte Strava pour récupérer automatiquement les kilomètres des nouvelles activités et les équipements déjà créés via Strava.
* *Critère d’acceptation :* Le MVP sera validé si un utilisateur lie son compte, réalise une sortie sur Strava, et voit la jauge d'usure de sa chaîne augmenter automatiquement dans l'application.
