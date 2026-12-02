---
date: 2026-12-08T19:00:00
draft: false
publishDate: 2026-12-01
# TODO: décommenter avec le bon lien une fois l'événement HelloAsso créé
register: "https://www.helloasso.com/associations/bjpc/evenements/decembre-2026-1"
tags:
 - Vidocq
 - Jakarta EE
 - MicroProfile
 - Java 25
 - Live coding
owner: 
title: "Soirée Vidocq, la stack Java souveraine"
#videos:
---

## Date et lieu

* Mardi 08 Décembre 2026 à 19h00
* Au [Morning Laborde]({{< ref "/location/morning-laborde.md" >}}) (2 rue Laborde, 75008 Paris), lieu réservé par [SCIAM](/about/sponsors#sciam)

> Les sessions sont filmées et le public est photographié.
Les photographies sont ensuite publiées sur le site du Paris JUG et autres médias de l'associations Paris JUG.
En acceptant cette invitation, vous autorisez le Paris JUG à publier votre photo sur les médias sus-mentionnés.

> Les **inscrits** à l'évènement non présents **5 minutes avant le début de la session**, soit à 19h25, verront leurs **places remises à disposition**.  
Les **non inscrits** à l'évènement ne pourront donc y assister que sous réserve de **places disponibles** sur place **5 min avant le début de la session**, soit à 19h25.  
L’inscription implique de posséder une adresse mail valide sur laquelle vous recevrez une demande de confirmation à laquelle il vous faudra répondre afin de valider votre inscription.
**Toute inscription non confirmée ne sera pas prise en compte !**

{{< register-section >}}

<!-- TODO: supprimer cette section une fois le lien HelloAsso activé -->
## Inscription

Les inscriptions ouvriront le **jeudi 3 décembre 2026 à 7h00**.

## Détails

### 19h00 : Accueil

### 19h30 : Vidocq : quatre phrases, un TCK, et un runtime Jakarta EE complet

Mars 2026 : quatre phrases tapées dans Claude Code, avec le TCK officiel comme seul juge.
Huit mois plus tard, Vidocq est un runtime Java 25 certifié Jakarta EE 11 Core Profile et compatible MicroProfile, dont la version 0.4.0 est sortie fin novembre.
Comment l'IA a aidé, et où elle s'est trompée, on vous le racontera en quelques minutes.
Le reste de la soirée est consacré à ce qu'on a construit.

Vidocq implémente 21 spécifications qui passent leur TCK officiel : CDI Lite, REST, JSON-P et JSON-B pour le Core Profile, Servlet, Pages, Expression Language, Tags et Data côté Web Profile, et les huit specs de MicroProfile, de Config à Telemetry.
Persistence, Security et WebSocket sont déjà disponibles en preview.
Le tout tourne sur son propre serveur HTTP (HTTP/1.1, HTTP/2, TLS, gRPC), sans aucun framework tiers dessous.

Quatre choix d'architecture font sa différence, et on montrera ce que chacun coûte :

* Des Java Modules stricts, du runtime jusqu'à votre application, ce qui donne des images jlink et des installeurs jpackage sans effort.
* Le travail déplacé au build : génération de code par annotation processing, extensions CDI exécutées à la compilation, et la réflexion seulement en dernier recours, comptée et visible.
* Presque aucune dépendance tierce au runtime, avec une supply chain qui se lit d'une traite et beaucoup de code à maintenir nous-mêmes.
* Java 25 en fondation : virtual threads, ScopedValue, Class-File API, et CRaC pour redémarrer sans warm-up.

Après la présentation, on fera une petite démo en direct (sans IA) : de `vidocq create` à une image jlink, en passant par le mode dev et le code généré.

On finira par la roadmap vers la 1.0 et par les chantiers ouverts à qui veut y mettre les mains.

{{< speaker "antoine-sabot-durand" >}}

{{< speaker "yann-blazart" >}}

### 20h30 : Buffet offert par [SCIAM](/about/sponsors#sciam)

[{{< figure src="/img/sponsors/2026/sciam.svg" alt="sciam" class="sponsor-svg-logo" width="250" >}}](/about/sponsors#sciam)

### 21h00 : 30 minutes pour créer votre première application Vidocq, la stack Java souveraine 100 % européenne, sans aucune dépendance externe

Vidocq est une implémentation open source du Jakarta EE Core Profile et de MicroProfile, écrite en pur Java, sans aucune dépendance externe et validée par 5 650 tests TCK officiels.
Tout a commencé il y a quelques mois comme une expérience : vérifier si un agent de code, armé de specs détaillées et des TCK, pouvait construire une stack Java complète en partant de zéro.

Quelques mois plus tard, nous y voilà : une stack fonctionnelle, avec pas moins de 15 modules indépendants couvrant l'intégralité du Core Profile et de MicroProfile !
Rejoignez-moi pour une session de live coding où je vous ferai découvrir Vidocq en construisant de zéro une application complète qui utilise la plupart des modules disponibles.

Pas de slides, juste du live coding « humain », et peut-être un peu de vibe coding pendant les 5 dernières minutes.
Mon objectif : qu'à la fin de la session, vous ayez envie d'essayer cette stack et de contribuer à faire connaître ce beau projet souverain européen !

{{< speaker "sebastien-blanc" >}}

### 22h00 : 3ème mi-temps des juggers

{{< replay-section >}}

## Feedback

{{< sponsor-section >}}

{{% coc-section %}}
