# Guide détaillé : Structure interne d’une Feature

Ce document explique le rôle précis de chaque dossier au sein d’une **feature (module)** en **Clean Architecture**.

📌 **Exemple utilisé** : Feature **Agenda** → Action **Créer un rendez-vous**

---

## 1. `/domain` — Le cœur du métier

C’est la couche **la plus importante**.

- Elle **ne dépend de rien** (ni React, ni Next.js, ni API)
- 100 % **TypeScript pur**
- Elle contient les **règles métier**

### Ce qu’on y trouve

- **Entities** : objets métier + validations internes
- **Interfaces (Ports)** : contrats que l’infrastructure devra respecter

---

### Exemple concret

#### Entity

**Fichier** : `src/features/agenda/domain/entities/Appointment.ts`

```ts
export class Appointment {
  constructor(
    public readonly id: string,
    public readonly title: string,
    public readonly date: Date,
    public readonly durationInMinutes: number
  ) {
    // Règle métier pure
    if (durationInMinutes <= 0) {
      throw new Error("Un rendez-vous doit durer au moins 1 minute");
    }
  }

  // Logique métier
  get endTime(): Date {
    return new Date(this.date.getTime() + this.durationInMinutes * 60000);
  }
}
```

#### Repository (Interface)

**Fichier** : `src/features/agenda/domain/repositories/AppointmentRepository.ts`

```ts
import { Appointment } from "../entities/Appointment";

// Définition du besoin, pas de l’implémentation
export interface AppointmentRepository {
  save(appointment: Appointment): Promise<void>;
  findById(id: string): Promise<Appointment | null>;
}
```

### Pourquoi ?

Si demain :
- vous changez de base de données
- vous remplacez Next.js par React Native
- vous modifiez l’API

➡️ **Ce dossier ne change jamais**.

---

## 2. `/application` — Le chef d’orchestre

Cette couche contient les **Use Cases** (cas d’utilisation).

- Elle sait **quoi faire**
- Elle délègue **comment le faire** aux repositories

### Ce qu’on y trouve

- Une classe par action utilisateur
  - `CreateAppointment`
  - `CancelAppointment`

---

### Exemple concret

**Fichier** : `src/features/agenda/application/useCases/CreateAppointmentUseCase.ts`

```ts
import { Appointment } from "../../domain/entities/Appointment";
import { AppointmentRepository } from "../../domain/repositories/AppointmentRepository";

export class CreateAppointmentUseCase {
  constructor(private readonly appointmentRepo: AppointmentRepository) {}

  async execute(
    title: string,
    date: Date,
    duration: number
  ): Promise<Appointment> {
    // 1. Création de l’entité (validation métier incluse)
    const newAppointment = new Appointment(
      crypto.randomUUID(),
      title,
      date,
      duration
    );

    // 2. Persistance
    await this.appointmentRepo.save(newAppointment);

    return newAppointment;
  }
}
```

### Pourquoi ?

- Logique **testable unitairement**
- Possibilité d’injecter un **MockRepository**
- Aucun appel réseau lors des tests

---

## 3. `/infrastructure` — La plomberie

C’est la couche **technique**.

- API
- Base de données
- Fetch / Axios
- Mapping DTO ↔ Entity

### Ce qu’on y trouve

- Implémentations concrètes des repositories
- Mappers
- Appels HTTP

---

### Exemple concret

**Fichier** : `src/features/agenda/infrastructure/repositories/ApiAppointmentRepository.ts`

```ts
import { Appointment } from "../../domain/entities/Appointment";
import { AppointmentRepository } from "../../domain/repositories/AppointmentRepository";

export class ApiAppointmentRepository implements AppointmentRepository {
  async save(appointment: Appointment): Promise<void> {
    const dto = {
      id: appointment.id,
      title: appointment.title,
      start_at: appointment.date.toISOString(),
      duration: appointment.durationInMinutes,
    };

    const response = await fetch('/api/agenda', {
      method: 'POST',
      body: JSON.stringify(dto),
    });

    if (!response.ok) throw new Error("Erreur serveur");
  }

  async findById(id: string): Promise<Appointment | null> {
    return null; // Mapping inverse à implémenter
  }
}
```

### Pourquoi ?

Si l’API change (`start_at` → `startDate`) :

➡️ **Un seul fichier est modifié**

---

## 4. `/presentation` — L’interface utilisateur

C’est la couche **React**.

- Affiche les données
- Capture les actions utilisateur

### Ce qu’on y trouve

- Components (Screens, Forms)
- Hooks personnalisés
- ViewModels (optionnel)

---

### Exemple concret

**Fichier** : `src/features/agenda/presentation/components/CreateAppointmentForm.tsx`

```tsx
"use client";

import { useState } from "react";
import { CreateAppointmentUseCase } from "../../application/useCases/CreateAppointmentUseCase";
import { ApiAppointmentRepository } from "../../infrastructure/repositories/ApiAppointmentRepository";

export function CreateAppointmentForm() {
  const [title, setTitle] = useState("");

  const handleSubmit = async () => {
    const repo = new ApiAppointmentRepository();
    const useCase = new CreateAppointmentUseCase(repo);

    try {
      await useCase.execute(title, new Date(), 60);
      alert("Succès !");
    } catch (e: any) {
      alert(e.message);
    }
  };

  return (
    <div className="p-4 border rounded">
      <input value={title} onChange={e => setTitle(e.target.value)} />
      <button onClick={handleSubmit}>Créer RDV</button>
    </div>
  );
}
```

---

## Comparaison : Spaghetti vs Clean Architecture

### ❌ Approche Spaghetti

```tsx
export default function Page() {
  const [title, setTitle] = useState("");

  const submit = async () => {
    if (title.length === 0) return alert("Erreur");

    await fetch('/api/rdv', {
      method: 'POST',
      body: JSON.stringify({ title }),
    });
  };
}
```

**Problèmes** :
- Métier mélangé à l’UI
- Impossible à tester
- Fort couplage API / React

---

### ✅ Approche Clean Architecture

- **Domain** : Un RDV a un titre et une date
- **Application** : Je veux créer un RDV
- **Infrastructure** : Je le sauvegarde via HTTP
- **Presentation** : J’affiche un formulaire

### Avantages

1. Design change → `presentation`
2. Règle métier change → `domain`
3. API change → `infrastructure`

---

## Conclusion

Ce découpage permet :
- une **architecture scalable**
- un **travail en équipe serein**
- des **tests fiables**
- une maintenance long terme

C’est la base des projets professionnels complexes.

