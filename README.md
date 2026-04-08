🚆 Projet Base de Données Oracle – Gestion d’un Réseau Ferroviaire
📌 Description

Ce projet consiste à concevoir et implémenter une base de données Oracle permettant de gérer un réseau ferroviaire complet.

La base de données centralise les informations concernant :

les lignes ferroviaires
les trains
les wagons
les stations
les dépôts
les employés
les horaires
les maintenances

L’objectif est de gérer efficacement les informations logistiques, techniques et humaines du réseau.

🎯 Objectifs du projet

La base de données permet de :

gérer les informations du réseau ferroviaire
assurer la cohérence des données
suivre l’état des lignes et des stations
gérer les trains et leurs wagons
suivre les affectations du personnel
enregistrer les maintenances
fournir des requêtes statistiques sur le réseau

Exemples d’informations obtenues :

nombre de trains par dépôt
vitesse moyenne des trains
trains nécessitant une maintenance
capacité totale des trains
distance totale d’une ligne
🏗️ Modèle de données

Le modèle repose sur plusieurs entités principales :

Entité	Description
Ligne	représente une ligne ferroviaire
Train	train circulant sur une ligne
Wagon	wagon attaché à un train
Station	station ferroviaire
Dépôt	lieu de stockage et maintenance
Employé	personnel du réseau
Tronçon	portion de ligne entre deux stations
Horaire	horaire de passage d’un train
Affectation	affectation d’un employé à un train
Maintenance	opérations de maintenance sur un train

Le diagramme Entité / Association du projet décrit les relations entre ces entités (page 5 du document).

🗄️ Tables principales

La base contient notamment les tables suivantes :

Depot
Station
Ligne
Train
Wagon
Employe
Troncon
Horaire
Affectation
Maintenance

Chaque table possède :

une clé primaire
des clés étrangères
des contraintes d’intégrité

Exemple :

CREATE TABLE Train (
ID_Train NUMBER PRIMARY KEY,
Vitesse NUMBER CHECK (Vitesse >= 0) NOT NULL,
Climatisation NUMBER CHECK (Climatisation IN (1,0)) NOT NULL,
Etat VARCHAR2(30),
ID_Ligne NUMBER REFERENCES Ligne(ID_Ligne),
ID_Depot NUMBER REFERENCES Depot(ID_Depot)
);
🔒 Contraintes d’intégrité

Plusieurs contraintes assurent la cohérence de la base.

Exemples

✔ Un wagon doit avoir au moins une place

✔ Un train ne peut pas circuler s’il est en maintenance

✔ Un train ne peut pas avoir plus de 3 wagons

✔ Un dépôt ne peut contenir que :

10 trains maximum
25 employés maximum

✔ Un employé ne peut pas être affecté à deux trains en même temps

✔ L’heure d’arrivée doit être supérieure à l’heure de départ

Ces règles sont implémentées via des TRIGGERS Oracle.

👥 Gestion des rôles utilisateurs

La base de données définit plusieurs types d’utilisateurs :

Rôle	Description
Administrateur	accès complet à la base
Chef de dépôt	gestion trains, wagons, maintenance
Chef de ligne	gestion lignes, stations, horaires
Technicien	accès aux maintenances
Conducteur / Contrôleur	consultation affectations et horaires

Chaque rôle possède des droits spécifiques via GRANT.

👁️ Vues SQL

Plusieurs vues facilitent l’accès aux données importantes.

Exemples :
VUE_LIGNES_ACTIVES

Affiche les lignes actuellement en service.

VUE_TRAINS_DEPOT

Affiche les trains et leur dépôt associé.

VUE_MAINTENANCE_RECENTE

Liste les maintenances réalisées durant le dernier mois.

VUE_AFFECTATION

Permet de voir les employés affectés à chaque train.

VUE_HORAIRES_LIGNE

Affiche les horaires par ligne et par station.

📊 Exemples de requêtes

Le projet inclut plusieurs requêtes analytiques.

Nombre de trains par dépôt
SELECT d.ID_Depot, d.Nom,
COUNT(t.ID_Train) AS nb_trains,
AVG(t.Vitesse) AS vitesse_moyenne
FROM Depot d
LEFT JOIN Train t ON d.ID_Depot = t.ID_Depot
GROUP BY d.ID_Depot, d.Nom;
Trains sans maintenance depuis 6 mois
SELECT t.ID_Train
FROM Train t
WHERE NOT EXISTS (
SELECT 1
FROM Maintenance m
WHERE m.ID_Train = t.ID_Train
AND m.Date_Maint >= ADD_MONTHS(SYSDATE, -6)
);
📂 Jeu de données

Chaque table contient au minimum 30 tuples afin de tester les requêtes complexes.

Les données sont importées via :

INSERT SQL
SQL*Loader
fichiers CSV

Le jeu de données complet est disponible ici :

👉 https://github.com/Hugoat22/Donn-e-pour-projet-oracle

👨‍💻 Auteurs

Projet réalisé par :

Samy Achaibou
Alex Costa
Hugo Atlan
