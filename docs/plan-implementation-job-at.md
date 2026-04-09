# Plan d'implémentation — JOB-AT
## Plateforme régionale d'emploi pour l'Abitibi-Témiscamingue

**Date :** 9 avril 2026
**Auteur :** CJEAO
**Étude de faisabilité :** `docs/superpowers/specs/2026-04-08-etude-faisabilite-job-at.md`

---

## Contexte

Le CJEAO paie 2-5k$/an pour Jobstat, une plateforme d'affichage d'emploi externe. Les 5 CJE de la région (CJEAO, CJE Amos, CJEAE, Carrefour Rouyn-Noranda, CJET) n'ont aucun outil commun, et le marché de l'emploi régional est fragmenté sur 5+ plateformes (Jobstat, Jobillico, Indeed, Guichet-Emplois, Zone Abitibi).

**Objectif :** Développer JOB-AT, un portail régional d'emploi multi-tenant, développé en interne par Seb (CJEAO), pour centraliser les offres d'emploi, valoriser les employeurs, et produire du contenu régional. Lancement visé : octobre 2026.

---

## Stack technique

| Composante | Technologie |
|-----------|-------------|
| Frontend | Next.js 15 (App Router) + React + TypeScript |
| Styles | Tailwind CSS |
| Base de données | Supabase (PostgreSQL + Auth + Storage + RLS) |
| Hébergement | Vercel |
| Recherche | PostgreSQL Full-Text Search (français) |
| Analytics | Plausible ou Vercel Analytics |
| Images | Supabase Storage (buckets publics) |

---

## Phase 0 : Bootstrap du projet (3 jours)

- Initialiser le projet Next.js 15 + TypeScript + Tailwind + ESLint
- Créer le projet Supabase (instance production)
- Lier le repo Git à Vercel
- Établir la structure de dossiers :

```
src/
├── app/
│   ├── (public)/          # Pages publiques
│   ├── (admin)/           # Dashboard CJE
│   ├── (super-admin)/     # Super admin
│   ├── auth/              # Login, callback
│   └── api/               # Routes API
├── components/
│   ├── ui/                # Design system (Button, Card, Input, Badge)
│   ├── layout/            # Header, Footer, MobileNav, Sidebar
│   ├── jobs/              # Composants emploi
│   ├── employers/         # Composants employeurs
│   ├── articles/          # Composants éditoriaux
│   └── admin/             # Composants admin
├── lib/
│   ├── supabase/          # Clients (browser, server, admin) + types
│   ├── utils.ts
│   ├── constants.ts       # MRC, secteurs, types d'emploi
│   └── schemas.ts         # Validation Zod
└── hooks/
```

- Configurer les helpers Supabase (`@supabase/ssr`) pour server + client
- Layout de base (header, footer, responsive nav placeholder)

---

## Phase 1 : Schéma BD + Auth + Multi-tenant (5-6 jours)

### 1a. Schéma de base de données

Tables principales :

| Table | Rôle | Colonnes clés |
|-------|------|---------------|
| **mrc** | Les 5 MRC | slug, name, description, hero_image_url |
| **organization** | Les 5 CJE | mrc_id, name, slug, logo_url |
| **category** | ~20 secteurs | slug, name, icon, sort_order |
| **user_profile** | Étend auth.users | organization_id, role (super_admin/admin/editor) |
| **employer** | Profils entreprises | organization_id, mrc_id, profile_tier (free/essentiel/visibilite/partenaire) |
| **job** | Offres d'emploi | organization_id, employer_id, mrc_id, category_id, listing_tier (free/featured/premium), search_vector |
| **article** | Contenu éditorial | organization_id, article_type (article/portrait/conseil/actualite) |
| **sponsorship** | Commandites sections | section_slug, employer_id, dates actives |
| **analytics_event** | Suivi (append-only) | event_type, entity_type, entity_id |

**Recherche full-text :**
- Trigger PL/pgSQL sur `job` : search_vector = setweight(title, 'A') || setweight(description, 'B')
- Index GIN sur search_vector
- Requête avec `websearch_to_tsquery('french', ...)`

**Fichier :** `supabase/migrations/001_initial_schema.sql`

### 1b. Politiques RLS (multi-tenant)

Principe : `organization_id` est la clé de tenant sur chaque table de données.

- **Public SELECT** : jobs/employers/articles publiés, mrc, categories
- **Org-scoped ALL** : admins/editors ne voient/modifient que les données de leur CJE
- **Super-admin bypass** : vérifié via `user_profile.role = 'super_admin'`
- **Analytics** : INSERT anonyme (public), SELECT org-scopé

**Fichier :** `supabase/migrations/002_rls_policies.sql`

### 1c. Authentification

- Supabase Auth email/password (staff CJE seulement)
- `src/middleware.ts` : protège `/(admin)` et `/(super-admin)`
- `src/app/auth/login/page.tsx` + `src/app/auth/callback/route.ts`
- Redirection par rôle après login

### 1d. Données de base (seed)

- 5 MRC, 5 organisations, ~20 catégories
- 1 super admin + 5 admins test
- **Fichier :** `supabase/seed.sql`

---

## Phase 2 : Dashboard Admin — CRUD (10-12 jours)

C'est la colonne vertébrale. Les admins doivent pouvoir entrer des données pour alimenter le site.

### 2a. Layout admin + navigation (1.5 jours)
- Sidebar : Emplois, Employeurs, Articles, Statistiques
- Header avec nom de l'organisation et MRC
- `src/app/(admin)/layout.tsx`

### 2b. Gestion des emplois (3 jours)
- Liste avec filtres de statut, recherche, pagination
- Formulaire création/édition : title, employer, category, job_type, description (markdown), salaire, apply_url, listing_tier, status
- Server Actions pour CRUD + publish/archive
- Validation Zod
- **Fichiers :** `src/app/(admin)/emplois/` (page.tsx, nouveau/page.tsx, [id]/page.tsx)

### 2c. Gestion des employeurs (3 jours)
- Liste + CRUD complet
- Upload d'images (logo, cover) via Supabase Storage
- Composant `ImageUpload.tsx` réutilisable
- Buckets : `employer-logos`, `employer-covers`
- **Fichiers :** `src/app/(admin)/employeurs/`

### 2d. Gestion des articles (2.5 jours)
- Liste avec filtres type/statut + CRUD
- Éditeur markdown avec preview
- Upload d'image de couverture
- **Fichiers :** `src/app/(admin)/articles/`

### 2e. Statistiques admin (1 jour)
- Stats agrégées pour l'organisation : emplois actifs, vues, clics, top employeurs
- Cartes numériques (graphiques simples si le temps le permet)

---

## Phase 3 : Site public — Emplois + Employeurs (10-12 jours)

### 3a. Page d'accueil (2 jours)
- Hero avec barre de recherche
- Compteurs : X emplois, Y employeurs, 5 MRC
- Emplois en vedette (premium/featured)
- Employeurs vedettes
- Accès rapide par MRC (5 cartes)
- Derniers articles
- Bannière commandite
- **Fichier :** `src/app/(public)/page.tsx`

### 3b. Répertoire d'emplois avec recherche + filtres (3 jours)
- **Filtres dans l'URL** (SEO + partage) : `?q=&mrc=&categorie=&type=&salaire_min=`
- Server Component qui lit `searchParams` et query Supabase directement
- Sidebar filtres (desktop) / drawer (mobile)
- Cards emploi avec traitement visuel premium
- Emplois premium/featured épinglés en haut des résultats
- Pagination
- Full-text search PostgreSQL (français)
- **Fichier :** `src/app/(public)/emplois/page.tsx`

### 3c. Page détail d'un emploi (2 jours)
- `generateMetadata()` dynamique pour SEO
- JSON-LD `JobPosting` (compatible Google for Jobs)
- Contenu markdown rendu, infos employeur, bouton postuler
- Emplois reliés en sidebar
- Compteur de vues (server action fire-and-forget)
- Partage social (copier lien, Facebook, LinkedIn)
- **Fichier :** `src/app/(public)/emplois/[slug]/page.tsx`

### 3d. Répertoire + pages employeurs (3 jours)
- Grille d'employeurs filtrable par MRC
- Page profil : logo, cover, description, culture, emplois actifs
- Contenu conditionnel selon le tier (visibilite: galerie/vidéo, partenaire: badge + homepage)
- JSON-LD `Organization`
- **Fichiers :** `src/app/(public)/employeurs/page.tsx`, `[slug]/page.tsx`

---

## Phase 4 : Pages MRC + Contenu éditorial + SEO (6-7 jours)

### 4a. Pages par MRC (2 jours)
- Route : `src/app/(public)/mrc/[slug]/page.tsx`
- Contenu : hero MRC, emplois récents, employeurs locaux, articles reliés
- SEO : "emploi abitibi-ouest", "emploi rouyn-noranda" = termes de recherche stratégiques
- `generateStaticParams()` pour les 5 MRC

### 4b. Section articles (2.5 jours)
- Liste avec filtres par type (article, portrait, conseil, actualité) et MRC
- Page article complète : markdown rendu, image couverture, auteur, articles reliés
- JSON-LD `Article`
- **Fichiers :** `src/app/(public)/articles/page.tsx`, `[slug]/page.tsx`

### 4c. Infrastructure SEO (1.5 jours)
- `src/app/sitemap.ts` — Sitemap dynamique (emplois, employeurs, articles, MRC, pages statiques)
- `src/app/robots.ts`
- `src/app/api/og/route.tsx` — Images Open Graph dynamiques via `next/og`
- Canonical URLs, breadcrumbs structured data

---

## Phase 5 : Super Admin + Monétisation (5-6 jours)

### 5a. Dashboard super admin (2 jours)
- Stats globales, breakdown par MRC
- Gestion des organisations (activer/désactiver CJE)
- Gestion des utilisateurs (créer, désactiver, changer de rôle)
- **Fichiers :** `src/app/(super-admin)/`

### 5b. Gestion commandites + premium (2 jours)
- CRUD commandites (sections sponsorisées)
- Gestion des tiers emplois et employeurs (upgrade, expiry dates)
- **Fichiers :** `src/app/(super-admin)/commandites/`, `premium/`

### 5c. Analytiques globales (1.5 jours)
- Requêtes sur `analytics_event` agrégées par date, MRC, type
- Graphiques : vues dans le temps, top emplois, activité par MRC

---

## Phase 6 : Polish, Performance, Tests (5-6 jours)

### 6a. Design system + polish (2 jours)
- Thème Tailwind final (couleurs régionales, typographie)
- Audit responsive (mobile, tablette, desktop)
- États de chargement (skeletons), états vides, erreurs
- Notifications toast pour actions admin

### 6b. Performance (1.5 jours)
- `next/image` partout + config `remotePatterns` pour Supabase Storage
- ISR avec `revalidate = 300` (5 min) + revalidation on-demand via webhook Supabase
- `src/app/api/revalidate/route.ts`
- Vérification des index DB

### 6c. Automatisation expiration (0.5 jour)
- pg_cron ou Edge Function : expirer les emplois et réinitialiser les tiers premium

### 6d. Tests + corrections (2 jours)
- QA manuelle de tous les flux (login, CRUD, navigation publique, recherche, filtres)
- Vérification RLS (connexion comme différents admins CJE — confirmer l'isolation)
- Validation SEO (Google Rich Results Test, sitemap)
- Tests mobile sur vrais appareils

---

## Échéancier résumé

| Phase | Description | Jours | Dates cibles (2026) |
|-------|-------------|-------|---------------------|
| 0 | Bootstrap | 3 | 2-4 juin |
| 1 | Schéma + Auth + RLS | 5-6 | 5-12 juin |
| 2 | Admin CRUD | 10-12 | 15 juin - 3 juillet |
| 3 | Public: Emplois + Employeurs | 10-12 | 4-21 juillet |
| 4 | MRC + Articles + SEO | 6-7 | 22 juillet - 1 août |
| 5 | Super Admin + Monétisation | 5-6 | 4-11 août |
| 6 | Polish + Performance + QA | 5-6 | 12-22 août |
| Buffer | Overflow | 3-5 | 22-29 août |
| **Total** | | **47-54 + buffer** | **13 semaines** |

**Septembre 2026 :** Beta avec les 5 CJE, peuplement des données, contenu éditorial initial
**Octobre 2026 :** Lancement public + campagne de promotion régionale

---

## Décisions architecturales clés

### 1. Multi-tenant via `organization_id` + RLS
Chaque table porte `organization_id`. Les politiques RLS de Supabase isolent les données par CJE. Le rôle super_admin contourne l'isolation. C'est le pattern le plus simple pour 5 tenants.

### 2. Filtres dans l'URL (pas de state client)
Tous les filtres de recherche d'emploi vivent dans les `searchParams` de l'URL. Le page `/emplois` est un Server Component qui lit les params et query Supabase directement. Avantages : SEO indexable, URLs partageables, pas de state management côté client.

### 3. Monétisation comme attributs
Le statut premium/featured vit comme colonnes sur `job` et `employer` (`listing_tier`, `profile_tier`) avec dates d'expiration. Les commandites ont leur propre table car c'est une relation différente (au niveau de la section, pas de l'entité).

### 4. Markdown pour le contenu
Descriptions d'emploi et articles stockés en TEXT (Markdown). Rendu avec `react-markdown`. Pas de WYSIWYG complexe en V1 — le staff CJE peut apprendre le Markdown de base, un éditeur plus riche viendra en V2.

### 5. Server Components par défaut
Toutes les pages publiques sont des Server Components. Client Components uniquement où l'interactivité est nécessaire (filtres, nav mobile, upload images, éditeur markdown). Bundle JS minimal, pages rapides.

### 6. Analytics append-only
Table `analytics_event` simple en append-only. Compteurs de vues dénormalisés sur les entités (`view_count`). La table d'événements fournit l'analyse détaillée pour les dashboards. Suffisant pour le volume prévu (milliers d'événements/mois).

---

## Vérification end-to-end

Pour valider que tout fonctionne :

1. Se connecter comme admin CJEAO → créer un employeur → créer une offre → publier
2. Vérifier que le site public affiche l'offre avec les bons filtres
3. Se connecter comme admin d'un autre CJE → confirmer qu'il **ne voit PAS** l'offre du CJEAO en admin
4. Vérifier le JSON-LD sur une page emploi avec Google Rich Results Test
5. Tester la recherche full-text en français
6. Vérifier le sitemap dynamique
7. Tester sur mobile (responsive)
8. Tester les tiers premium (affichage visuel différencié)

---

## Fonctionnalités V2+ (futures)

- Candidature en ligne (upload CV)
- Alertes emploi par courriel
- Intégration API avec Emploi-Québec / Guichet-Emplois
- Application mobile (PWA)
- Tableau de bord marché du travail régional (données agrégées)
- Module d'attraction / immigration (portrait de la région pour candidats hors-AT)

---

*Ce plan accompagne l'étude de faisabilité JOB-AT. Les deux documents sont destinés à guider le développement et à servir de base de discussion avec les partenaires CJE.*
