# 🏢 Projet Base de Données – Agence Immobilière

## 📌 Description

Projet académique réalisé dans le cadre d’un module de Base de Données à l’Université de Poitiers.

L’objectif était de concevoir et implémenter une base de données relationnelle complète permettant de gérer l’activité d’une agence immobilière : gestion des biens, propriétaires, locataires, baux, paiements de loyers, factures et interventions.

Le projet comprend :
- Modélisation conceptuelle (Schéma Entité-Association)
- Schéma relationnel
- Définition des contraintes d’intégrité
- Implémentation sous LibreOffice Base
- Création de requêtes paramétrées
- Conception de formulaires utilisateurs

---

## 🏗 Modélisation

### 🎯 Objectif métier

Permettre à une agence immobilière de :

- Administrer les biens confiés par des propriétaires  
- Gérer les mandats (simple ou gestion)  
- Établir et suivre les baux  
- Suivre les paiements de loyers  
- Gérer les factures liées aux interventions  

---

### 📊 Entités principales

- AGENCE
- PERSONNEL
- PROPRIETAIRE
- LOCATAIRE
- BIEN
- BAIL
- PAIEMENT_LOYER
- FACTURE
- ENTREPRISE
- INTERVENTION

Le schéma complet est disponible dans le fichier :  
`SEA_PROJET_BDD.pdf`

---

### 🔗 Associations principales

- MANDATE : relie Agence, Propriétaire et Bien  
- POSSEDE : relie un propriétaire à ses biens  
- EST_LOUE : relie un bien à un bail  
- REGLE : relie un bail aux paiements  
- FACTURE_POUR : relie une facture à l’agence ou au propriétaire  
- LIE_A : relie une facture à une intervention  
- INTERVIENT : relie une entreprise aux interventions  

---

## ⚙️ Choix de modélisation

Plusieurs ajustements ont été réalisés afin d’assurer la cohérence du modèle :

- Ajout de l’association FACTURE_POUR pour relier correctement les factures
- Gestion de la quittance via l’attribut `Quittance_Num` dans PAIEMENT_LOYER
- Distinction entre mandat simple et mandat de gestion via l’attribut `Type_mandat`
- Rattachement explicite d’un bien à une agence (`ID_Agence` dans BIEN)

---

## 🔐 Contraintes d’intégrité

Le modèle respecte :

- Intégrité d’entité (clé primaire dans chaque table)
- Intégrité référentielle (clés étrangères)
- Contraintes de domaine (ex : ENUM pour Type_mandat)
- Contraintes de cardinalité (ex : un bail peut avoir plusieurs paiements)

---

## 💻 Implémentation

L’implémentation a été réalisée sous LibreOffice Base :

### ✔ Création des tables
- Définition des types de données
- Clés primaires et étrangères
- Nullabilité contrôlée

### ✔ Mise en place des relations
Configuration graphique des cardinalités dans l’outil Relations.

### ✔ Requêtes paramétrées
Création de requêtes permettant :
- Recherche dynamique
- Consultation des paiements
- Consultation des factures

### ✔ Formulaires
Développement de formulaires pour :
- Saisie des données
- Consultation rapide
- Exécution de requêtes

---

## 🧪 Tests

Une phase de test a été réalisée afin de :
- Vérifier la cohérence des relations
- Tester les requêtes
- Valider les formulaires

---

## 🤝 Collaboration

Projet réalisé en binôme  
Université de Poitiers – 2025  

Co-auteur : **[Yahya MEJRI – sans compte GitHub]**

---

## 🧠 Compétences développées

- Modélisation relationnelle
- Conception de schéma entité-association
- Gestion des contraintes d’intégrité
- Implémentation sous SGBD
- Analyse des règles métier
- Résolution d’incohérences de modélisation

---

## 📁 Structure du repository

- `SEA_PROJET_BDD.pdf` — Schéma Entité-Association (SEA)
- `Rapport_Partie_1.odt` — Rapport : modélisation + contraintes
- `Rapport_Partie_2.odt` — Rapport : implémentation LibreOffice Base
- `Dictionnaire_BDD_AgenceImmobliere.ods` — Dictionnaire de données
- `Implémentation_sous_libre_office_base.odb` — Fichier LibreOffice Base (BDD)

---

## 🛠 Évolutions techniques envisageables

- Migration vers MySQL ou PostgreSQL
- Création d’une interface web (PHP ou Python)

---
