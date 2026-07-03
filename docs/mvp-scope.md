# Définition du MVP

## Finalité du MVP

Le MVP de `SEO Quick Audit` doit prouver qu’il est possible d’obtenir, à partir d’une URL, un diagnostic SEO de premier niveau utile et compréhensible sans mettre en place une architecture lourde.

Le MVP vise donc une seule promesse : **analyser une page web publique et afficher immédiatement un rapport SEO simplifié, sans persistance en base de données**.

## Définition fonctionnelle du MVP

Le MVP permet à un utilisateur de :

1. saisir l’URL complète d’une page ;
2. lancer l’analyse depuis l’interface ;
3. laisser le serveur récupérer le HTML ;
4. extraire plusieurs indicateurs SEO de premier niveau ;
5. calculer un score indicatif ;
6. consulter un rapport structuré en résultats positifs, avertissements, erreurs et recommandations.

## Ce qui est impérativement inclus

### Entrée utilisateur

- un champ de saisie d’URL ;
- une validation minimale du format ;
- un déclenchement explicite de l’analyse ;
- un retour visuel en cas de chargement ou d’échec.

### Analyse côté serveur

- appel réseau effectué côté serveur ;
- récupération du HTML brut ;
- gestion du statut HTTP principal ;
- limitation volontaire à une page unique.

### Familles de contrôles MVP

#### Métadonnées principales

- présence du `title` ;
- longueur approximative du `title` ;
- présence de la meta description ;
- longueur de la meta description ;
- présence de `canonical` ;
- présence de `robots` ;
- présence de `lang` sur `<html>` ;
- présence des balises Open Graph ;
- présence de métadonnées Twitter Cards.

#### Structure des titres

- présence d’un `h1` ;
- détection de plusieurs `h1` ;
- cohérence simple de la hiérarchie des titres ;
- mise en évidence de sauts de niveau significatifs.

#### Images

- nombre total d’images ;
- images sans attribut `alt` ;
- attributs `alt` vides ;
- présence ou absence de dimensions déclarées.

#### Liens

- nombre de liens internes ;
- nombre de liens externes ;
- liens sans texte explicite ;
- détection de libellés peu descriptifs simples ;
- présence éventuelle de `nofollow`.

#### Contenu simple

- nombre de mots estimé ;
- volume textuel global ;
- repérage de paragraphes très longs ;
- indication d’un contenu jugé faible au regard de seuils simples.

#### Signaux techniques simples

- accessibilité de la page ;
- code HTTP reçu ;
- HTTPS ou non ;
- présence d’un viewport mobile ;
- présence d’un favicon ;
- présence de données structurées JSON-LD ;
- présence de `robots.txt` et `sitemap.xml` à titre indicatif.

### Restitution du rapport

- un score global sur 100 ou équivalent ;
- un résumé chiffré des contrôles conformes, avertissements et erreurs ;
- une liste détaillée de résultats ;
- un message explicatif par règle ;
- une recommandation associée lorsque nécessaire.

## Ce qui est explicitement exclu du MVP

### Persistance

- aucune base de données ;
- aucun historique permanent ;
- aucune authentification utilisateur ;
- aucune sauvegarde d’audits d’une session à l’autre.

### Analyse avancée

- aucun crawl multi-pages ;
- aucune exploration de sitemap ;
- aucun rendu JavaScript via `Playwright` ;
- aucune détection fiable de liens cassés à grande échelle ;
- aucune analyse SEO sémantique avancée ;
- aucun benchmark concurrentiel.

### Export et collaboration

- pas d’export PDF obligatoire dans le MVP ;
- pas de partage de rapport ;
- pas de tableau de bord historique.

## Hypothèses de fonctionnement

- l’URL analysée doit être publiquement accessible ;
- le HTML principal doit être directement renvoyé par le serveur cible ;
- l’analyse s’appuie sur des seuils simples et pédagogiques ;
- le score reste un indicateur interne de qualité relative.

## Limites assumées

- les sites protégés ou bloquant les robots peuvent être inexploitables ;
- les pages très dépendantes de JavaScript peuvent produire un audit incomplet ;
- les redirections multiples peuvent compliquer l’analyse ;
- certaines recommandations resteront génériques ;
- l’outil n’évalue pas la performance SEO réelle dans les moteurs de recherche.

## Règles de cadrage anti-dérive

Pour rester compatible avec 4 semaines de stage, toute idée doit être confrontée aux questions suivantes :

1. est-elle indispensable pour analyser correctement une seule page ?
2. est-elle démontrable sans complexifier fortement l’architecture ?
3. peut-elle être terminée, testée et documentée dans le temps imparti ?

Si la réponse est non à l’une de ces questions, la fonctionnalité doit être reportée dans un lot futur.

## Définition de “Done” du MVP

Le MVP est considéré comme terminé lorsque :

- un utilisateur peut soumettre une URL valide depuis l’interface ;
- le serveur récupère le HTML et déclenche l’analyse ;
- un ensemble cohérent de règles MVP produit des résultats ;
- le rapport affiche score, synthèse et recommandations ;
- aucun stockage en base de données n’est nécessaire au fonctionnement ;
- les limites et exclusions sont visibles dans la documentation.