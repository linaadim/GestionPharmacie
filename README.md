💊 Application Web — Gestion de Pharmacie

 📌 Description du projet

Ce projet est une application web réalisée avec **Spring Boot** et sécurisée avec **Spring Security**.  
Elle permet la gestion complète d’une pharmacie, incluant la commande et la facturation des médicaments, la gestion des comptes clients, fournisseurs et employés (personnel ou gérant), ainsi que le suivi des livraisons.

---

 🎯 Objectifs principaux

- Automatiser la gestion des commandes de médicaments pour les **clients** et les **fournisseurs**.  
- Générer et suivre les **factures** et **livraisons** associées aux commandes.  
- Gérer les rôles et droits d’accès avec **Spring Security** (client, fournisseur, employé, gérant).  
- Centraliser la gestion des stocks et du suivi des transactions.  
- Fournir une solution fiable, sécurisée et accessible via une interface web.


 👤 Rôles & fonctionnalités

 🔹 Client
- Créer un compte et s’authentifier.  
- Consulter le catalogue de médicaments.  
- Passer des commandes de médicaments.  
- Générer et consulter ses factures.  
- Suivre l’état des livraisons (en préparation, expédiée, livrée).  

 🔹 Fournisseur
- Créer un compte fournisseur et s’authentifier.  
- Consulter les demandes de médicaments de la pharmacie.  
- Gérer les commandes reçues (acceptation/refus).  
- Générer des factures de livraison.  
- Suivre les livraisons effectuées.  

 🔹 Employé
- Peut être **personnel** ou **gérant** (distinction par rôle Spring Security).  
- **Personnel** : 
  - Gérer les commandes clients (préparation, validation).  
  - Enregistrer les livraisons.  
  - Suivre le stock de médicaments.  
- **Gérant** : 
  - A toutes les permissions du personnel.  
  - Gérer les comptes utilisateurs (ajout, suppression, mise à jour).  
  - Consulter les statistiques (ventes, approvisionnements, stocks).  

---

 🛠️ Fonctionnalités principales

- **Authentification & autorisation** avec Spring Security (roles : CLIENT, FOURNISSEUR, EMPLOYE, GERANT).  
- **Gestion des utilisateurs** (CRUD complet).  
- **Gestion des médicaments** (ajout, modification, suppression, stock).  
- **Commandes** : création, validation, suivi.  
- **Facturation** : génération automatique après commande validée.  
- **Livraison** : suivi des étapes de livraison.  


