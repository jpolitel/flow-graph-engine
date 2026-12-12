# Changelog

Toutes les évolutions notables de ce projet sont documentées ici.

Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.1.0/) et le projet adhère
au [Semantic Versioning](https://semver.org/lang/fr/).

## [Non publié]

## [0.3.1] — 2026-12-12

### Modifié

- L'exploration exhaustive n'est plus réservée aux composantes d'au plus 14 nœuds : seul le
  budget d'expansions décide désormais. Le plafond rejetait des composantes peu reliées dont
  l'exploration complète ne coûtait que quelques centaines d'expansions sur 50 000.
  `getMaxReachableLength` devient ainsi exact sur bien plus de graphes, et `generateSequence`
  trouve un chemin existant là où les marches seules pouvaient le manquer.
- Le budget de l'exploration exhaustive est **partagé** entre les composantes d'un même
  appel au lieu d'être alloué à chacune : le coût d'un appel reste borné quel que soit le
  nombre de composantes.

### Notes

- Coût mesuré sous Node sur des graphes aléatoires de 60 et 200 nœuds, où le budget
  s'épuise sans rien prouver : environ +12 ms par appel de `getMaxReachableLength`. Sur les
  graphes que le budget suffit à prouver, la borne cesse de fluctuer d'un appel à l'autre.
- Aucun changement d'API.

## [0.3.0] — 2026-08-21

### Ajouté

- Découpage explicite du sous-graphe en composantes faiblement connexes. La taille d'une
  composante majorant la longueur des chemins qu'elle contient, celles qui ne peuvent plus
  dépasser le meilleur chemin trouvé sont écartées : les tentatives ne sont plus dispersées
  sur des composantes sans espoir, et la recherche s'arrête dès qu'aucune ne peut faire
  mieux.
- Exploration exhaustive des composantes d'au plus 14 nœuds, sous budget d'expansions borné,
  lorsque les marches aléatoires n'ont pas atteint la longueur demandée. L'ordre de parcours
  est tiré au sort : la garantie ne se paie pas d'une séquence figée, et une graine reste
  reproductible.

### Modifié

- `getMaxReachableLength` renvoie désormais une borne **exacte** sur les sous-graphes assez
  petits pour être explorés entièrement, au lieu d'un minorant systématique. Au-delà, le
  comportement heuristique est inchangé. La valeur ne peut que croître à graphe égal : le
  contrat « la génération ne dépasse jamais la borne » est préservé.
- `generateSequence` atteint la longueur demandée dans des cas où les marches échouaient,
  typiquement un graphe où les points de départ tirés au sort mènent surtout à des
  culs-de-sac. À `maxAttempts: 1` sur un tel graphe, le résultat passe d'aléatoire à fiable.

### Notes

- L'exhaustivité est décidée par un budget d'expansions autant que par le nombre de nœuds :
  une composante de 14 nœuds peu reliée se prouve, la même densément reliée bascule sur
  l'heuristique.
- Aucun changement d'API : les deux améliorations sont internes à `generateSequence` et
  `getMaxReachableLength`.

## [0.2.0] — 2026-08-21

### Ajouté

- `seed` dans `GenerationOptions` : à graine, graphe et options identiques,
  `generateSequence` et `getMaxReachableLength` produisent toujours le même résultat. Les
  applications consommatrices peuvent ainsi tester des séquences exactes au lieu de se
  limiter à des invariants. Nombre ou chaîne, hachés de la même façon. Sans graine, le
  comportement est inchangé (`Math.random`).
- `nodeWeights` et `tagWeights` dans `GenerationOptions` : pondération du tirage du point de
  départ et du choix du successeur. Les poids **multiplient** le poids structurel issu du
  degré sortant, sans le remplacer ; les poids des tags d'un même nœud se multiplient entre
  eux, puis par le poids du nœud.

### Modifié

- Un candidat de poids nul n'est plus jamais tiré tant qu'un candidat de poids strictement
  positif subsiste. Un poids nul devient donc un « dernier recours » exact — le nœud reste
  empruntable s'il est le seul passage possible. Auparavant, un résidu de calcul en virgule
  flottante pouvait le sélectionner avec une probabilité de l'ordre de 2⁻³².

### Notes

- Un poids ne filtre pas : `requiredTags` reste le seul mécanisme d'exclusion.
- Le générateur pseudo-aléatoire (mulberry32, sans dépendance) est interne et volontairement
  absent de l'API publique.

## [0.1.1] — 2026-08-13

### Modifié

- Publication npm par Trusted Publishing (OIDC) au lieu d'un `NPM_TOKEN` en secret de
  dépôt. Changement d'infrastructure uniquement : le contenu du paquet est identique à
  celui de la 0.1.0.

## [0.1.0] — 2026-08-12

### Ajouté

- `buildGraph(nodes)` : compilation d'une liste de nœuds en graphe orienté, avec union des
  arêtes déclarées via `successors` et `predecessors`, suppression des doublons, des boucles
  sur soi-même et des références vers des nœuds inexistants.
- `generateSequence(graph, options)` : génération d'un chemin simple par marche aléatoire
  pondérée avec backtracking borné. Ne lève jamais d'exception ; retourne le meilleur chemin
  trouvé avec `truncated: true` si la longueur demandée est hors de portée.
- `getMaxReachableLength(graph, options)` : borne heuristique de la longueur atteignable
  dans le sous-graphe autorisé.
- `findDanglingReferences(nodes)` : diagnostic des références d'arêtes cassées, pour les
  scripts de validation de catalogue côté application.
- Filtrage du sous-graphe par `knownNodeIds` et par `requiredTags` (sémantique « au moins un
  tag en commun »).
- Double build CommonJS + ESM avec déclarations de types, sans dépendance runtime.
- Sourcemaps autonomes (`inlineSources`) : les sources TypeScript sont embarquées dans les
  `.map`, `src/` n'étant pas publié. Les stack traces des applications consommatrices
  remontent ainsi au TypeScript d'origine.
- Couverture des cas limites : graphe vide, nœud unique, nœud isolé, cycle simple,
  composantes disjointes, filtre excluant tous les nœuds, longueur nulle ou négative.

### Notes

- La génération utilise `Math.random` : elle n'est pas reproductible. Une stratégie
  déterministe seedable est prévue en 0.3.
- Les `tsconfig` évitent `moduleResolution: node` (alias `node10`), déprécié depuis
  TypeScript 6 et supprimé en TypeScript 7, au profit de `nodenext` — avec une sortie
  `esnext` + `bundler` pour le seul build ESM. Le projet reste compilé en TypeScript 5.x
  tant que `ts-jest` n'accepte pas TypeScript 6.
