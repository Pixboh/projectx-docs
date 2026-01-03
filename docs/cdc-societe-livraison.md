# Cahier des Charges Fonctionnel - Module Société de Livraison

## 1. Introduction

### 1.1 Contexte
Ce document décrit les spécifications fonctionnelles du module Société de Livraison de la plateforme. Ce module permet aux sociétés de livraison de recevoir et gérer les courses provenant des boutiquiers partenaires.

### 1.2 Objectifs
- Permettre aux sociétés de livraison de s'inscrire et configurer leur offre
- Recevoir les demandes de course en temps réel
- Gérer le cycle de vie des livraisons (acceptation → livraison)
- Fournir une application mobile pour les opérations terrain

### 1.3 Utilisateurs Cibles
- **Gestionnaires** : Responsables des sociétés de livraison (dashboard web)
- **Dispatcheurs** : Personnel assignant les courses aux livreurs
- **Livreurs** : Personnel terrain effectuant les livraisons (app mobile)

### 1.4 Types de Sociétés

| Type | Description | Intégration |
|------|-------------|-------------|
| Avec API | Société disposant d'une API existante (ex: Yango) | Connecteur automatique |
| Sans API | Société sans système informatique avancé | Dashboard + App mobile |

---

## 2. Dashboard Web - Fonctionnalités

### 2.1 Inscription et Validation

#### 2.1.1 Inscription Société
**Description** : Permettre à une société de livraison de s'inscrire sur la plateforme.

**Étape 1 - Informations Société**

| Champ | Type | Obligatoire | Validation |
|-------|------|-------------|------------|
| Nom de la société | Texte | Oui | Min 2 caractères |
| Email professionnel | Email | Oui | Format email valide, unique |
| Mot de passe | Password | Oui | Min 8 caractères, 1 majuscule, 1 chiffre |
| Téléphone principal | Texte | Oui | Format sénégalais (+221) |
| NINEA | Texte | Oui | Format NINEA valide |
| Registre de commerce | Texte | Non | - |
| Adresse siège | Texte | Oui | - |
| Quartier | Select | Oui | Liste des quartiers |

**Étape 2 - Informations Responsable**

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Nom complet | Texte | Oui |
| Fonction | Texte | Oui |
| Téléphone direct | Texte | Oui |
| Email direct | Email | Oui |

**Étape 3 - Flotte et Services**

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Types de véhicules | Multi-select | Oui |
| Nombre de véhicules par type | Numbers | Oui |
| Zones couvertes (quartiers) | Multi-select | Oui |
| Types de livraison proposés | Multi-select | Oui |
| Horaires d'opération | Time ranges | Oui |

**Étape 4 - Documents**

| Document | Format | Obligatoire |
|----------|--------|-------------|
| NINEA (scan) | PDF/Image | Oui |
| Registre de commerce | PDF/Image | Non |
| Assurance flotte | PDF/Image | Oui |
| Logo société | Image | Non |

**Règles métier** :

- L'inscription est soumise à validation par l'admin
- Email de confirmation envoyé à la soumission
- Délai de validation : 24-48h ouvrées

**Statuts d'inscription** :

| Statut | Description |
|--------|-------------|
| `pending` | En attente de validation |
| `approved` | Validé, compte actif |
| `rejected` | Refusé (avec motif) |
| `suspended` | Suspendu temporairement |

#### 2.1.2 Connexion
**Description** : Authentification des utilisateurs de la société.

**Fonctionnalités** :
- Connexion email + mot de passe
- Gestion multi-utilisateurs (voir section 2.2.3)
- Blocage après 5 tentatives échouées

---

### 2.2 Gestion du Compte

#### 2.2.1 Profil Société
**Description** : Gérer les informations de la société.

**Sections modifiables** :
- Informations générales (nom, adresse, contacts)
- Logo et identité visuelle
- Documents légaux (mise à jour)
- Informations bancaires (pour paiements futurs)

#### 2.2.2 Configuration des Services
**Description** : Définir l'offre de services de la société.

**Types de Véhicules** :

| Véhicule | Poids max | Dimensions max | Actif |
|----------|-----------|----------------|-------|
| Vélo | 5 kg | 30x30x30 cm | ✓/✗ |
| Moto | 15 kg | 50x40x40 cm | ✓/✗ |
| Tricycle | 30 kg | 80x60x60 cm | ✓/✗ |
| Voiture | 50 kg | 100x80x60 cm | ✓/✗ |
| Camionnette | 200 kg | 200x150x150 cm | ✓/✗ |

**Types de Livraison** :

| Type | Délai | Description | Actif |
|------|-------|-------------|-------|
| Express | < 1h | Livraison immédiate | ✓/✗ |
| Same-day | < 4h | Livraison dans la journée | ✓/✗ |
| Standard | J+1 | Livraison lendemain | ✓/✗ |

**Horaires d'Opération** :
- Par jour de la semaine
- Heure de début / Heure de fin
- Jours fériés (actif/inactif)

#### 2.2.3 Gestion des Utilisateurs
**Description** : Gérer les accès au dashboard.

**Rôles disponibles** :

| Rôle | Permissions |
|------|-------------|
| Admin | Accès complet, gestion utilisateurs |
| Manager | Gestion courses, stats, sans config société |
| Dispatcher | Réception et assignation courses uniquement |
| Viewer | Consultation seule |

**Fonctionnalités** :
- Inviter un utilisateur (email)
- Assigner un rôle
- Désactiver / Supprimer un utilisateur
- Historique des connexions

---

### 2.3 Gestion des Tarifs

#### 2.3.1 Grille Tarifaire par Quartier
**Description** : Définir les tarifs de livraison entre quartiers.

**Structure de la grille** :

```
              | Plateau | Médina | Almadies | Parcelles | ...
--------------+---------+--------+----------+-----------+-----
Plateau       |  1500   |  2000  |   2500   |   3000    | ...
Médina        |  2000   |  1500  |   2500   |   2500    | ...
Almadies      |  2500   |  2500  |   1500   |   3500    | ...
...           |   ...   |  ...   |   ...    |   ...     | ...
```

**Paramètres par cellule** :

| Paramètre | Description |
|-----------|-------------|
| Tarif de base | Prix en FCFA |
| Supplément poids | Par tranche de kg |
| Supplément express | Majoration % pour express |

**Fonctionnalités** :
- Import/Export CSV de la grille
- Modification en masse
- Historique des modifications
- Prévisualisation avant publication

#### 2.3.2 Suppléments et Options
**Description** : Configurer les suppléments tarifaires.

| Supplément | Type | Valeur |
|------------|------|--------|
| Poids > 5kg | Par kg | +200 FCFA/kg |
| Poids > 15kg | Par kg | +300 FCFA/kg |
| Express (< 1h) | % | +50% |
| Hors horaires | Fixe | +500 FCFA |
| Week-end | % | +25% |
| Fragile | Fixe | +300 FCFA |

#### 2.3.3 Zones Non Desservies
**Description** : Indiquer les quartiers non couverts.

**Fonctionnalités** :
- Désactiver un quartier (collecte et/ou livraison)
- Désactivation temporaire (avec dates)
- Message personnalisé si zone non desservie

---

### 2.4 Réception des Demandes de Course

#### 2.4.1 File d'Attente des Demandes
**Description** : Afficher les nouvelles demandes de course en temps réel.

**Interface** :
- Liste en temps réel (WebSocket)
- Notification sonore à chaque nouvelle demande
- Compteur de demandes en attente

**Informations affichées** :

| Champ | Description |
|-------|-------------|
| ID Course | Référence unique |
| Boutique | Nom du boutiquier |
| Collecte | Quartier + adresse |
| Livraison | Quartier + adresse |
| Colis | Description + poids |
| Type | Express / Same-day / Standard |
| Tarif | Montant proposé |
| Délai d'acceptation | Countdown |

**Actions** :
- ✓ Accepter
- ✗ Refuser (avec motif optionnel)

#### 2.4.2 Délai d'Acceptation
**Description** : Temps imparti pour accepter une course.

**Règles** :

| Type de livraison | Délai d'acceptation |
|-------------------|---------------------|
| Express | 2 minutes |
| Same-day | 10 minutes |
| Standard | 30 minutes |

**Comportement si non répondu** :
- La demande est automatiquement proposée à une autre société
- La course reste visible mais marquée "Expirée"

#### 2.4.3 Refus de Course
**Description** : Décliner une demande de course.

**Motifs de refus** (optionnel) :
- Zone non desservie actuellement
- Pas de véhicule disponible
- Créneau horaire indisponible
- Colis hors capacité
- Autre (texte libre)

**Règles** :
- Statistique de taux d'acceptation visible
- Taux d'acceptation trop bas → alerte admin

---

### 2.5 Gestion des Courses Acceptées

#### 2.5.1 Liste des Courses
**Description** : Afficher toutes les courses de la société.

**Onglets** :

| Onglet | Description |
|--------|-------------|
| À assigner | Courses acceptées, en attente d'assignation |
| En cours | Courses assignées, pas encore livrées |
| Terminées | Courses livrées (aujourd'hui) |
| Historique | Toutes les courses passées |

**Filtres** :
- Par statut
- Par livreur
- Par quartier (collecte/livraison)
- Par date
- Par type de véhicule

#### 2.5.2 Assignation des Livreurs
**Description** : Assigner une course à un livreur.

**Interface** :
- Liste des livreurs disponibles
- Statut actuel de chaque livreur (libre, en course, hors ligne)
- Localisation approximative (si app mobile active)
- Nombre de courses en cours par livreur

**Assignation** :
1. Sélectionner la course
2. Choisir le livreur
3. Confirmer l'assignation
4. Notification push envoyée au livreur

**Règles** :
- Un livreur peut avoir plusieurs courses simultanées
- Alerte si livreur surchargé (> 3 courses)

#### 2.5.3 Suivi en Temps Réel
**Description** : Suivre l'avancement des courses.

**Vue carte** :
- Position des livreurs (si app mobile active)
- Points de collecte et livraison
- Itinéraires en cours

**Vue liste** :
- Statut de chaque course
- Temps écoulé depuis assignation
- Alertes retard

#### 2.5.4 Mise à Jour des Statuts (Dashboard)
**Description** : Mettre à jour manuellement le statut d'une course.

**Transitions possibles** :
```
assigned → picked_up → in_transit → delivered
                                  ↘ failed
```

**Informations requises par statut** :

| Statut | Champs requis |
|--------|---------------|
| picked_up | Heure de collecte |
| in_transit | - |
| delivered | Heure de livraison, preuve (photo optionnelle) |
| failed | Motif d'échec, tentative de relivraison |

---

### 2.6 Gestion des Livreurs

#### 2.6.1 Liste des Livreurs
**Description** : Gérer la flotte de livreurs.

**Informations par livreur** :

| Champ | Description |
|-------|-------------|
| Nom complet | Identité |
| Téléphone | Contact |
| Type de véhicule | Moto / Vélo / Voiture |
| Statut | Actif / Inactif / En congé |
| Courses aujourd'hui | Nombre |
| Note moyenne | Étoiles |

#### 2.6.2 Ajout d'un Livreur
**Description** : Enregistrer un nouveau livreur.

**Données requises** :

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Nom complet | Texte | Oui |
| Téléphone | Texte | Oui |
| Email | Email | Non |
| Type de véhicule | Select | Oui |
| Numéro permis | Texte | Si moto/voiture |
| Photo | Image | Non |

**Processus** :
1. Création du profil livreur
2. Génération d'un code d'activation
3. Livreur télécharge l'app et saisit le code
4. Compte activé

#### 2.6.3 Performance des Livreurs
**Description** : Suivre les performances individuelles.

**Indicateurs** :
- Nombre de courses (jour/semaine/mois)
- Taux de livraison réussie
- Temps moyen de livraison
- Note moyenne (évaluations boutiquiers)
- Incidents signalés

---

### 2.7 Statistiques et Rapports

#### 2.7.1 Tableau de Bord
**Description** : Vue d'ensemble de l'activité.

**Indicateurs temps réel** :
- Courses en attente d'assignation
- Courses en cours
- Livreurs actifs / disponibles

**Indicateurs période** :
- Nombre total de courses
- Chiffre d'affaires
- Taux d'acceptation
- Taux de livraison réussie
- Délai moyen de livraison
- Top quartiers (collecte/livraison)
- Performance par livreur

#### 2.7.2 Rapports
**Description** : Générer des rapports détaillés.

**Types de rapports** :

| Rapport | Description |
|---------|-------------|
| Activité | Courses par période |
| Financier | Revenus et volumes |
| Performance livreurs | Stats individuelles |
| Géographique | Répartition par quartier |

**Formats** :
- Affichage dashboard
- Export PDF
- Export Excel/CSV

---

### 2.8 Notifications Dashboard

#### 2.8.1 Centre de Notifications
**Description** : Historique des notifications reçues.

**Types de notifications** :

| Type | Description |
|------|-------------|
| Nouvelle course | Demande reçue |
| Course expirée | Non répondue à temps |
| Livreur connecté/déconnecté | Statut flotte |
| Alerte retard | Course en retard |
| Évaluation reçue | Note d'un boutiquier |

#### 2.8.2 Alertes Temps Réel
**Description** : Alertes immédiates sur le dashboard.

**Mécanismes** :
- Badge compteur (nouvelles courses)
- Notification sonore (configurable)
- Pop-up toast pour événements critiques

---

### 2.9 Solde et Retraits

> **Modèle de paiement** : La société de livraison dispose d'un **solde créditeur** sur la plateforme qui se cumule à chaque course livrée. Elle peut **retirer son solde à tout moment** via Mobile Money (Wave, Orange Money). Les frais de transaction sont prélevés sur la marge de la plateforme, pas sur la société.

#### 2.9.1 Principe du Solde
**Description** : Comment la société accumule et retire ses gains.

**Flux** :
```
Course livrée ──→ Solde société crédité ──→ Retrait à la demande
                  (montant dû par la         (via Mobile Money)
                   plateforme)
```

**Calcul par course** :
- La plateforme affiche au boutiquier un tarif avec sa marge incluse
- La société est créditée du tarif qu'elle a défini (sans la marge)
- Exemple : Tarif société = 2 000 FCFA → Solde société +2 000 FCFA

#### 2.9.2 Consultation du Solde
**Description** : Voir le solde disponible et l'historique.

**Affichage** :
```
┌─────────────────────────────────────────────────────────┐
│  VOTRE SOLDE                                            │
│  ═══════════════════════════════════════════════════    │
│                                                         │
│          125 400 FCFA                                   │
│          disponible                                     │
│                                                         │
│  [ 💳 Retirer ]                                         │
│                                                         │
│  ─────────────────────────────────────────────────────  │
│  Aujourd'hui : + 18 500 FCFA (8 courses)                │
│  Cette semaine : + 87 200 FCFA (42 courses)             │
│  [Voir l'historique complet]                            │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Informations affichées** :
- Solde actuel disponible
- Gains du jour / de la semaine
- Nombre de courses correspondantes

#### 2.9.3 Historique des Transactions
**Description** : Voir toutes les transactions (courses et retraits).

**Types de transactions** :

| Type | Description | Impact solde |
|------|-------------|--------------|
| Course livrée | Livraison effectuée avec succès | + montant |
| Retrait | Transfert vers Mobile Money | - montant |
| Ajustement | Correction (litige, erreur) | +/- montant |

**Filtres** :
- Par période
- Par type de transaction
- Par livreur (pour les courses)
- Export CSV

#### 2.9.4 Retrait du Solde
**Description** : Transférer tout ou partie du solde vers Mobile Money.

**Interface** :
```
┌─────────────────────────────────────────────────────────┐
│  RETIRER MON SOLDE                                      │
│  ═══════════════════════════════════════════════════    │
│                                                         │
│  Solde disponible : 125 400 FCFA                        │
│                                                         │
│  Montant à retirer :                                    │
│  ┌─────────────────────────────────────────────────┐    │
│  │  125 400                                FCFA    │    │
│  └─────────────────────────────────────────────────┘    │
│  [ Tout retirer ] [ 100 000 ] [ 50 000 ]                │
│                                                         │
│  Retirer vers :                                         │
│  ○ Wave - 77 XXX XX XX (par défaut)                     │
│  ○ Orange Money - 78 XXX XX XX                          │
│  [ + Ajouter un compte ]                                │
│                                                         │
│  [ Retirer ]                                            │
│                                                         │
│  ℹ️ Aucun frais de retrait                              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Fonctionnalités** :
- Retrait total ou partiel
- Montants prédéfinis (raccourcis)
- Choix du compte de destination

**Moyens de retrait** :
- Wave
- Orange Money

**Flux de retrait** :
1. Saisie du montant à retirer
2. Choix du compte de destination
3. Confirmation
4. Transfert initié (immédiat ou sous 24h selon le montant)
5. Solde mis à jour instantanément

**Règles** :
- Montant minimum : 5 000 FCFA
- **Aucun frais pour la société** (frais absorbés par la plateforme)
- Délai : Immédiat pour < 100 000 FCFA, sous 24h au-delà
- Confirmation par SMS

#### 2.9.5 Gestion des Comptes de Retrait
**Description** : Configurer les comptes Mobile Money pour les retraits.

**Données par compte** :

| Champ | Type | Description |
|-------|------|-------------|
| Type | Select | Wave / Orange Money |
| Numéro | Texte | Numéro de téléphone |
| Nom titulaire | Texte | Nom associé au compte |
| Par défaut | Boolean | Compte utilisé par défaut |

**Règles** :
- Maximum 3 comptes enregistrés
- Vérification du numéro par code SMS
- Modification soumise à vérification (sécurité)

---


## 3. Application Mobile Unifiée (Livreur & Dispatcher)

> **Principe clé** : Une seule application mobile pour les livreurs ET les dispatchers. Le type de profil est **détecté automatiquement** à partir du compte créé par le gestionnaire. L'application doit être la plus légère possible. Taille cible < 15 MB.

---

### 3.1 Première Connexion et Activation

#### 3.1.1 Activation du Compte
**Description** : Saisie du code d'activation envoyé par le gestionnaire.

**Prérequis** :
- Le gestionnaire a créé le compte (livreur ou dispatcher) depuis le dashboard web
- Un **code d'activation à 6 chiffres** a été généré et communiqué (SMS, WhatsApp, oral)

**Interface** :
```
┌─────────────────────────────────┐
│                                 │
│         [Logo Plateforme]       │
│                                 │
│   Activation du compte          │
│                                 │
│   Entrez votre numéro de        │
│   téléphone :                   │
│   ┌─────────────────────────┐   │
│   │  +221 7X XXX XX XX      │   │
│   └─────────────────────────┘   │
│                                 │
│   Entrez le code d'activation   │
│   reçu de votre responsable :   │
│   ┌─────────────────────────┐   │
│   │      [ 6 chiffres ]     │   │
│   └─────────────────────────┘   │
│                                 │
│       [ Activer mon compte ]    │
│                                 │
└─────────────────────────────────┘
```

**Validation** :
- Le numéro de téléphone doit correspondre à celui enregistré par le gestionnaire
- Le code d'activation doit être valide et non expiré
- Le **profil (livreur ou dispatcher) est détecté automatiquement** depuis le compte

**Après validation** :
- L'app récupère les informations du compte (nom, rôle, société)
- Redirection automatique vers le bon mode (Livreur ou Dispatcher)

**Erreurs possibles** :

| Erreur | Message |
|--------|---------|
| Code invalide | "Code incorrect. Vérifiez auprès de votre responsable." |
| Code expiré | "Ce code a expiré. Demandez un nouveau code." |
| Téléphone inconnu | "Numéro non reconnu. Contactez votre responsable." |

#### 3.1.2 Création du PIN
**Description** : Définir un code PIN pour les connexions futures.

**Interface** :
```
┌─────────────────────────────────┐
│                                 │
│   Bienvenue Moussa !            │
│   Vous êtes connecté en tant    │
│   que LIVREUR / DISPATCHER      │
│                                 │
│   Créez votre code PIN          │
│   (4 chiffres)                  │
│                                 │
│        ●  ●  ●  ●               │
│                                 │
│   Confirmez votre code PIN      │
│                                 │
│        ○  ○  ○  ○               │
│                                 │
│       [ Valider ]               │
│                                 │
└─────────────────────────────────┘
```

**Règles** :
- PIN à 4 chiffres
- Confirmation obligatoire
- PIN stocké de manière sécurisée (hashé localement)

#### 3.1.3 Connexions Suivantes
**Description** : Authentification rapide par PIN.

**Interface** :
```
┌─────────────────────────────────┐
│                                 │
│   Bonjour Moussa !              │
│   [Photo profil si disponible]  │
│                                 │
│   Entrez votre code PIN         │
│                                 │
│        ○  ○  ○  ○               │
│                                 │
│   [ Code oublié ? ]             │
│                                 │
└─────────────────────────────────┘
```

**Règles** :
- Session persistante (30 jours)
- Blocage après 5 tentatives échouées (demander nouveau code au gestionnaire)
- "Code oublié" → Demander un nouveau code d'activation au gestionnaire

---

### 3.2 Mode Dispatcher

> Fonctionnalités visibles uniquement si le profil choisi est **Dispatcher**

#### 3.2.1 Écran Principal Dispatcher
**Description** : Liste des courses à assigner.

**Interface** :
```
┌─────────────────────────────────┐
│  📋 Dispatcher    [🔔 3]        │
│  ═══════════════════════════    │
│                                 │
│  COURSES À ASSIGNER (3)         │
│                                 │
│  ┌─────────────────────────┐    │
│  │ #DEL-12345              │    │
│  │ Plateau → Almadies      │    │
│  │ 🔴 Express | il y a 5min│    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ #DEL-12346              │    │
│  │ Médina → Parcelles      │    │
│  │ 🟡 Same-day | il y a 2h │    │
│  └─────────────────────────┘    │
│                                 │
│  ───────────────────────────    │
│  [📍 En cours: 5] [✓ Livrées: 12]│
│                                 │
└─────────────────────────────────┘
```

#### 3.2.2 Assignation d'un Livreur
**Description** : Assigner une course à un livreur.

**Interface** (après tap sur une course) :
```
┌─────────────────────────────────┐
│  ← Course #DEL-12345            │
│  ═══════════════════════════    │
│                                 │
│  Plateau → Almadies | Express   │
│  Colis: 2x T-shirts (0.5 kg)    │
│                                 │
│  ───────────────────────────    │
│  CHOISIR UN LIVREUR :           │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🟢 Moussa Diop          │    │
│  │    Moto | 1 course      │    │
│  │  [📞 Appeler] [📱 SMS]  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ 🟡 Ibrahima Fall        │    │
│  │    Moto | 2 courses     │    │
│  │  [📞 Appeler] [📱 SMS]  │    │
│  └─────────────────────────┘    │
│                                 │
│  ┌─────────────────────────┐    │
│  │ ⚫ Amadou Sow (sans app)│    │
│  │    Tricycle             │    │
│  │  [📞 Appeler] [📱 SMS]  │    │
│  └─────────────────────────┘    │
│                                 │
│       [ ✓ Assigner ]            │
│                                 │
└─────────────────────────────────┘
```

**Indicateurs de statut livreur** :

| Icône | Signification |
|-------|---------------|
| 🟢 | En ligne, disponible |
| 🟡 | En ligne, en course |
| 🔴 | Hors ligne |
| ⚫ | Sans application (jamais connecté) |

**Boutons d'action** :

| Bouton | Action | Description |
|--------|--------|-------------|
| 📞 Appeler | Intent téléphone | Appel direct via carte SIM |
| 📱 SMS | Intent SMS pré-rempli | Ouvre l'app SMS native |

**Message SMS pré-formaté** :
```
COURSE #{ref}
Collecte: {adresse_collecte}, {quartier_collecte}
Contact: {nom_contact} - {tel_contact}
---
Livraison: {adresse_livraison}, {quartier_livraison}
Destinataire: {nom_dest} - {tel_dest}
---
Type: {type_livraison}
```

**Règles** :
- Le SMS est envoyé via la **carte SIM du dispatcher** (pas par la plateforme)
- L'app ouvre l'application SMS native avec le message pré-rempli
- Le dispatcher peut modifier le message avant envoi

#### 3.2.3 Livreurs Sans Application
**Description** : Gérer les livreurs qui n'ont pas installé l'app.

**Workflow** :
1. Le dispatcher voit l'icône ⚫ et la mention "(sans app)"
2. Il clique sur "📱 SMS" pour envoyer les détails de la course
3. Il appelle le livreur pour confirmer (📞)
4. Il clique sur "Assigner" pour confirmer l'assignation
5. Le dispatcher devra mettre à jour les statuts depuis le **dashboard web** ou manuellement

#### 3.2.4 Courses en Cours
**Description** : Suivi des courses assignées.

**Accès** : Tap sur "📍 En cours" en bas de l'écran

**Affichage** :
- Liste des courses assignées (aujourd'hui)
- Statut actuel (assignée, collectée, en transit)
- Livreur assigné
- Bouton appeler le livreur

#### 3.2.5 Mise à Jour du Statut (Dispatcher)
**Description** : Le dispatcher peut mettre à jour le statut d'une course depuis l'app mobile.

**Cas d'usage** :
- Le livreur n'a pas l'app (livreur sans smartphone)
- Le livreur a un problème avec son app
- Mise à jour manuelle nécessaire

**Interface** (tap sur une course en cours) :
```
┌─────────────────────────────────┐
│  ← Course #DEL-12345            │
│  ═══════════════════════════    │
│                                 │
│  Livreur: Moussa Diop           │
│  [📞 Appeler le livreur]        │
│                                 │
│  Statut actuel: ASSIGNÉE        │
│                                 │
│  ───────────────────────────    │
│  METTRE À JOUR LE STATUT :      │
│                                 │
│  [ ✓ Collecté ]                 │
│  [ ✓ Livré ]  [ ✗ Échec ]       │
│                                 │
└─────────────────────────────────┘
```

**Actions disponibles** :

| Bouton | Action | Statut résultant |
|--------|--------|------------------|
| ✓ Collecté | Marque le colis récupéré | `picked_up` |
| ✓ Livré | Marque la livraison effectuée | `delivered` |
| ✗ Échec | Signale un problème | `failed` (+ motif) |

**Motifs d'échec** :
- Destinataire absent
- Adresse introuvable
- Refusé par le destinataire
- Autre

#### 3.2.6 Notifications Push Dispatcher
**Événements** :
- Nouvelle course acceptée (à assigner)
- Course en retard (> délai prévu)
- Échec de livraison signalé

---

### 3.3 Mode Livreur

> Fonctionnalités visibles uniquement si le profil choisi est **Livreur**

#### 3.3.1 Écran Principal Livreur
**Description** : Affichage de la course active et toggle de disponibilité.

**Interface** :
```
┌─────────────────────────────────┐
│  🏍️ Livreur                     │
│  ═══════════════════════════    │
│                                 │
│  ┌─────────────────────────┐    │
│  │  🟢 EN LIGNE    [Toggle]│    │
│  └─────────────────────────┘    │
│                                 │
│  ───────────────────────────    │
│  COURSE ACTIVE                  │
│  #DEL-12345 | Express           │
│                                 │
│  📍 COLLECTE                    │
│  123 Rue Félix Faure, Plateau   │
│  👤 Moussa - 77 123 45 67       │
│  [📞 Appeler]  [🗺️ Naviguer]    │
│                                 │
│  📍 LIVRAISON                   │
│  45 Avenue Bourguiba, Almadies  │
│  👤 Fatou - 78 987 65 43        │
│  [📞 Appeler]  [🗺️ Naviguer]    │
│                                 │
│  ───────────────────────────    │
│  [ ✓ Collecté ]                 │
│  [ ✓ Livré ]  [ ✗ Échec ]       │
│                                 │
│  ───────────────────────────    │
│  [Historique: 5 courses]        │
│                                 │
└─────────────────────────────────┘
```

#### 3.3.2 Statut de Disponibilité
**Description** : Toggle simple en/hors ligne.

| Statut | Description | Icône |
|--------|-------------|-------|
| En ligne | Prêt à recevoir des courses | 🟢 |
| Hors ligne | Fin de service | 🔴 |

**Règles** :
- La géolocalisation n'est active que si "En ligne" ET course en cours
- Passage en "Hors ligne" ne désassigne pas les courses en cours

#### 3.3.3 Actions sur la Course

| Bouton | Action | Résultat |
|--------|--------|----------|
| 📞 Appeler | Intent téléphone | Appel via carte SIM |
| 🗺️ Naviguer | Intent maps | Ouvre Google Maps / Waze |
| ✓ Collecté | Mise à jour statut | Passe en `picked_up` |
| ✓ Livré | Mise à jour statut | Passe en `delivered` |
| ✗ Échec | Signalement problème | Choix du motif |

#### 3.3.4 Mise à Jour du Statut
**Transitions** :

| Étape | Action | Statut |
|-------|--------|--------|
| 1 | Course assignée | `assigned` |
| 2 | "Collecté" | `picked_up` |
| 3 | (automatique) | `in_transit` |
| 4a | "Livré" | `delivered` |
| 4b | "Échec" | `failed` |

**Motifs d'échec** (liste simple) :
- Destinataire absent
- Adresse introuvable
- Refusé par le destinataire
- Autre

#### 3.3.5 Historique Simplifié
**Description** : Voir les courses du jour uniquement.

**Accès** : Tap sur "Historique" en bas de l'écran

**Affichage** :
- Liste des courses terminées aujourd'hui
- Statut final (✓ livré / ✗ échec)
- Quartiers (collecte → livraison)

#### 3.3.6 Géolocalisation Temps Réel
**Description** : Partage de la position en arrière-plan pour le tracking client.

**Fonctionnement** :
- Active uniquement pendant une course (`picked_up` ou `in_transit`)
- Envoi de la position toutes les **30 secondes**
- Fonctionne en **arrière-plan** (même si l'app est minimisée)
- Arrêt automatique après `delivered` ou `failed`

**Données envoyées** :

| Donnée | Description |
|--------|-------------|
| latitude | Position GPS |
| longitude | Position GPS |
| timestamp | Horodatage |
| course_id | Référence de la course |

**Optimisation Batterie** :
- Précision GPS adaptative (haute précision en mouvement)
- Fréquence réduite si immobile (1 min)
- "Fused Location Provider" (Android) / "Significant Location Changes" (iOS)

**Consentement** :
- Permission demandée à l'activation du compte
- Explication claire : "Pour permettre au client de suivre sa livraison"
- Refus possible mais empêche de recevoir des courses

#### 3.3.7 Notifications Push Livreur
**Événements** :
- Nouvelle course assignée

---

### 3.4 Gestion des Comptes (Dashboard Web)

#### 3.4.1 Création d'un Livreur ou Dispatcher
**Description** : Le gestionnaire crée les comptes depuis le dashboard web.

**Données requises** :

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Nom complet | Texte | Oui |
| Téléphone | Texte | Oui |
| Rôle | Select | Oui (Livreur / Dispatcher) |
| Type de véhicule | Select | Si Livreur |

**Processus** :
1. Gestionnaire crée le compte sur le dashboard
2. Un **code d'activation à 6 chiffres** est généré
3. Le code est affiché à l'écran (et optionnellement envoyé par SMS)
4. Le gestionnaire communique le code à la personne (SMS, WhatsApp, oral)
5. La personne télécharge l'app, choisit son profil, entre le code
6. Compte activé !

#### 3.4.2 Code d'Activation

| Propriété | Valeur |
|-----------|--------|
| Format | 6 chiffres numériques |
| Validité | 48 heures |
| Usage | Une seule fois |
| Régénération | Possible depuis le dashboard |

**Actions gestionnaire** :
- Voir le code actuel
- Régénérer un nouveau code (invalide l'ancien)
- Envoyer le code par SMS (optionnel, via plateforme)

---

### 3.5 Exigences Techniques

#### 3.5.1 Taille et Performance

| Critère | Valeur cible |
|---------|--------------|
| Taille APK/IPA | < 15 MB |
| RAM utilisée | < 50 MB |
| Démarrage (après PIN) | < 2 sec |
| Consommation batterie | Optimisée |

#### 3.5.2 Fonctionnalités Exclues (MVP)
Pour garder l'app légère :

- ❌ Photo de profil
- ❌ Statistiques détaillées
- ❌ Historique > 1 jour
- ❌ Photo preuve de livraison
- ❌ Signature électronique
- ❌ Chat intégré
- ❌ Carte intégrée (utilise apps externes)

> ✅ **Inclus** : Géolocalisation temps réel (tracking client)

#### 3.5.3 Compatibilité

| Plateforme | Version minimum |
|------------|-----------------|
| Android | 7.0 (API 24) |
| iOS | 12.0 |

#### 3.5.4 Mode Hors Ligne
**Limité** : Connexion internet requise.
- Message d'erreur si pas de connexion
- Retry automatique
- Les courses en cours restent affichées (cache local)

#### 3.5.5 Communication via Carte SIM
**Principe** : Appels et SMS via la carte SIM, pas par la plateforme.

**Avantages** :
- Pas de coût pour la plateforme
- Numéro familier pour le destinataire
- Implémentation simple (intents natifs)

**Implémentation** :
- Appeler → Intent `tel:{numero}`
- SMS → Intent `sms:{numero}?body={message}`

**Implémentation** :
- Bouton "Appeler" → Intent `tel:{numero}`
- Bouton "SMS" → Intent `sms:{numero}?body={message}`

---

## 4. Intégration API (Sociétés avec API)

### 4.1 Principe
Pour les sociétés disposant déjà d'une API (ex: Yango), l'intégration est automatisée.

### 4.2 Flux d'Intégration
```
Plateforme                    API Société
    │                              │
    ├── Demande de tarif ────────► │
    │ ◄──── Réponse tarif ─────────┤
    │                              │
    ├── Création course ─────────► │
    │ ◄──── Confirmation ──────────┤
    │                              │
    │ ◄──── Webhook statut ────────┤
    │ ◄──── Webhook statut ────────┤
    │ ◄──── Webhook livré ─────────┤
    │                              │
```

### 4.3 Configuration Requise
| Paramètre | Description |
|-----------|-------------|
| URL de base API | Endpoint de l'API partenaire |
| Clé API | Authentification |
| Mapping statuts | Correspondance des statuts |
| Webhook URL | URL pour recevoir les mises à jour |

### 4.4 Connecteur Yango (Exemple)
**Statut** : En attente de disponibilité API à Dakar

**Endpoints à intégrer** :
- Calcul de tarif
- Création de course
- Annulation
- Webhooks de suivi

---

## 5. Notifications

### 5.1 Notifications Dashboard (Gestionnaire/Dispatcher)

| Événement | Dashboard | Email | SMS |
|-----------|-----------|-------|-----|
| Nouvelle demande de course | ✓ (temps réel) | | |
| Course expirée (non répondue) | ✓ | | |
| Livreur connecté/déconnecté | ✓ | | |
| Course livrée | ✓ | | |
| Échec de livraison | ✓ | ✓ | |
| Nouvelle évaluation | ✓ | | |
| Compte validé/refusé | ✓ | ✓ | |

### 5.2 Notifications App Mobile (Livreur)

| Événement | Push | In-app |
|-----------|------|--------|
| Nouvelle course assignée | ✓ | ✓ |
| Course réassignée | ✓ | ✓ |
| Rappel course en attente | ✓ | ✓ |
| Message du dispatch | ✓ | ✓ |

---

## 6. Exigences Non Fonctionnelles

### 6.1 Performance
- Dashboard : chargement < 3 secondes
- Temps réel : latence < 2 secondes (WebSocket)
- App mobile : démarrage < 3 secondes

### 6.2 Disponibilité
- Uptime cible : 99.5%
- App mobile : fonctionnement hors ligne partiel (consultation)

### 6.3 Sécurité
- HTTPS obligatoire
- Authentification sécurisée (JWT)
- Données livreurs chiffrées
- Géolocalisation : consentement explicite

### 6.4 Compatibilité
**Dashboard** :
- Chrome, Firefox, Safari, Edge (2 dernières versions)
- Responsive (tablette minimum)

**App Mobile** :
- iOS 13+
- Android 8+

### 6.5 Performance App Mobile
- Consommation batterie optimisée
- Géolocalisation basse consommation
- Taille app < 50 MB

---

## 7. Annexes

### 7.1 Statuts de Course (Cycle de Vie)

```
                    ┌─────────────────────────────────────┐
                    │                                     │
                    ▼                                     │
┌─────────┐   ┌──────────┐   ┌──────────┐   ┌───────────┐ │
│ pending │──►│ confirmed│──►│ assigned │──►│ picked_up │ │
└─────────┘   └──────────┘   └──────────┘   └───────────┘ │
     │              │              │              │        │
     │              │              │              ▼        │
     │              │              │        ┌───────────┐  │
     │              │              │        │ in_transit│  │
     │              │              │        └───────────┘  │
     │              │              │              │        │
     │              │              │        ┌─────┴─────┐  │
     │              │              │        ▼           ▼  │
     │              │              │   ┌─────────┐ ┌──────┐│
     │              │              │   │delivered│ │failed││
     │              │              │   └─────────┘ └──────┘│
     │              │              │                   │   │
     ▼              ▼              ▼                   │   │
┌───────────────────────────────────────┐             │   │
│              cancelled                │◄────────────┘   │
└───────────────────────────────────────┘                 │
     ▲                                                    │
     └────────────────────────────────────────────────────┘
```

### 7.2 Motifs d'Échec de Livraison

| Code | Motif | Action suggérée |
|------|-------|-----------------|
| `absent` | Destinataire absent | Nouvelle tentative |
| `address_not_found` | Adresse introuvable | Contacter expéditeur |
| `refused` | Colis refusé | Retour expéditeur |
| `damaged` | Colis endommagé | Signalement |
| `other` | Autre | À qualifier |

### 7.3 Types de Véhicules

| Code | Libellé | Poids max | Icône |
|------|---------|-----------|-------|
| `bike` | Vélo | 5 kg | 🚲 |
| `moto` | Moto | 15 kg | 🏍️ |
| `tricycle` | Tricycle | 30 kg | 🛺 |
| `car` | Voiture | 50 kg | 🚗 |
| `van` | Camionnette | 200 kg | 🚐 |

### 7.4 Types de Livraison

| Code | Libellé | Délai indicatif |
|------|---------|-----------------|
| `express` | Express | < 1 heure |
| `same_day` | Same-day | < 4 heures |
| `standard` | Standard | J+1 |

### 7.5 Quartiers de Dakar (MVP)

*(Liste identique au CDC Boutiquier)*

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

