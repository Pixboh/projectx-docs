# 🚚 Plateforme de Livraison B2B - Dakar

> Plateforme SaaS connectant les boutiques e-commerce aux sociétés de livraison à Dakar, Sénégal.

[![Status](https://img.shields.io/badge/Status-En%20développement-yellow)]()
[![Stack](https://img.shields.io/badge/Backend-Java%20%7C%20Spring%20%7C%20Go-blue)]()
[![Frontend](https://img.shields.io/badge/Frontend-Vue.js-green)]()
[![Mobile](https://img.shields.io/badge/Mobile-React%20Native-purple)]()

---

## 📋 Description

Première solution de livraison "sans effort" pour les e-commerçants à Dakar. Inspirée du modèle **Sendcloud**, adaptée au marché africain.

**Proposition de valeur** : Les boutiquiers intègrent notre API dans leur checkout pour proposer la livraison à leurs clients. La plateforme dispatche automatiquement les courses aux sociétés de livraison partenaires.

---

## 🎯 Fonctionnalités Principales

### Pour les Boutiquiers (E-commerçants)
- 📦 Création de courses (manuelle ou via API)
- 🔑 Génération d'API keys pour intégration
- 📊 Dashboard de suivi des livraisons
- 💳 Système de solde avec paiement Mobile Money (Wave, Orange Money)
- ⭐ Notation des sociétés de livraison
- 🔌 Plugin WooCommerce disponible

### Pour les Sociétés de Livraison
- 📱 Dashboard web + Application mobile
- ⚡ Réception des courses en temps réel
- 📍 Gestion des tarifs par quartier
- 👥 Gestion de la flotte de livreurs
- 💰 Retrait des gains via Mobile Money

### Pour les Clients Finaux
- 🔗 Lien de tracking avec géolocalisation temps réel
- 📧 Notifications par SMS/Email

### Backoffice Admin
- ✅ Validation des inscriptions
- 📈 Statistiques et tableaux de bord
- ⚙️ Configuration système (quartiers, tarifs, etc.)
- 🎫 Gestion des litiges

---

## 🏗️ Architecture Technique

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │  Dashboard  │  │  Dashboard  │  │  Backoffice Admin   │  │
│  │  Boutiquier │  │   Société   │  │                     │  │
│  │   (Vue.js)  │  │   (Vue.js)  │  │      (Vue.js)       │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                        BACKEND                               │
│  ┌─────────────────────────┐  ┌───────────────────────────┐ │
│  │      Java / Spring      │  │           Go              │ │
│  │  • API principale       │  │  • Calcul tarifs          │ │
│  │  • Logique métier       │  │  • Webhooks               │ │
│  │  • Gestion utilisateurs │  │  • Intégrations externes  │ │
│  └─────────────────────────┘  └───────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                      MOBILE                                  │
│  ┌─────────────────────────────────────────────────────────┐│
│  │              React Native (iOS + Android)               ││
│  │         App unifiée Livreur & Dispatcher                ││
│  └─────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────┘
                              │
┌─────────────────────────────────────────────────────────────┐
│                    INFRASTRUCTURE                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ PostgreSQL  │  │    VPS      │  │  Mobile Money API   │  │
│  │             │  │ (MVP)→AWS   │  │  (Wave/Orange)      │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

---

## 📁 Structure du Projet

```
mmr-project/
├── README.md
├── plan-deliveryPlatform.prompt.md    # Plan général du projet
├── docs/
│   ├── cdc-boutiquier.md              # Cahier des charges - Module Boutiquier
│   ├── cdc-societe-livraison.md       # Cahier des charges - Module Société de Livraison
│   └── cdc-backoffice-admin.md        # Cahier des charges - Backoffice Admin
└── ...
```

---

## 💰 Modèle Économique

| Acteur | Modèle |
|--------|--------|
| **Boutiquiers** | Gratuit à l'inscription, marge sur chaque livraison |
| **Sociétés de livraison** | Adhésion gratuite |
| **Plateforme** | Marge sur les tarifs des sociétés de livraison |

### Flux de Paiement
```
Boutiquier ──→ Plateforme ──→ Société de Livraison
         (solde prépayé)  (solde à retirer)
```

- **Boutiquiers** : Solde débiteur, paient via Mobile Money quand ils veulent
- **Sociétés** : Solde créditeur, retirent via Mobile Money quand elles veulent
- **Moyens de paiement** : Wave, Orange Money

---

## 🗺️ Zone de Couverture (MVP)

- **Dakar uniquement**
- Tarification par quartier
- Support de tous types de véhicules (vélo, moto, voiture, camionnette)

---

## 🔌 API Publique

### Authentification
```
Authorization: Bearer pk_live_xxxxxxxxxxxxx
```

### Endpoints Principaux

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| `GET` | `/api/v1/rates` | Calcul des tarifs de livraison |
| `POST` | `/api/v1/deliveries` | Création d'une course |
| `GET` | `/api/v1/deliveries/{id}` | Statut d'une course |
| `POST` | `/api/v1/deliveries/{id}/cancel` | Annulation |

### Webhooks
- `delivery.confirmed` - Course confirmée
- `delivery.picked_up` - Colis récupéré
- `delivery.delivered` - Livraison effectuée
- `delivery.failed` - Échec de livraison

---

## 👥 Équipe

| Rôle | Effectif | Temps |
|------|----------|-------|
| Chef de projet / Dev Backend | 1 | 20h/sem |
| Développeur Backend | 1 | 20h/sem |
| Développeur Frontend Vue.js | 1 | 20h/sem |
| Développeur Frontend + Mobile | 1 | 20h/sem |
| Designer UI/UX | 1 | 20h/sem |

---

## 📅 Roadmap

- [x] Définition du plan projet
- [x] Rédaction des cahiers des charges
- [ ] Finalisation identité de marque (nom, logo)
- [ ] Setup environnement de développement
- [ ] Développement MVP
- [ ] Tests beta avec partenaires
- [ ] Lancement

---

## 📚 Documentation

| Document | Description |
|----------|-------------|
| [Plan Projet](./plan-deliveryPlatform.prompt.md) | Vision globale, décisions, architecture |
| [CDC Boutiquier](./docs/cdc-boutiquier.md) | Spécifications module e-commerçants |
| [CDC Société Livraison](./docs/cdc-societe-livraison.md) | Spécifications module livreurs |
| [CDC Backoffice](./docs/cdc-backoffice-admin.md) | Spécifications administration |

---

## 🛠️ Technologies

| Composant | Technologie |
|-----------|-------------|
| Backend API | Java 17+ / Spring Boot |
| Services haute performance | Go |
| Frontend Web | Vue.js 3 |
| Application Mobile | React Native |
| Base de données | PostgreSQL |
| Infrastructure MVP | VPS (OVH / Hetzner) |
| Infrastructure Scale | AWS |

---

## 📞 Contact

*Informations de contact à définir*

---

## 📄 Licence

*Licence à définir*

---

<p align="center">
  <i>Plateforme de livraison B2B pour le marché africain 🌍</i>
</p>

