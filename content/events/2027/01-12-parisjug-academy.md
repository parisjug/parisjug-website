---
date: 2027-01-12T19:00:00
#draft: true
publishDate: 2026-12-29
register: "https://www.helloasso.com/associations/bjpc/evenements/janvier-2027"
tags:
- java
- test
- AI
-  OpenSpec
- Copilot
- Globsframework
- Spring PetClinic
- QuickPerf
- JUnit
- JEP 483
- cache AOT
- GraalVM Native Image
owner: 
title: "Soirée Parisjug Academy 2027"
#videos:
---

## Date et lieu

* Mardi 12 janvier 2027 à 19h00
* Dans [les locaux de Mirakl]({{< ref "/location/mirakl.md" >}})

> Les sessions sont filmées et le public est photographié.
Les photographies sont ensuite publiées sur le site du Paris JUG et autres médias de l'associations Paris JUG.
En acceptant cette invitation, vous autorisez le Paris JUG à publier votre photo sur les médias sus-mentionnés.

> Les **inscrits** à l'évènement non présents **5 minutes avant le début de la session**, soit à 19h25, verront leurs **places remises à disposition**.  
Les **non inscrits** à l'évènement ne pourront donc y assister que sous réserve de **places disponibles** sur place **5 min avant le début de la session**, soit à 19h25.  
L’inscription implique de posséder une adresse mail valide sur laquelle vous recevrez une demande de confirmation à laquelle il vous faudra répondre afin de valider votre inscription.
**Toute inscription non confirmée ne sera pas prise en compte !**

{{< register-section >}}

## Détails

### 19h00 : Accueil

### 19h30 à 19h50 : OpenSpec et Copilot: Du ticket JIRA aux tests d'acceptance, automatisation du développement complet d'une story en mode "SDD" 

"Problématique: vérifier la conformité de l'implémentation d'une story en mode ""vibe coding"" depuis le ticket JIRA  en passant par les tests d'acceptance définis avec OpenSpec, jusqu'à la code review et la chaine CI/CD

1. Personnalisation d'OpenSpec avec des skills ""custom""
        ○ Synchronisation du cycle de vie du ticket JIRA avec le workflow OpenSpec,
        ○ Génération des tests d'acceptance dans JIRA sur la base du spec.md défini avec OpenSpec
2. Qualité du code généré:
        ○ Présentation des skills de codage ""ai-guidelines"" (extension Copilot/VS Code)

3. Implémentation avec Gherkin/Cucumber des tests d'acceptance définis avec OpenSpec

4. Exécution des tests d'acceptance et envoi des rapports avec JIRA/XRAY dans la chaine CI/CD

5. Synthèse et visualisation de la story (OpenSpec/JIRA/Execution XRAY) avec une extension VS Code ""maison""."

Par Vincent Ballada

### 19h50 à 20h10 : les bibliothèques ont un métamodèle et nous ?

Je souhaiterais presenter de nouveau Globsframework. Mais en passant par l'angle du code générique présent dans beaucoup de libraries (hibernate, Json, etc)

Par Marc Guiot

### 20h10 à 20h30 : Monde ouvert, monde fermé : jusqu’où contraindre Java pour démarrer plus vite ?

Pour démarrer plus vite, Java doit déplacer du travail avant l'exécution et, pour cela, accepter des contraintes. Project Leyden (JEP 483, cache AOT) et GraalVM Native Image répondent par deux contrats opposés : des contraintes faibles et sélectionnables d'un côté, le monde fermé de l'autre. 

Démos sur Spring PetClinic à l'appui, nous verrons ce que chaque contrat coûte et ce qu'il rapporte.

Par Max	Tekpa

### 20h30 : Buffet offert par [Mirakl]({{< ref "/location/mirakl.md" >}})

[{{< figure src="/img/sponsors/2027/mirakl.svg" alt="mirakl" class="sponsor-svg-logo" width="250" >}}]({{< ref "/location/mirakl.md" >}})

### 20h30 à 20h50 : Ils étaient dix ! — Les dix anti-patterns qui saccagent vos tests unitaires

"Vos tests sont tous verts, votre couverture affiche 100 %... et pourtant, un bug de plus passe en prod.

Comme dans un bon roman policier, le coupable est souvent sous vos yeux : un anti-pattern de test.

Dans cette présentation, je vous emmène à la rencontre de dix suspects classiques, du Mockery qui ne teste que ses propres mocks au Slow Poke qui vous envoie prendre un café à chaque lancement.

Pour chacun, on décortique le symptôme, le problème qu'il cache, et surtout comment s'en sortir, pour écrire des tests qui disent enfin la vérité."

Par Christophe Charles 

### 20h50 à 21h10 : Un diff, une faille, un LLM : enquête sur une review ratée

Une pull request Java, un reviewer LLM qui signale, à raison, une faille. Affaire classée ?
Mais avec le même diff appliqué à du code sain, il arrive à la même conclusion. 
Sur une autre PR en apparence anodine, il ne détecte rien, et la faille passe inaperçue. 
Rien d’anormal à cela : avec le diff seul, le modèle ne dispose d’aucun élément pour distinguer le code vulnérable du code sain.
 
Exécutions réelles à l’appui, j'enquêterai sur plusieurs cas. 
Code appelé, code voisin, configuration, usages : l'indice qui aurait pu permettre au modèle de conclure de façon exacte n'est jamais au même endroit, et le contexte qui révèle une faille n'est pas toujours celui qui prouve son absence. 

Je montrerai aussi pourquoi durcir la consigne ne fait que déplacer l'erreur, ce que dit la recherche récente, et donnerai quelques pistes pour choisir ce contexte.

En bref, je propose une introduction accessible à un problème complexe : quel contexte fournir au modèle pour obtenir une review utile ?"

Par Sophie Laurent

### 21h10 à 21h30 : Dompter son IA pour éviter les  N+1 select avec quickperf

Les LLM accélèrent fortement le développement de fonctionnalités, mais ils accélèrent aussi l’arrivée de problèmes en production.

Non déterministes par nature, ils génèrent facilement du code qui « marche » tout en introduisant des anti-patterns classiques comme les N+1 selects avec Hibernate ou Spring Data JPA. 

Dans cette présentation, nous verrons concrètement les problématiques spécifiques que les LLM amènent lorsqu’on leur demande d’écrire du code métier ou d’accès aux données, comment les « dompter » avec QuickPerf qui permet de détecter rapidement les N+1 selects pour sécuriser le code généré.

Un cas concret sera présenté en démo : on laisse l’IA produire du code, on détecte le N+1, on le corrige, puis on le verrouille avec un test QuickPerf.

L’objectif est de repartir avec des réflexes concrets pour faire de son assistant de code un allié de la performance, plutôt qu’un générateur silencieux de problèmes de performance en production.

Par Walid Debbech 

### 21h40: Vote et remise des diplômes

### 22h00 : 3ème mi-temps des juggers

{{< replay-section >}}

## Feedback

{{< sponsor-section >}}

{{% coc-section %}}