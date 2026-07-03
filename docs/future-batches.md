# Lots d’évolution post-MVP

## Objectif du document

Ce document formalise les évolutions à envisager après la livraison du MVP. Il permet de protéger le périmètre des 4 semaines tout en conservant une vision claire de la suite possible du produit.

## Principes de priorisation

Chaque lot est évalué selon :

- sa valeur produit ;
- sa difficulté technique ;
- ses dépendances vis-à-vis du MVP ;
- son impact sur l’architecture.

## Vue d’ensemble des lots

| Lot | Intitulé | Valeur produit | Difficulté | Dépendances clés |
| --- | --- | --- | --- | --- |
| Lot 1 | Sauvegarde des analyses et historique | Élevée | Moyenne | Base de données, modèle d’analyse |
| Lot 2 | Analyse multi-pages via sitemap | Élevée | Moyenne à forte | File d’exécution, parsing de sitemap |
| Lot 3 | Exports et partage | Moyenne | Moyenne | Rapport stable, formats de sortie |
| Lot 4 | Liens cassés et contrôles réseau étendus | Moyenne à élevée | Forte | Multiples requêtes réseau |
| Lot 5 | Métriques SEO avancées | Moyenne | Forte | Règles plus riches, arbitrage métier |
| Lot 6 | Rendu JavaScript avec Playwright | Élevée sur certains sites | Forte | Infrastructure navigateur, coûts d’exécution |

## Lot 1 — Sauvegarde des analyses et historique

### Objectif

Permettre à l’utilisateur de conserver les audits dans le temps pour comparer l’évolution d’une page ou d’un site.

### Contenu possible

- base de données relationnelle ;
- table des analyses ;
- table des résultats détaillés ;
- historique des audits par URL ;
- affichage de la date, du score et du résumé de chaque analyse.

### Valeur produit

- forte valeur pour le suivi d’amélioration ;
- rend l’outil plus utile au quotidien ;
- ouvre la voie à la comparaison temporelle.

### Difficulté

- moyenne, car nécessite un modèle de données, des migrations, une stratégie de lecture/écriture et une UI d’historique.

### Dépendances

- stabilité du format de rapport ;
- décision de stack de persistance, par exemple `Prisma` avec `SQLite` ou `PostgreSQL`.

### Priorité

**Priorité 1** après MVP.

## Lot 2 — Analyse d’un site entier via sitemap

### Objectif

Étendre l’outil de l’analyse mono-page à une vision plus globale du site.

### Contenu possible

- saisie d’une URL de sitemap ;
- lecture et parsing de `sitemap.xml` ;
- récupération d’un ensemble d’URLs ;
- exécution séquentielle ou batchée des audits ;
- synthèse site-wide par page, catégorie et score moyen.

### Valeur produit

- très forte, car rapproche l’outil d’un usage réel de diagnostic global.

### Difficulté

- moyenne à forte, car le volume de requêtes augmente et le temps d’analyse devient un sujet important.

### Dépendances

- moteur d’analyse page stable ;
- idéalement persistance pour stocker les résultats ;
- éventuellement gestion de file ou limitation de débit.

### Priorité

**Priorité 2** après mise en place de l’historique.

## Lot 3 — Exports et partage de rapports

### Objectif

Permettre à l’utilisateur de conserver ou transmettre un audit.

### Contenu possible

- export JSON ;
- export PDF ;
- impression d’un rapport ;
- lien de partage si une base de données existe.

### Valeur produit

- utile pour les présentations, démonstrations et échanges.

### Difficulté

- moyenne, selon le niveau de finition attendu.

### Dépendances

- modèle de rapport stabilisé ;
- composants UI suffisamment homogènes.

### Priorité

**Priorité 3**.

## Lot 4 — Contrôles avancés des liens et du réseau

### Objectif

Enrichir l’audit avec des vérifications plus coûteuses mais plus concrètes.

### Contenu possible

- détection de liens cassés ;
- suivi des redirections par lien ;
- mesure plus fine des codes de réponse ;
- contrôle renforcé des ressources externes.

### Valeur produit

- importante pour la qualité technique d’un site ;
- particulièrement utile en audit plus complet.

### Difficulté

- forte, car cela multiplie les appels réseau et la complexité des échecs possibles.

### Dépendances

- gestion robuste des timeouts et erreurs ;
- éventuellement exécution asynchrone plus évoluée.

### Priorité

**Priorité 4**.

## Lot 5 — Métriques SEO plus avancées

### Objectif

Affiner l’intelligence métier du rapport au-delà des contrôles de surface.

### Contenu possible

- fréquence de termes ;
- analyse plus poussée des paragraphes ;
- score par catégorie ;
- densité de contenu ;
- contrôles structuraux plus détaillés.

### Valeur produit

- intéressante, mais à manier avec prudence pour éviter des conclusions trop affirmatives.

### Difficulté

- forte, car il faut définir des règles crédibles, interprétables et pédagogiques.

### Dépendances

- base de règles bien conçue ;
- stratégie claire de communication des limites.

### Priorité

**Priorité 5**.

## Lot 6 — Analyse des pages fortement rendues en JavaScript avec Playwright

### Objectif

Permettre l’analyse de pages dont le HTML initial est insuffisant pour produire un audit fiable.

### Contenu possible

- lancement d’un navigateur automatisé ;
- attente du rendu ;
- récupération du DOM final ;
- audit sur HTML rendu.

### Valeur produit

- très élevée pour certains sites modernes ;
- permet de couvrir des cas impossibles avec un simple fetch HTML.

### Difficulté

- forte, à cause de la lourdeur d’exécution, de la consommation de ressources et de la complexité des environnements.

### Dépendances

- MVP parfaitement stable ;
- architecture capable de supporter des traitements plus lents ;
- éventuellement infrastructure dédiée.

### Priorité

**Priorité 6**.

## Ordre recommandé d’implémentation

1. sauvegarde des analyses et historique ;
2. analyse multi-pages via sitemap ;
3. export et partage ;
4. liens cassés et contrôles réseau étendus ;
5. métriques avancées ;
6. rendu JavaScript avec `Playwright`.

## Dépendances d’architecture à anticiper

- introduction d’une base de données ;
- refonte partielle du format de stockage ;
- besoin possible de tâches longues ou asynchrones ;
- mécanismes de limitation et de fiabilité réseau ;
- éventuelle séparation plus nette entre UI, API et moteur d’analyse.

## Règle de gouvernance produit

Une évolution future ne doit être engagée que si :

- le MVP est stable ;
- son intérêt utilisateur est clair ;
- son coût technique est compris ;
- elle n’introduit pas une dette disproportionnée par rapport à la valeur attendue.