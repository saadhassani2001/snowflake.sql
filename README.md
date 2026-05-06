# ❄️ Snowflake Final Lab Project (L3 Data Engineering)

## 📌 Description du projet

Ce projet est un **laboratoire complet de Data Engineering sur Snowflake**.  
Il simule un environnement réel de retail avec :
- magasins au Maroc
- produits
- commandes générées automatiquement
- données marketing et logistique
- indicateurs de performance (KPI)

L’objectif est de pratiquer :
- la création de data warehouse
- la génération de données simulées
- l’utilisation de JSON dans SQL
- l’analyse de données (BI / KPI)

---

## 🏗️ Architecture du projet

Le projet contient les tables suivantes :

### 🏬 STORES
Informations sur les magasins :
- ville
- région
- date d’ouverture

### 📦 PRODUCTS
Catalogue des produits :
- catégorie
- prix de revient
- prix de vente

### 🧾 ORDERS_RAW
Table principale des ventes :
- commandes générées automatiquement
- quantité
- prix unitaire
- discount
- canal de vente (WEB / STORE / PARTNER)
- metadata JSON (campagne, device, paiement, livraison)

### 🎯 KPI_TARGETS
Objectifs business :
- chiffre d’affaires cible
- marge cible
- par région et par mois

---

## ⚙️ Technologies utilisées

- Snowflake SQL
- Data Warehouse
- SQL avancé
- JSON (VARIANT / OBJECT_CONSTRUCT)
- Data Generation (GENERATOR, RANDOM)

---

## 📊 Fonctionnalités du projet

✔ Création d’un Data Warehouse Snowflake  
✔ Génération de 1200 commandes simulées  
✔ Intégration de données JSON (metadata marketing)  
✔ Modélisation de données retail  
✔ Simulation KPI business par région  
✔ Analyse prête pour BI (Power BI / Tableau)

---

## 🧠 Concepts appris

- Data Warehousing
- ETL simplifié
- Data Modeling (star-like structure)
- SQL avancé Snowflake
- Handling JSON in SQL
- Business KPI tracking

---

## 🚀 Comment exécuter le projet

1. Créer un warehouse Snowflake :
```sql
CREATE WAREHOUSE WH_L3_FINAL;
