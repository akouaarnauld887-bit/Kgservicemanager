# KG SERVICE MANAGER

Application web de gestion multiservices pour KG SERVICE : clients, élèves, formateurs, employés, commandes, coiffure, formations, stocks, finances, publicités et facturation.

## Stack
- React + TypeScript + Vite
- Supabase Auth + PostgreSQL + Row Level Security
- Recharts pour les graphiques
- Tailwind CSS (base) et styles personnalisés

## 1. Prérequis
- Node.js 20 ou plus récent
- Un compte Supabase
- Un compte GitHub

## 2. Installation locale
```bash
npm install
cp .env.example .env.local
```
Ouvrez `.env.local` et remplacez les valeurs :
```env
VITE_SUPABASE_URL=https://VOTRE-PROJET.supabase.co
VITE_SUPABASE_ANON_KEY=VOTRE_CLE_ANON
```
Dans Supabase, ouvrez **SQL Editor**, collez tout le contenu de `supabase/schema.sql`, puis exécutez-le.

Ensuite :
```bash
npm run dev
```
Ouvrez l'adresse locale indiquée par Vite.

## 3. Créer le premier compte
Sur la page de connexion, cliquez sur **Créer le compte propriétaire**. Le déclencheur SQL crée une organisation KG SERVICE et le profil propriétaire lors de l'inscription.

Si la confirmation d'e-mail Supabase est activée, confirmez l'adresse e-mail avant de vous connecter.

## 4. Ajouter le projet sur GitHub
```bash
git init
git add .
git commit -m "Initial KG SERVICE Manager"
git branch -M main
git remote add origin https://github.com/VOTRE-COMPTE/kg-service-manager.git
git push -u origin main
```
Ne poussez jamais `.env.local`, une clé `service_role`, un mot de passe ou des données réelles de clients. Le fichier `.gitignore` exclut déjà `.env.local`.

## 5. Déploiement Vercel
1. Importez le dépôt GitHub dans Vercel.
2. Choisissez le framework **Vite**.
3. Ajoutez `VITE_SUPABASE_URL` et `VITE_SUPABASE_ANON_KEY` dans les variables d'environnement.
4. Lancez le déploiement.
5. Dans Supabase > Authentication > URL Configuration, ajoutez l'URL de votre site dans Site URL et Redirect URLs.

## Fonctionnalités incluses dans cette première base
- Authentification Supabase et profil propriétaire.
- Tableau de bord avec statistiques de base.
- Modules CRUD : clients, élèves, formateurs, employés, services, commandes, rendez-vous coiffure, cours, présences, notes, stocks, recettes, dépenses, publicités et factures.
- Recherche dans les modules.
- Export CSV des listes.
- Interface responsive ordinateur et téléphone.
- Devise FCFA et fuseau Africa/Brazzaville.
- Isolation des données par organisation via RLS.

## Important — périmètre de cette version
Cette livraison est une **base MVP fonctionnelle**, pas encore un ERP final prêt à gérer une entreprise sans vérification. Les formulaires CRUD écrivent dans Supabase après configuration. Les modules de facturation ne génèrent pas encore de PDF, les fichiers photo ne sont pas encore téléversés, les notifications/WhatsApp/SMS et l'assistant Gemini ne sont pas encore connectés. Le suivi des paiements et des stocks doit être renforcé avant usage comptable réel.

Les comptes élèves, formateurs et employés doivent être créés via une fonction serveur sécurisée (Supabase Edge Function + service_role) pour être rattachés à la même organisation. Ne jamais faire cette opération avec une clé secrète dans le frontend.

## Conseils avant production
- Tester les politiques RLS avec plusieurs comptes.
- Ajouter une Edge Function pour inviter les membres et attribuer les rôles.
- Ajouter Supabase Storage avec des buckets privés pour les portraits et documents.
- Implémenter les PDF de factures/reçus.
- Ajouter des sauvegardes automatiques et une politique de conservation.
- Faire vérifier la sécurité et les calculs financiers avant de traiter des données réelles.
