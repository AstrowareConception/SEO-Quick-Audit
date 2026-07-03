# Spécifications techniques

## Objectif du document

Ce document décrit la cible technique du MVP `SEO Quick Audit`. Il sert de référence de conception pour l’étudiant et de base de validation pour le tuteur. L’objectif n’est pas de figer une architecture industrielle, mais de définir une implémentation simple, cohérente et réaliste pour 4 semaines.

## Principes techniques structurants

- **application full-stack unique** avec `Next.js` ;
- **interface en `React`** pour la saisie et l’affichage du rapport ;
- **analyse effectuée côté serveur** pour contourner les restrictions CORS ;
- **aucune base de données dans le MVP** ;
- **validation stricte des entrées** avec `Zod` ;
- **parsing HTML** avec `Cheerio` ;
- **UI rapide à produire** avec `Tailwind CSS` et `DaisyUI`.

## Stack cible

### Frameworks et langage

- `Next.js`
- `React`
- `TypeScript`

### UI

- `Tailwind CSS`
- `DaisyUI`

### Analyse et validation

- `Cheerio`
- `Zod`

### Visualisation optionnelle MVP+

- `Recharts` pour représenter un score ou une répartition des résultats, si le temps le permet.

## Architecture cible

```mermaid
graph LR
  User[Utilisateur] --> UI[Interface React]
  UI --> API[POST /api/analyze]
  API --> Fetch[Service de récupération HTML]
  Fetch --> Parser[Parser Cheerio]
  Parser --> Rules[Moteur de règles SEO]
  Rules --> Score[Calcul du score]
  Score --> Response[Rapport JSON]
  Response --> UI
```

## Découpage logique recommandé

### 1. Interface utilisateur

Responsabilités :

- afficher le formulaire de saisie d’URL ;
- gérer les états de l’interface ;
- envoyer la requête d’analyse ;
- afficher le rapport ou les erreurs.

### 2. Route API d’analyse

Responsabilités :

- recevoir et valider la requête ;
- orchestrer la récupération HTML ;
- déclencher le parsing ;
- exécuter les règles ;
- calculer le score et la synthèse ;
- renvoyer une réponse structurée.

### 3. Service de récupération HTML

Responsabilités :

- exécuter la requête HTTP côté serveur ;
- récupérer le statut, l’URL finale et le corps HTML ;
- détecter les cas d’échec simples ;
- exposer un format exploitable par le parseur.

### 4. Parser SEO

Responsabilités :

- charger le HTML dans `Cheerio` ;
- extraire les données brutes utiles aux règles ;
- centraliser les sélecteurs HTML ;
- éviter que chaque règle reparcoursse inutilement tout le document.

### 5. Moteur de règles

Responsabilités :

- appliquer des contrôles élémentaires à partir des données extraites ;
- produire des résultats homogènes ;
- associer un code, une catégorie, un statut et une sévérité à chaque règle.

### 6. Calcul du score

Responsabilités :

- convertir les résultats de règles en score global ;
- pondérer les catégories ;
- produire un total simple, pédagogique et stable.

## Flux d’exécution attendu

1. L’utilisateur saisit une URL dans l’interface.
2. Le client appelle `POST /api/analyze`.
3. La route valide la charge utile avec `Zod`.
4. Le serveur récupère le HTML de la page cible.
5. Le parseur extrait les données SEO utiles.
6. Le moteur applique les règles MVP.
7. Le calculateur produit score et synthèse.
8. La route renvoie un rapport JSON au client.
9. Le client affiche le rapport formaté.

## Contrat API indicatif

### Endpoint

```ts
POST /api/analyze
```

### Requête

```json
{
  "url": "https://example.com/page"
}
```

### Validation attendue

- `url` obligatoire ;
- type `string` ;
- format URL valide ;
- protocole `http` ou `https`.

### Réponse de succès

```json
{
  "url": "https://example.com/page",
  "finalUrl": "https://example.com/page",
  "statusCode": 200,
  "score": 72,
  "summary": {
    "passed": 8,
    "warnings": 4,
    "errors": 3
  },
  "categories": {
    "metadata": 3,
    "headings": 2,
    "images": 2,
    "links": 2,
    "content": 1,
    "technical": 2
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

### Réponse d’erreur fonctionnelle

```json
{
  "error": {
    "code": "INVALID_URL",
    "message": "L’URL fournie est invalide.",
    "details": null
  }
}
```

## Modèle de données logique du rapport

### Request model

```ts
type AnalyzeRequest = {
  url: string;
};
```

### Result model

```ts
type SeoRuleResult = {
  code: string;
  category: "metadata" | "headings" | "images" | "links" | "content" | "technical";
  status: "success" | "warning" | "error" | "info";
  severity: "low" | "medium" | "high";
  message: string;
  recommendation?: string;
  details?: Record<string, unknown>;
};
```

### Response model

```ts
type AnalyzeResponse = {
  url: string;
  finalUrl?: string;
  statusCode?: number;
  score: number;
  summary: {
    passed: number;
    warnings: number;
    errors: number;
  };
  categories: Record<string, number>;
  results: SeoRuleResult[];
};
```

## Règles MVP à implémenter techniquement

### Métadonnées

- `TITLE_PRESENT`
- `TITLE_LENGTH`
- `META_DESCRIPTION_PRESENT`
- `META_DESCRIPTION_LENGTH`
- `CANONICAL_PRESENT`
- `ROBOTS_META_PRESENT`
- `HTML_LANG_PRESENT`
- `OPEN_GRAPH_PRESENT`
- `TWITTER_CARDS_PRESENT`

### Titres

- `H1_PRESENT`
- `H1_UNIQUE`
- `HEADING_STRUCTURE`

### Images

- `IMAGES_ALT_MISSING`
- `IMAGES_ALT_EMPTY`
- `IMAGES_DIMENSIONS_MISSING`

### Liens

- `LINKS_INTERNAL_EXTERNAL_COUNT`
- `LINKS_EMPTY_TEXT`
- `LINKS_GENERIC_ANCHOR`
- `LINKS_NOFOLLOW_PRESENT`

### Contenu

- `CONTENT_WORD_COUNT`
- `CONTENT_LONG_PARAGRAPHS`
- `CONTENT_LOW_TEXT_VOLUME`

### Technique

- `HTTP_STATUS_OK`
- `HTTPS_USED`
- `VIEWPORT_PRESENT`
- `FAVICON_PRESENT`
- `JSONLD_PRESENT`
- `ROBOTS_TXT_PRESENT`
- `SITEMAP_PRESENT`

## Recommandations de structure de code

Exemple de découpage possible :

```text
src/
  app/
    page.tsx
    api/
      analyze/
        route.ts
  components/
    analyze-form.tsx
    report-summary.tsx
    report-results.tsx
  lib/
    seo/
      fetch-page.ts
      parse-document.ts
      score-report.ts
      rules/
        metadata.ts
        headings.ts
        images.ts
        links.ts
        content.ts
        technical.ts
    schemas/
      analyze-request.ts
      analyze-response.ts
```

Ce découpage reste indicatif. L’important est de séparer clairement :

- la validation d’entrée ;
- la récupération distante ;
- l’extraction HTML ;
- la logique métier ;
- le rendu UI.

## Contraintes non fonctionnelles

- temps de réponse raisonnable sur des pages publiques standard ;
- messages d’erreur explicites ;
- cohérence des statuts et des sévérités ;
- code structuré de manière à faciliter l’ajout de nouvelles règles ;
- aucun besoin d’infrastructure de base de données pour le MVP.

## Sécurité et robustesse minimales

- valider strictement l’URL d’entrée ;
- limiter les réponses à des contenus HTML ;
- prévoir un timeout réseau ;
- éviter les messages d’erreur bruts côté utilisateur ;
- ne pas exécuter de JavaScript tiers côté serveur.

## Arbitrages techniques assumés

- pas de `Prisma` dans le MVP malgré l’idée initiale, car il n’y a pas de base de données ;
- pas de `Playwright` dans le MVP, car le rendu JS complet serait trop coûteux pour 4 semaines ;
- `Recharts` reste optionnel pour ne pas retarder la livraison d’un rapport textuel clair ;
- la détection de `robots.txt` et `sitemap.xml` peut rester simple et indicative.

## Critères d’acceptation techniques

- la stack `Next.js`, `React`, `TypeScript`, `Tailwind CSS`, `DaisyUI`, `Cheerio` et `Zod` est explicitement cadrée ;
- l’analyse est décrite comme un flux serveur ;
- le contrat `POST /api/analyze` est défini ;
- le format des résultats SEO est homogène et exploitable ;
- la séparation entre MVP et futures extensions techniques est claire.