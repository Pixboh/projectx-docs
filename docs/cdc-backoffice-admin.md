# Cahier des Charges Fonctionnel - Backoffice Admin

## 1. Introduction

### 1.1 Contexte
Ce document décrit les spécifications fonctionnelles du Backoffice Admin de la plateforme de livraison B2B. Ce module permet aux administrateurs de la plateforme de gérer l'ensemble des opérations, utilisateurs, et paramètres du système.

### 1.2 Objectifs
- Valider les inscriptions des boutiquiers et sociétés de livraison
- Superviser l'activité globale de la plateforme
- Gérer la facturation et les paiements
- Configurer les paramètres système (quartiers, tarifs, etc.)
- Assurer le support et la résolution des litiges

### 1.3 Utilisateurs Cibles
- **Super Admin** : Accès complet à toutes les fonctionnalités
- **Admin** : Gestion courante sans accès aux configurations critiques
- **Support** : Gestion des tickets et litiges uniquement
- **Comptable** : Accès aux fonctionnalités financières uniquement

---

## 2. Authentification et Sécurité

### 2.1 Connexion Admin

**Description** : Authentification sécurisée des administrateurs.

**Interface** :
- Email + Mot de passe
- Authentification à deux facteurs (2FA) obligatoire

**Règles de sécurité** :

| Règle | Valeur |
|-------|--------|
| Longueur mot de passe | Min 12 caractères |
| Complexité | Majuscule, minuscule, chiffre, caractère spécial |
| Expiration mot de passe | 90 jours |
| Tentatives avant blocage | 3 |
| Durée de blocage | 30 minutes |
| Session inactive | Déconnexion après 15 minutes |

### 2.2 Gestion des Comptes Admin

**Description** : Créer et gérer les comptes administrateurs.

**Fonctionnalités** :
- Créer un nouvel admin
- Assigner un rôle
- Désactiver / Réactiver un compte
- Réinitialiser le mot de passe
- Forcer la déconnexion
- Historique des connexions

**Données par admin** :

| Champ | Type | Obligatoire |
|-------|------|-------------|
| Nom complet | Texte | Oui |
| Email | Email | Oui |
| Téléphone | Texte | Oui |
| Rôle | Select | Oui |
| Statut | Actif/Inactif | Oui |

### 2.3 Rôles et Permissions

| Rôle | Boutiquiers | Sociétés | Courses | Facturation | Config | Admins |
|------|-------------|----------|---------|-------------|--------|--------|
| Super Admin | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Admin | ✓ | ✓ | ✓ | ✓ | ✗ | ✗ |
| Support | Lecture | Lecture | ✓ | ✗ | ✗ | ✗ |
| Comptable | Lecture | Lecture | Lecture | ✓ | ✗ | ✗ |

### 2.4 Journal d'Audit

**Description** : Tracer toutes les actions des administrateurs.

**Données enregistrées** :

| Champ | Description |
|-------|-------------|
| Timestamp | Date et heure de l'action |
| Admin | Nom et ID de l'admin |
| Action | Type d'action (création, modification, suppression, validation...) |
| Entité | Type d'objet concerné (boutiquier, société, course...) |
| ID Entité | Identifiant de l'objet |
| Détails | Anciennes et nouvelles valeurs |
| IP | Adresse IP de l'admin |

**Fonctionnalités** :
- Recherche par période, admin, type d'action
- Export CSV
- Rétention : 2 ans minimum

---

## 3. Gestion des Boutiquiers

### 3.1 Liste des Boutiquiers

**Description** : Afficher tous les boutiquiers de la plateforme.

**Colonnes** :
- ID
- Nom de la boutique
- Email
- Téléphone
- Quartier
- Date d'inscription
- Statut (actif, suspendu, en attente)
- Nombre de courses
- Solde factures

**Filtres** :
- Par statut
- Par quartier
- Par période d'inscription
- Par volume de courses
- Recherche texte (nom, email, téléphone)

**Actions** :
- Voir le détail
- Valider / Rejeter (si en attente)
- Suspendre / Réactiver
- Envoyer un message

### 3.2 Validation des Inscriptions

**Description** : Valider les nouveaux boutiquiers.

> Note MVP : Les boutiquiers sont auto-validés après confirmation email. Cette section est pour une validation manuelle optionnelle si activée.

**Interface** :
```
┌─────────────────────────────────────────────────────────┐
│  INSCRIPTIONS EN ATTENTE (3)                            │
│  ═══════════════════════════════════════════════════    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Boutique Modou Fashion                         │    │
│  │  modou@email.com | 77 123 45 67                 │    │
│  │  Inscrit le 22/12/2025 (il y a 2h)              │    │
│  │                                                 │    │
│  │  NINEA: 12345678901234                          │    │
│  │  Quartier: Plateau                              │    │
│  │  Type: Mode et accessoires                      │    │
│  │  Site: www.modou-fashion.sn                     │    │
│  │                                                 │    │
│  │  [ ✓ Valider ]  [ ✗ Rejeter ]  [ 👁 Détail ]   │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Actions** :
- **Valider** : Active le compte, email de bienvenue envoyé
- **Rejeter** : Avec motif obligatoire, email de refus envoyé
- **Détail** : Voir toutes les informations

### 3.3 Détail d'un Boutiquier

**Description** : Fiche complète d'un boutiquier.

**Sections** :

1. **Informations générales**
   - Nom, email, téléphone
   - NINEA, adresse
   - Date d'inscription
   - Statut actuel

2. **API Keys**
   - Liste des clés actives
   - Date de création, dernière utilisation
   - Action : Révoquer une clé

3. **Adresses de collecte**
   - Liste des adresses enregistrées

4. **Activité**
   - Nombre total de courses
   - Courses ce mois
   - Taux de succès
   - Graphique d'évolution

5. **Facturation**
   - Factures en cours
   - Historique des paiements
   - Solde actuel

6. **Historique des courses**
   - Liste paginée des dernières courses
   - Lien vers le détail de chaque course

### 3.4 Actions sur un Boutiquier

| Action | Description | Notification |
|--------|-------------|--------------|
| Suspendre | Désactive temporairement le compte | Email + SMS |
| Réactiver | Réactive un compte suspendu | Email |
| Supprimer | Suppression définitive (RGPD) | Email de confirmation |
| Créditer | Ajouter un avoir sur le compte | Email |
| Message | Envoyer un email/SMS personnalisé | - |

---

## 4. Gestion des Sociétés de Livraison

### 4.1 Liste des Sociétés

**Description** : Afficher toutes les sociétés de livraison.

**Colonnes** :
- ID
- Nom de la société
- Email
- Téléphone
- Type d'intégration (API / Manuel)
- Date d'inscription
- Statut (actif, suspendu, en attente)
- Nombre de livreurs
- Taux d'acceptation
- Note moyenne

**Filtres** :
- Par statut
- Par type d'intégration
- Par note minimum
- Par volume de courses
- Recherche texte

### 4.2 Validation des Inscriptions

**Description** : Valider les nouvelles sociétés de livraison.

**Vérifications requises** :

| Document | Statut | Action |
|----------|--------|--------|
| NINEA | ✓ Vérifié / ✗ Non vérifié / ⏳ En attente | Voir le document |
| Registre de commerce | ✓ / ✗ / ⏳ | Voir le document |
| Assurance flotte | ✓ / ✗ / ⏳ | Voir le document |

**Interface** :
```
┌─────────────────────────────────────────────────────────┐
│  VALIDATION - Express Livraison Dakar                   │
│  ═══════════════════════════════════════════════════    │
│                                                         │
│  Informations société                                   │
│  ───────────────────                                    │
│  Nom: Express Livraison Dakar                           │
│  Email: contact@express-dakar.sn                        │
│  Téléphone: 33 123 45 67                                │
│  NINEA: 98765432109876                                  │
│  Adresse: 45 Avenue Bourguiba, Plateau                  │
│                                                         │
│  Responsable                                            │
│  ───────────────────                                    │
│  Nom: Amadou Ba                                         │
│  Fonction: Directeur                                    │
│  Tél: 77 987 65 43                                      │
│                                                         │
│  Flotte déclarée                                        │
│  ───────────────────                                    │
│  🏍️ Motos: 15                                           │
│  🛺 Tricycles: 5                                        │
│  🚗 Voitures: 3                                         │
│                                                         │
│  Documents                                              │
│  ───────────────────                                    │
│  [📄 NINEA] ⏳ À vérifier      [ Valide ] [ Invalide ]  │
│  [📄 RC]    ⏳ À vérifier      [ Valide ] [ Invalide ]  │
│  [📄 Assurance] ⏳ À vérifier  [ Valide ] [ Invalide ]  │
│                                                         │
│  ─────────────────────────────────────────────────────  │
│  Notes internes:                                        │
│  ┌─────────────────────────────────────────────────┐    │
│  │                                                 │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  [ ✓ Valider la société ]  [ ✗ Rejeter ]               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

**Règles** :
- Tous les documents obligatoires doivent être validés
- Motif obligatoire en cas de rejet
- Email automatique envoyé (validation ou rejet)

### 4.3 Détail d'une Société

**Sections** :

1. **Informations générales**
   - Coordonnées, NINEA, documents
   - Type d'intégration (API/Manuel)

2. **Configuration**
   - Types de véhicules actifs
   - Types de livraison proposés
   - Zones couvertes (quartiers)
   - Horaires d'opération

3. **Grille tarifaire**
   - Visualisation de la grille quartier × quartier
   - Suppléments configurés

4. **Livreurs et Dispatchers**
   - Liste des comptes créés
   - Statut (actif, app installée, en ligne)
   - Performance individuelle

5. **Statistiques**
   - Taux d'acceptation
   - Taux de livraison réussie
   - Délai moyen
   - Note moyenne
   - Évolution sur 30 jours

6. **Historique des courses**
   - Liste paginée

### 4.4 Actions sur une Société

| Action | Description | Notification |
|--------|-------------|--------------|
| Suspendre | Désactive, ne reçoit plus de courses | Email |
| Réactiver | Réactive le compte | Email |
| Supprimer | Suppression définitive | Email |
| Modifier tarifs | Ajuster les marges appliquées | - |
| Priorité | Définir la priorité d'affichage | - |

---

## 5. Gestion des Courses

### 5.1 Liste des Courses

**Description** : Vue globale de toutes les courses de la plateforme.

**Colonnes** :
- ID / Référence
- Date de création
- Boutiquier
- Société de livraison
- Livreur
- Collecte (quartier)
- Livraison (quartier)
- Statut
- Montant
- Actions

**Filtres** :
- Par statut
- Par période
- Par boutiquier
- Par société de livraison
- Par quartier (collecte ou livraison)
- Recherche (référence, téléphone destinataire)

**Onglets rapides** :
- Toutes
- En cours (assigned, picked_up, in_transit)
- Problèmes (failed, litiges)
- Aujourd'hui

### 5.2 Détail d'une Course

**Sections** :

1. **Informations générales**
   - Références (interne, commande boutiquier)
   - Dates (création, collecte, livraison)
   - Statut actuel

2. **Boutiquier**
   - Nom, contact
   - Lien vers fiche boutiquier

3. **Colis**
   - Description
   - Poids, dimensions
   - Valeur déclarée

4. **Collecte**
   - Adresse complète
   - Contact, téléphone
   - Instructions

5. **Livraison**
   - Destinataire
   - Adresse complète
   - Téléphone
   - Instructions

6. **Service de livraison**
   - Société
   - Livreur assigné
   - Type de véhicule
   - Tarif (détail : base + marge)

7. **Timeline**
   - Historique complet des événements
   - Timestamps précis
   - Actions admin si intervention

8. **Tracking**
   - Carte avec positions GPS enregistrées
   - Lien de tracking public

9. **Litige** (si applicable)
   - Historique du litige
   - Messages échangés
   - Résolution

### 5.3 Actions sur une Course

| Action | Conditions | Description |
|--------|------------|-------------|
| Annuler | Statut < picked_up | Annule et notifie toutes les parties |
| Réassigner | Statut < picked_up | Change de société/livreur |
| Forcer statut | Tout statut | Change le statut manuellement |
| Créer litige | Tout statut | Ouvre un ticket de litige |
| Rembourser | delivered/failed | Rembourse le boutiquier |
| Contacter | - | Appeler/SMS boutiquier, livreur, destinataire |

### 5.4 Tableau de Bord Temps Réel

**Description** : Vue temps réel de l'activité.

**Indicateurs** :
- Courses en cours maintenant
- Courses créées aujourd'hui
- Courses livrées aujourd'hui
- Courses en échec aujourd'hui
- Livreurs en ligne

**Carte temps réel** :
- Position des livreurs actifs
- Courses en transit
- Filtres par société

**Alertes** :
- Courses en retard (> délai estimé + 30min)
- Échecs répétés (même livreur, même société)
- Livreur immobile depuis longtemps

---

## 6. Soldes et Transactions

> **Modèle de paiement** : Système de solde pour tous les utilisateurs. Les boutiquiers ont un solde débiteur (ils doivent à la plateforme) qu'ils règlent quand ils veulent. Les sociétés de livraison ont un solde créditeur (la plateforme leur doit) qu'elles retirent quand elles veulent. Les frais de transaction Mobile Money sont prélevés sur la marge de la plateforme.

### 6.1 Vue d'Ensemble des Soldes

**Description** : Tableau de bord financier global.

**Indicateurs** :

| Indicateur | Description |
|------------|-------------|
| Total dû par boutiquiers | Somme des soldes débiteurs |
| Total dû aux sociétés | Somme des soldes créditeurs |
| Marge plateforme (mois) | CA - montants dus aux sociétés |
| Transactions aujourd'hui | Paiements et retraits du jour |

**Alertes financières** :
- Boutiquiers avec solde > seuil d'alerte
- Retraits en attente de validation

### 6.2 Soldes Boutiquiers

**Description** : Gérer les soldes des boutiquiers.

**Liste des soldes** :

| Colonne | Description |
|---------|-------------|
| Boutiquier | Nom de la boutique |
| Solde actuel | Montant dû à la plateforme |
| Dernière course | Date de la dernière course |
| Dernier paiement | Date et montant |
| Statut | Normal, Alerte, Suspendu |
| Actions | Voir détail, Créditer, Suspendre |

**Filtres** :
- Par statut (Normal, Alerte, Suspendu)
- Par tranche de solde
- Recherche par nom

**Seuils d'alerte** (configurables) :

| Seuil | Statut | Action automatique |
|-------|--------|-------------------|
| < 50 000 FCFA | Normal | Aucune |
| 50 000 - 100 000 FCFA | Alerte niveau 1 | Notification dashboard |
| 100 000 - 150 000 FCFA | Alerte niveau 2 | + Email |
| 150 000 - 200 000 FCFA | Alerte niveau 3 | + SMS |
| > 200 000 FCFA | Suspendu | Blocage nouvelles courses |

**Actions admin** :

| Action | Description |
|--------|-------------|
| Voir historique | Toutes les transactions du boutiquier |
| Créditer avoir | Ajouter un crédit (remboursement, geste commercial) |
| Ajuster solde | Correction manuelle avec motif |
| Suspendre | Bloquer les nouvelles courses |
| Réactiver | Lever la suspension |
| Relancer | Envoyer un rappel de paiement |

### 6.3 Paiements Boutiquiers

**Description** : Suivi des paiements reçus des boutiquiers.

**Liste des paiements** :

| Colonne | Description |
|---------|-------------|
| Date | Date et heure du paiement |
| Boutiquier | Nom de la boutique |
| Montant | Montant payé |
| Mode | Wave / Orange Money |
| Référence | N° transaction Mobile Money |
| Statut | Réussi, Échoué, En attente |

**Paiements automatiques** :
- Les paiements via Wave/Orange Money sont détectés automatiquement (webhook)
- Le solde est mis à jour instantanément
- Notification envoyée au boutiquier

**Paiements manuels** :
- En cas de problème technique, l'admin peut enregistrer un paiement manuellement
- Preuve requise (capture d'écran, référence transaction)
- Traçabilité dans le journal d'audit

### 6.4 Soldes Sociétés de Livraison

**Description** : Gérer les soldes des sociétés de livraison.

**Liste des soldes** :

| Colonne | Description |
|---------|-------------|
| Société | Nom de la société |
| Solde disponible | Montant dû par la plateforme |
| En attente | Montant des courses non encore créditées |
| Courses ce mois | Nombre de courses |
| Dernier retrait | Date et montant |
| Actions | Voir détail, Ajuster |

**Détail d'un solde société** :
- Historique des courses (crédit)
- Historique des retraits (débit)
- Historique des ajustements
- Graphique d'évolution

**Actions admin** :

| Action | Description |
|--------|-------------|
| Voir historique | Toutes les transactions |
| Ajuster solde | Correction manuelle avec motif |
| Bloquer retrait | Empêcher les retraits (litige en cours) |
| Débloquer | Lever le blocage |

### 6.5 Retraits Sociétés de Livraison

**Description** : Suivi des retraits effectués par les sociétés.

**Liste des retraits** :

| Colonne | Description |
|---------|-------------|
| Date | Date de la demande |
| Société | Nom de la société |
| Montant | Montant demandé |
| Destination | Wave / Orange Money + numéro |
| Statut | En attente, En cours, Effectué, Échoué |
| Actions | Valider, Rejeter, Voir |

**Workflow de retrait** :

```
Demande → Validation auto → Transfert → Effectué
              ↓ (si montant > seuil)
          Validation manuelle
```

**Règles** :
- Retrait < 100 000 FCFA : Automatique et immédiat
- Retrait ≥ 100 000 FCFA : Validation admin requise (sous 24h)
- Frais de transaction : Prélevés sur la marge plateforme (pas sur la société)

**Actions admin** :

| Action | Description |
|--------|-------------|
| Valider | Approuve le retrait (si validation requise) |
| Rejeter | Refuse avec motif (fonds retournés au solde) |
| Forcer | Relancer un transfert échoué |

### 6.6 Transactions et Réconciliation

**Description** : Vue globale de toutes les transactions financières.

**Types de transactions** :

| Type | Source | Impact |
|------|--------|--------|
| Course | Automatique | Boutiquier +, Société +, Plateforme + (marge) |
| Paiement boutiquier | Mobile Money | Boutiquier - |
| Retrait société | Mobile Money | Société - |
| Avoir boutiquier | Admin | Boutiquier - |
| Ajustement | Admin | Variable |

**Réconciliation** :
- Vérification quotidienne des flux Mobile Money
- Alerte si écart détecté
- Rapprochement manuel si nécessaire

### 6.7 Rapports Financiers

**Types de rapports** :

| Rapport | Description |
|---------|-------------|
| Chiffre d'affaires | Total des courses par période |
| Marges | Marge brute et nette (après frais transaction) |
| Soldes en cours | État des soldes boutiquiers et sociétés |
| Flux de trésorerie | Entrées (paiements) vs Sorties (retraits) |
| Frais de transaction | Coût des transactions Mobile Money |

**Périodes** : Jour, Semaine, Mois, Trimestre, Année, Personnalisé

**Export** : PDF, Excel, CSV

---


## 7. Configuration du Système

### 7.1 Gestion des Quartiers

**Description** : Configurer la liste des quartiers de Dakar.

**Données par quartier** :

| Champ | Type | Description |
|-------|------|-------------|
| Code | Texte | Identifiant unique (ex: `plateau`) |
| Nom | Texte | Nom affiché (ex: "Plateau") |
| Zone | Select | Zone géographique (Dakar Centre, Banlieue...) |
| Coordonnées | GPS | Centre du quartier (lat, lng) |
| Actif | Boolean | Quartier disponible ou non |

**Actions** :
- Ajouter un quartier
- Modifier
- Désactiver (ne supprime pas, masque)
- Réactiver

**Import/Export** : CSV

### 7.2 Types de Véhicules

**Description** : Configurer les types de véhicules disponibles.

**Données** :

| Champ | Type | Description |
|-------|------|-------------|
| Code | Texte | Identifiant (ex: `moto`) |
| Nom | Texte | Nom affiché |
| Icône | Emoji/Image | Représentation visuelle |
| Poids max | Number | Capacité en kg |
| Dimensions max | Text | L × l × h en cm |
| Actif | Boolean | Disponible ou non |

### 7.3 Types de Livraison

**Description** : Configurer les types de livraison.

**Données** :

| Champ | Type | Description |
|-------|------|-------------|
| Code | Texte | Identifiant (ex: `express`) |
| Nom | Texte | Nom affiché |
| Délai indicatif | Texte | Ex: "< 1 heure" |
| Délai d'acceptation | Number | Minutes pour accepter |
| Actif | Boolean | Disponible ou non |

### 7.4 Paramètres de Marge

**Description** : Configurer les marges de la plateforme.

**Options** :

| Paramètre | Type | Description |
|-----------|------|-------------|
| Marge par défaut | % | Pourcentage ajouté aux tarifs sociétés |
| Marge par société | % | Marge spécifique par société |
| Marge par type de livraison | % | Majoration express par exemple |
| Montant minimum | FCFA | Marge minimum par course |

### 7.5 Paramètres de Solde et Paiements

**Description** : Configurer les règles de gestion des soldes.

**Seuils boutiquiers** :

| Paramètre | Valeur par défaut | Description |
|-----------|-------------------|-------------|
| Alerte niveau 1 | 50 000 FCFA | Notification dashboard |
| Alerte niveau 2 | 100 000 FCFA | + Email de rappel |
| Alerte niveau 3 | 150 000 FCFA | + SMS de rappel |
| Suspension auto | 200 000 FCFA | Blocage nouvelles courses |

**Retraits sociétés** :

| Paramètre | Valeur par défaut | Description |
|-----------|-------------------|-------------|
| Montant min retrait | 5 000 FCFA | Minimum pour retirer |
| Seuil validation manuelle | 100 000 FCFA | Au-delà, validation admin requise |
| Délai retrait auto | Immédiat | Si < seuil validation |
| Délai retrait manuel | 24h | Si ≥ seuil validation |

**Frais de transaction** :

| Paramètre | Valeur | Description |
|-----------|--------|-------------|
| Frais Wave | ~1% | Prélevés sur marge plateforme |
| Frais Orange Money | ~1.5% | Prélevés sur marge plateforme |
| Frais visibles utilisateur | 0 FCFA | Aucun frais pour les utilisateurs |

### 7.6 Templates de Communication

**Description** : Personnaliser les emails et SMS.

**Templates disponibles** :

| Template | Canal | Déclencheur |
|----------|-------|-------------|
| Bienvenue boutiquier | Email | Validation inscription |
| Bienvenue société | Email | Validation inscription |
| Rejet inscription | Email | Rejet avec motif |
| Facture émise | Email | Nouvelle facture |
| Rappel paiement | Email + SMS | Échéance proche |
| Relance impayé | Email + SMS | Facture en retard |
| Suspension compte | Email + SMS | Suspension |
| Course confirmée (client) | Email + SMS | Nouvelle course |
| Livreur en route (client) | SMS | Statut in_transit |
| Livraison effectuée (client) | Email | Statut delivered |

**Édition** :
- Variables disponibles : `{nom}`, `{reference}`, `{montant}`, `{date}`, etc.
- Prévisualisation avant sauvegarde

---

## 8. Support et Litiges

### 8.1 Tickets de Support

**Description** : Gérer les demandes de support.

**Sources des tickets** :
- Formulaire de contact (site public)
- Dashboard boutiquier (bouton "Aide")
- Page de tracking (client final)
- Création manuelle par admin

**Données d'un ticket** :

| Champ | Type | Description |
|-------|------|-------------|
| N° Ticket | Auto | Identifiant unique |
| Type | Select | Question, Problème technique, Litige, Autre |
| Priorité | Select | Basse, Normale, Haute, Urgente |
| Source | Auto | Boutiquier, Société, Client, Admin |
| Statut | Select | Ouvert, En cours, En attente, Résolu, Fermé |
| Assigné à | Select | Admin responsable |
| Course liée | Select | Si applicable |

**Interface** :
```
┌─────────────────────────────────────────────────────────┐
│  TICKETS DE SUPPORT                          [+ Créer]  │
│  ═══════════════════════════════════════════════════    │
│                                                         │
│  Filtres: [Statut ▼] [Priorité ▼] [Assigné ▼] [🔍]     │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │ 🔴 #TKT-0042 | URGENT                           │    │
│  │ Colis perdu - Course #DEL-12345                 │    │
│  │ Boutiquier: Modou Fashion | il y a 30 min       │    │
│  │ Assigné à: Fatou (Support)                      │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
│  ┌─────────────────────────────────────────────────┐    │
│  │ 🟡 #TKT-0041 | NORMALE                          │    │
│  │ Question sur la facturation                     │    │
│  │ Boutiquier: Tech Store | il y a 2h              │    │
│  │ Assigné à: Non assigné                          │    │
│  └─────────────────────────────────────────────────┘    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 8.2 Gestion d'un Ticket

**Fonctionnalités** :
- Historique des échanges (messages)
- Réponse avec templates ou texte libre
- Pièces jointes
- Notes internes (non visibles par le demandeur)
- Changement de statut
- Assignation / Réassignation
- Lien vers course, boutiquier, société

**Actions rapides** :
- Rembourser (si litige sur course)
- Créditer un avoir
- Suspendre un compte
- Escalader (changer priorité)

### 8.3 Litiges sur Courses

**Description** : Cas spécifique de litige sur une livraison.

**Types de litiges** :

| Type | Description | Résolution type |
|------|-------------|-----------------|
| Colis non livré | Marqué livré mais non reçu | Enquête, remboursement |
| Colis endommagé | Colis abîmé à la réception | Remboursement partiel/total |
| Colis perdu | Colis disparu | Remboursement |
| Retard excessif | Livraison très en retard | Avoir, excuse |
| Mauvaise adresse | Livré à la mauvaise adresse | Relivraison |

**Workflow litige** :
1. Ouverture (par boutiquier, client, ou admin)
2. Investigation (contact livreur, société)
3. Décision (remboursement, rejet, compromis)
4. Clôture avec motif

### 8.4 Statistiques Support

**Indicateurs** :
- Tickets ouverts
- Temps moyen de première réponse
- Temps moyen de résolution
- Tickets par catégorie
- Tickets par admin
- Satisfaction (si enquête post-résolution)

---

## 9. Tableau de Bord Global

### 9.1 KPIs Principaux

**Affichage temps réel** :

| Indicateur | Description |
|------------|-------------|
| Courses aujourd'hui | Nombre total |
| CA aujourd'hui | Chiffre d'affaires |
| Courses en cours | Nombre actuel |
| Livreurs en ligne | Nombre actuel |
| Taux de succès (7j) | % livraisons réussies |
| Tickets ouverts | Nombre de tickets non résolus |

### 9.2 Graphiques

**Visualisations** :
- Évolution des courses (30 derniers jours)
- Répartition par statut (pie chart)
- Top 10 boutiquiers (volume)
- Top 10 sociétés (volume)
- Répartition géographique (heatmap Dakar)
- Heures de pointe (histogramme par heure)

### 9.3 Alertes et Notifications

**Types d'alertes** :

| Alerte | Seuil | Action |
|--------|-------|--------|
| Nouvelle inscription société | Immédiat | Notification dashboard |
| Facture en retard | J+1 | Notification + email recap |
| Ticket urgent | Immédiat | Notification + son |
| Taux d'échec élevé | > 10% sur 24h | Notification |
| Livreur immobile | > 30 min en course | Notification |

---

## 10. Intégrations et API

### 10.1 Connecteurs Sociétés de Livraison

**Description** : Gérer les intégrations API avec les sociétés.

**Par société avec API** :
- Statut de connexion (connecté, erreur, déconnecté)
- Logs des requêtes (succès, erreurs)
- Configuration (clés API, endpoints)
- Test de connexion

### 10.2 Passerelles de Paiement

**Description** : Configurer les intégrations paiement.

**Wave** :
- Clés API (production, sandbox)
- Webhook URL
- Logs des transactions

**Orange Money** :
- Clés API
- Webhook URL
- Logs des transactions

### 10.3 Notifications

**Description** : Configurer les services de notification.

**SMS** :
- Fournisseur (Orange SMS, Twilio, etc.)
- Clés API
- Solde / Crédits restants
- Logs des envois

**Email** :
- Fournisseur SMTP ou API (SendGrid, Mailgun)
- Configuration
- Logs des envois

---

## 11. Exigences Non Fonctionnelles

### 11.1 Performance
- Chargement dashboard < 3 secondes
- Export CSV < 10 secondes (jusqu'à 10 000 lignes)
- Temps réel : latence < 5 secondes

### 11.2 Sécurité
- HTTPS obligatoire
- 2FA obligatoire pour tous les admins
- Sessions sécurisées (JWT avec expiration courte)
- Audit trail complet
- Accès par IP autorisées (optionnel)

### 11.3 Compatibilité
- Navigateurs : Chrome, Firefox, Safari, Edge (dernières versions)
- Responsive : Tablette minimum (pas mobile)

### 11.4 Sauvegarde
- Backup base de données : quotidien
- Rétention : 30 jours minimum
- Test de restauration : mensuel

---

## 12. Annexes

### 12.1 Statuts des Entités

**Boutiquiers** :

| Statut | Description |
|--------|-------------|
| `pending` | En attente de validation email |
| `active` | Compte actif |
| `suspended` | Suspendu (impayé, fraude...) |
| `deleted` | Supprimé (RGPD) |

**Sociétés de livraison** :

| Statut | Description |
|--------|-------------|
| `pending` | En attente de validation admin |
| `active` | Compte actif |
| `suspended` | Suspendu |
| `deleted` | Supprimé |

**Courses** :

| Statut | Description |
|--------|-------------|
| `pending` | En attente de validation boutiquier |
| `confirmed` | Confirmée, en attente d'acceptation société |
| `assigned` | Assignée à un livreur |
| `picked_up` | Colis collecté |
| `in_transit` | En cours de livraison |
| `delivered` | Livrée avec succès |
| `failed` | Échec de livraison |
| `cancelled` | Annulée |

### 12.2 Codes d'Erreur API

| Code | Description |
|------|-------------|
| 400 | Requête invalide |
| 401 | Non authentifié |
| 403 | Non autorisé (permissions) |
| 404 | Ressource non trouvée |
| 409 | Conflit (doublon, état incohérent) |
| 422 | Données invalides |
| 429 | Trop de requêtes (rate limit) |
| 500 | Erreur serveur |

### 12.3 Rôles et Permissions Détaillés

| Permission | Super Admin | Admin | Support | Comptable |
|------------|-------------|-------|---------|-----------|
| Voir boutiquiers | ✓ | ✓ | ✓ | ✓ |
| Valider boutiquiers | ✓ | ✓ | ✗ | ✗ |
| Suspendre boutiquiers | ✓ | ✓ | ✗ | ✗ |
| Supprimer boutiquiers | ✓ | ✗ | ✗ | ✗ |
| Voir sociétés | ✓ | ✓ | ✓ | ✓ |
| Valider sociétés | ✓ | ✓ | ✗ | ✗ |
| Suspendre sociétés | ✓ | ✓ | ✗ | ✗ |
| Supprimer sociétés | ✓ | ✗ | ✗ | ✗ |
| Voir courses | ✓ | ✓ | ✓ | ✓ |
| Modifier courses | ✓ | ✓ | ✓ | ✗ |
| Annuler courses | ✓ | ✓ | ✓ | ✗ |
| Voir factures | ✓ | ✓ | ✗ | ✓ |
| Créer factures | ✓ | ✓ | ✗ | ✓ |
| Enregistrer paiements | ✓ | ✓ | ✗ | ✓ |
| Gérer tickets | ✓ | ✓ | ✓ | ✗ |
| Rembourser | ✓ | ✓ | ✗ | ✓ |
| Config système | ✓ | ✗ | ✗ | ✗ |
| Gérer admins | ✓ | ✗ | ✗ | ✗ |
| Voir audit | ✓ | ✓ | ✗ | ✗ |

