# agentic-coding

Skills Claude Code réutilisables pour coder sur n'importe quel projet — génériques,
sans dépendance à un stack ou un client en particulier.

Le dépôt est une **marketplace de plugins Claude Code** : les skills sont regroupés en
quatre plugins qu'on active projet par projet.

| Plugin | Contenu |
|---|---|
| `agentic-product` | Workflow produit : capture Notion, cadrage de feature, évol UX, raffinement (problème, PRD, pre-mortem, user stories) |
| `agentic-engineering` | Code et tests : TDD, revue de code, diagnostic de bugs, dette technique, stratégie de tests, conflits de merge, création de skills |
| `agentic-database` | Base de données : modélisation, migrations, optimisation, sécurité Supabase |
| `agentic-design` | Design : orchestration, UI front anti-slop, flows et architecture de l'info, fausses interfaces marketing |
| `hallmark` | **Externe** ([Nutlope/hallmark](https://github.com/Nutlope/hallmark)) : pages et sites nouveaux qui n'ont pas l'air générés (voir « Plugins externes ») |
| `impeccable` | **Externe** ([pbakaus/impeccable](https://github.com/pbakaus/impeccable)) : design d'app, critique, audit et finitions (voir « Plugins externes ») |
| `ponytail` | **Externe** ([DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)) : mode « dev senior paresseux », le moins de code possible (voir « Plugins externes ») |
| `mattpocock-skills` | **Externe** ([mattpocock/skills](https://github.com/mattpocock/skills)) : la collection complète de Matt Pocock, grilling, spec et tickets, implémentation (voir « Plugins externes ») |

## Installation

### Dans un projet (recommandé)

Ajouter dans `.claude/settings.json` du projet, puis commit le fichier :

```json
{
  "extraKnownMarketplaces": {
    "agentic-coding": {
      "source": { "source": "github", "repo": "Faustin0124/agentic-coding" }
    }
  },
  "enabledPlugins": {
    "agentic-product@agentic-coding": true,
    "agentic-engineering@agentic-coding": true,
    "agentic-database@agentic-coding": true,
    "agentic-design@agentic-coding": true,
    "hallmark@agentic-coding": true,
    "impeccable@agentic-coding": true
  },
  "env": {
    "IMPECCABLE_NO_UPDATE_CHECK": "1",
    "DO_NOT_TRACK": "1"
  }
}
```

Ce fichier active les plugins **sans les télécharger**
([documentation](https://code.claude.com/docs/en/plugins/install#choose-an-install-scope)) :

- **En local** : une fois par clone, ajouter la marketplace puis installer chaque plugin avec
  `claude plugin install <nom>@agentic-coding --scope project` (commandes ci-dessous).
- **Sessions cloud** (claude.ai/code) : la marketplace déclarée par le dépôt n'est pas ajoutée.
  Ajouter les plugins à son compte sur https://claude.ai/customize/plugins.

Ne garder dans `enabledPlugins` que les plugins utiles au projet. `impeccable` installe
des hooks : le retirer, avec le bloc `env`, pour un projet sans interface. Les deux variables
coupent sa vérification de mise à jour et sa télémétrie (voir « Plugins externes »). `ponytail` n'est pas
dans l'exemple : il change la façon de répondre pour toute la session, à ajouter
(`"ponytail@agentic-coding": true`) seulement si on le veut. `mattpocock-skills` non plus :
il double quatre skills d'`agentic-engineering` (voir « Plugins externes »). Chaque personne doit
d'abord faire confiance au dossier du projet pour que la marketplace soit chargée.

### Pour soi, dans tous ses projets

Dans une session Claude Code :

```
/plugin marketplace add Faustin0124/agentic-coding
/plugin install agentic-product@agentic-coding
```

Ou en ligne de commande : `claude plugin marketplace add Faustin0124/agentic-coding`
puis `claude plugin install agentic-product@agentic-coding` (ajouter `--scope project`
pour écrire dans `.claude/settings.json` du projet courant).

### Utilisation

Les skills se déclenchent seuls quand la demande correspond à leur description. Pour en
appeler un explicitement, préfixer par le nom du plugin : `/agentic-product:feature-scoping`,
`/agentic-engineering:bug-diagnostics`…

**Doublons** : si ton compte claude.ai active déjà des plugins qui contiennent des skills du
même nom (`code-review`, `frontend-design`…), n'active pas les deux versions dans le même
projet, sinon Claude peut prendre la mauvaise.

### Sans plugin (copie à la main)

Copier le dossier d'un skill dans `.claude/skills/` du projet :

```bash
cp -R plugins/<plugin>/skills/<nom-du-skill> /chemin/vers/projet/.claude/skills/
```

La copie ne suit pas les mises à jour du dépôt ; le plugin, si.

## `agentic-product`

| Skill | Usage |
|---|---|
| `product-notes` | Convertit une note en vrac en Epic/User Story structurée dans un backlog Notion, sans base figée |
| `feature-scoping` | Cadrage d'une feature simple en 5 phases, comme `bug-diagnostics` : besoin et taille → ancrage dans le code → impact → plan → ticket (Notion/GitHub/local) |
| `ux-evolution` | Évol d'un parcours ou écran existant : captures + irritants utilisateur → inventaire, causes, 2–3 options, reco v1, prompt Lovable et métriques |
| `product-flow` | Chef d'orchestre pour les sujets moyens à gros : part d'un item du backlog Notion (ou d'un problème brut) et répond à 4 questions, une validation à chaque fois ; Notion fait foi, un brouillon local sert à reprendre |
| `jobs-to-be-done` | Jobs fonctionnels, sociaux et émotionnels derrière le comportement client : bien définir le problème |
| `mom-test` | Guide d'entretien, audit de questions et tri vrai/faux signal dans des transcripts |
| `amazon-working-backwards` | PR/FAQ pour tester si une idée vaut la peine d'être construite avant de spécifier |
| `write-prd` | Point d'entrée PRD : questions ciblées puis génération du spec, avec le flux complet recommandé |
| `craft-spec` | Notes en vrac → PRD structuré (problème, métriques, scope, solution, stories, questions ouvertes) |
| `draft-spec` | Spec détaillé : exploration de solutions, parcours précis, critères d'acceptation testables |
| `pre-mortem` | Imaginer l'échec avant de livrer : risques réels (avec parade), fausses alertes, non-dits |
| `create-user-stories` | PRD → user stories prêtes pour le dev avec critères Given/When/Then |

Les huit skills de `jobs-to-be-done` à `create-user-stories` sont issus de
[amplitude/builder-skills](https://github.com/amplitude/builder-skills) (plugin
`product-skills`), traduits en français et débarrassés de leurs dépendances à Amplitude.

### Workflow produit : de l'idée au dev

`product-notes` capture une idée dans le backlog Notion ; selon sa taille, elle part ensuite vers `feature-scoping`, `ux-evolution` ou `product-flow`, qui la raffine en quatre questions avec une validation à chaque fois :

```
product-notes (capture dans Notion)
        │
        ├─ petite feature ──────────► feature-scoping (5 phases, lit le code → ticket)
        ├─ évol d'un écran existant ► ux-evolution
        │
product-flow ── 0. De quoi parle-t-on ? ──► choisit par où commencer
        │  1. Le problème est réel, ça vaut le coup ?  (mom-test / jobs-to-be-done,
        │                                               amazon-working-backwards si doute)
        │  2. Qu'est-ce qu'on construit ?              (write-prd / craft-spec / draft-spec)
        │  3. Qu'est-ce qui pourrait mal tourner ?     (pre-mortem)
        │  4. Prêt pour le dev ?                       (create-user-stories, puis
        │                                               feature-scoping par story P0)
        ▼
export Notion (Epic puis stories) — Notion fait foi ; brouillon docs/<sujet>.md pour reprendre
```

- Un item de taille Epic est raffiné au niveau Epic (un seul PRD), puis découpé en stories validées avant écriture.
- Pour une **petite feature** (une story, problème connu, pas de nouveau modèle de données), `feature-scoping` fait le cadrage en 5 phases, du besoin au ticket, en lisant le code ; il renvoie vers `product-flow` si le sujet s'avère plus gros.
- Pour faire évoluer un écran ou un parcours **qui existe déjà** (captures + irritants utilisateur), passe directement par `ux-evolution` ; `product-flow` y renvoie aussi depuis son cadrage.
- Chaque skill reste utilisable seul (`/agentic-product:mom-test`, `/agentic-product:pre-mortem`…) sans passer par `product-flow`.
- `ux-evolution` s'appuie sur `product-designer` et `frontend-design` : active aussi `agentic-design` pour en profiter.
- **Prérequis** : le connecteur Notion pour la capture et l'export (`product-notes`, `product-flow`). Sans Notion, `product-flow` fonctionne avec un problème donné en conversation, et son brouillon `docs/<sujet>.md` devient le document de référence.

## `agentic-engineering`

| Skill | Usage |
|---|---|
| `bug-diagnostics` | Diagnostic de bug en 5 phases : triage → cause racine → propagation → plan → ticket (Notion/GitHub/local) |
| `diagnosing-bugs` | Diagnostic de bugs difficiles en 6 phases : boucle de feedback → repro/minimise → hypothèses → instrumentation → fix → nettoyage |
| `tdd` | Boucle red-green-refactor : bons tests vs anti-patterns, seams pré-accordés, un slice à la fois |
| `test-architect` | Stratégie de tests : pyramide de tests, isolation, tests par propriété, quality gates |
| `code-review` | Review du diff sur deux axes indépendants (Standards + baseline Fowler / Spec), lancés en sous-agents parallèles |
| `codebase-design` | Vocabulaire partagé pour les modules "deep" : interface, seam, adapter, leverage, locality |
| `tech-debt-manager` | Audit dette technique (deps, types, code smells, tests, sécurité) → backlog exécutable scoré |
| `resolving-merge-conflicts` | Résout un merge/rebase conflit par conflit en retrouvant l'intention de chaque source, jamais d'`--abort` |
| `skill-creator` | Créer et itérer sur des skills Claude Code |

Les cinq skills `tdd`, `diagnosing-bugs`, `code-review`, `codebase-design` et `resolving-merge-conflicts` viennent de [mattpocock/skills](https://github.com/mattpocock/skills) (bucket `engineering`, skills model-invoked), adaptés ici en enlevant leur dépendance à son propre workflow (tracker d'issues, `/setup-matt-pocock-skills`) pour rester autonomes.

## `agentic-database`

| Skill | Usage |
|---|---|
| `database-schema-design` | Modélisation de données, migrations, relations |
| `database-migrations` | Évolution de schéma sans downtime, rollback |
| `database-optimizer` | Optimisation de perf DB, tuning de requêtes |
| `supabase-security` | RLS, sécurité multi-tenant, tokens Supabase |

## `agentic-design`

| Skill | Usage |
|---|---|
| `design-flow` | Chef d'orchestre : cadrage → `DESIGN.md` → construction → relecture, avec le bon skill à chaque étape et une validation à chaque fois |
| `frontend-design` | UI/composants front anti-slop : lit `design.md` en priorité, sinon infère le goût (dials, anti-clichés, pre-flight) |
| `product-designer` | Flows, architecture de l'info, navigation, code UI structurel — complémentaire de `frontend-design` pour le goût visuel |
| `stageshow` | Fausses interfaces produit pour le marketing (hero, carte de feature, bento, démo animée avec curseur) en React, avec un kit, des exemples et des outils qui filment le résultat |

`stageshow` vient de [benjitaylor/skills](https://github.com/benjitaylor/skills) (version 1.1.1, commit `299140f`), copié tel quel sous licence MIT (voir `plugins/agentic-design/skills/stageshow/LICENSE` et `NOTICE.md` pour les icônes et marques tierces). Pour le mettre à jour, recopier le dossier depuis la source. Le kit demande React 18+ ; la prévisualisation et le filmage demandent Node 20.19+, `npm install` dans le dossier du skill et Chrome.

## Plugins externes

La marketplace référence aussi des plugins d'autres dépôts, sans les copier : l'entrée de
`.claude-plugin/marketplace.json` pointe vers le dépôt GitHub et un commit précis (`sha`),
pour qu'une mise à jour de l'auteur n'arrive jamais sans relecture.

| Plugin | Source | Commit | Usage |
|---|---|---|---|
| `hallmark` | [Nutlope/hallmark](https://github.com/Nutlope/hallmark) (MIT) | `04977e1` (v2.0.0) | Pages et sites **nouveaux** (landing, marketing) : 50 thèmes, vérifications dans un navigateur, relecture par un sous-agent. Ne touche pas un design existant sauf `/hallmark:hallmark redesign <chemin>` ou `audit <chemin>`. |
| `impeccable` | [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0) | `98b3a9d` (v4.13.22) | Écrans d'app, design system, et surtout le design existant : `/impeccable:impeccable critique`, `audit`, `polish`, `document`, `init`… |
| `ponytail` | [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT) | `ebd8654` (v5.3.3) | Mode « dev senior paresseux » : la plus petite modification qui résout toute la tâche, réutiliser l'existant avant d'écrire, finir par ce qui a été laissé de côté. Skills `/ponytail:ponytail [lite\|full\|ultra\|off]`, `ponytail-review`, `ponytail-audit`, `ponytail-debt`, `ponytail-gain`, `ponytail-help`. |
| `mattpocock-skills` | [mattpocock/skills](https://github.com/mattpocock/skills) (MIT) | `f72828b` (v1.3.2) | 27 skills, sans hooks ni serveur MCP. Ceux qu'on n'a pas ailleurs : `grill-me` / `grilling` (interrogatoire serré d'un plan), `grill-with-docs` (idem + ADR et glossaire), `to-spec` et `to-tickets` (conversation → spec → tickets), `implement` / `implement-spec`, `wayfinder` (très gros chantier sur plusieurs sessions), `prototype` (prototype jetable), `domain-modeling`, `improve-codebase-architecture`, `research`, `pr` (corps de PR), `handoff` (passer le relais à une autre session), `retro`, `teach`, `wait-what`, `to-questionnaire`, `wizard`, `writing-for-agents`, `triage`, `ask-matt` (aiguillage). |

**Ce que ponytail installe** (relu sur `ebd8654`) : des hooks Node au démarrage de session,
au lancement d'un sous-agent et à chaque message, qui réinjectent le mode actif. Au démarrage,
il lit la liste des fichiers suivis par git pour donner une carte du projet. Il écrit son état
dans `~/.config/ponytail/` et, par défaut, une ligne par tâche (coût, tokens, tests) dans
`~/.config/ponytail/band/<projet>.csv`. Rien ne sort de la machine sauf si on renseigne
l'option `webhookUrl` (vide par défaut). Il est actif toute la session : « stop ponytail »
ou `/ponytail:ponytail off` pour le couper. Il recoupe en partie `code-review`
(`ponytail-review`) et `tech-debt-manager` (`ponytail-debt`) : les skills agentic-* restent
la référence, ponytail donne un angle « moins de code ».

**À savoir sur mattpocock-skills** (relu sur `f72828b`) :
- **Doublons** : `tdd`, `diagnosing-bugs`, `code-review` et `codebase-design` existent aussi dans
  `agentic-engineering`, en version adaptée sans dépendance à son workflow. Si les deux plugins
  sont actifs, Claude peut prendre l'un ou l'autre : appeler la version voulue avec son préfixe
  (`/agentic-engineering:code-review`). Les versions agentic-* restent la référence.
- **Configuration préalable** : `code-review`, `to-spec`, `to-tickets`, `triage`, `wayfinder` et
  `implement-spec` supposent un tracker d'issues configuré. Lancer une fois
  `/mattpocock-skills:setup-matt-pocock-skills` dans le projet (il écrit sa config dans le dépôt).
- **Recoupements produit** : `to-spec` / `to-tickets` font un travail proche de
  `feature-scoping` et `create-user-stories`, mais publient dans GitHub Issues plutôt que Notion.
  Pour Pradio, Notion reste la source de vérité : garder les skills agentic-product pour le
  cadrage, et piocher `grill-me`, `prototype` ou `handoff` quand ils servent.

**Ce qu'impeccable installe** (relu en partie et testé sur `98b3a9d`, moteur `0.1.57`) : des
hooks au démarrage de session, après chaque édition ou écriture de fichier et en fin de tour.
Ils lancent un moteur binaire, téléchargé au premier usage depuis les releases GitHub de
l'auteur et vérifié par une somme de contrôle présente dans le dépôt. Il écrit dans
`~/.impeccable/`, dans `.impeccable/` du projet et dans `.git/info/exclude`.

- **Réseau** : dans un test isolé, les hooks n'ont tenté aucune connexion. Le chargement du
  contexte contacte impeccable.style pour vérifier la version. Le tirage des directions
  visuelles y va aussi ; `IMPECCABLE_OFFLINE=1` coupe tout.
- **`IMPECCABLE_NO_UPDATE_CHECK=1`** : sans elle, le serveur de l'auteur peut déclarer la
  version trop ancienne et faire proposer `npx impeccable update`, qui installe une version
  non relue, hors du commit figé.
- **Télémétrie** : d'après le code, rien n'est envoyé sans un oui explicite ;
  `DO_NOT_TRACK=1` évite en plus la question.
- **Compte Impeccable** : ne pas s'y connecter. Une fois connecté, et après accord par type
  d'envoi, le moteur peut envoyer `DESIGN.md`, critiques et prototypes.
- **Règles** : elles signalent par exemple la police Inter. Si le design system l'impose,
  ignorer la règle (`hooks ignore-value overused-font inter`).

Non vérifié : tout le code, la correspondance entre le binaire et les sources, le compte, le
mode « live » et la capture dans le navigateur.

Répartition entre skills design (détaillée dans `design-flow`) : `impeccable` pour l'app et
le design existant, `hallmark` pour les nouvelles pages marketing, `stageshow` pour les fausses
captures du produit. `frontend-design` prend le relais quand `impeccable` n'est pas activé.
Les vérifications dans le navigateur de hallmark demandent Node 18+, `puppeteer-core` et Chrome ;
sans eux, ses vérifications statiques tournent quand même.

`taste-skill` a été comparé à `hallmark` en décembre 2026 (une même landing page avec chacun)
et n'a pas été retenu : les deux visent le même besoin, et `hallmark` fournit une base plus
complète.

**Mettre à jour un plugin externe** : relire les changements de l'auteur depuis le commit
figé, puis remplacer le `sha` dans `marketplace.json`.

**Ajouter un plugin externe** : vérifier qu'il a un `.claude-plugin/plugin.json` (ou un dossier
`skills/`), lire ce qu'il installe (hooks, serveurs MCP, scripts), puis ajouter une entrée avec
`"source": { "source": "github", "repo": "<owner>/<repo>", "sha": "<commit complet>" }` et
tester avec `claude plugin install <nom>@agentic-coding`.

## Ajouter un nouveau skill

1. Le placer dans `plugins/<plugin>/skills/<nom-du-skill>/SKILL.md`, dans le plugin qui correspond à son usage.
2. Augmenter `version` dans `plugins/<plugin>/.claude-plugin/plugin.json`, pour que les projets qui l'utilisent récupèrent la mise à jour.
3. Vérifier avec `claude plugin validate .` à la racine du dépôt.
4. L'ajouter au tableau du plugin dans ce README.

Un skill générique développé sur un projet spécifique (ex: Pradio) mérite sa place ici
seulement s'il ne contient aucune référence au projet d'origine (stack précis, noms de
personnes, conventions internes, etc.). Sinon il reste dans le repo du projet.
