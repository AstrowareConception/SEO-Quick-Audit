# Plan Scrum — 4 sprints d’une semaine

## Objectif du document

Ce document découpe le stage en 4 sprints d’une semaine. Chaque sprint est conçu pour être pilotable, mesurable et suffisamment détaillé pour favoriser l’autonomie de l’étudiant.

## Cadre général

- durée totale : 4 semaines ;
- cadence : 1 sprint = 1 semaine ;
- objectif principal : livrer un MVP démontrable d’analyse SEO d’une page, sans base de données ;
- méthode : progression incrémentale avec arbitrage strict du périmètre.

## Définition commune de fin de sprint

Chaque sprint est considéré comme terminé si :

- les éléments prévus sont réellement livrés ;
- les points bloquants sont documentés ;
- une démonstration simple est possible ;
- les écarts entre prévu et réalisé sont explicités ;
- l’étudiant est capable d’auto-évaluer sa progression.

## Sprint 1 — Cadrage, setup, structure du produit et premier formulaire

### Objectif du sprint

Poser les fondations du projet, stabiliser le périmètre MVP, préparer l’environnement de développement et livrer une première interface de saisie d’URL.

### Résultat attendu en fin de sprint

- le projet est lancé avec la stack cible ;
- le périmètre MVP est compris et matérialisé dans le backlog ;
- l’interface de base permet de saisir une URL ;
- la validation initiale côté client est amorcée ;
- la structure du projet est prête pour accueillir l’analyse serveur.

### User stories concernées

- `US-01` — Saisir une URL
- `US-02` — Valider l’URL avant traitement
- préparation technique de `US-03`

### Tâches détaillées

#### 1. Comprendre le besoin et figer le périmètre

- relire le brief, le MVP, l’analyse fonctionnelle et les user stories ;
- reformuler le problème à résoudre ;
- identifier ce qui est hors MVP pour éviter toute dérive.

#### 2. Préparer l’environnement projet

- initialiser le projet `Next.js` avec `TypeScript` ;
- installer `Tailwind CSS` et `DaisyUI` ;
- préparer l’arborescence principale ;
- ajouter les dépendances prévues pour la suite comme `Zod` et `Cheerio`.

#### 3. Définir la structure UI minimale

- créer la page principale ;
- intégrer un layout simple et propre ;
- prévoir une zone formulaire et une zone résultat vide.

#### 4. Développer le formulaire d’analyse

- ajouter un champ URL ;
- ajouter un bouton d’action ;
- gérer un premier état local de saisie ;
- préparer les messages de validation.

#### 5. Mettre en place la validation client

- vérifier le format général de l’URL ;
- gérer le cas d’un champ vide ;
- bloquer une soumission invalide ;
- afficher un message compréhensible.

#### 6. Préparer le pilotage du sprint suivant

- lister les interfaces et types nécessaires ;
- préparer les fichiers ou modules qui accueilleront la route API et la logique métier ;
- documenter les décisions de structure.

### Livrables du sprint

- dépôt configuré avec la stack choisie ;
- UI de saisie fonctionnelle ;
- validation client de l’URL ;
- backlog Sprint 2 clarifié ;
- notes de cadrage éventuelles.

### Critères d’acceptation

- le projet démarre localement ;
- la page d’accueil affiche un formulaire exploitable ;
- l’utilisateur ne peut pas soumettre une URL manifestement invalide ;
- le code est organisé pour accueillir l’analyse serveur sans refonte immédiate.

### Bonus possibles

- soigner la charte visuelle avec `DaisyUI` ;
- prévoir un composant réutilisable pour les messages d’erreur ;
- préparer une maquette de rapport vide.

### Risques spécifiques

- perdre trop de temps sur le design visuel ;
- commencer trop tôt les règles d’analyse avant de stabiliser la structure ;
- sous-estimer la nécessité de cadrer les états UI.

### Auto-évaluation de fin de sprint

L’étudiant peut se poser les questions suivantes :

- est-ce que le périmètre MVP est clair sans ambiguïté ?
- est-ce que le projet technique est proprement initialisé ?
- est-ce que la saisie d’URL fonctionne sans assistance ?
- est-ce que les erreurs de saisie sont compréhensibles ?
- est-ce que je sais précisément quoi construire au Sprint 2 ?

## Sprint 2 — Récupération HTML côté serveur et premières règles d’analyse

### Objectif du sprint

Mettre en place la chaîne serveur d’analyse : validation de la requête, récupération du HTML et premières règles SEO exploitables.

### Résultat attendu en fin de sprint

- une route `POST /api/analyze` existe ;
- l’URL est validée côté serveur ;
- le HTML d’une page publique peut être récupéré ;
- les premières catégories d’analyse produisent des résultats structurés ;
- les erreurs principales sont gérées.

### User stories concernées

- `US-03` — Lancer une analyse côté serveur
- `US-04` — Obtenir un audit des métadonnées
- `US-05` — Obtenir un audit de la structure des titres
- `US-11` — Être informé des erreurs d’analyse
- amorce de `US-09`

### Tâches détaillées

#### 1. Créer la route d’analyse

- créer `POST /api/analyze` ;
- définir la forme de la requête et de la réponse ;
- intégrer la validation `Zod`.

#### 2. Développer le service de récupération HTML

- implémenter l’appel réseau côté serveur ;
- récupérer le code HTTP, l’URL finale et le contenu ;
- gérer le timeout ;
- filtrer les contenus non HTML si possible.

#### 3. Introduire le parsing HTML

- charger le HTML avec `Cheerio` ;
- extraire les balises utiles aux premières règles ;
- centraliser les accès aux données.

#### 4. Implémenter les premières règles métier

- `title` présent et longueur ;
- meta description présente et longueur ;
- canonical ;
- meta robots ;
- `lang` sur `<html>` ;
- `h1` présent et unique ;
- détection de sauts de niveau simples dans les titres.

#### 5. Structurer le format de résultat

- définir le modèle `result` ;
- attribuer un code, une catégorie, un statut et une sévérité à chaque règle ;
- produire une synthèse simple.

#### 6. Gérer les cas d’échec principaux

- URL invalide ;
- page inaccessible ;
- timeout ;
- contenu non HTML.

### Livrables du sprint

- route API fonctionnelle ;
- validation serveur ;
- parser HTML opérationnel ;
- premières règles SEO exécutées ;
- réponse JSON cohérente.

### Critères d’acceptation

- une URL valide peut déclencher une analyse serveur ;
- la réponse API contient déjà des résultats structurés ;
- les métadonnées et titres sont audités ;
- un échec réseau ou une URL invalide renvoie un message exploitable.

### Bonus possibles

- commencer la détection du viewport et du HTTPS ;
- exposer davantage de détails de diagnostic dans les réponses ;
- préparer des tests unitaires sur quelques règles métier.

### Risques spécifiques

- mélanger logique réseau, parsing et règles dans un seul fichier ;
- gérer trop de cas SEO avancés trop tôt ;
- négliger les cas d’erreur au profit du seul cas nominal.

### Auto-évaluation de fin de sprint

- est-ce que le serveur analyse réellement une page distante ?
- est-ce que les règles produisent un format de sortie homogène ?
- est-ce que les cas d’échec sont compréhensibles ?
- est-ce que le code est déjà extensible pour les autres catégories ?

## Sprint 3 — Rapport utilisateur, scoring, catégories et expérience UI

### Objectif du sprint

Transformer la réponse serveur brute en un rapport utilisateur clair, hiérarchisé et exploitable, tout en complétant les catégories d’analyse prioritaires.

### Résultat attendu en fin de sprint

- le rapport est lisible dans l’interface ;
- un score global est calculé ;
- les résultats sont regroupés et catégorisés ;
- les catégories images, liens, contenu et signaux techniques simples sont couvertes ;
- l’expérience utilisateur est crédible pour une démonstration.

### User stories concernées

- `US-06` — Obtenir un audit des images
- `US-07` — Obtenir un audit des liens
- `US-08` — Obtenir un audit de contenu simple
- `US-09` — Obtenir un audit de signaux techniques simples
- `US-10` — Consulter un rapport synthétique et détaillé
- `US-12` — Afficher les catégories du rapport
- `US-15` — Soigner l’expérience utilisateur du chargement

### Tâches détaillées

#### 1. Finaliser le moteur de règles MVP

- ajouter les règles images ;
- ajouter les règles liens ;
- ajouter les règles contenu simple ;
- ajouter les signaux techniques simples.

#### 2. Mettre en place le scoring

- définir une logique de pondération simple ;
- transformer les résultats en score global ;
- compter succès, avertissements et erreurs ;
- vérifier que le score reste pédagogique.

#### 3. Construire les composants de rapport

- composant résumé ;
- composant liste de résultats ;
- regroupement par catégories ;
- affichage de la sévérité et des recommandations.

#### 4. Améliorer l’expérience utilisateur

- état de chargement lisible ;
- remise à zéro propre entre deux analyses ;
- gestion visuelle des messages d’erreur ;
- hiérarchisation des informations les plus importantes.

#### 5. Tester sur plusieurs URLs publiques

- sélectionner quelques pages simples ;
- comparer rapidement les sorties avec l’inspection HTML ;
- corriger les règles manifestement incohérentes.

### Livrables du sprint

- moteur de règles MVP quasi complet ;
- score global opérationnel ;
- rapport UI lisible ;
- catégories visibles ;
- gestion de chargement et erreurs améliorée.

### Critères d’acceptation

- l’utilisateur voit un score et une synthèse claire ;
- les résultats sont regroupés de façon compréhensible ;
- images, liens, contenu et technique simple apparaissent dans le rapport ;
- l’interface peut être montrée en démonstration sans explication lourde.

### Bonus possibles

- ajouter une vue graphique du score avec `Recharts` ;
- afficher une arborescence des titres ;
- enrichir les détails par règle avec des métriques supplémentaires.

### Risques spécifiques

- créer un score opaque ou difficile à expliquer ;
- surcharger l’interface avec trop de détails ;
- manquer de cohérence entre catégories et sévérités.

### Auto-évaluation de fin de sprint

- est-ce que le rapport est compréhensible par un non expert ?
- est-ce que je peux expliquer le score sans ambiguïté ?
- est-ce que les catégories principales du MVP sont bien couvertes ?
- est-ce que l’interface est déjà démontrable ?

## Sprint 4 — Finalisation, robustesse, documentation, démonstration et bonus

### Objectif du sprint

Stabiliser le MVP, améliorer la robustesse, finaliser la documentation projet et préparer une démonstration claire.

### Résultat attendu en fin de sprint

- le parcours principal fonctionne de bout en bout ;
- les limites du produit sont clairement assumées ;
- la démonstration est prête ;
- la documentation utilisateur et technique est cohérente ;
- les éventuels bonus sont intégrés seulement si le MVP est stable.

### User stories concernées

- consolidation de `US-01` à `US-11`
- éventuellement `US-13`, `US-14`, `US-16`, `US-17` ou `US-18` si le temps le permet

### Tâches détaillées

#### 1. Corriger les défauts restants

- corriger les bugs identifiés sur le parcours nominal ;
- fiabiliser les messages d’erreur ;
- vérifier la cohérence des catégories et du score.

#### 2. Renforcer la robustesse minimale

- revoir les validations d’entrée ;
- sécuriser les timeouts et cas d’échec réseau ;
- vérifier la lisibilité du comportement sur plusieurs cas limites.

#### 3. Finaliser la documentation du projet

- relire la documentation de cadrage ;
- documenter les arbitrages réalisés pendant le développement ;
- compléter les consignes de démonstration si nécessaire.

#### 4. Préparer la démonstration finale

- choisir un jeu d’URLs de démonstration ;
- préparer un scénario de présentation ;
- expliquer clairement les limites du MVP.

#### 5. Ajouter seulement les bonus sûrs

- intégrer un bonus uniquement s’il n’introduit pas d’instabilité ;
- refuser les ajouts tardifs qui menacent la livraison.

### Livrables du sprint

- MVP stabilisé ;
- documentation cohérente ;
- jeu de démonstration prêt ;
- liste assumée des limites et suites possibles.

### Critères d’acceptation

- une analyse complète peut être démontrée du début à la fin ;
- les principaux cas d’erreur connus ont un comportement correct ;
- le MVP respecte le périmètre sans base de données ;
- la démonstration et la documentation permettent de comprendre ce qui a été fait, ce qui reste hors scope et pourquoi.

### Bonus possibles

- export JSON ;
- graphique de score ;
- arborescence des titres ;
- meilleure présentation visuelle du rapport.

### Risques spécifiques

- consacrer la dernière semaine à des bonus au détriment de la stabilité ;
- minimiser les limites réelles de l’outil ;
- arriver en démonstration avec des URLs non fiables ou non testées.

### Auto-évaluation de fin de sprint

- le MVP fonctionne-t-il réellement de bout en bout ?
- puis-je montrer le produit sans intervention technique imprévue ?
- les limites sont-elles clairement formulées ?
- ai-je résisté à la dérive de périmètre ?

## Synthèse des priorités par sprint

| Sprint | Priorité principale | Résultat clé |
| --- | --- | --- |
| Sprint 1 | Cadrage + setup + formulaire | Base projet propre et saisie d’URL prête |
| Sprint 2 | Chaîne serveur d’analyse | Route API + récupération HTML + premières règles |
| Sprint 3 | Rapport et règles MVP complètes | Score + résultats catégorisés + UI démontrable |
| Sprint 4 | Stabilisation et démonstration | MVP finalisé, documenté et présentable |

## Grille d’auto-pilotage hebdomadaire

À la fin de chaque semaine, l’étudiant doit noter :

- ce qui était prévu ;
- ce qui a été livré ;
- ce qui bloque encore ;
- ce qui est reporté ;
- si le MVP reste atteignable dans les délais.

Cette grille simple permet d’éviter les dérives silencieuses et de garder une vision claire de l’avancement réel.