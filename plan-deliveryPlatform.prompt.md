## Plan: Plateforme de Livraison B2B pour E-commerce au Sénégal

Création d'une plateforme SaaS connectant les boutiques e-commerce aux sociétés de livraison à Dakar. Modèle type "Sendcloud" adapté au marché africain : les boutiquiers intègrent l'API pour proposer la livraison au checkout, la plateforme dispatch les courses aux sociétés de livraison (avec ou sans API). Monétisation par marge sur les tarifs. MVP prévu avec une équipe de 5 personnes en temps partiel.

---

## Synthèse du Projet

| Élément | Décision |
|---------|----------|
| **Cible principale** | Boutiquiers e-commerce à Dakar |
| **Proposition de valeur** | "La livraison sans effort" - Première solution sans gestion logistique |
| **Modèle économique** | Marge sur les prix des sociétés de livraison (évolutif) |
| **Zone MVP** | Dakar uniquement, tarification par quartier |
| **Devise** | FCFA, paiement Mobile Money (Wave, Orange Money) |
| **Stack technique** | Java/Spring + Go (backend), Vue.js (frontend), React Native (mobile) |
| **Infrastructure** | VPS pour démarrer, migration AWS ultérieure |
| **Équipe** | 5 personnes (2 backend, 2 frontend/1 mobile, 1 UI/UX), 20h/semaine |
| **Date MVP** | 1er juin 2025 |

---

## Utilisateurs et Rôles

### Boutiquiers (Clients Payants)
- E-commerçants avec plateforme de commande en ligne
- Toutes tailles (du petit vendeur au gros e-commerce)
- Intégration via API key dans leur checkout
- Fonctionnalités : configuration livraison, création course (auto/manuelle), suivi, facturation mensuelle

### Sociétés de Livraison (Partenaires)
- **Avec API** : Intégration directe (ex: Yango si disponible), tarifs temps réel
- **Sans API** : Dashboard web + App mobile + alertes, mise à jour manuelle des statuts
- Gèrent leur propre flotte en interne (MVP)
- Tous moyens de transport (moto, vélo, voiture)

### Clients Finaux (Indirects)
- N'interagissent pas directement avec la plateforme
- Reçoivent un lien de tracking + email de suivi
- Passent commande sur le site du boutiquier

---

## Fonctionnalités MVP

### Dashboard Boutiquier
1. Inscription / Connexion / Gestion du compte
2. Génération et gestion des API keys
3. Configuration des services de livraison activés
4. Création de course (manuelle ou via API, auto ou différée)
5. Suivi des livraisons en cours
6. Historique des livraisons
7. Consultation des factures (facturation mensuelle)
8. Notation des sociétés de livraison

### Dashboard Société de Livraison
1. Inscription / Validation du compte
2. Configuration des tarifs et zones de livraison (par quartier)
3. Réception des demandes de course (alerte temps réel)
4. Acceptation/Refus des courses (intervalle de temps limité)
5. Mise à jour manuelle du statut de livraison
6. Historique et statistiques

### Application Mobile (Société de Livraison)
- React Native (iOS + Android)
- Réception alertes push
- Acceptation/refus courses
- Mise à jour statuts en temps réel

### API Publique
1. Calcul des tarifs de livraison (checkout)
2. Création d'une course
3. Suivi du statut d'une course
4. Webhooks pour notifications (mise à jour statut)

### Intégrations E-commerce
- Plugin WooCommerce (prioritaire)
- API publique pour intégration custom

### Backoffice Admin
1. Validation des inscriptions (boutiquiers + sociétés)
2. Gestion des sociétés de livraison
3. Suivi des transactions / facturation
4. Tableau de bord et statistiques

---

## Architecture Technique

### Backend
- **Java/Spring** : API principale, logique métier, gestion utilisateurs
- **Go** : Services hautes performances (calcul tarifs, webhooks, intégrations)

### Frontend
- **Vue.js** : Dashboard boutiquier, dashboard société de livraison, backoffice admin

### Mobile
- **React Native** : App société de livraison (iOS + Android)

### Infrastructure
- **MVP** : VPS (OVH, Hetzner ou local)
- **Scale** : Migration AWS

### Base de données
- PostgreSQL (recommandé)

### Notifications
- SMS pour alertes boutiquiers
- Push notifications pour app mobile
- Email pour tracking client final
- Webhooks pour intégrations

---

## Modèle Économique

### Phase 1 - Croissance (MVP)
- **Boutiquiers** : Gratuit à l'inscription, marge sur chaque livraison
- **Sociétés de livraison** : Adhésion gratuite
- **Monétisation** : Marge sur les tarifs réels des sociétés de livraison

### Phase 2 - Maturité (Future)
- Abonnements boutiquiers (forfaits selon volume)
- Référencement payant pour sociétés de livraison
- Assignation prioritaire de courses (premium)
- Négociation/imposition des grilles tarifaires

### Flux de Paiement
```
Boutiquier ──→ Plateforme ──→ Société de Livraison
         (solde prépayé)  (solde à retirer)
```

- **Boutiquier** : Dispose d'un solde qu'il recharge et règle à tout moment via Mobile Money
- **Plateforme** : Prélève sa marge sur chaque course, frais de transaction inclus dans la marge
- **Société de livraison** : Dispose d'un solde qu'elle peut retirer à tout moment via Mobile Money

### Système de Solde
- **Boutiquier** : Solde débiteur (doit de l'argent à la plateforme), paie quand il veut
- **Société de livraison** : Solde créditeur (la plateforme lui doit), retire quand elle veut
- **Frais de transaction** : Prélevés sur la marge de la plateforme (pas sur l'utilisateur)


### Moyens de Paiement
- Wave
- Orange Money

---

## Zones et Tarification

### Couverture MVP
- Dakar uniquement
- Tarification par quartier (standard local)
- Liste des quartiers à définir

### Critères de Tarification
- Zone de départ / arrivée (quartier)
- Distance
- Poids du colis
- Type de véhicule (moto, vélo, voiture)
- Type de livraison (express, same-day, J+1)

### Gestion des Tarifs
- Chaque société définit sa grille (MVP)
- Négociation possible
- Marge ajoutée par la plateforme

---

## Équipe et Organisation

### Composition
| Rôle | Nombre | Temps |
|------|--------|-------|
| Chef de projet / Dev Backend | 1 | 20h/sem |
| Développeur Backend | 1 | 20h/sem |
| Développeur Frontend Vue.js | 1 | 20h/sem |
| Développeur Frontend + Mobile | 1 | 20h/sem |
| Designer UI/UX | 1 | 20h/sem |

### Planning MVP
- **Date cible** : 1er juin 2025
- **Durée** : ~5,5 mois
- **Capacité** : ~550h/personne, ~2750h total

### Rémunération
- Répartition equity à définir
- Parts de la société pour les développeurs

---

## Identité de Marque (À Définir)

### Nom
- **Critères** : Professionnel, africain, neutre, scalable (expansion future)
- **Pistes** : À brainstormer

### Positionnement
- **Message clé** : "La livraison sans effort"
- **Différenciation** : Première solution sans gestion logistique à Dakar

### Identité Visuelle
- Style : Coloré, africain, moderne
- Couleurs : À définir
- Logo : À créer

---

## Prochaines Étapes

### 1. Finalisation Identité
- [ ] Brainstorming et choix du nom
- [ ] Création logo et charte graphique
- [ ] Achat domaine

### 2. Documentation
- [ ] Cahier des charges fonctionnel détaillé
- [ ] User stories et wireframes
- [ ] Spécifications techniques
- [ ] Modèle de données

### 3. Architecture
- [ ] Schéma d'architecture détaillé
- [ ] Choix base de données
- [ ] Structure des microservices
- [ ] Setup environnement de développement

### 4. Planification
- [ ] Découpage en sprints (2 semaines)
- [ ] Backlog produit priorisé
- [ ] Attribution des tâches

### 5. Partenariats
- [ ] Contact Yango pour API
- [ ] Identification sociétés de livraison locales (3-5)
- [ ] Recherche boutiquiers beta-testeurs (2-3)

### 6. Légal et Équipe
- [ ] Répartition equity entre les 5 membres
- [ ] Structure juridique (si nécessaire)

---

## Risques Identifiés

| Risque | Impact | Mitigation |
|--------|--------|------------|
| API Yango non disponible à Dakar | Moyen | Focus sur sociétés sans API d'abord |
| Équipe temps partiel (20h/sem) | Élevé | Priorisation stricte, MVP minimal |
| Impayés facturation mensuelle | Moyen | Suivi rigoureux, passage portefeuille |
| Adoption sociétés de livraison | Élevé | Onboarding simplifié, valeur claire |
| Concurrence future | Moyen | First-mover advantage, partenariats |

---

## Questions Ouvertes

1. **Nom de la plateforme** - À définir lors d'un brainstorming dédié
2. **Répartition equity** - À documenter séparément
3. **Liste des quartiers Dakar** - À fournir pour la tarification
4. **Sociétés de livraison cibles** - À lister pour les premiers partenariats

