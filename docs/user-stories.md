# User stories priorisées

## Objectif du document

Ce backlog priorisé sert à piloter le stage avec une logique d’arbitrage claire. Les stories sont regroupées par priorité `Must`, `Should`, `Could` et `Later` afin de sécuriser le MVP avant d’envisager des évolutions.

## Règles de lecture

- `Must` : indispensable pour livrer le MVP.
- `Should` : important, mais possible après le cœur du MVP.
- `Could` : amélioration utile si le planning le permet.
- `Later` : hors périmètre des 4 semaines, à documenter pour la suite.

## Must — MVP indispensable

### US-01 — Saisir une URL

**En tant qu’** utilisateur
**Je veux** saisir l’URL d’une page web
**Afin de** lancer un audit SEO.

**Valeur**

- point d’entrée obligatoire du produit.

**Critères d’acceptation**

- un champ de saisie est présent ;
- un bouton permet de lancer l’analyse ;
- l’URL vide ou mal formée est refusée.

### US-02 — Valider l’URL avant traitement

**En tant qu’** utilisateur
**Je veux** être informé immédiatement si mon URL est invalide
**Afin de** corriger ma saisie sans attendre un échec serveur.

**Critères d’acceptation**

- la validation s’effectue avant l’analyse ;
- un message clair est affiché ;
- seuls `http` et `https` sont acceptés.

### US-03 — Lancer une analyse côté serveur

**En tant qu’** utilisateur
**Je veux** que la page soit analysée côté serveur
**Afin de** contourner les limites CORS du navigateur.

**Critères d’acceptation**

- l’analyse n’est pas effectuée directement depuis le navigateur ;
- la route serveur tente de récupérer le HTML distant ;
- les erreurs réseau sont gérées.

### US-04 — Obtenir un audit des métadonnées

**En tant qu’** utilisateur
**Je veux** vérifier les balises SEO principales
**Afin de** repérer rapidement les absences ou anomalies les plus visibles.

**Critères d’acceptation**

- le rapport couvre `title`, meta description, canonical, robots, `lang`, Open Graph et Twitter Cards ;
- chaque point est restitué avec un statut.

### US-05 — Obtenir un audit de la structure des titres

**En tant qu’** utilisateur
**Je veux** visualiser si la hiérarchie de titres est cohérente
**Afin de** corriger les problèmes de structure éditoriale.

**Critères d’acceptation**

- présence de `h1` vérifiée ;
- unicité de `h1` vérifiée ;
- incohérences simples détectées.

### US-06 — Obtenir un audit des images

**En tant qu’** utilisateur
**Je veux** savoir si mes images sont correctement renseignées
**Afin de** détecter les `alt` manquants ou vides.

**Critères d’acceptation**

- nombre d’images total affiché ;
- images sans `alt` remontées ;
- `alt` vides signalés.

### US-07 — Obtenir un audit des liens

**En tant qu’** utilisateur
**Je veux** identifier mes liens internes, externes et peu descriptifs
**Afin de** améliorer la navigation et le balisage éditorial.

**Critères d’acceptation**

- liens internes et externes comptés ;
- liens sans texte repérés ;
- ancres génériques simples signalées.

### US-08 — Obtenir un audit de contenu simple

**En tant qu’** utilisateur
**Je veux** obtenir des indicateurs de volume textuel
**Afin de** détecter un contenu potentiellement trop faible ou mal structuré.

**Critères d’acceptation**

- un nombre approximatif de mots est calculé ;
- les paragraphes trop longs peuvent être signalés ;
- un contenu très faible peut déclencher un avertissement.

### US-09 — Obtenir un audit de signaux techniques simples

**En tant qu’** utilisateur
**Je veux** voir quelques indicateurs techniques clés
**Afin de** compléter le diagnostic global.

**Critères d’acceptation**

- statut HTTP remonté ;
- HTTPS vérifié ;
- viewport, favicon, JSON-LD, `robots.txt` et `sitemap.xml` vérifiés lorsque possible.

### US-10 — Consulter un rapport synthétique et détaillé

**En tant qu’** utilisateur
**Je veux** voir un rapport clair
**Afin de** comprendre mes priorités de correction.

**Critères d’acceptation**

- un score global est affiché ;
- un résumé compte succès, avertissements et erreurs ;
- les résultats détaillés sont listés avec recommandations.

### US-11 — Être informé des erreurs d’analyse

**En tant qu’** utilisateur
**Je veux** comprendre pourquoi une analyse a échoué
**Afin de** savoir si je peux corriger le problème.

**Critères d’acceptation**

- les cas d’URL invalide, page inaccessible, timeout et contenu non HTML sont distingués ;
- les messages restent compréhensibles.

## Should — important après le cœur du MVP

### US-12 — Afficher les catégories du rapport

**En tant qu’** utilisateur
**Je veux** voir les résultats regroupés par catégories
**Afin de** lire plus facilement l’audit.

### US-13 — Afficher davantage de détails par règle

**En tant qu’** utilisateur
**Je veux** comprendre pourquoi une règle a échoué
**Afin de** corriger plus précisément le problème.

### US-14 — Indiquer les redirections observées

**En tant qu’** utilisateur
**Je veux** savoir si la page auditée redirige
**Afin de** interpréter correctement le diagnostic.

### US-15 — Soigner l’expérience utilisateur du chargement

**En tant qu’** utilisateur
**Je veux** visualiser clairement l’état de traitement
**Afin de** ne pas relancer inutilement l’analyse.

## Could — bonus si le temps le permet

### US-16 — Visualiser graphiquement le score

**En tant qu’** utilisateur
**Je veux** une représentation visuelle du score
**Afin de** lire encore plus rapidement le résultat global.

### US-17 — Afficher une arborescence des titres

**En tant qu’** utilisateur
**Je veux** voir une vue hiérarchique des titres
**Afin de** mieux comprendre la structure de la page.

### US-18 — Exporter le rapport en JSON

**En tant qu’** utilisateur
**Je veux** récupérer les résultats au format JSON
**Afin de** les réutiliser ou les archiver manuellement.

## Later — hors MVP et hors stage court

### US-19 — Conserver un historique persistant

**En tant qu’** utilisateur
**Je veux** retrouver mes analyses passées
**Afin de** comparer mes audits dans le temps.

### US-20 — Analyser plusieurs pages via un sitemap

**En tant qu’** utilisateur
**Je veux** lancer un audit multi-pages depuis un sitemap
**Afin de** obtenir une vision site-wide.

### US-21 — Détecter les liens cassés

**En tant qu’** utilisateur
**Je veux** repérer les liens cassés
**Afin de** corriger les défauts de navigation.

### US-22 — Analyser les pages rendues en JavaScript

**En tant qu’** utilisateur
**Je veux** analyser des pages fortement dynamiques
**Afin de** obtenir un diagnostic plus complet.

### US-23 — Exporter un rapport PDF

**En tant qu’** utilisateur
**Je veux** générer un document de restitution
**Afin de** partager facilement le résultat.

### US-24 — Sauvegarder des statistiques et tendances

**En tant qu’** utilisateur
**Je veux** conserver et comparer des mesures dans le temps
**Afin de** suivre l’évolution d’un site.

## Matrice d’arbitrage MVP / futur

| Story | Priorité | MVP | Commentaire |
| --- | --- | --- | --- |
| US-01 à US-11 | Must | Oui | Socle minimum pour une première démonstration cohérente |
| US-12 à US-15 | Should | Partiel selon avancement | À intégrer si le cœur d’analyse est déjà stable |
| US-16 à US-18 | Could | Optionnel | Bonus de restitution et confort utilisateur |
| US-19 à US-24 | Later | Non | Relèvent des lots post-MVP |

## Dépendances entre stories

- `US-01` et `US-02` sont prérequis de toutes les autres.
- `US-03` conditionne l’ensemble du moteur d’analyse.
- `US-04` à `US-09` alimentent `US-10`.
- `US-11` dépend de `US-03` et du traitement d’échec.
- `US-12` à `US-18` dépendent d’un rapport déjà structuré.
- `US-19` à `US-24` supposent des extensions d’architecture hors MVP.

## Critères de pilotage du backlog

- aucune story `Should`, `Could` ou `Later` ne doit retarder la livraison de `US-01` à `US-11` ;
- les stories futures doivent être documentées, mais ne doivent pas brouiller la définition du MVP ;
- les bonus ne sont acceptables que si la chaîne complète d’analyse du MVP fonctionne déjà de bout en bout.