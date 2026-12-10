# Pièges de production

Relevés en production entre juin et décembre 2026, sur de vraies scènes. À lire avant d'ouvrir une scène lourde, de dupliquer un comp, de référencer un précomp ou de livrer. En cas de doute, `get_layer_definition` et les hints du MCP font foi.

## Scène et session

- **Grosse scène** : ouvrir par `api.openScene` puis tout parcourir (`getAllSceneLayers`, connexions) a figé Cavalry. Laisser l'utilisateur ouvrir la scène, puis faire des lectures ciblées. Si Cavalry se relance sur un écran noir, renommer `~/Library/Preferences/Cavalry/workspace.json` (macOS) remet l'interface en place.
- **Comp actif** : l'utilisateur peut en changer pendant la séance. Faire `api.setActiveComp(...)` dans le script même qui crée, importe ou mesure.
- **`return` au premier niveau** d'un `execute_script` est refusé.
- **`api.setFrame`** est limité à la plage de lecture du comp. Pour tester hors plage, élargir `playbackEnd`, puis restaurer.
- **« Script execution failed » ne veut pas dire que rien n'a été fait** : `api.createCompReference` a renvoyé cette erreur alors que la référence existait. Vérifier avant de relancer.
- **Repères de timeline** : `api.getTimeMarkers()` sans argument (attributs `absTime`, `label`). Ce sont des consignes de l'utilisateur : les lire avant d'agir.

## Clés et courbes

- Clés pointées : `rotation.z` (pas `rotation`), `scale.x` **et** `scale.y` ensemble. `getKeyframeTimes` ne liste pas toujours `position.x` et `position.y` : les interroger directement.
- **Sélectionner des clés ne sélectionne pas le calque** (`api.getSelection()` reste vide). Passer par `api.getSelectedKeyframeIds()` et `api.getAttributeFromKeyframeId(id)`, puis retrouver le calque avec `api.getKeyframeIdsForAttribute`.
- **Aucune lecture de tangente** : `modifyKeyframeTangent` écrit seulement. Un panneau d'easing montre ce qui va être appliqué, pas l'existant.
- **Échelle négative** : une courbe élastique ou une anticipation peut passer sous 0, et l'élément se retourne. Échantillonner le minimum ; borner la clé fautive à 0 garde le reste de la courbe.
- Pas de clés sur l'`index` d'un `assetFromSmartFolder` (valeurs figées) : préférer `frame` + `javaScript`, et revérifier dans un appel séparé.

## Comps et références

- **Décaler une référence** : `api.offsetLayerTime(ref, n)`. `api.set(timeOffset)` n'a pas l'effet attendu.
- **Cadences différentes** : activer `preserveFPS` sur la référence (comp à 30 i/s dans un comp à 23,976).
- **Une référence est rognée à sa propre résolution** : calculer l'échelle pour couvrir, sinon des bandes apparaissent.
- **Son pivot est centré sur son contenu** : la position finale ne se déduit pas de « échelle × contenu ». Mesurer l'emprise sur un rendu.
- `api.duplicate` copie aussi les connexions amont : `disconnectInput` ensuite. Une copie peut arriver décalée : comparer son emprise à celle de la source. `api.duplicate(comp, false)` partage les précomps au lieu de les copier.
- Dupliquer un `autoAnimate` depuis un autre comp que le comp actif donne une copie qui lit mal le temps : dupliquer le comp entier.
- Dossiers d'assets : `api.createAssetGroup` (`api.create("assetGroup")` est interdit).
- Un calque garde le point de sortie que le comp avait à sa création : `setOutFrame` aussi sur le calque.

## Images, vidéo, texte

- **`footageShape` ne se crée pas par script** : importer à la main (glisser-déposer, Separate Layers pour un fichier en calques).
- `api.reloadAsset("asset#N")` met à jour les pixels d'un fichier en calques, **pas** les positions ni les tailles. Un changement de mise en page demande un nouvel import.
- Modifier le pivot d'un `footageShape` déplace le calque : `position += pivot`, puis vérifier avec `getBoundingBox`.
- Changer de vidéo : `api.loadAsset`, puis `api.connect(asset, "id", imageShader, "image", true)`.
- `autoAnimate` sur un **groupe** traite chaque forme séparément, sans décalage : un `autoAnimate` par mot. Son décalage est une durée totale répartie entre les mots : pour caler un seul mot, le séparer.
- `circleDistribution` : `startAngle` = 90° moins l'angle usuel.
- **Fond transparent** : passer `{r,g,b,a:0}`. Une chaîne à huit chiffres est lue en ARGB (`"#20202000"` donne un voile gris).

## Interface de script

- `ui.Draw` : Y vers le haut. Noms exacts : `ui.Checkbox`, `addEntry`, `setMin` / `setMax`. `setRange`, `setFixedWidth`, `setSpacing` et `setChecked` n'existent pas et laissent une fenêtre vide.
- Suivre la sélection en direct : `ui.addCallbackObject(obj)` avec `onKeySelectionChanged`, `onSelectionChanged`, `onAttrChanged`…

## Contrôler avant de livrer

- `snapshot_layer` peut sortir blanc ou oublier des précomps décalés : contrôler avec `api.renderPNGFrame`. **Après un `api.connect`, rendre deux fois** : la première image peut être périmée.
- Mesurer sur la couche alpha du rendu plutôt qu'à l'œil : `ffmpeg … alphaextract,bbox` pour l'emprise, `alphaextract,format=gray,signalstats` pour les images d'apparition et de disparition (seuil bas, environ 5 : 20 rate un voile à 9 %).
- Extraire une image précise avec `select='eq(n,…)'` ; `-ss` avant `-i` sur deux entrées a donné une image fausse.
- Échantillonner chaque pièce image par image (minimum et maximum d'échelle, rotation, opacité), et dire ce qui n'a pas été vu en lecture continue.

## Suivre un point filmé

Deux étages : un null `TRACK` porte les clés de suivi (ne pas toucher), un null enfant `REGLAGE` reste libre et sans clé. Les effets se branchent sous `REGLAGE`. Si le suivi est posé sur le calque que l'utilisateur déplace, son geste casse le suivi.
