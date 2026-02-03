## 1 Choix d'Architecture Front-end : `type` vs `class` vs `interface`

Cette section explique les choix techniques réalisés côté **React + TypeScript**, notamment l'utilisation de `type` à la place des `class` et des `interface`.

### 1.1 Du Constructeur (Classe) au Type : Pourquoi ce passage ?

Dans une approche orientée objet classique (Java, C#), on manipule des **classes** avec des constructeurs.

**Ancienne approche (Classe)**
```ts
const data = new DashboardData(...)
```

En React avec TypeScript, on adopte plutôt une approche fonctionnelle basée sur des **types** et des objets littéraux.

**Nouvelle approche (Type)**
```ts
const data: DashboardData = { ... }
```

#### Avantages de cette approche

**Sérialisation native**  
Les données reçues depuis une API sont en **JSON**, donc déjà sous forme d’objets simples.  
Avec des classes, il faut ré-instancier chaque objet après un `fetch`.  
Avec des `type`, le JSON correspond déjà exactement à la structure attendue.

**Légèreté (Bundle Size)**  
Les classes génèrent du code JavaScript (constructeurs, prototypes, méthodes).  
Les `type` disparaissent complètement à la compilation TypeScript → JavaScript.  
➡ L’application finale est donc plus légère.

**Immuabilité (clé en React)**  
En React, on évite de modifier un objet existant. On crée plutôt une nouvelle version :
```ts
setData(prev => ({ ...prev, value: "new" }))
```
Les objets typés avec `type` s’intègrent parfaitement à cette logique.  
Les classes, au contraire, encouragent souvent la mutation :
```ts
data.value = "new" // ❌ Mauvaise pratique en React
```

---

### 1.2 Pourquoi `type` plutôt que `interface` ?

Les deux permettent de décrire des formes d’objets en TypeScript, mais `type` est aujourd’hui souvent préféré dans les projets modernes.

| Caractéristique | `type` | `interface` |
|-----------------|--------|-------------|
| Syntaxe | `export type User = { ... }` | `export interface User { ... }` |
| Union de types |  Possible (`type A = B | C`) |  Impossible |
| Types calculés (Omit, Pick…) |  Très naturel |  Plus limité |
| Extension | Via intersections (`&`) | Via `extends` |
| Déclaration ouverte |  Fermée |  Autorise le *Declaration Merging* |

#### Pourquoi `type` est utilisé dans ce projet

**Flexibilité**  
Exemple utilisé dans le projet :
```ts
type CreateUser = Omit<UserEntity, "id">
```
Ces manipulations de types sont plus naturelles avec `type`.

**Cohérence**  
Certains objets métier comme des *Value Objects* (`StatColor`, etc.) nécessitent `type` (notamment pour les unions de valeurs).  
Utiliser `type` partout apporte une cohérence visuelle et conceptuelle.

**Clarté architecturale**  
Un `type` agit comme un **contrat fermé**.  
Une `interface` peut être enrichie ailleurs dans le code sans qu’on le voie immédiatement (*declaration merging*), ce qui peut créer des bugs subtils dans une architecture propre (*Clean Architecture*).