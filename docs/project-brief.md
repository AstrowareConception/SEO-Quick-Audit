# Sujet de stage — SEO Quick Audit

## Intitulé proposé

**SEO Quick Audit / SEO Check — analyseur SEO simplifié de pages web**

## Contexte

De nombreuses pages web présentent des défauts SEO visibles dès une première lecture du HTML : balises essentielles manquantes, structure de titres incohérente, images mal renseignées, liens peu explicites ou signaux techniques absents. Pourtant, les outils professionnels du marché sont souvent trop riches, trop coûteux ou trop complexes pour un besoin d’apprentissage.

Le projet consiste à concevoir et réaliser une application web pédagogique capable d’analyser une page à partir de son URL et de restituer un diagnostic SEO de premier niveau. L’application doit être suffisamment concrète pour être démontrable en fin de stage, tout en restant accessible à un étudiant autonome sur une durée de 4 semaines.

Ce projet s’inscrit dans la stratégie d’`Astroware Conception`, agence de développement et organisme de formation créée et dirigée par `Térence FERUT`, qui souhaite développer à terme son propre outil d’audit SEO. Le stage sert donc à lancer une première version réaliste et maîtrisée, tout en préparant une trajectoire produit plus ambitieuse après le MVP.

## Problématique

Comment fournir, à partir d’une simple URL, un rapport SEO clair et immédiatement exploitable, sans chercher à reproduire toute la profondeur fonctionnelle d’outils comme Semrush, Ahrefs ou Screaming Frog ?

Le projet doit répondre à cette question en combinant :

- récupération du HTML côté serveur ;
- extraction d’indicateurs SEO simples ;
- application de règles lisibles ;
- synthèse des résultats dans un rapport priorisé.

## Objectifs du stage

### Objectifs produit

- permettre à un utilisateur de saisir une URL publique ;
- analyser le HTML retourné par cette URL côté serveur ;
- générer un rapport SEO simplifié et pédagogique ;
- afficher un score interne, des points conformes, des erreurs, des avertissements et des recommandations.

### Objectifs pédagogiques

Le sujet doit permettre à l’étudiant de travailler simultanément sur :

- le développement web avec `Next.js` et `React` ;
- la séparation front / serveur au sein d’une même application ;
- le parsing HTML avec `Cheerio` ;
- la modélisation de règles métier ;
- la validation de données avec `Zod` ;
- la structuration d’un backlog et d’un projet Scrum court ;
- la documentation technique et fonctionnelle.

## Résultat attendu

En fin de stage, l’étudiant doit pouvoir présenter une application web capable de :

1. recevoir une URL valide ;
2. lancer une analyse côté serveur ;
3. extraire un ensemble d’indicateurs SEO de premier niveau ;
4. calculer un score simple ;
5. restituer les résultats de manière compréhensible et priorisée.

Le résultat doit être démontrable sur plusieurs URLs publiques simples et accompagné d’une documentation claire.

## Publics cibles

### Utilisateur principal

- étudiant, intégrateur, développeur junior, rédacteur web ou petit responsable de site qui souhaite un diagnostic rapide sans expertise SEO avancée.

### Parties prenantes du projet

- l’étudiant qui conçoit et implémente le produit ;
- le tuteur qui suit la progression ;
- l’évaluateur qui vérifie la cohérence du cadrage, de la réalisation et de la démonstration.

## Proposition de valeur

L’application ne cherche pas à produire une vérité SEO absolue. Elle fournit un **audit pédagogique de premier niveau**, basé sur des règles explicites et compréhensibles. Sa valeur repose sur :

- la simplicité d’usage ;
- la lisibilité des résultats ;
- la capacité à expliquer les défauts détectés ;
- la rapidité d’obtention d’un diagnostic ;
- la pertinence du projet comme support d’apprentissage full-stack.

## Périmètre du stage

### Inclus

- analyse d’une seule page à la fois ;
- récupération HTML côté serveur ;
- audit de métadonnées, titres, images, liens, contenu simple et signaux techniques ;
- calcul d’un score indicatif ;
- restitution des résultats dans une interface claire ;
- documentation et pilotage Scrum sur 4 semaines.

### Exclus du MVP

- base de données ;
- historique persistant des analyses ;
- crawl multi-pages ;
- analyse complète d’un site via sitemap ;
- rendu JavaScript avancé via navigateur automatisé ;
- promesse de conformité SEO exhaustive.

## Contraintes majeures

- **durée courte** : 4 semaines seulement ;
- **autonomie forte** : le cadrage doit réduire la dépendance au tuteur ;
- **MVP sans persistance** : tout doit fonctionner sans base de données ;
- **analyse serveur obligatoire** : pour éviter les limites CORS côté navigateur ;
- **score pédagogique** : ne jamais présenter la note comme un standard officiel.

## Livrables attendus

### Livrables produit

- une interface permettant la saisie d’URL ;
- une route d’analyse côté serveur ;
- un moteur de règles SEO de premier niveau ;
- un rapport synthétique et détaillé.

### Livrables de pilotage

- backlog priorisé ;
- découpage en 4 sprints ;
- documentation fonctionnelle et technique ;
- critères d’acceptation et supports d’auto-évaluation.

## Critères de réussite du stage

Le stage sera considéré comme réussi si :

- le MVP est fonctionnel sur des pages publiques standards ;
- le périmètre annoncé a été respecté sans dérive majeure ;
- les résultats affichés sont cohérents, compréhensibles et justifiés ;
- les limites de l’outil sont clairement documentées ;
- la progression Scrum est traçable à travers les sprints et les livrables ;
- l’étudiant est capable d’expliquer ses choix techniques et fonctionnels.

## Risques principaux

- pages inaccessibles ou bloquées par anti-bot ;
- pages majoritairement rendues en JavaScript ;
- surcharge fonctionnelle due à un MVP trop ambitieux ;
- confusion entre score interne et audit SEO expert ;
- dispersion si les sprints ne sont pas cadrés finement.

## Ligne directrice de cadrage

La priorité absolue est de livrer une première version fiable, claire et démontrable. Toute fonctionnalité non indispensable à l’analyse d’une page unique doit être considérée comme une amélioration future, même si elle est séduisante ou techniquement intéressante.