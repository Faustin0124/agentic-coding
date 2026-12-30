---
name: design-flow
description: Chef d'orchestre du design d'un écran, d'un parcours, d'une app ou d'un site, du cadrage à la relecture. Choisit le bon skill à chaque étape (product-designer pour les parcours, impeccable pour l'app et le design existant, hallmark pour les nouvelles pages marketing, stageshow pour les fausses captures), avec une validation à chaque fois, pour que deux skills design ne travaillent pas sur la même chose. Déclencheurs : "designe cette feature", "on part de zéro sur l'interface", "quel skill design utiliser", "du cadrage à l'écran fini", "refais le design de", "prépare le design du produit".
---

# Design Flow

**De la demande à l'écran vérifié, en quatre étapes.**

Ce skill orchestre, il ne fait pas le travail des autres. Ici on décide **quel skill prend la main, quand passer à la suite, et ce qui fait foi**.

## Qui fait quoi

| Besoin | Skill | Plugin |
|---|---|---|
| Quels écrans, quels parcours, quelle navigation | `product-designer` | `agentic-design` |
| Écran d'app, dashboard, design system, critique, audit, retouche d'un design existant | `impeccable` | `impeccable` (externe) |
| **Nouvelle** landing page ou nouveau site marketing | `hallmark` | `hallmark` (externe) |
| Fausse capture du produit, démo animée pour le marketing | `stageshow` | `agentic-design` |

Règles de répartition :
- **Un seul skill de goût par écran.** Ne combine pas `impeccable`, `hallmark` et `frontend-design` sur la même page.
- **Design existant** (retouche, critique, audit) → `impeccable`, même pour un site marketing. `hallmark` n'y touche que si l'utilisateur le nomme.
- **`impeccable` n'est pas activé dans le projet** → utilise `frontend-design` à sa place, et dis-le.
- **`hallmark` n'est pas activé** → propose de l'activer, sinon utilise `frontend-design`.
- L'utilisateur nomme un skill → on suit son choix.

## Ce qui fait foi

`design.md` / `DESIGN.md` à la racine : quand il existe, il l'emporte sur les goûts par défaut de tous les skills. Une règle de design system propre au projet passe avant lui si le projet le dit.

## Parcours

Commence à l'étape utile : une retouche va directement à l'étape 4.

### Étape 1. Cadrer
Qui utilise l'écran, pour faire quoi, et est-ce nouveau ou existant ? Ne pose que les questions dont la réponse manque. Pour plusieurs écrans ou un parcours, appelle `product-designer`.

> **Validation 1.** La liste des écrans ou des pages, leur rôle, et le skill choisi pour chacun.

### Étape 2. Poser le design system
S'il n'y a pas de `DESIGN.md` :
- code existant → `/impeccable:impeccable document` pour le tirer du code ;
- projet neuf → `/impeccable:impeccable init`.

Passe cette étape pour une page isolée et jetable.

> **Validation 2.** Le `DESIGN.md`, ou la décision de s'en passer.

### Étape 3. Construire
Un écran ou une page à la fois, avec le skill choisi à l'étape 1. Pour une page marketing qui montre le produit, `hallmark` construit la page et `stageshow` les fausses captures.

> **Validation 3.** Une capture de chaque écran, en desktop et en mobile.

### Étape 4. Relire et finir
- App ou design existant : `/impeccable:impeccable critique`, puis `audit` (accessibilité, performance, responsive), puis `polish`.
- Page construite avec `hallmark` : sa propre vérification fait partie de sa construction. `/hallmark:hallmark audit <chemin>` pour une seconde lecture.

> **Validation 4.** Ce qui a été corrigé, et ce qui reste à faire.
