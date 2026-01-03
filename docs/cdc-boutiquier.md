# Cahier des Charges Fonctionnel - Module Boutiquier

## 1. Introduction

### 1.1 Contexte
Ce document décrit les spécifications fonctionnelles du module Boutiquier de la plateforme de livraison B2B. Ce module permet aux e-commerçants de Dakar d'intégrer des services de livraison dans leur boutique en ligne sans gérer la logistique.

### 1.2 Objectifs
- Permettre aux boutiquiers de s'inscrire et configurer leur compte
- Fournir une API pour l'intégration au checkout des boutiques e-commerce
- Gérer la création et le suivi des courses de livraison
- Offrir un tableau de bord complet pour la gestion quotidienne

### 1.3 Utilisateurs Cibles
- E-commerçants avec site de vente en ligne (WooCommerce, custom, etc.)
- Vendeurs sur réseaux sociaux avec système de commande
- Toutes tailles de commerce (du petit vendeur au gros e-commerce)

---

## 2. Fonctionnalités Détaillées

### 2.1 Inscription et Authentification

#### 2.1.1 Inscription Boutiquier
**Description** : Permettre à un nouveau boutiquier de créer un compte sur la plateforme.

**Données requises** :

| Champ | Type | Obligatoire | Validation |
|-------|------|-------------|------------|
| Nom de la boutique | Texte | Oui | Min 2 caractères |
| Email professionnel | Email | Oui | Format email valide, unique |
| Mot de passe | Password | Oui | Min 8 caractères, 1 majuscule, 1 chiffre |
| Téléphone | Texte | Oui | Format sénégalais (+221) |
| NINEA | Texte | Non | Format NINEA valide |
| Adresse de la boutique | Texte | Oui | - |
| Quartier | Select | Oui | Liste des quartiers de Dakar |
| Type de produits | Multi-select | Oui | Liste prédéfinie |
| Site web / URL boutique | URL | Non | Format URL valide |

**Règles métier** :
- L'email doit être unique dans le système
- Un email de confirmation est envoyé après inscription
- Le compte est actif immédiatement après confirmation email

**Critères d'acceptation** :
- [ ] Le formulaire affiche les erreurs de validation en temps réel
- [ ] Un email de confirmation est envoyé dans les 2 minutes
- [ ] Le boutiquier peut se connecter après confirmation

#### 2.1.2 Connexion
**Description** : Authentification du boutiquier.

**Fonctionnalités** :
- Connexion par email + mot de passe
- Option "Se souvenir de moi" (session 30 jours)
- Lien "Mot de passe oublié"

**Règles métier** :
- Blocage après 5 tentatives échouées (15 minutes)
- Session expirée après 24h d'inactivité (ou 30 jours si "Se souvenir")

#### 2.1.3 Réinitialisation Mot de Passe
**Description** : Permettre au boutiquier de récupérer l'accès à son compte.

**Flux** :
1. Boutiquier saisit son email
2. Email avec lien de réinitialisation envoyé (valide 1h)
3. Boutiquier définit un nouveau mot de passe

---

### 2.2 Gestion du Profil et Compte

#### 2.2.1 Profil Boutique
**Description** : Gérer les informations de la boutique.

**Données modifiables** :
- Nom de la boutique
- Logo (upload image)
- Adresse principale (point de collecte par défaut)
- Téléphone
- Informations légales (NINEA)
- Type de produits vendus

**Critères d'acceptation** :
- [ ] Les modifications sont sauvegardées en temps réel
- [ ] Le logo accepte les formats JPG, PNG (max 2MB)
- [ ] L'historique des modifications est conservé

#### 2.2.2 Adresses de Collecte
**Description** : Gérer plusieurs points de collecte pour les colis.

**Fonctionnalités** :
- Ajouter une adresse de collecte
- Définir une adresse par défaut
- Modifier / Supprimer une adresse
- Associer un contact (nom + téléphone) par adresse

**Données par adresse** :

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Libellé | Texte | Oui |
| Adresse complète | Texte | Oui |
| Quartier | Select | Oui |
| Nom du contact | Texte | Oui |
| Téléphone contact | Texte | Oui |
| Instructions | Textarea | Non |
| Par défaut | Boolean | Non |

---

### 2.3 Gestion des API Keys

#### 2.3.1 Génération d'API Key
**Description** : Permettre au boutiquier de générer des clés API pour intégrer la plateforme.

**Fonctionnalités** :
- Générer une nouvelle API key
- Nommer l'API key (ex: "Production", "Test", "WooCommerce")
- Définir les permissions (lecture seule, lecture/écriture)
- Afficher la clé une seule fois à la création

**Règles métier** :
- Maximum 5 API keys actives par compte
- La clé secrète n'est affichée qu'une fois (copier à la création)
- Chaque clé a un préfixe identifiable (ex: `pk_live_`, `pk_test_`)

#### 2.3.2 Gestion des API Keys
**Description** : Administrer les clés API existantes.

**Fonctionnalités** :
- Lister les API keys (nom, date création, dernière utilisation)
- Désactiver temporairement une clé
- Supprimer définitivement une clé
- Régénérer une clé (nouvelle clé, même permissions)

**Critères d'acceptation** :
- [ ] La suppression demande une confirmation
- [ ] L'historique d'utilisation est visible (dernières 100 requêtes)
- [ ] Une alerte est envoyée si une clé n'est pas utilisée depuis 30 jours

---

### 2.4 Configuration des Services de Livraison

#### 2.4.1 Catalogue des Services
**Description** : Afficher tous les services de livraison disponibles sur la plateforme.

**Informations affichées par service** :
- Nom de la société de livraison
- Logo
- Types de véhicules proposés (moto, vélo, voiture)
- Types de livraison (express, same-day, J+1)
- Zones couvertes (quartiers)
- Note moyenne (étoiles)
- Nombre d'avis

**Filtres disponibles** :
- Par type de véhicule
- Par type de livraison
- Par quartier couvert
- Par note minimum

#### 2.4.2 Activation des Services
**Description** : Choisir les services de livraison à proposer aux clients.

**Fonctionnalités** :
- Activer / Désactiver un service de livraison
- Définir des préférences par service :
  - Priorité d'affichage (ordre)
  - Marge additionnelle (optionnel)
  - Restrictions (poids max, quartiers exclus)

**Règles métier** :
- Au moins un service doit être activé pour utiliser l'API
- Les services désactivés ne sont plus proposés au checkout

#### 2.4.3 Règles de Sélection Automatique
**Description** : Configurer la logique de sélection du service de livraison.

**Options** :
- **Manuel** : Le client choisit parmi les options au checkout
- **Moins cher** : Sélection automatique du tarif le plus bas
- **Plus rapide** : Sélection automatique du délai le plus court
- **Préféré** : Toujours utiliser un service spécifique

---

### 2.5 Création de Course

#### 2.5.1 Création Manuelle (Dashboard)
**Description** : Permettre au boutiquier de créer une course depuis le dashboard.

**Étapes du formulaire** :

**Étape 1 - Informations Colis**

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Référence commande | Texte | Non |
| Description produits | Textarea | Oui |
| Poids estimé (kg) | Number | Oui |
| Dimensions (L x l x h) | Numbers | Non |
| Valeur déclarée (FCFA) | Number | Non |
| Instructions spéciales | Textarea | Non |

**Étape 2 - Point de Collecte**

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Adresse de collecte | Select (adresses enregistrées) ou saisie | Oui |
| Quartier collecte | Select | Oui |
| Contact collecte | Texte | Oui |
| Téléphone collecte | Texte | Oui |
| Créneau de collecte | DateTime | Oui |

**Étape 3 - Point de Livraison**

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Nom du destinataire | Texte | Oui |
| Téléphone destinataire | Texte | Oui |
| Adresse de livraison | Texte | Oui |
| Quartier livraison | Select | Oui |
| Instructions livraison | Textarea | Non |

**Étape 4 - Choix du Service**
- Affichage des services disponibles avec :
  - Nom du service
  - Type de véhicule
  - Tarif calculé (avec marge)
  - Délai estimé
- Sélection du service souhaité

**Étape 5 - Confirmation**
- Récapitulatif complet
- Montant total
- Bouton "Confirmer la course"

#### 2.5.2 Création via API
**Description** : Créer une course programmatiquement depuis la boutique e-commerce.

**Endpoint** : `POST /api/v1/deliveries`

**Payload** :
```json
{
  "reference": "CMD-12345",
  "pickup": {
    "address_id": "addr_xxx",
    "scheduled_at": "2025-01-15T10:00:00Z"
  },
  "delivery": {
    "recipient_name": "Moussa Diop",
    "recipient_phone": "+221771234567",
    "address": "123 Rue Félix Faure",
    "district": "plateau",
    "instructions": "Appeler à l'arrivée"
  },
  "package": {
    "description": "2x T-shirts, 1x Pantalon",
    "weight_kg": 0.5,
    "declared_value": 25000
  },
  "service_id": "svc_xxx",
  "auto_create": false
}
```

**Paramètre `auto_create`** :
- `true` : La course est créée immédiatement
- `false` : La course est en attente de validation manuelle

#### 2.5.3 Mode de Création Automatique
**Description** : Configuration du comportement de création des courses.

**Options** :

| Mode | Description |
|------|-------------|
| Immédiat | Course créée dès réception de la demande API |
| Différé | Course créée X minutes après la demande |
| Manuel | Course en attente, validation requise sur le dashboard |

**Configuration** :
- Mode par défaut
- Délai pour le mode différé (15min, 30min, 1h, 2h)
- Horaires de création automatique (ex: 9h-18h seulement)

---

### 2.6 Suivi des Livraisons

#### 2.6.1 Liste des Courses
**Description** : Afficher toutes les courses du boutiquier.

**Colonnes affichées** :
- Référence (interne + commande)
- Date de création
- Destinataire (nom + téléphone)
- Quartier livraison
- Service de livraison
- Statut
- Montant
- Actions

**Filtres** :
- Par statut
- Par période (aujourd'hui, 7 jours, 30 jours, personnalisé)
- Par service de livraison
- Par quartier
- Recherche texte (référence, nom, téléphone)

**Statuts possibles** :

| Statut | Description | Couleur |
|--------|-------------|---------|
| `pending` | En attente de validation | Gris |
| `confirmed` | Confirmée, en attente d'assignation | Bleu |
| `assigned` | Assignée à un livreur | Bleu foncé |
| `picked_up` | Colis récupéré | Orange |
| `in_transit` | En cours de livraison | Orange |
| `delivered` | Livrée | Vert |
| `failed` | Échec de livraison | Rouge |
| `cancelled` | Annulée | Gris foncé |

#### 2.6.2 Détail d'une Course
**Description** : Afficher toutes les informations d'une course.

**Sections** :
1. **Informations générales** : Références, dates, statut
2. **Colis** : Description, poids, dimensions, valeur
3. **Collecte** : Adresse, contact, créneau
4. **Livraison** : Destinataire, adresse, instructions
5. **Service** : Société, véhicule, tarif
6. **Historique** : Timeline des événements (création, assignation, collecte, livraison)
7. **Actions** : Annuler, contacter le support

#### 2.6.3 Lien de Tracking Client
**Description** : Fournir un lien de suivi pour le client final avec géolocalisation temps réel.

**Format du lien** : `https://[domaine]/track/{tracking_code}`

**Page de tracking (publique)** :

| Élément | Description |
|---------|-------------|
| Statut actuel | Étape de la livraison (confirmé, en route, livré...) |
| Timeline | Historique simplifié des étapes |
| Carte temps réel | Position du livreur sur une carte (si en cours) |
| ETA | Estimation d'arrivée calculée |
| Livreur | Prénom uniquement (pas de nom complet) |

**Géolocalisation temps réel** :
- Affichage de la position du livreur sur une carte
- Mise à jour automatique toutes les **30 secondes**
- Disponible uniquement pendant les statuts `picked_up` et `in_transit`
- Calcul de l'ETA basé sur la position et la destination

**Informations masquées** (confidentialité) :
- Nom complet du livreur
- Numéro de téléphone du livreur
- Informations sur le boutiquier
- Tarifs et montants

**Actions client** :
- Contacter le support (formulaire)
- Signaler un problème

**Accès au tracking** :
- **Boutiquier** : Via le dashboard (bouton "Suivre" sur chaque course)
- **Client final** : Via le lien reçu par SMS/email

---

### 2.7 Historique et Statistiques

#### 2.7.1 Historique des Livraisons
**Description** : Consulter l'historique complet des courses passées.

**Fonctionnalités** :
- Liste paginée avec filtres avancés
- Export CSV / Excel
- Détail de chaque course

#### 2.7.2 Tableau de Bord Statistiques
**Description** : Vue d'ensemble de l'activité.

**Indicateurs affichés** :
- Nombre de courses (jour, semaine, mois)
- Taux de livraison réussie
- Délai moyen de livraison
- Montant total dépensé
- Répartition par service de livraison
- Répartition par quartier
- Évolution sur les 30 derniers jours (graphique)

---

### 2.8 Solde et Paiements

> **Modèle de paiement** : Le boutiquier dispose d'un **solde** sur la plateforme qui se cumule à chaque course. Il peut régler son solde **à tout moment** via Mobile Money (Wave, Orange Money). Pas de facture mensuelle obligatoire.

#### 2.8.1 Consultation du Solde
**Description** : Voir le solde actuel et l'historique.

**Affichage** :
```
┌─────────────────────────────────────────────────────────┐
│  VOTRE SOLDE                                            │
│  ═══════════════════════════════════════════════════    │
│                                                         │
│          15 750 FCFA                                    │
│          à régler                                       │
│                                                         │
│  [ 💳 Payer maintenant ]                                │
│                                                         │
│  ─────────────────────────────────────────────────────  │
│  Dernières courses :                                    │
│  • Aujourd'hui - #DEL-123 - 2 500 FCFA                  │
│  • Aujourd'hui - #DEL-122 - 1 800 FCFA                  │
│  • Hier - #DEL-121 - 3 200 FCFA                         │
│  [Voir tout l'historique]                               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Informations affichées** :
- Solde actuel (montant dû à la plateforme)
- Dernières courses avec montants
- Historique des paiements effectués

#### 2.8.2 Historique des Transactions
**Description** : Voir toutes les transactions (courses et paiements).

**Types de transactions** :

| Type | Description | Impact solde |
|------|-------------|--------------|
| Course | Livraison effectuée | + montant |
| Paiement | Règlement via Mobile Money | - montant |
| Avoir | Crédit accordé (remboursement, geste commercial) | - montant |

**Filtres** :
- Par période
- Par type de transaction
- Export CSV

#### 2.8.3 Paiement du Solde
**Description** : Régler tout ou partie du solde à tout moment.

**Interface** :
```
┌─────────────────────────────────────────────────────────┐
│  PAYER MON SOLDE                                        │
│  ═══════════════════════════════════════════════════    │
│                                                         │
│  Solde actuel : 15 750 FCFA                             │
│                                                         │
│  Montant à payer :                                      │
│  ┌─────────────────────────────────────────────────┐    │
│  │  15 750                                 FCFA    │    │
│  └─────────────────────────────────────────────────┘    │
│  [ Tout payer ] [ 10 000 ] [ 5 000 ]                    │
│                                                         │
│  Mode de paiement :                                     │
│  ○ Wave                                                 │
│  ○ Orange Money                                         │
│                                                         │
│  [ Payer ]                                              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Fonctionnalités** :
- Paiement total ou partiel
- Montants prédéfinis (raccourcis)
- Choix du mode de paiement

**Moyens de paiement** :
- Wave
- Orange Money

**Flux de paiement** :
1. Saisie du montant à payer
2. Choix du moyen de paiement
3. Redirection vers Wave/Orange Money
4. Confirmation et retour sur la plateforme
5. Solde mis à jour instantanément

**Règles** :
- Montant minimum : 1 000 FCFA
- Pas de frais pour le boutiquier (frais absorbés par la plateforme)
- Reçu de paiement disponible (PDF)

#### 2.8.4 Alertes de Solde
**Description** : Notifications liées au solde.

| Seuil | Notification |
|-------|--------------|
| Solde > 50 000 FCFA | Rappel de paiement (dashboard) |
| Solde > 100 000 FCFA | Rappel de paiement (dashboard + email) |
| Solde > 150 000 FCFA | Alerte (dashboard + email + SMS) |
| Solde > 200 000 FCFA | Suspension des nouvelles courses |

**Note** : Les seuils sont configurables par l'admin.

---

### 2.9 Notation des Services

#### 2.9.1 Noter une Livraison
**Description** : Permettre au boutiquier d'évaluer un service après livraison.

**Critères de notation** :
- Note globale (1 à 5 étoiles)
- Ponctualité
- État du colis
- Communication

**Commentaire** : Texte libre optionnel

**Règles métier** :
- Notation possible uniquement après livraison (statut `delivered` ou `failed`)
- Une seule notation par course
- Modification possible pendant 7 jours

---

## 3. API Publique

### 3.1 Authentification
**Méthode** : API Key dans le header

```
Authorization: Bearer pk_live_xxxxxxxxxxxxx
```

### 3.2 Endpoints

#### 3.2.1 Calcul des Tarifs
**Endpoint** : `GET /api/v1/rates`

**Paramètres** :

| Param | Type | Description |
|-------|------|-------------|
| pickup_district | string | Quartier de collecte |
| delivery_district | string | Quartier de livraison |
| weight_kg | number | Poids en kg |
| vehicle_type | string | Type de véhicule (optionnel) |

**Réponse** :
```json
{
  "rates": [
    {
      "service_id": "svc_xxx",
      "service_name": "Express Moto",
      "provider": "Livreur Express",
      "vehicle_type": "moto",
      "price": 2500,
      "currency": "XOF",
      "estimated_duration": "45 min",
      "available": true
    }
  ]
}
```

#### 3.2.2 Création de Course
**Endpoint** : `POST /api/v1/deliveries`

*(Voir section 2.5.2)*

#### 3.2.3 Statut d'une Course
**Endpoint** : `GET /api/v1/deliveries/{delivery_id}`

**Réponse** :
```json
{
  "id": "del_xxx",
  "reference": "CMD-12345",
  "status": "in_transit",
  "tracking_url": "https://xxx/track/ABC123",
  "pickup": { ... },
  "delivery": { ... },
  "service": { ... },
  "timeline": [
    {
      "status": "confirmed",
      "timestamp": "2025-01-15T10:05:00Z"
    },
    {
      "status": "picked_up",
      "timestamp": "2025-01-15T10:30:00Z"
    }
  ]
}
```

#### 3.2.4 Annulation
**Endpoint** : `POST /api/v1/deliveries/{delivery_id}/cancel`

**Règles** :
- Annulation possible uniquement si statut `pending` ou `confirmed`
- Remboursement automatique si déjà facturé

### 3.3 Webhooks

**Configuration** : URL de webhook dans le dashboard

**Événements** :

| Événement | Description |
|-----------|-------------|
| `delivery.confirmed` | Course confirmée |
| `delivery.assigned` | Livreur assigné |
| `delivery.picked_up` | Colis récupéré |
| `delivery.in_transit` | En cours de livraison |
| `delivery.delivered` | Livraison effectuée |
| `delivery.failed` | Échec de livraison |
| `delivery.cancelled` | Course annulée |

**Payload webhook** :
```json
{
  "event": "delivery.delivered",
  "delivery_id": "del_xxx",
  "reference": "CMD-12345",
  "timestamp": "2025-01-15T11:30:00Z",
  "data": {
    "status": "delivered",
    "delivered_at": "2025-01-15T11:28:00Z",
    "proof_url": "https://xxx/proof/abc123.jpg"
  }
}
```

---

## 4. Plugin WooCommerce

### 4.1 Installation
- Téléchargement depuis le dashboard ou WordPress.org
- Activation dans WordPress
- Configuration avec API Key

### 4.2 Configuration
- Saisie de l'API Key
- Mapping des quartiers WooCommerce → plateforme
- Activation des services souhaités
- Mode de création (auto/manuel)

### 4.3 Fonctionnement
- Affichage des options de livraison au checkout
- Calcul automatique des tarifs
- Création de course à la validation de commande
- Synchronisation des statuts (webhook → WooCommerce)

---

## 5. Notifications

### 5.1 Notifications Boutiquier

| Événement | Email | SMS | Dashboard |
|-----------|-------|-----|-----------|
| Inscription confirmée | ✓ | | |
| Course créée | | | ✓ |
| Course confirmée | | | ✓ |
| Colis récupéré | | ✓ | ✓ |
| Livraison effectuée | | ✓ | ✓ |
| Échec de livraison | ✓ | ✓ | ✓ |
| Facture disponible | ✓ | | ✓ |
| Facture en retard | ✓ | ✓ | ✓ |

### 5.2 Notifications Client Final

| Événement | Email | SMS |
|-----------|-------|-----|
| Course confirmée + lien tracking | ✓ | ✓ |
| Colis en cours de livraison | | ✓ |
| Livraison effectuée | ✓ | |

---

## 6. Exigences Non Fonctionnelles

### 6.1 Performance
- Temps de réponse API < 500ms (95e percentile)
- Calcul des tarifs < 2 secondes
- Dashboard : chargement < 3 secondes

### 6.2 Disponibilité
- Uptime cible : 99.5%
- Maintenance planifiée : nuit (2h-5h)

### 6.3 Sécurité
- HTTPS obligatoire
- Hashage des mots de passe (bcrypt)
- API Keys chiffrées en base
- Rate limiting : 100 requêtes/minute par API Key

### 6.4 Compatibilité
- Navigateurs : Chrome, Firefox, Safari, Edge (2 dernières versions)
- Mobile : Responsive design

---

## 7. Annexes

### 7.1 Liste des Quartiers de Dakar (MVP)
*(À compléter avec la liste réelle)*

- Plateau
- Médina
- Almadies
- Ngor
- Ouakam
- Mermoz
- Sacré-Cœur
- Fann
- Point E
- Liberté 1-6
- Grand Dakar
- Parcelles Assainies
- Guédiawaye
- Pikine
- Rufisque
- ...

### 7.2 Types de Produits
- Mode et accessoires
- Électronique
- Alimentation
- Cosmétiques
- Maison et décoration
- Livres et papeterie
- Sport et loisirs
- Autres

### 7.3 Types de Véhicules
| Type | Poids max | Usage |
|------|-----------|-------|
| Vélo | 5 kg | Petits colis, centre-ville |
| Moto | 15 kg | Standard |
| Tricycle | 30 kg | Colis moyens, zones denses |
| Voiture | 50 kg | Colis volumineux |
| Camionnette | 200 kg | Gros volumes |

