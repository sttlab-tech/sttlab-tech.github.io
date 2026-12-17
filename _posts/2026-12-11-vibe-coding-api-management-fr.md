---
layout: post
title: "Qui gardera les gardiens ? L'API Management à l'ère du vibe coding"
date: 2026-12-11
lang: fr
published: true
tags: [API Management, IA agentique, DevSecOps]
description: "L'API Management sert à garder le contrôle de ses IA. Or c'est de plus en plus l'IA qui écrit les APIs et leurs politiques, et qui outille leur gouvernance : le gardien est en passe d'être construit par ce qu'il doit garder. Où tracer la ligne entre ce que l'IA fait et ce que l'humain décide ?"
read_time: 12
---

« Qui gardera les gardiens ? » La question est de Juvénal (*Quis custodiet ipsos custodes ?*) ; elle a dix-neuf siècles, et n'a jamais autant résonné qu'à l'ère de l'IA. La culture populaire lui a donné de nombreux visages. Dans *Terminator 2*, pour protéger l'humanité d'une machine, on envoie une autre machine. Dans *Blade Runner*, celui qui traque les réplicants en est peut-être un lui-même. Entre le contrôleur et le contrôlé, la frontière se brouille.

L'API Management en est exactement là. Il est devenu l'un des principaux dispositifs par lesquels une entreprise garde le contrôle de ses IA : savoir ce qui est exposé, qui s'en sert, ce que cela coûte, et pouvoir dire stop. Mais ce que l'ère de l'IA exige de lui dépasse ce qu'une équipe peut tenir à la main : des APIs par centaines, des agents qui en appellent d'autres, une identité à vérifier à chaque appel, une chaîne de responsabilité à conserver de bout en bout. Pour tenir cette échelle et cette complexité, l'API Management doit s'industrialiser bien plus fortement qu'il ne l'a fait jusqu'ici : automatiser, standardiser, partout. Or seule l'IA industrialise à ce rythme. C'est elle, de plus en plus, qui écrit les contrats, les politiques et les tests ; c'est vers elle aussi qu'on se tourne pour lire un trafic qu'aucune équipe ne peut plus suivre. Elle tend à fabriquer le dispositif, puis à le surveiller. Le gardien, l'API Management, se trouve peu à peu construit, et secondé, par ce qu'il doit garder : l'IA.

Le paradoxe est réel. Mais quelle autre voie, sinon se laisser submerger ? Plutôt que de se demander s'il faut s'appuyer sur l'IA, mieux vaut en fixer les limites : ce qu'on lui confie, ce que l'humain se réserve, et de quelle IA on accepte de dépendre.

## L'API Management, plus nécessaire que jamais

À l'ère du *vibe coding*, on génère une API en quelques minutes : on décrit une intention en langage naturel, et l'IA écrit le code. Certains y voient la fin de l'API Management, alors que c'est sa révolution qui commence : de la conception d'une API à son retrait, l'IA en chamboule chaque étape.

Elle agit aux deux bouts de la chaîne. En amont, elle écrit : avec le *vibe coding*, les APIs se comptent très vite par centaines. En aval, elle consomme : appeler un modèle, lire une donnée, déclencher une action par un outil MCP, tout passe par des interfaces, au point que l'IA agentique consacre l'omniprésence des APIs dans l'architecture d'entreprise.

Dans l'API Management lui-même, l'IA intervient à tous les niveaux. Le *vibe coding* ne s'arrête pas au développement des APIs : il produit aussi leur gouvernance, des politiques à la configuration des gateways et aux pipelines de déploiement, tout ce qui relève de l'API Management proprement dit. En production, enfin, des modèles de classification surveillent le trafic.

Mais l'IA à tous les niveaux, ce n'est pas l'IA aux commandes. Entre ce qu'elle fait et ce que l'humain décide, entre ce qui peut être probabiliste et ce qui doit rester déterministe, il faut tracer une ligne.

## Avant Git, l'IA agit

Cette ligne existe déjà dans toutes les organisations qui livrent du logiciel : c'est le dépôt Git.

En amont, l'IA peut agir. Elle propose un contrat, génère le code et les politiques, écrit les tests, les exécute, lit les erreurs, corrige, recommence. C'est le territoire du *vibe coding*. Tout cela est probabiliste — deux exécutions ne donneront pas deux fois le même résultat — et on l'accepte, parce que rien de ce qu'elle fait à ce stade n'a d'effet en production. Elle travaille dans un périmètre isolé.

On attend d'une API qu'elle soit sûre, traçable, et capable de rendre des comptes : qui a demandé quoi, avec quels droits. Ces exigences se traitent dès la conception : c'est le *shift left*. La pratique est connue de longue date, mais elle demande un travail minutieux que, faute de temps, on escamotait souvent. L'IA lève cet obstacle : contrat, politiques, tests, pipeline de déploiement, elle écrit tout, pour chaque API.

Ce qui franchit la frontière, en revanche, ce sont des fichiers : un contrat, du code, des politiques, des tests. On sait qui les a déposés et ce qui a changé depuis la version précédente, et l'on peut toujours revenir en arrière. Surtout, tout y reste lisible : un humain peut vérifier ce qui entre, et l'auditer si nécessaire. Le code revient donc en force, et le no-code change de métier : il ne sert plus à écrire, mais à relire, car un schéma se lit plus vite que mille lignes générées. D'où une règle simple, qui évite bien des débats : ce qui fait foi, c'est le code versionné dans Git. Le prompt, lui, ne donne qu'une intention.

Reste un risque : cent APIs, cent manières de faire. L'éviter est le rôle du *platform engineering*, et l'IA s'y révèle un remarquable outil de standardisation. Les règles de la plateforme sont consignées dans des *skills*, de simples fichiers texte que l'assistant applique dès la génération ; un catalogue, qu'il consulte avant de créer quoi que ce soit, évite les doublons. L'API d'une équipe ressemble ainsi à celle de l'équipe voisine sans qu'un architecte ait à tout contrôler.

Cette plateforme fonctionne en libre-service. Les équipes métier, qui connaissent le besoin, s'abonnent à ce qui existe et créent ce qui manque, sans ticket ni expert à attendre. Elles avancent vite et en autonomie, parce que tout ce qu'elles trouvent au catalogue — APIs, événements, modèles IA, agents, outils MCP — est déjà gouverné. C'est ce qui concilie agilité et contrôle. L'équipe API Management, elle, change de métier : elle ne fabrique plus chaque API, elle construit la plateforme.

## Après Git, l'homologation ne change pas

Une fois le code dans Git, l'IA n'agit plus. Ce qui est commité emprunte les mêmes canaux d'homologation qu'aujourd'hui : mêmes étapes, mêmes environnements, mêmes validations. Des chaînes automatisées, mais pas agentiques — rejouables, auditables, qui produisent le même résultat à chaque exécution.

C'est moins un conservatisme qu'une mesure d'atténuation du risque. Le cadre de conformité existant reste valable, précisément parce que l'agent ne déploie pas et n'homologue pas. Aucun auditeur n'a à se prononcer sur le comportement d'un modèle : il se prononce, comme hier, sur un artefact et sur la chaîne qui l'a conduit en production.

Reste une objection sérieuse : cette homologation, conçue pour un rythme humain, tiendra-t-elle face à des centaines d'APIs ? Pas telle quelle. Il faut l'enrichir, et l'IA y contribue, à condition de rester du bon côté de la ligne. Elle crée le problème du volume ; elle fournit aussi de quoi y répondre. Elle sait produire à faible coût ce qu'on n'écrivait jamais faute de temps : tests aux limites, tests de sécurité, tests de charge. Or un test généré, une fois dans Git, est du code comme un autre : il rend le même verdict à chaque exécution. L'IA renforce donc l'homologation sans y introduire de hasard.

Encore faut-il que ces tests ne soient pas le miroir du code qu'ils vérifient. Si le même agent écrit l'un et l'autre à partir du même contresens, les tests passeront, et l'erreur avec eux : un test déterministe n'est pas pour autant un test juste. Ils doivent donc dériver du contrat, pas de l'implémentation, être produits par un autre agent que celui qui a codé l'API, et rester vérifiables au même titre que le reste. « Il faut que, par la disposition des choses, le pouvoir arrête le pouvoir », écrivait Montesquieu. C'est la meilleure réponse à Juvénal : des contrôles croisés et indépendants plutôt qu'une chaîne de surveillants. Elle vaut aussi entre IA.

## En production, ce n'est plus la même IA

En production, l'IA est toujours là, mais elle change de rôle : elle n'agit plus, elle surveille. On n'a d'ailleurs pas besoin d'elle partout. Limiter un débit, vérifier qu'un appel respecte son contrat : des politiques APIM classiques, déterministes, le font très bien sans elle. Elle devient nécessaire pour ce qu'on ne sait pas écrire à l'avance : un agent qui respecte tous ses quotas mais aspire lentement la base clients, une requête parfaitement conforme qui cherche à manipuler un modèle. Il ne s'agit plus de vérifier une règle mais de lire un comportement, et à cette échelle aucune équipe ne le fait à l'œil nu.

On retrouve ici le paradoxe de départ, et le soupçon de *Blade Runner* : si le contrôleur est de même nature que le contrôlé, il en partage les faiblesses. Tout l'enjeu est d'éviter cette confusion, et c'est possible : ce n'est pas la même IA des deux côtés de la frontière. En amont, des modèles génératifs, qui suivent des instructions — donc manipulables, sujets aux hallucinations et à l'empoisonnement du contexte. En aval, des modèles de classification et de détection d'anomalies, issus du *machine learning* classique : ils ne génèrent rien, ne suivent pas d'instructions, reçoivent des données et rendent un score. On ne les retourne pas avec une phrase cachée dans une donnée. Moins vulnérables, donc, mais pas infaillibles : un classifieur se trompe, se contourne et dérive.

Surtout, il ne décide pas. Bloquer une requête anormale se joue en quelques millisecondes, sans humain ; mais le modèle se borne à noter, et c'est une politique qui tranche : laisser passer, ralentir, bloquer, alerter. Ces politiques et leurs seuils, une IA peut les écrire ; mais ils sont versionnés comme le reste, et c'est un humain qui les homologue. L'humain garde aussi la main sur le tableau électrique : des disjoncteurs coupent d'eux-mêmes un agent qui boucle ou un budget qui s'emballe, un *kill switch* permet de tout arrêter. Et lorsqu'un modèle génératif intervient en production, pour expliquer une alerte ou proposer une correction, il ne fait que proposer : un humain tranche.

## Pouvoir changer de modèle, et savoir s'en passer

Reste à savoir de quelle IA l'on parle. Si nos défenses reposent sur le modèle d'un fournisseur américain ou chinois, la question de la souveraineté se pose d'elle-même. Elle porte moins sur le choix du modèle que sur la possibilité d'en changer.

Cette possibilité se construit. L'IA écrit dans des formats standards, dépose ses fichiers dans Git, et n'agit sur la plateforme que par des interfaces ouvertes : une ligne de commande, une API, un protocole comme MCP. Rien dans la plateforme ne dépend alors d'un modèle en particulier, et chacun vient avec le sien — *bring your own model* —, auto-hébergé ou opéré par un fournisseur européen. Les modèles passent ; ce qui dure, ce sont les règles, les templates, les *skills*. Là est le patrimoine de l'entreprise, à condition qu'il loge chez elle, dans son Git, dans un format ouvert : s'il vit dans l'outil d'un fournisseur, on n'a fait que déplacer le verrou.

La frontière Git a ici une seconde vertu. Qu'un fournisseur coupe l'accès du jour au lendemain, et rien ne s'arrête côté APIs : ce qui tourne en production est du code, et il nous appartient. Quant aux modèles de classification utilisés en production, ils sont assez petits pour tourner sur notre infrastructure et s'entraîner sur notre propre trafic.

Le risque est ailleurs. Dans les prix, d'abord : il y aura des chocs pétroliers de l'IA. Hier, on redoutait le départ du collaborateur qui savait tout ; demain, on redoutera un changement dans les conditions d'utilisation d'un outil. Cela appelle un plan de contingence, pensé avant. Dans la capacité à corriger, ensuite. Le jour où il faut patcher en urgence une API écrite par une IA devenue indisponible, il n'y a que deux voies : un autre modèle, ou la main. La première suppose de l'avoir essayé avant la crise, car les modèles ne se comportent pas tous de la même façon. La seconde suppose que quelqu'un sache encore lire et écrire ce code. Cette compétence s'entretient : on relit pour de vrai, et de temps à autre on traite un correctif sans IA, comme on fait un exercice incendie.

## L'IA propose, l'humain dispose

Résumons, en quatre principes :

- **Une frontière, Git.** Avant, l'IA génère : elle est probabiliste, ce qu'elle produit ne l'est pas. Après, on exécute du code déterministe.
- **La bonne IA au bon endroit.** Générative là où l'erreur se rattrape, de classification là où elle coûte cher.
- **La liberté de changer de modèle**, et si possible de s'en passer.
- **Un humain aux commandes.** Il fixe les règles que les machines appliquent, et peut vérifier ce qui entre.

Le paradoxe, lui, n'est pas levé : on ne garde pas le contrôle de ses IA sans IA. L'IA est à la fois ce qu'il faut maîtriser et ce qui permet de le faire. Tout tient aux règles qu'on lui fixe, et à celui qui les fixe.

Aujourd'hui, c'est encore un humain : l'IA propose, l'humain dispose. Mais sa place a changé. La défense antimissile le montre depuis longtemps : quand l'interception se joue en secondes, personne n'appuie sur un bouton. La machine évalue la menace, une règle d'engagement tranche, et cette règle a été fixée par des humains, qui gardent la main sur l'interrupteur. C'est le schéma de nos gateways. L'humain n'est pas sorti de la boucle ; il est remonté en amont, de la décision à la règle. Rien ne garantit qu'il y reste. Il faudra qu'il comprenne encore les règles qu'il valide. Il faudra surtout qu'on veuille encore de lui. Sa validation ralentit tout, et elle coûte. Juvénal demandait qui garderait les gardiens. Notre époque pose une question plus prosaïque : combien de temps acceptera-t-on encore de les payer ?
