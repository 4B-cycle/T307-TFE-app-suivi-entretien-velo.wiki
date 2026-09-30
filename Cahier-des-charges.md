# Cahier des charges : Application de suivi d'entretien cycliste

## Description de la problématique

En compétition, l'optimisation du matériel est essentielle, mais les solutions actuels ne sont pas assez précises. La gestion du matériel sur Strava ou Garmin reste très basique. Dès que l'on souhaite pousser l'entretien un peu plus loin. Comme suivre les cycles d'une chaîne traitée à la cire chaude, vérifier l'usure d'un maillon rapide ou surveiller l'état précis d'une transmission, il n'existe aucune solution vraiment adaptée.

Le projet consiste à développer une application web de suivi d'usure des composants du vélo. Le suivi kilométrique sera automatisé via l'API Strava afin d'éviter toute saisie manuelle. L'objectif est d'anticiper l'usure des composants et de planifier les opérations d'entretien (comme les bains de cire). C'est un point clé pour la performance : un composant trop usé diminue le rendement mécanique et accélère la dégradation du reste de la transmission. Des alertes de maintenance pourront être envoyées directement sur le compteur Garmin.

## Utilisateur et rôle

* **Le Cycliste :** Utilisateur principal du système, il configure ses vélos, synchronise ses activités, et consulte l'état d'usure de son matériel.

## Fonctionnalités attendues

**1. Suivi de l'usure et gestion des équipements**
* Calcul de l'usure pour des pièces spécifiques : chaîne, cassette, pneus, maillon rapide.
* Création de "garages virtuels" pour interchanger facilement des composants (ex: roues carbone vs roues d'entraînement avec pneu et chambre à air de cette roue là). 
* *Critère d’acceptation :* L’utilisateur peut modifier la paire de roues active ; l'usure s'applique uniquement aux composants actuellement montés(pneu, cassette, chambre à air).

**2. Importation et synchronisation Strava**
* Importation automatique du matériel existant et des nouvelles activités réalisées via l'API Strava.
* *Critère d’acceptation :* À la fin d'une sortie synchronisée sur Strava, les kilomètres s'ajoutent automatiquement aux composants spécifique du vélo utilisé (par exemple changer la paire de roue).

**3. Écosystème Garmin Connect IQ**
* Développement d'un widget/app Connect IQ pour afficher les alertes d'entretien directement sur le compteur.
* *Critère d’acceptation :* Le compteur Garmin affiche une alerte visuelle lorsqu'un composant atteint sa limite d'usure (ex: chaîne à re-cirer).

## Contraintes existantes

* **Contraintes techniques :** Dépendance aux API externes (Strava, Garmin) nécessitant de gérer les limites de requêtes et les tokens d'authentification (OAuth).
* **Contraintes temporelles :** Le projet doit représenter une charge de travail d'environ 450 heures et s'aligner sur les échéances du département TI de l'EPHEC.

## Contraintes législatives et de sécurité

* **Sécurisation :** Les mots de passe et les tokens d'API (Strava) des utilisateurs seront chiffrés dans la base de données pour empêcher toute fuite d'accès.
* **RGPD :** Le traitement des données d'activités sportives requiert un consentement explicite. Les données ne seront pas partagées.
* *Critère d’acceptation :* L'authentification OAuth Strava est fonctionnelle et sécurisée.

## Organisation du travail

**Méthodologie**
Le projet suivra une méthodologie Agile avec un développement itératif. Un outil de versioning (Git/GitHub) sera utilisé dès la création du projet pour documenter l'évolution du code, conformément aux attentes.

**Produit Minimum Viable (MVP)**

Le MVP de l'application intégrera :
* Une base de données relationnelle opérationnelle.
* Une interface web sécurisée.
* La liaison avec un compte Strava pour récupérer automatiquement les kilomètres des nouvelles activités et les équipements déjà créé via Strava.
* *Critère d’acceptation :* Le MVP sera validé si un utilisateur lie son compte, réalise une sortie sur Strava, et voit la jauge d'usure de sa chaîne augmenter automatiquement dans l'application.