# Analyse fonctionnelle

## Objectif du document

Cette analyse fonctionnelle décrit le comportement attendu de `SEO Quick Audit` du point de vue utilisateur. Elle sert à transformer l’idée initiale en exigences suffisamment claires pour qu’un étudiant autonome puisse concevoir, développer et valider le MVP sans recadrage constant.

## Vision fonctionnelle

L’application permet à un utilisateur de soumettre l’URL d’une page web publique afin d’obtenir un diagnostic SEO simplifié. Ce diagnostic doit être :

- rapide à produire ;
- facile à comprendre ;
- structuré par niveau de gravité ;
- accompagné de recommandations actionnables ;
- explicite sur ses limites.

## Utilisateurs visés

### Persona 1 — Étudiant développeur

**Profil**

- développeur junior ou étudiant full-stack ;
- connaît le HTML, CSS, JavaScript et les bases de React ;
- découvre la logique produit, les règles métier et le SEO technique.

**Besoins**

- comprendre clairement ce que l’application doit faire ;
- disposer d’un périmètre stable ;
- pouvoir prioriser entre indispensable et bonus.

**Attentes**

- des règles d’analyse explicites ;
- des cas d’erreur bien décrits ;
- des critères de validation observables.

### Persona 2 — Utilisateur non expert SEO

**Profil**

- responsable de petit site, rédacteur, intégrateur ou freelance junior ;
- veut détecter rapidement des problèmes visibles sur une page ;
- n’a pas besoin d’un outil SEO industriel.

**Besoins**

- saisir une URL simplement ;
- comprendre immédiatement si la page présente des défauts ;
- savoir quoi corriger en priorité.

**Attentes**

- interface claire ;
- vocabulaire compréhensible ;
- recommandations concrètes.

### Persona 3 — Tuteur / évaluateur

**Profil**

- suit un projet court avec peu de temps de pilotage quotidien.

**Besoins**

- vérifier rapidement que le produit livré correspond au périmètre ;
- voir la logique d’arbitrage MVP / hors MVP ;
- évaluer la progression d’un sprint à l’autre.

## Problème à résoudre

L’utilisateur veut savoir si une page web présente des défauts SEO de premier niveau sans devoir inspecter manuellement le code HTML ou utiliser un outil complexe. L’application doit donc transformer une page brute en rapport synthétique, hiérarchisé et pédagogique.

## Objectifs fonctionnels

- permettre la soumission d’une URL valide ;
- analyser le HTML côté serveur ;
- regrouper les résultats par catégories SEO lisibles ;
- distinguer ce qui est conforme, perfectible ou bloquant ;
- expliquer les constats avec des recommandations.

## Parcours utilisateur principal

### Étape 1 — Saisie de l’URL

L’utilisateur arrive sur la page principale et voit :

- un champ de saisie ;
- une indication sur le format attendu ;
- un bouton de lancement d’analyse ;
- éventuellement un texte rappelant les limites de l’outil.

**Résultat attendu**

- l’utilisateur comprend immédiatement l’action à effectuer.

### Étape 2 — Validation initiale

Avant l’appel serveur, l’application vérifie que :

- la valeur n’est pas vide ;
- l’URL est correctement formée ;
- le protocole est acceptable, idéalement `http` ou `https`.

**Résultat attendu**

- l’utilisateur reçoit un message d’erreur immédiat si la saisie est invalide.

### Étape 3 — Lancement de l’analyse

Une fois l’URL validée, l’interface envoie la demande au serveur. L’utilisateur doit percevoir qu’un traitement est en cours.

**Résultat attendu**

- affichage d’un état de chargement ;
- prévention des doubles soumissions involontaires.

### Étape 4 — Récupération et traitement côté serveur

Le serveur tente de récupérer le HTML de la page cible, puis applique les règles d’analyse prévues au MVP.

**Résultat attendu**

- soit un rapport est généré ;
- soit une erreur explicite est renvoyée.

### Étape 5 — Consultation du rapport

Le rapport doit présenter clairement :

- un score global ;
- un résumé du nombre de succès, avertissements et erreurs ;
- les résultats détaillés par catégorie ;
- les recommandations associées.

**Résultat attendu**

- l’utilisateur identifie rapidement les problèmes prioritaires.

## Contenu du rapport attendu

### Résumé global

Le résumé donne une lecture rapide de l’audit :

- score indicatif ;
- statut général de la page ;
- volume de points conformes ;
- volume de points à corriger.

### Détail des résultats

Chaque résultat d’analyse doit contenir, au minimum :

- un code ou identifiant de règle ;
- une catégorie ;
- un statut ;
- une sévérité ;
- un message explicatif ;
- une recommandation.

### États de résultat

Les statuts fonctionnels recommandés sont :

- **success** : la règle est respectée ;
- **warning** : le point est améliorable mais non bloquant ;
- **error** : la règle révèle un défaut significatif ;
- **info** : information utile sans impact fort sur le score, si ce niveau est retenu.

### Sévérité

La sévérité permet de prioriser l’action :

- `low` ;
- `medium` ;
- `high`.

## Familles d’analyses fonctionnelles

### 1. Métadonnées principales

L’application doit vérifier la présence et la qualité minimale des métadonnées essentielles.

#### Contrôles attendus

- balise `title` présente ;
- longueur du `title` dans un intervalle pédagogique ;
- meta description présente ;
- longueur de la meta description ;
- lien canonical présent ;
- meta `robots` présente ;
- attribut `lang` présent sur `<html>` ;
- présence d’Open Graph ;
- présence de Twitter Cards.

#### Intention métier

Aider l’utilisateur à repérer rapidement les balises structurantes d’une page et leurs absences les plus visibles.

### 2. Structure des titres

L’application doit analyser la hiérarchie des titres HTML.

#### Contrôles attendus

- présence d’un `h1` ;
- détection de plusieurs `h1` ;
- repérage d’une hiérarchie incohérente ;
- détection de sauts de niveaux importants, par exemple `h2` vers `h4`.

#### Intention métier

Mettre en évidence des problèmes de structuration éditoriale et de lisibilité sémantique.

### 3. Images

L’application doit produire une vue simple de la qualité descriptive des images.

#### Contrôles attendus

- nombre total d’images ;
- images sans `alt` ;
- images avec `alt` vide ;
- absence de dimensions déclarées si l’information est disponible dans le HTML.

#### Intention métier

Sensibiliser aux enjeux d’accessibilité, de contexte sémantique et de qualité d’intégration.

### 4. Liens

L’application doit distinguer les types de liens et signaler les formulations peu utiles.

#### Contrôles attendus

- nombre de liens internes ;
- nombre de liens externes ;
- liens sans texte ;
- ancres génériques de type « cliquez ici » ;
- présence de `nofollow`.

#### Intention métier

Faire apparaître des défauts de navigation, de compréhension ou d’optimisation éditoriale.

### 5. Contenu

L’application doit produire des indicateurs simples sur le texte visible.

#### Contrôles attendus

- nombre approximatif de mots ;
- volume textuel total ;
- paragraphes anormalement longs ;
- contenu très faible selon un seuil pédagogique.

#### Intention métier

Donner un signal sur la densité et la structuration du contenu sans prétendre juger sa valeur SEO réelle.

### 6. Aspects techniques simples

L’application doit remonter quelques signaux techniques faciles à vérifier automatiquement.

#### Contrôles attendus

- page accessible ou non ;
- code HTTP ;
- présence d’une redirection ;
- usage de `https` ;
- présence d’un viewport mobile ;
- présence d’un favicon ;
- présence de données structurées JSON-LD ;
- présence de `robots.txt` ;
- présence de `sitemap.xml`.

#### Intention métier

Compléter le diagnostic avec des éléments techniques compréhensibles par un utilisateur non expert.

## Règles métier générales

- l’analyse porte sur une seule page par requête ;
- le HTML doit être récupéré côté serveur ;
- les résultats sont calculés à partir du HTML reçu, pas d’un rendu navigateur complet ;
- le score est une synthèse pédagogique interne ;
- les messages doivent rester compréhensibles et non dogmatiques.

## Cas d’erreur à gérer

### URL invalide

**Déclencheur**

- format incorrect ou protocole non accepté.

**Comportement attendu**

- blocage avant appel serveur ;
- message clair invitant à corriger l’URL.

### Page inaccessible

**Déclencheur**

- erreur réseau, DNS introuvable, connexion refusée.

**Comportement attendu**

- échec explicite de l’analyse ;
- message résumant que la page n’a pas pu être récupérée.

### Timeout

**Déclencheur**

- la page répond trop lentement.

**Comportement attendu**

- arrêt propre du traitement ;
- message indiquant qu’un délai maximum a été dépassé.

### Contenu non HTML

**Déclencheur**

- réponse de type PDF, image, fichier binaire ou autre contenu non exploitable comme page HTML.

**Comportement attendu**

- refus d’analyse ;
- message indiquant que la ressource cible n’est pas une page HTML.

### Redirection

**Déclencheur**

- redirection simple ou multiple.

**Comportement attendu**

- signaler l’existence d’une redirection dans le rapport ou le retour d’analyse ;
- continuer si la destination finale est récupérable.

### Site bloquant l’analyse

**Déclencheur**

- anti-bot, captcha, protection applicative, blocage serveur.

**Comportement attendu**

- afficher que l’analyse n’a pas pu être menée dans de bonnes conditions ;
- ne pas produire de faux rapport rassurant.

## Limites fonctionnelles à afficher à l’utilisateur

- l’outil n’analyse qu’une seule page à la fois ;
- l’outil n’inspecte pas l’ensemble d’un site dans le MVP ;
- les pages rendues surtout en JavaScript peuvent être partiellement analysées ;
- le score ne garantit pas la performance dans Google ;
- certaines règles reposent sur des seuils indicatifs et non sur des normes absolues.

## Valeur métier du score

Le score n’est pas une certification SEO. Fonctionnellement, il sert à :

- donner un repère rapide ;
- aider à prioriser les corrections ;
- rendre le rapport plus lisible pour un non expert.

Il ne doit pas masquer la lecture détaillée des résultats.

## Critères d’acceptation fonctionnels globaux

- l’utilisateur comprend comment lancer une analyse sans accompagnement ;
- l’application différencie clairement succès, avertissements et erreurs ;
- les catégories d’analyse sont lisibles ;
- les messages d’erreur évitent les formulations techniques inutiles ;
- les limites du produit sont assumées et visibles ;
- le rapport aide à décider quoi corriger en premier.