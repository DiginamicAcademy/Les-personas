# Syllabus — La persona dans tous ses états

## 1. Fiche signalétique

| Élément | Contenu |
|---|---|
| **Intitulé** | La persona dans tous ses états |
| **Version du cours** | v1.0.0 |
| **Durée** | 1 jour, soit 7 heures |
| **Langue** | Français |
| **Titres RNCP visés** | RNCP37873 — Concepteur développeur d'applications (CDA)<br>RNCP37674 — Développeur web et web mobile (DWWM)<br>RNCP40573 — Expert en informatique et systèmes d'information (EISI)<br>RNCP41879 — Consultant en assistance à maîtrise d'ouvrage informatique (AMOA) |
| **Blocs visés** | RNCP37873BC02<br>RNCP37674BC01<br>RNCP40573BC02<br>RNCP41879BC01<br>RNCP41879BC04 |
| **Dépôt du cours** | [DiginamicAcademy/Les-personas](https://github.com/DiginamicAcademy/Les-personas) |

Les fiches de référence sont publiées par France Compétences :
[RNCP37873](https://www.francecompetences.fr/recherche/rncp/37873/),
[RNCP37674](https://www.francecompetences.fr/recherche/rncp/37674/),
[RNCP40573](https://www.francecompetences.fr/recherche/rncp/40573/),
[RNCP41879](https://www.francecompetences.fr/recherche/rncp/41879/).

## 2. Public visé

Cette formation s'adresse aux apprenants engagés dans l'un des titres RNCP
déclarés, et plus particulièrement dans les blocs où la persona alimente
directement les livrables professionnels.

| Titre | Bloc visé | Ce que la persona alimente |
|---|---|---|
| **CDA** — Concepteur développeur d'applications | RNCP37873BC02 — Concevoir et développer une application sécurisée organisée en couches | Analyse des besoins, récits utilisateur, cas d'utilisation, critères d'acceptation, tests |
| **DWWM** — Développeur web et web mobile | RNCP37674BC01 — Développer la partie front-end d'une application web ou web mobile sécurisée | Maquettes, choix d'interface, accessibilité, contenus |
| **EISI** — Expert en informatique et systèmes d'information | RNCP40573BC02 — Piloter des projets informatiques | Cadrage, arbitrage de portefeuille, priorisation des fonctionnalités |
| **AMOA** — Consultant en assistance à maîtrise d'ouvrage informatique | RNCP41879BC01 — Étude des besoins métier et études fonctionnelles | Recueil des besoins, ateliers, exigences, recette, conduite du changement |
| **AMOA** — Consultant en assistance à maîtrise d'ouvrage informatique | RNCP41879BC04 — Travail en contexte Agile | Récits utilisateur, priorisation, vision produit |

La persona commerciale est étudiée comme une seconde vue de la persona d'usage,
utile aux échanges avec les équipes commerciales ; elle ne définit pas un public
supplémentaire.

## 3. Prérequis

- Aucun prérequis sur la persona : la méthode est présentée de bout en bout.
- Lire et comprendre le français.
- Être à l'aise avec un tableur et un traitement de texte ; les modèles fournis
  sont au format OpenDocument et s'ouvrent avec LibreOffice, Microsoft Office,
  Google Docs / Sheets ou OnlyOffice.
- Aucun projet préalable n'est requis : les exercices s'appuient sur le fil
  rouge Panier Local ; un projet personnel peut servir de terrain de
  transposition.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin de ce cours, les apprenants sauront :

1. Expliquer ce qu'est une persona, à quoi elle sert, et ce qui la distingue
   d'une cible marketing ou d'un segment.
2. Préparer et mener une collecte de données utilisateurs : entretiens,
   observation, questionnaire, données existantes.
3. Analyser ces données avec des variables comportementales pour faire émerger
   des groupes d'utilisateurs.
4. Rédiger une persona crédible, utile et sans stéréotype, et choisir entre
   persona primaire, secondaire et anti-persona.
5. Mettre la persona en forme sur un canvas graphique et dans des documents
   partageables (tableur et texte OpenDocument).
6. Faire vivre la persona dans le projet : scénarios, priorisation, récits
   utilisateur, mises à jour.
7. Exploiter la persona dans le métier visé par leur titre.
8. Passer d'une persona d'usage à une persona commerciale, et inversement.

### Contribution aux blocs déclarés

Le cours travaille les compétences suivantes, telles que `RNCP.yaml` les porte
pour les blocs déclarés dans `config.yaml`.

| Bloc | Compétence travaillée |
|---|---|
| **RNCP37873BC02** — Concevoir et développer une application sécurisée organisée en couches | Analyser les besoins et maquetter une application |
| **RNCP37674BC01** — Développer la partie front-end d'une application web ou web mobile sécurisée | Maquetter des interfaces utilisateur web ou web mobile |
| **RNCP40573BC02** — Piloter des projets informatiques | Analyser la problématique du client et formaliser une étude d'opportunité |
| **RNCP40573BC02** — Piloter des projets informatiques | Évaluer et prioriser les fonctionnalités requises |
| **RNCP41879BC01** — Étude des besoins métier et études fonctionnelles | Recueillir et formaliser les besoins métier |
| **RNCP41879BC01** — Étude des besoins métier et études fonctionnelles | Réaliser ou valider les spécifications fonctionnelles |
| **RNCP41879BC04** — Travail en contexte Agile | Structurer l'expérience utilisateur à partir des types d'utilisateurs et de leurs parcours |
| **RNCP41879BC04** — Travail en contexte Agile | Prioriser les éléments du backlog selon la valeur pour les utilisateurs |
| **RNCP41879BC04** — Travail en contexte Agile | Évaluer le succès du produit par des indicateurs et les retours utilisateurs |

## 5. Programme minuté

La journée est organisée autour du fil rouge **Panier Local**, une plateforme de
commande auprès de producteurs locaux, et de ses données : huit entretiens et
212 réponses à un questionnaire. Chaque séquence comprend l'exercice du chapitre
correspondant.

| Horaire | Durée | Séquence | Contenu |
|---|:-:|---|---|
| 09 h 00 – 09 h 15 | 15 min | Accueil et cadrage | Objectifs, fil rouge, supports et déroulé de la journée |
| 09 h 15 – 10 h 00 | 45 min | 01 — Comprendre la persona | Définition, origine, usages, types ; ce qu'une persona n'est pas. Exercice de classement cible / segment / persona |
| 10 h 00 – 10 h 45 | 45 min | 02 — Collecter les données | Sources qualitatives et quantitatives, recrutement, guide d'entretien, grille de collecte, RGPD. Exercice de reformulation de questions |
| 10 h 45 – 11 h 00 | 15 min | Pause | |
| 11 h 00 – 11 h 45 | 45 min | 03 — Analyser et segmenter | Variables comportementales, placement des participants, repérage des groupes, poids quantitatif. Exercice sur le neuvième entretien |
| 11 h 45 – 12 h 30 | 45 min | 04 — Rédiger la persona | Rubriques, citation, scénario, implications produit, pièges à éviter. Exercice de critique d'une fiche |
| 12 h 30 – 13 h 30 | 60 min | Déjeuner | Hors temps de formation |
| 13 h 30 – 14 h 00 | 30 min | 05 — Le canvas graphique | Zones et ordre de lecture, calcul des curseurs, supports SVG, ODS et ODT. Exercice de positionnement des variables |
| 14 h 00 – 14 h 30 | 30 min | 06 — Les modèles tableur et texte | Classeur de travail, fiche à diffuser, conventions de saisie et formules. Exercice sur le classeur |
| 14 h 30 – 15 h 15 | 45 min | 07 — Faire vivre la persona | Scénarios et parcours, récits utilisateur, priorisation pondérée, validation et mise à jour. Exercice de synthèse |
| 15 h 15 – 15 h 30 | 15 min | Pause | |
| 15 h 30 – 16 h 15 | 45 min | 08 — La persona selon votre titre | CDA, DWWM, AMOA, EISI : livrables, arbitrages et chapitres prioritaires. Exercice par titre |
| 16 h 15 – 16 h 45 | 30 min | 09 — Persona d'usage et persona commerciale | Deux questions, deux vues ; transferts dans les deux sens ; RGPD et finalité. Exercice Hugo / Sophie |
| 16 h 45 – 17 h 00 | 15 min | Synthèse et évaluation | Retour sur les productions, critères de qualité, ressources pour aller plus loin |

Le temps de formation représente 7 heures, pauses incluses ; le déjeuner est
hors de ce décompte.

## 6. Méthodes pédagogiques

- **Fil rouge unique.** Les neuf chapitres s'appuient sur le même cas, Panier
  Local, et sur les mêmes données ; chaque étape réutilise la production de la
  précédente.
- **Alternance d'apports et d'exercices.** Chaque chapitre se termine par un
  exercice corrigé en séance, suivi d'un temps de correction commentée.
- **Mise en pratique sur les modèles.** Les apprenants utilisent le classeur
  `.ods`, la fiche `.odt` et le canvas `.svg`, `.ods` ou `.odt` fournis avec le
  cours.
- **Ateliers collaboratifs.** Le canvas est utilisé en atelier, notamment pour
  travailler les implications produit et les livrables propres à chaque titre.
- **Arbitrages explicites.** La priorisation pondérée et l'anti-persona servent
  de support à des décisions argumentées, plutôt qu'à des choix implicites.

## 7. Moyens

- Le cours public complet : neuf chapitres, l'annexe « Ressources » (glossaire,
  bibliographie) et l'annexe « Outils en ligne ».
- Les modèles fournis : canvas vierge et exemple en SVG, ODS et ODT ; classeur
  de travail et classeur exemple ; fiche persona modèle et exemple.
- Un poste de travail par apprenant avec un tableur et un traitement de texte
  compatibles OpenDocument.
- Une impression du canvas en A3 pour l'atelier, ou sa reproduction dans un
  outil de tableau blanc.
- Un accès à Internet est utile pour l'annexe « Outils en ligne », mais n'est
  pas nécessaire aux exercices principaux.

## 8. Modalités d'évaluation

L'évaluation de ce module est **formative**. Elle s'appuie sur les exercices
des chapitres et sur l'exercice de synthèse, corrigés en séance.

| Moment | Exercice | Ce qui est évalué |
|---|---|---|
| Chapitre 01 | Classer des phrases en cible marketing, segment ou persona | Distinction des notions |
| Chapitre 02 | Reformuler des questions d'entretien | Qualité du recueil, absence de suggestion |
| Chapitre 03 | Placer un neuvième participant et réexaminer une décision | Analyse par variables et argumentation |
| Chapitre 04 | Relever les défauts d'une fiche persona | Rigueur de rédaction, absence de stéréotype |
| Chapitre 05 | Calculer la position des curseurs d'une persona | Justesse du calcul et lecture du canvas |
| Chapitre 06 | Faire évoluer un groupe et un poids dans le classeur | Compréhension des formules et des effets |
| Chapitre 07 | Justifier ou refuser trois demandes, rédiger un récit utilisateur | Usage de la persona pour décider |
| Chapitre 08 | Produire le livrable du titre préparé | Transposition au métier visé |
| Chapitre 09 | Construire une vue commerciale et préparer des questions d'usage | Transfert entre les deux vues, vigilance RGPD |
| Annexe B | Comparer une persona générée par IA à celle de l'exemple | Esprit critique et traçabilité |

Les critères de réussite portent sur la rigueur méthodologique, la traçabilité
aux données, la capacité à trancher un arbitrage et la qualité de la
formalisation. Cette évaluation ne remplace pas les épreuves de certification
des titres visés.

## 9. Accessibilité

- Les supports sont rédigés en français et fournis dans des formats ouverts et
  textuels (Markdown, ODT, ODS, SVG), agrandissables et compatibles avec les
  lecteurs d'écran.
- Les modèles sont modifiables : les textes, les couleurs et la taille des
  zones peuvent être adaptés sans perdre la structure du canvas ni de la fiche.
- Aucun contenu audio ou vidéo n'est requis pour suivre le cours.
- Le rythme, les supports et les modalités de travail peuvent être adaptés
  (temps supplémentaires, travail en binôme, restitution orale ou écrite) en
  lien avec l'organisme de formation.
- Le cours lui-même sensibilise à l'accessibilité : la persona met en évidence
  des situations de handicap temporaires ou situationnelles, et le chapitre 08
  relie ces situations aux exigences RGAA et WCAG.

## 10. Ressources

### Ressources du cours

- Les neuf chapitres du cours, de « Comprendre la persona » à « Persona d'usage
  et persona commerciale », dans le
  [dépôt du cours](https://github.com/DiginamicAcademy/Les-personas).
- L'annexe A — Ressources : glossaire, bibliographie et pistes pour aller plus
  loin.
- L'annexe B — Outils en ligne : Digipad, Digiboard, Miro, Canva, HubSpot Make
  My Persona, avec leurs limites et les précautions RGPD.
- Les modèles et canvas, dans les dossiers `modeles/` et `assets/` du cours.

### Références externes

- [Nielsen Norman Group — articles sur les personas](https://www.nngroup.com/topic/personas/)
- [CNIL — le RGPD et les données personnelles](https://www.cnil.fr/fr/rgpd-de-quoi-parle-t-on)
- [LibreOffice](https://fr.libreoffice.org/) pour ouvrir et modifier les modèles
  OpenDocument.
- [Inkscape](https://inkscape.org/fr/) pour modifier le canvas SVG.
- Les fiches France Compétences des titres visés, citées en section 1.

## 11. Mise à jour

Ce syllabus décrit la version **v1.0.0** du cours « La persona dans tous ses
états ». Il a été généré le **3 décembre 2026** à partir de `config.yaml` et du
contenu du cours, en même temps que `RNCP.yaml`.

Les deux documents suivent les versions publiées du cours : une nouvelle
version du dépôt du cours entraîne leur régénération. La version prise en compte
est consignée dans `CoursPublic.lock`, aux côtés de `RNCP.yaml` et de ce
syllabus.
