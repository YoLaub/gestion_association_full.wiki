# Architecture Modulaire (Feature-First)

## Avec Clean Architecture

Cette structure permet de séparer les responsabilités par domaine métier (**Features**) tout en respectant les principes de la **Clean Architecture**.  
Compatible **Next.js 16+**.

---

## Structure des dossiers

```txt
/src
├── /app                   # Routes Next.js & API Endpoints
│   ├── /api               # Route Handlers
│   │   └── /auth          # Ex: NextAuth endpoints
│   ├── /auth              # Pages de login/register
│   ├── /agenda            # Pages protégées
│   └── /admin             # Pages protégées par rôle
│
├── /features              # Cœur métier découpé par modules
│   ├── /auth              # Feature transverse
│   │   ├── /domain        # User, Role, Permissions (Entities)
│   │   ├── /application   # LoginUseCase, CheckPermissionUseCase
│   │   ├── /infrastructure# NextAuth config, Adapters
│   │   └── /presentation  # LoginForm, ProtectedRoute
│   │
│   ├── /agenda
│   │   ├── /domain
│   │   ├── /application
│   │   ├── /infrastructure
│   │   └── /presentation
│   │
│   └── /boutique
│
├── /shared                # Code réutilisable entre les modules
│   ├── /components        # UI Kit
│   ├── /hooks             # Hooks génériques
│   └── /utils             # Fonctions utilitaires
│
└── /lib                   # Config outils tiers (Prisma, Firebase, etc.)
```

---

## Pourquoi cette approche ?

### 1. Isolation des domaines
Chaque équipe est responsable de son dossier dans `/features`.  
Une modification dans la feature **Boutique** n’impacte pas la feature **Agenda**.

### 2. Couplage faible
Les modules ne doivent pas importer directement le code interne d’un autre module.

**Règle d’or :**  
Un module peut consommer :
- la couche `presentation`
- les `entities`

Mais **jamais** les implémentations `infrastructure` d’un autre module.

### 3. Facilité de navigation
Tout le code lié à une feature est regroupé au même endroit, ce qui facilite la prise en main par un nouveau développeur.

---

## Le cas spécial : l’Authentification (Feature transverse)

L’authentification est une feature utilisée par toutes les autres.

### Principes
1. **Définition**  
   Tout ce qui concerne la connexion, l’inscription et les rôles reste dans `/features/auth`.

2. **Exposition**  
   Le module Auth expose des **Hooks** ou **Services** simples à consommer.

### Exemple d’utilisation dans la feature Agenda

```ts
// features/agenda/presentation/AgendaScreen.tsx
import { useAuth } from '@/features/auth/presentation/hooks/useAuth';

export function AgendaScreen() {
  const { user, hasRole } = useAuth();

  if (!hasRole('ADMIN')) {
    return <p>Accès refusé</p>;
  }

  return <div>Bienvenue dans l'agenda, {user.name}</div>;
}
```

---

## Détail des couches d’une Feature

### `/domain`
Logique métier pure.
- **Entities** : modèles de données (ex: `Product.ts`)
- **Repositories (interfaces)** : contrats d’accès aux données

### `/application`
Cas d’utilisation.
- Exemples : `AddProductToCart.ts`, `LoginUser.ts`
- Orchestration entre le domaine et les repositories

### `/infrastructure`
Implémentation technique.
- Repositories concrets (API, Prisma, Firebase, etc.)
- Mappers (API → Entities)

### `/presentation`
UI et logique côté React.
- Composants
- Hooks appelant les Use Cases

---

## Gestion des API (Route Handlers)

Les fichiers `route.ts` dans `/app/api/...` jouent le rôle de **contrôleurs HTTP**.

**Aucune logique métier ne doit s’y trouver.**

### Exemple : `/app/api/agenda/route.ts`

```ts
import { NextResponse } from 'next/server';
import { CreateEventUseCase } from '@/features/agenda/application/CreateEventUseCase';
import { AgendaRepositoryImpl } from '@/features/agenda/infrastructure/AgendaRepositoryImpl';

const agendaRepository = new AgendaRepositoryImpl();
const createEventUseCase = new CreateEventUseCase(agendaRepository);

export async function POST(request: Request) {
  try {
    const body = await request.json();
    const newEvent = await createEventUseCase.execute(body);

    return NextResponse.json(newEvent, { status: 201 });
  } catch (error) {
    return NextResponse.json({ error: 'Erreur création' }, { status: 400 });
  }
}
```

---

## Gestion des routes (Spécificité Next.js 16)

Dans Next.js 16, les paramètres sont **asynchrones**.

### Exemple : `/app/boutique/[id]/page.tsx`

```ts
import { ProductDetailScreen } from '@/features/boutique/presentation/screens/ProductDetailScreen';

interface PageProps {
  params: Promise<{ id: string }>;
}

export default async function Page({ params }: PageProps) {
  const resolvedParams = await params;
  return <ProductDetailScreen productId={resolvedParams.id} />;
}
```

