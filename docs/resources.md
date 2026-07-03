# Ressources utiles

## Objectif du document

Ce document liste les ressources externes à consulter et les ressources internes à produire afin d’aider un étudiant à travailler avec un maximum d’autonomie pendant le stage.

## Ressources techniques utiles

### Framework et front-end

- documentation `Next.js` : architecture de projet, App Router, routes API, récupération de données ;
- documentation `React` : composants, état local, formulaires, rendering conditionnel ;
- documentation `TypeScript` : typage des objets, unions, fonctions et validation du modèle de données.

### UI et styling

- documentation `Tailwind CSS` : utilitaires, responsive design, composition d’interfaces ;
- documentation `DaisyUI` : composants visuels rapides à intégrer pour formulaires, alertes, cards et boutons.

### Parsing et validation

- documentation `Cheerio` : sélection et extraction d’éléments HTML ;
- documentation `Zod` : validation d’URL, parsing d’objets, gestion d’erreurs.

### Visualisation

- documentation `Recharts` si un affichage graphique du score est retenu.

## Ressources métier utiles

### SEO technique et balisage

- guides sur les balises `title`, meta description, canonical, `robots` et `lang` ;
- ressources pédagogiques sur la hiérarchie des titres ;
- documentation sur les métadonnées sociales Open Graph et Twitter Cards ;
- contenus sur les fondamentaux `robots.txt`, `sitemap.xml`, `favicon`, viewport et JSON-LD.

### Accessibilité et qualité HTML

- rappels sur l’usage pertinent des attributs `alt` ;
- ressources sur la qualité des libellés de liens ;
- bonnes pratiques de structure éditoriale.

### Gestion de projet

- ressources Scrum de base : définition d’un sprint, backlog, objectif de sprint, revue et rétrospective ;
- modèles simples de journal de bord et de compte rendu hebdomadaire.

## Ressources à produire par l’étudiant

### 1. Schéma d’architecture simplifié

À produire dès le début du projet pour visualiser :

- l’interface ;
- la route API ;
- le service de récupération HTML ;
- le parseur ;
- le moteur de règles ;
- la génération du rapport.

### 2. Jeu d’URLs de test

Préparer une petite liste de pages publiques pour couvrir plusieurs cas :

- page bien structurée ;
- page avec peu de métadonnées ;
- page avec images sans `alt` ;
- page avec structure de titres imparfaite ;
- page difficile ou impossible à analyser.

### 3. Exemples de rapports attendus

Construire quelques maquettes ou exemples textuels montrant :

- le résumé global ;
- les catégories ;
- les erreurs ;
- les avertissements ;
- les recommandations.

### 4. Tableau de suivi backlog / sprint

Prévoir un tableau simple avec :

- user story ;
- priorité ;
- sprint cible ;
- statut ;
- remarques.

### 5. Journal de bord hebdomadaire

Conserver un document de suivi comprenant :

- objectifs de la semaine ;
- réalisé ;
- difficultés ;
- décisions prises ;
- questions ouvertes.

### 6. Liste des arbitrages techniques

Documenter les choix structurants comme :

- pourquoi l’analyse se fait côté serveur ;
- pourquoi la base de données est exclue du MVP ;
- pourquoi `Playwright` n’est pas intégré au départ ;
- comment le score est calculé.

### 7. Support de démonstration finale

Préparer :

- un scénario de démo ;
- des URLs testées à l’avance ;
- les messages clés sur le MVP ;
- la liste des limites connues ;
- les pistes d’évolution post-MVP.

## Ordre recommandé d’exploitation des ressources

### Semaine 1

- documentation `Next.js`, `Tailwind CSS`, `DaisyUI` ;
- ressources Scrum de base ;
- création du schéma d’architecture et du backlog de travail.

### Semaine 2

- documentation `Zod` et `Cheerio` ;
- références HTML/SEO sur les balises et titres ;
- préparation du jeu d’URLs de test.

### Semaine 3

- ressources sur l’UX de restitution, la lisibilité de rapport et éventuellement `Recharts` ;
- enrichissement des exemples de rapports.

### Semaine 4

- ressources de démonstration, synthèse de projet et auto-évaluation ;
- consolidation du journal de bord et des arbitrages.

## Checklist d’autonomie

Si l’étudiant bloque, il doit vérifier dans cet ordre :

1. la consigne est-elle déjà cadrée dans les fichiers du dossier `docs` ?
2. la user story concernée est-elle bien priorisée dans le backlog ?
3. le sprint en cours inclut-il réellement ce travail ?
4. la documentation officielle de la librairie répond-elle déjà à la question ?
5. le blocage est-il technique, fonctionnel ou lié au périmètre ?

Cette discipline évite de solliciter le tuteur pour des questions déjà couvertes par le cadrage.

## Critères de qualité des ressources produites

- elles doivent être réutilisables ;
- elles doivent aider à prendre une décision ou à exécuter un sprint ;
- elles doivent être simples à relire en fin de projet ;
- elles doivent clarifier, et non complexifier, le travail de l’étudiant.