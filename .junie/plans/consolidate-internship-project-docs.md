---
sessionId: session-260703-191504-cldb
---

# Requirements

### Overview & Goals
Transformer `docs/first-idea.md` en un dossier de lancement complet pour un sujet de stage de 4 semaines autour de **SEO Quick Audit / SEO Check**, destiné à un étudiant autonome.

Le livrable sera un ensemble de fichiers `.md` structurés, exploitables pour cadrer le projet avant démarrage : vision produit, MVP, spécifications fonctionnelles, spécifications techniques, backlog priorisé, découpage Scrum en 4 sprints d’une semaine, critères d’auto-évaluation et ressources.

### Source actuelle
Le projet ne contient actuellement qu’un dossier `docs` avec `docs/first-idea.md`. Ce fichier décrit déjà :

- le principe d’une application d’analyse SEO simplifiée à partir d’une URL ;
- une analyse côté serveur via route API Next.js pour éviter les limites CORS ;
- les familles d’indicateurs SEO : balises principales, titres, images, liens, contenu, aspects techniques ;
- un exemple de rapport avec score, points positifs, erreurs et avertissements ;
- une première idée de périmètre sur 4 semaines ;
- une option de base de données, mais le besoin utilisateur précise que le MVP doit fonctionner **sans base de données** ;
- une stack envisageable : `Next.js`, `React`, `Cheerio`, `Zod`, `Recharts`, export PDF/JSON, etc.

### Scope
#### In Scope
- Produire une documentation projet complète en Markdown.
- Définir un **MVP réaliste** : analyse d’une seule page, génération de statistiques SEO de premier niveau, sans persistance en base de données.
- Structurer les évolutions futures par lots : analyse depuis sitemap, sauvegarde des statistiques, analyses plus poussées, métriques supplémentaires, export, historique, analyse de liens cassés, rendu JS via Playwright, etc.
- Définir une analyse fonctionnelle détaillée : personas, objectifs, parcours, règles métier, limites, cas d’erreur.
- Définir des spécifications techniques alignées avec la stack demandée : `React`, `Next.js`, `Tailwind CSS`, `DaisyUI`, API côté serveur, parsing HTML avec `Cheerio`, validation avec `Zod`.
- Hiérarchiser les user stories selon une logique MVP / Should / Could / Later.
- Décrire 4 sprints d’une semaine avec objectifs, livrables attendus, tâches détaillées, critères d’acceptation, bonus et auto-évaluation.
- Fournir une liste de ressources utiles et de ressources à produire par l’étudiant.

#### Out of Scope
- Implémenter l’application ou créer/modifier le code source applicatif.
- Ajouter une base de données dans le MVP.
- Transformer immédiatement le sujet en clone de Semrush, Ahrefs ou Screaming Frog.
- Garantir une analyse SEO exhaustive ou officielle : le score restera un indicateur pédagogique interne.

### Functional Requirements
- Le dossier doit permettre à un étudiant de comprendre :
  - le problème à résoudre ;
  - le périmètre exact du MVP ;
  - les fonctionnalités attendues ;
  - les règles d’analyse SEO de premier niveau ;
  - les contraintes techniques ;
  - le déroulé Scrum sur 4 semaines ;
  - comment s’auto-évaluer chaque semaine.
- Les sprints doivent être suffisamment détaillés pour alimenter un lancement projet sans nécessiter un recadrage quotidien.
- Les améliorations post-MVP doivent être séparées clairement du MVP pour éviter la dérive de périmètre.

### Proposed Markdown Deliverables
- `docs/README.md` — index du dossier de cadrage et ordre de lecture.
- `docs/project-brief.md` — sujet de stage consolidé, contexte, objectifs, périmètre et livrables.
- `docs/functional-analysis.md` — analyse fonctionnelle poussée.
- `docs/mvp-scope.md` — définition précise du MVP sans base de données et limites assumées.
- `docs/technical-specifications.md` — architecture Next.js / React / Tailwind / DaisyUI et contrats API.
- `docs/user-stories.md` — backlog hiérarchisé et priorisé.
- `docs/scrum-sprints.md` — 4 sprints d’une semaine avec découpage détaillé, objectifs, attendus, bonus et auto-évaluation.
- `docs/future-batches.md` — lots d’amélioration après MVP.
- `docs/resources.md` — ressources utiles, documentation technique et ressources à produire.

# Technical Design

### Current Documentation State
Le seul fichier identifié est `docs/first-idea.md`. Il sert de matière première et contient déjà les grandes idées métier et techniques : analyse d’une URL, récupération HTML côté serveur, règles SEO, scoring, rapport et limites.

La nouvelle documentation consolidera ce contenu dans plusieurs fichiers spécialisés plutôt que de surcharger `first-idea.md`.

### Key Decisions
- **Documentation découpée par usage** : un fichier par angle de cadrage (`brief`, analyse fonctionnelle, specs techniques, backlog, sprints, ressources) pour faciliter la lecture par l’étudiant, le tuteur et l’évaluateur.
- **MVP sans base de données** : le MVP analysera une page et affichera un rapport immédiat en mémoire côté serveur/client. La persistance sera explicitement classée en lot futur.
- **Analyse serveur obligatoire** : l’analyse HTML sera décrite comme une route API Next.js, conformément à `first-idea.md`, afin d’éviter les blocages CORS côté navigateur.
- **Règles SEO explicites et pédagogiques** : chaque règle aura une intention, une méthode de calcul, une sévérité possible et une recommandation utilisateur.
- **Scrum sur 4 sprints d’une semaine** : chaque sprint aura un objectif produit, des user stories associées, un découpage précis, des attendus vérifiables, des bonus et une grille d’auto-évaluation.

### Proposed Documentation Structure
```text
docs/
  first-idea.md                 # source initiale conservée
  README.md                     # index du dossier de cadrage
  project-brief.md              # sujet de stage complet
  functional-analysis.md        # analyse fonctionnelle détaillée
  mvp-scope.md                  # périmètre MVP sans base de données
  technical-specifications.md   # specs techniques et architecture cible
  user-stories.md               # backlog priorisé
  scrum-sprints.md              # 4 sprints détaillés
  future-batches.md             # évolutions post-MVP
  resources.md                  # ressources utiles et à produire
```

### Target Technical Architecture to Document
La documentation technique décrira une architecture cible cohérente avec la demande :

```mermaid
graph LR
  User[Utilisateur] --> UI[Next.js React UI]
  UI --> API[Route API analyse]
  API --> Fetch[Fetch HTML]
  Fetch --> Parser[Cheerio parser]
  Parser --> Rules[Moteur de règles SEO]
  Rules --> Report[Rapport JSON]
  Report --> UI
```

### Technical Content to Include
- Stack : `Next.js`, `React`, `TypeScript`, `Tailwind CSS`, `DaisyUI`, `Cheerio`, `Zod`, éventuellement `Recharts`.
- Architecture applicative cible :
  - formulaire de saisie d’URL ;
  - route serveur d’analyse ;
  - service de récupération HTML ;
  - parseur SEO ;
  - moteur de règles ;
  - calcul de score ;
  - rendu du rapport.
- Contrat API indicatif :
```ts
POST /api/analyze

Request:
{
  "url": "https://example.com/page"
}

Response:
{
  "url": "https://example.com/page",
  "statusCode": 200,
  "score": 72,
  "summary": {
    "passed": 8,
    "warnings": 4,
    "errors": 3
  },
  "results": [
    {
      "code": "TITLE_LENGTH",
      "category": "metadata",
      "status": "warning",
      "severity": "medium",
      "message": "Le titre comporte 68 caractères.",
      "recommendation": "Viser environ 30 à 60 caractères."
    }
  ]
}
```
- Catégories de règles MVP :
  - métadonnées principales ;
  - structure des titres ;
  - images ;
  - liens ;
  - contenu textuel simple ;
  - indicateurs techniques simples.

### Risks & Mitigations
- **Périmètre trop large pour 4 semaines** : isoler strictement le MVP sans base de données et reporter sitemap, historique et analyses avancées.
- **Pages non analysables** : documenter les limites : anti-bot, pages très JS, authentification, délais réseau, redirections.
- **Score mal interprété** : préciser qu’il s’agit d’un score interne d’aide au diagnostic, pas d’une vérité SEO officielle.
- **Autonomie de l’étudiant** : fournir des critères d’acceptation, checklists, ressources et auto-évaluations à chaque sprint.

# Testing

### Validation Approach
La validation portera sur la qualité et l’exploitabilité des fichiers Markdown produits, pas sur l’exécution d’une application.

### Documentation Checks
- Vérifier que chaque fichier `.md` annoncé existe dans `docs/`.
- Vérifier que le MVP est clairement défini comme : analyse d’une page, statistiques de premier niveau, aucune base de données.
- Vérifier que la base de données, l’historique et les analyses multi-pages sont classés en améliorations futures.
- Vérifier que les 4 sprints d’une semaine sont détaillés avec :
  - objectif ;
  - user stories concernées ;
  - tâches ou sous-livrables ;
  - critères d’acceptation ;
  - bonus ;
  - auto-évaluation.
- Vérifier que la stack technique demandée apparaît explicitement : `React`, `Next.js`, `Tailwind CSS`, `DaisyUI`.
- Vérifier que les ressources utiles et les ressources à produire sont listées.

### Acceptance Criteria
- Le dossier peut être remis tel quel à un étudiant pour lancer le stage.
- Le tuteur peut suivre l’avancement grâce aux sprints et critères d’acceptation.
- Les limites et exclusions du MVP sont suffisamment claires pour éviter la dérive de périmètre.
- Les évolutions post-MVP sont priorisées et séparées du travail des 4 semaines.

# Delivery Steps

### ✓ Step 1: Consolider le sujet de stage et le périmètre MVP
Le sujet de stage est formalisé avec un périmètre MVP clair, réaliste et sans base de données.

- Créer `docs/README.md` comme point d’entrée du dossier documentaire.
- Créer `docs/project-brief.md` avec le contexte, la problématique, les objectifs pédagogiques, les livrables et les limites.
- Créer `docs/mvp-scope.md` pour cadrer précisément le MVP : analyse d’une URL, extraction HTML serveur, statistiques SEO de premier niveau, rapport immédiat sans persistance.
- Reprendre et organiser les éléments utiles de `docs/first-idea.md` sans dupliquer inutilement tout le contenu brut.

### ✓ Step 2: Rédiger l’analyse fonctionnelle complète
L’analyse fonctionnelle décrit précisément les utilisateurs, parcours, règles métier et comportements attendus.

- Créer `docs/functional-analysis.md` avec personas, besoins, objectifs utilisateur et parcours principal.
- Décrire les familles d’analyses : métadonnées, titres, images, liens, contenu et aspects techniques simples.
- Définir les états du rapport : score, points conformes, erreurs, avertissements et recommandations.
- Décrire les cas d’erreur : URL invalide, page inaccessible, timeout, contenu non HTML, redirections, site bloquant l’analyse.
- Ajouter les limites fonctionnelles à communiquer clairement à l’utilisateur.

### ✓ Step 3: Définir les spécifications techniques et le backlog priorisé
Les choix techniques et les user stories sont documentés de façon directement exploitable pour le développement.

- Créer `docs/technical-specifications.md` avec la stack `Next.js`, `React`, `TypeScript`, `Tailwind CSS`, `DaisyUI`, `Cheerio` et `Zod`.
- Décrire l’architecture cible : interface React, route API Next.js, récupération HTML serveur, parsing, moteur de règles, scoring et rendu du rapport.
- Documenter les contrats indicatifs de la route `POST /api/analyze` et du modèle de résultat SEO.
- Créer `docs/user-stories.md` avec des user stories hiérarchisées par priorité : `Must`, `Should`, `Could`, `Later`.
- Relier les user stories au MVP et aux évolutions futures pour faciliter l’arbitrage.

### ✓ Step 4: Construire le plan Scrum détaillé sur 4 sprints
Le projet est découpé en 4 sprints d’une semaine avec objectifs, attendus, bonus et auto-évaluation.

- Créer `docs/scrum-sprints.md` avec un sprint 1 orienté cadrage, maquette, setup et premier formulaire.
- Détailler un sprint 2 orienté récupération HTML serveur, validation URL et premières règles d’analyse.
- Détailler un sprint 3 orienté rapport utilisateur, scoring, catégorisation des résultats et expérience UI.
- Détailler un sprint 4 orienté finalisation, robustesse, documentation, démonstration et bonus éventuels.
- Pour chaque sprint, inclure les objectifs, user stories, tâches détaillées, livrables, critères d’acceptation, bonus et grille d’auto-évaluation.

### ✓ Step 5: Documenter les évolutions futures et les ressources
Les lots post-MVP et les supports d’autonomie sont prêts pour guider la suite du projet.

- Créer `docs/future-batches.md` avec les lots suivants : analyse site entier via sitemap, sauvegarde des statistiques, historique, exports, liens cassés, métriques avancées, analyse JS avec Playwright.
- Prioriser ces lots selon valeur produit, difficulté et dépendances techniques.
- Créer `docs/resources.md` avec les ressources utiles : documentation Next.js, React, Tailwind CSS, DaisyUI, Cheerio, Zod, SEO technique, accessibilité et gestion de projet Scrum.
- Lister les ressources à produire par l’étudiant : schémas d’architecture, exemples de rapports, jeux d’URLs de test, journal de bord, démonstration finale.
- Relire la cohérence globale entre tous les fichiers Markdown pour éviter contradictions et chevauchements.