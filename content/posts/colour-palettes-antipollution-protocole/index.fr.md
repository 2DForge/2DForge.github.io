---
date: '2026-11-30T10:09:09+01:00'
draft: false
title: "Harmony colour palettes : un&nbsp;tuto&nbsp;antipollution"
tags: ['toon boom', 'harmony']
categories: ['Pipeline', 'Colour Palettes']
keywords: ['animation 2D', 'pipeline', 'colour palettes', 'antipollution', 'toon boom' ]
description: 'Toon Boom Harmony : un protocole éprouvé en production pour éviter la pollution des colour palettes (doublons, TPL, pencil textures) et alléger votre serveur.'
summary: 'Harmony permet une gestion très ouverte des colour palettes, mais, sans contrôle fin, la pollution des "colour palettes" peut vite devenir apocalyptique ! Cette pollution a des impacts directs sur les performances du logiciel mais aussi sur le serveur qui répertorie tous les fichiers colour palettes. Voici un protocole pour y remédier.'
featureimage: 'featured.webp'
showHero: true
heroStyle: 'background'
layoutBackgroundBlur: true
showTableOfContents: true
upcoming: false
---

{{< lead >}}
Harmony permet une gestion très ouverte des *palettes* (*colour* & *pencil texture*), mais, sans contrôle fin, la pollution des *palettes* peut vite devenir apocalyptique ! Voici un protocole éprouvé en production pour y remédier.
{{< /lead >}}

## Résumé

{{< steps >}}
{{< step number="!!" title="La pollution peut coûter très cher" >}}
  La pollution du dossier *palette-library* affecte les performances d'Harmony et l'accumulation des fichiers générés peut devenir énorme sur le serveur. 
  {{< /step >}}
{{< step number="1" title="Passer à Harmony 25.1" >}}
  Depuis cette version, Harmony optimise les *palettes* lors de la création d'un TPL (template, fichier .tpl).
  {{< /step >}}
{{< step number="2" title="Configuration des préférences" >}}
  Sans incidence sur la pollution, les préférences *Template* améliorent la gestion des *palettes* et prévient des problématiques.
  {{< /step >}}
{{< step number="3" title="Supprimer les *palettes* par défaut" >}}
  Toujours supprimer les *palettes* (*colour* & *pencil textures*) créées par défaut.
  {{< /step >}}
{{< step number="4" title="Créer une source unique pour les *palettes* communes et *Tool Presets*" >}}
  Créer une scène source unique pour toutes les *palettes* communes aux *assets* et aux *shots*. Créer depuis cette scène les *Tool Presets*.
  {{< /step >}}
{{< step number="5" title="Partager PROPREMENT les *palettes* communes et *Tool Presets*" >}}
  La façon de partager ces *palettes* communes et *Tool Presets* est la première des clés contre la pollution.
  {{< /step >}}
{{< step number="6" title="Toujours nettoyer les *TPLs* (si Harmony 25.0.1 ou antérieure)" >}}
  Le nettoyage des *palettes* des *TPLs* est la deuxième clé contre la pollution.
  {{< /step >}}
{{< /steps >}}


## La pollution
Elle se manifeste par de nombreux doublons de *colours* et de *pencil textures*, et par des *palettes* inutilisées embarquées dans les TPLs. Cette pollution des *palettes* a des impacts directs sur les performances du logiciel Harmony lors de l'édition d'une scène quel que soit le département. Mais cela impacte aussi le serveur qui répertorie tous les fichiers *palettes* .plt ainsi que tous les fichiers *pencil texture* .tga. Au gré des itérations de chaque plan, le serveur peut accumuler un nombre conséquent de fichiers totalement inutiles.

## Exemple et conséquences chiffrées

### Scène polluée
Dans cette capture d'écran (scène issue d'une véritable production), le dossier *palette-library* qui contient l'ensemble des *palettes* représente **973 fichiers** (.plt et .tga), 46 dossiers *pencil texture* et 1 dossier invisible .deleted, soit 1 020 éléments, pour **510 Mo**. Chacun des 46 dossiers contient plusieurs fichiers .tga qui servent pour les *pencil textures* (alors qu'au final, une seule est utilisée :grimacing:). Une grande partie des fichiers sont des doublons ou inutilisés. 
![dossier library scène polluée](pollution-palettes-exemple.webp)

Extrapolons à partir de cette donnée, l'occupation des dossiers *palette-library* sur le serveur pour une série TV de 52 épisodes (150 plans en moyenne) si tous les plans ont le même niveau de pollution (nombre et poids des fichiers), avec l'hypothèse que le pipeline copie chaque scène Harmony pour chaque itération (12) entre le premier build et la take compo finale validée. On obtient : **47,7 To** (52 x 150 x 12 x 510) et **91 millions de fichiers** (52 x 150 x 12 x 973). Tout ça rien que pour le stockage des *palettes*. J'espère que votre serveur est costaud !  

> *Scène Harmony polluée : 6 626 fichiers (en tout) / 4,5 Go.*  

{{< stats >}}
{{< stat value="11 %" label="Poids" >}}510 Mo / 4,5 Go<br>1 scène{{< /stat >}}
{{< stat value="15 %" label="Fichiers" >}}973 / 6626<br>1 scène{{< /stat >}}
{{< stat value="47,7 To 91 M" label="Total" >}} série TV 52 ep{{< /stat >}}
{{< /stats >}}


### Scène dépolluée

Maintenant nettoyons cette scène Harmony des *palettes* inutilisées (File > Remove Unused Files), voilà ce que l'on obtient : **18 fichiers** (17 .plt + 1 .tga + 1 dossier *pencil texture* + 1 dossier invisible .deleted = 20 éléments) pour **9,4 Mo**.  
**Soit une réduction de 98 % en poids de fichier et en nombre de fichiers**.  

![dossier library scene depolluée](palettes-clean.webp)

Extrapolons à partir de cette nouvelle donnée, l'occupation des dossiers *palette-library* sur le serveur pour cette même série TV. On obtient alors : **0,88 To** (52 x 150 x 12 x 9,4 Mo) et **1,7 million de fichiers** (52 x 150 x 12 x 18). C'est nettement mieux. Le serveur vous en remercira, la prod et l'IT pourront dormir sereinement :wink:.  

> *Scène Harmony dépolluée : 5 671 fichiers (en tout) / 4 Go*  

{{< stats >}}
{{< stat value="0,24 %" label="Poids" >}}9,4Mo / 4 Go<br>1 scène{{< /stat >}}
{{< stat value="0,32 %" label="Fichiers" >}}18 / 5671<br>1 scène{{< /stat >}}
{{< stat value="0,88 To 1,7 M" label="Total" >}} série TV 52 ep{{< /stat >}}
{{< /stats >}}

{{< lead >}}
Même si l'exemple pris reste excessif (mais pas forcément irréaliste), le but est de démontrer que la pollution des *palettes* n'est pas un problème à prendre à la légère. 
{{< /lead >}}

<div class="mt-6">
{{< alert icon="triangle-exclamation" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}

La **solution curative** (**File > Remove Unused Files**) existe mais elle doit être exécutée et réitérée régulièrement, demande du temps de développement si on veut l'automatiser et réclame des ressources informatiques, du temps d'exécution qu'il vaut mieux économiser.<br> **Un [protocole](/posts/colour-palettes-antipollution-protocole/#le-protocole) préventif est beaucoup plus intéressant !**

{{< /alert >}}
</div>

---

## L'origine du mal

### Colour ID & nomenclature

Voici le mécanisme à comprendre pour cerner les problèmes de gestion des couleurs. Avec Harmony chaque *colour* créée a sa propre ID. Ce qui implique que l'on peut créer autant de couleurs avec le même nom et la même valeur RVBA. Harmony identifie chacune de ces "mêmes" couleurs comme une couleur unique et les répertorie ainsi.  
![Info colour ](colour_params.webp)
En créant 4 scènes Harmony par défaut et en consultant le dossier *palette-library*, les 5 couleurs créées par défaut (Black/White/Red/Green/Blue) ont chacune une ID propre, seule la *colour* Vectorize Line a une ID identique. Les *Pencil Textures* par défaut ont quant à elles une ID identique. Enfin toutes les palettes ont une nomenclature propre (ici *NewScene1* + *NewScene1_pencil_texture*, *NewScene2* + *NewScene2_pencil_texture*, *NewScene3* + *NewScene3_pencil_texture*, *NewScene4* + *NewScene4_pencil_texture*).

![Dossier palette-library - colour ID](colourID.webp)
![Dossier palette-library - texture ID](textureID.webp)


### TPL

Avec Harmony 25.0.1 ou antérieure, quand un élément est placé en *Library* (TPL), l'ensemble des palettes qui contiennent les *colours* & *pencil textures* de la scène à l'origine du TPL est répertorié, même si l'élément n'utilise qu'une infime partie de ces *colours* & *pencil textures*. Si vous mettez en *Library* un élément qui utilise 1 palette, depuis une scène qui comporte 32 palettes, le TPL comportera alors ces 32 palettes : il aura sa propre pollution.

{{< alert icon="bell" >}}
  **À partir d'Harmony 25.1, Toon Boom a changé le comportement lors de la création d'un TPL : c'est enfin optimisé [(ici)](/posts/colour-palettes-antipollution-protocole/#%c3%a9tape-1--passer-%c3%a0-harmony-251).** 
{{< /alert >}}


### Exemple

Avec Harmony 25.0.1 ou antérieure, créons 1 *asset* à partir de chacune des scènes *NewScene2*, *NewScene3* et *NewScene4*, mettons-les en *Library* (.tpl), puis importons ces TPLs dans *NewScene1* :
![NewScene1_colour_palette](NewScene1_1.webp "NewScene1 : colour palette")
![NewScene2_colour_palette](NewScene1_2.webp "NewScene2 : colour palette")
![NewScene3_colour_palette](NewScene1_3.webp "NewScene3 : colour palette")
![NewScene4_colour_palette](NewScene1_4.webp "NewScene4 : colour palette")
![NewScene1_pencil_texture_palette](NewScene1_1text.webp "NewScene1 : pencil texture palette")
![NewScene2_pencil_texture_palette](NewScene1_2text.webp "NewScene2 : pencil texture palette")
![NewScene3_pencil_texture_palette](NewScene1_3text.webp "NewScene3 : pencil texture palette")
![NewScene4_pencil_texture_palette](NewScene1_4text.webp "NewScene4 : pencil texture palette")

On constate que chaque palette de chaque TPL a été importée. Pourtant, chaque *colour* et chaque *pencil texture* est strictement identique en valeur RVBA et en bitmap. On a donc 3 doublons de chaque *colour* et de chaque *pencil texture* !

Maintenant, refaisons le même import après avoir donné les mêmes noms aux palettes des TPLs : *default* et *pencil texture* :
![NewScene1_colour_palette](NewScene1_1rename.webp "Palette: default")
![NewScene1_pencil_texture_palette](NewScene1_1rename2.webp "Palette: pencil_texture")

On constate que chaque *colour* de TPL se retrouve dans la même palette *default*, mais que la *colour* *Vectorize Line* n'y est qu'une seule fois ! De même, dans la palette *pencil texture*, on ne retrouve qu'une seule fois chaque texture.  
Qu'est-ce qui s'est passé ? Lors de l'import, Harmony identifie chaque *colour* grâce à la paire *palette_name* / *colour ID*. Si cette paire est identique, Harmony ne réimporte pas la *colour*. Par défaut, la *colour* *Vectorize Line* et chaque *pencil texture* ont la même *colour ID* d'une scène à l'autre, et elles sont répertoriées dans des palettes de même nom : elles n'ont donc été importées qu'une seule fois.  
Les couleurs par défaut (*Black*/*White*/*Red*/*Green*/*Blue*) sont elles aussi dans une palette nommée *default*, mais comme elles n'ont pas la même *colour ID* d'une scène à l'autre, elles ont toutes été importées dans la palette *default* : elles sont dupliquées.

<div class="mt-6">

{{< alert icon="bell" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}**Ce qu'il faut retenir : une *colour* n'est pas dupliquée à l'import si son couple *palette_name* / *colour ID* est identique à celui déjà présent dans la scène.**
{{< /alert >}}

</div>

### Coût d'un import TPL

En reprenant notre scène d'exemple polluée, ses 74 *palettes* contiennent **1 189 entrées** *palette_name* / *colour ID*.

Importons dans cette scène un TPL dont la pollution est de **248 entrées** : avec Harmony 25.0.1 ou antérieure, c'est ce qui arrive à un TPL créé depuis une scène aussi polluée. Harmony doit alors comparer les entrées du TPL avec celles de la scène. Le nombre d'opérations dépend de l'algorithme de Toon Boom, que nous ne connaissons pas :
+ si Harmony compare toutes les paires d'entrées, cela peut aller hypothétiquement jusqu'à **294 872 opérations** (1 189 x 248) ;
+ s'il cherche directement chaque couple *palette_name* / *colour ID* (table de correspondance), ce sera de l'ordre de **1 437 opérations** (1 189 + 248).

Une fois dépolluée, cette scène n'a plus que **17 *palettes* pour 181 entrées** et le TPL dépollué ne contient plus que **5 *palettes* pour 31 entrées**.

Voici ce que donnent trois combinaisons d'import :

| Scène | TPL | Toutes les paires (n x m) | Recherche directe (n + m) |
|---|---|---|---|
| Polluée (1 189) | Pollué (248) | 294 872 | 1 437 |
| Polluée (1 189) | Dépollué (31) | 36 859 (8 fois moins) | 1 220 (1,2 fois moins) |
| Dépolluée (181) | Dépollué (31) | 5 611 (52,6 fois moins) | 212 (6,8 fois moins) |

Quel que soit l'algorithme, le gain va dans le même sens : entre la situation polluée et la situation dépolluée, Harmony a **de 6,8 à 52,6 fois moins d'opérations** à effectuer.

Par expérience, un temps d'import de TPL peut passer de 30 secondes à 1 seconde entre une situation polluée et dépolluée.

---

## Le protocole

{{< alert icon="fire" >}}
**Ce protocole est à mettre en place DÈS LE DÉBUT DU DÉPARTEMENT DESIGN car c'est à cette étape que l'origine de la pollution est créée !**
{{< /alert >}}


### Étape 1 : Passer à Harmony 25.1

  Cette version d'Harmony introduit un nouveau comportement :  
  les nouveaux TPLs créés ne contiennent plus l’ensemble des palettes figurant dans la liste des palettes de la scène ; ils incluent uniquement les palettes utilisées par les dessins présents dans le TPL !  
  [Release note officielle (General)](https://docs.toonboom.com/help/harmony-25/premium/release-notes/harmony/harmony-25-1-release-notes.html)  
  
 {{< alert icon="heart" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}
  **Le nettoyage des TPLs n'est plus à faire.  
  Il est automatisé directement par Harmony.  
  Rien que pour ça, une mise à jour s'impose !** :rocket:
  {{< /alert >}}  
  

### Étape 2 : Configuration des préférences
  Le choix du paramètre *Template* > *Paste* / *Drag & Drop* n'a pas d'incidence sur la pollution mais, selon la valeur choisie, il vous évitera d'autres soucis de gestion avec les *palettes*.
  Ce paramètre définit le comportement d'Harmony lors d'un copier / coller ou d'un cliquer / glisser depuis la *Library* ou entre 2 scènes Harmony.
  
  ![Harmony 25 préférences : Templates](Harm27_pref.webp "Harmony 25 et version ultérieure")
  ![Harmony 24 préférences : Templates](Harm24_pref.webp "Harmony 24 et version antérieure")

  ***Copy palettes if they do not exist*** est la valeur par défaut du paramètre. Avec cette valeur, les *palettes* sont associées à la scène dans laquelle on clique / glisse un élément ou un TPL.  
  + 1 > ça prévient que toute modification de *colour* par un artiste impacte l'ensemble de la prod et tout nouveau rendu.
  + 2 > ça simplifie totalement le partage de scènes avec des artistes à distance sur un poste autonome.  

  {{< alert >}}
  Pour les scènes **SHOT** (département box/lao/posing/anim/compo) imposer ce réglage : ***Copy palettes if they do not exist***
  {{< /alert >}}
  
  Avec la valeur ***Link to original palettes***, Harmony crée un "lien" vers la scène source, quand on clique / glisse un élément ou un TPL. Si la / les *palettes* de la scène source sont modifiées après, alors la / les *palettes* de l'élément / TPL sont mises à jour dans toutes les scènes où il est utilisé. Cette mise à jour fonctionne dans les 2 sens : une / des *palettes* modifiées dans une scène (où l'élément ou TPL a été importé) entraîne la modification de / des *palettes* de la scène source.  
  Mais attention le *LINK* n'évite ni la pollution ni l'inflation du nombre de fichiers .plt et .tga.  
  Le *LINK* n'est pas un vrai lien : les fichiers .plt et .tga sont quand même copiés dans le dossier *palette-library* ET leurs mises à jour sont automatisées. Les liens vers les *palettes* (chemin absolu) sont répertoriés dans le fichier *PALETTE_LIST*.
  ![fichier PALETTE_LIST](palette-link.webp "fichier PALETTE_LIST")

  
  {{< alert >}}
  Pour les scènes ***ASSET***, le ***LINK*** peut être intéressant lors de la phase de développement du design, la direction artistique étant évolutive.  
  {{< /alert >}}

  Une fois le design des assets validé, il ne devrait pas y avoir de changement des *palettes* en production. Le cas échéant (ça arrive souvent en début de prod) il est préférable d'éditer les fichiers .plt et .tga par script pour répercuter cette modification sur plusieurs fichiers .stage / .xstage.


### Étape 3 : Suppression des *palettes* par défaut
  Dès la création d'une nouvelle scène que ce soit pour un *asset* ou un *shot*, supprimer toujours les palettes *colour* & *pencil textures* qui sont créées par défaut.  
  ![Suppression des palettes (couleurs & textures) par défaut](palette_suppression.webp)

  {{< alert icon="bell">}}
  **Il n'y a qu'une seule exception, la scène qui sert de source pour les *pencil textures* si vous décidez d'utiliser une / des *pencil textures* par défaut existantes.**
  {{< /alert >}}

  Si vous avez besoin d'utiliser une / des *pencil textures* existantes par défaut alors supprimez toutes les *pencil textures* non utilisées et renommez la palette *pencil textures* suivant la *convention de nommage* de la prod.
  <br>
  Et si vous avez malencontreusement supprimé la *palette pencil textures* alors que vous vouliez utiliser une des textures par défaut, vous pouvez toujours les restaurer > [tuto](https://docs.toonboom.com/help/harmony-27/premium/drawing/recovering-default-pencil-texture-palette.html)

  
### Étape 4 : Création d'une scène source pour des *palettes* communes et&nbsp;*Tool&nbsp;Presets*

#### *Palettes* communes
  Dans un workflow 2D cut-out, il existe de nombreuses *colours* qui sont communes aux assets et aux scènes : celles pour les *Master-Controller*, les *Handles*, les *pencil textures*, les *mattes* etc.  
  Depuis votre scène source, créez la / les *palettes* qui regroupent ces couleurs communes, exemple ci-dessous :  
  Pour la prod *Polo sans bobo* | *© Big Company* une scène Harmony *commonPalettes_v001* a été créée qui regroupe les 4 *palettes* communes aux *assets* : CUTTER, POLO_PENCIL_TEXT, RIG, SHADOW. Cette scène a été mise à jour plusieurs fois jusqu'à la v003 pour couvrir les besoins naissants.

  ![Palette cutter](similar_palettes_1.webp "Palette CUTTER pour tous les mattes (rig/compo)")
  ![Palette pencil texture](similar_palettes_2.webp "Palette POLO_PENCIL_TEXT pour les pencil textures utilisées pour la line des assets")
  ![Palette rig](similar_palettes_3.webp "Palette RIG pour les couleurs de tous les Master controllers")
  ![Palette shadow](similar_palettes_4.webp "Palette SHADOW pour la colour des ombres au sol de tous les assets")

#### *Tool Presets*
  Si un projet demande l'utilisation d'outils de dessin à main levée (*pencil*, *brush*, *eraser*) pour des annotations mais surtout **pour du redessin par les designers ou animateurs, il est impératif de créer des *Tool Presets* pour éviter une autre source de pollution** (les outils *pencil* / *brush* / *eraser* utilisent des *colours* et parfois des *pencil textures*).  

  Toujours depuis votre scène source, créer vos *Tool Presets*.  
  Exemple de 3 *Tool Presets* : 1 pour le redessin (pencil + texture), 2 pour les annotations (pencil + colour). Utiliser les *Tool Properties* & *Pencil Properties* pour qualifier vos *Tool Preset*. Utiliser la fonction *New Tool Preset* pour les enregistrer.

  ![New Tool Preset](toolPreset_new.webp "Pour créer un Tool Preset > Tool Bar = Tool Presets")

  Le premier *Tool Preset* POLO_LINE (pour le redessin) = preset Fixed Thickness 2 + texture T_Charcoal (palette = POLO_PENCIL_TEXT) => Enregistrer ce *Tool Preset* sans *Colour*
  {{< gallery >}}
    <img src="toolPreset_1.webp" class="grid-w66" />
    <img src="toolPreset_new1.webp" class="grid-w33" />
  {{< /gallery >}}

  Le deuxième *Tool Preset* Annotation_RTK = preset Pencil 2 + colour C_cutter1 (palette CUTTER) + texture = none => Enregistrer ce *Tool Preset* avec *Colour*
  {{< gallery >}}
    <img src="toolPreset_2.webp" class="grid-w66" />
    <img src="toolPreset_new2.webp" class="grid-w33" />
  {{< /gallery >}}

  Le troisième *Tool Preset* Annotation_NOTES = preset Pencil 2 + colour C_cutter4 (palette CUTTER) + texture = none => Enregistrer ce *Tool Preset* avec *Colour*
  {{< gallery >}}
    <img src="toolPreset_3.webp" class="grid-w66" />
    <img src="toolPreset_new3.webp" class="grid-w33" />
  {{< /gallery >}}

  Vos 3 *Tool Presets* sont paramétrés :
  {{< gallery >}}
    <img src="toolPreset_icon1.webp" class="grid-w33" />
    <img src="toolPreset_icon2.webp" class="grid-w33" />
    <img src="toolPreset_icon3.webp" class="grid-w33" />
  {{< /gallery >}}

  Exporter vos 3 *Tool Presets* enregistrés (*Manage Tool Presets*).  
  Attention on ne peut pas nommer l'export :grimacing: !  
  Enregistrer les *Tool Presets* dans un dossier *Tool_Presets_v001*, pour pouvoir faire des mises à jour *Tool_Presets_v002*, *Tool_Presets_v003*… et garder des archives de vos *Tool_Presets*.
  ![tool presets export](exportToolPresets.webp "Export des 3 Tool Presets : POLO_LINE , Annotations_RTK, Annotation_NOTES")


### Étape 5 : Partager PROPREMENT les *palettes* communes et&nbsp;*Tool&nbsp;Presets*

#### Les *palettes* communes

  Dès la création d'une nouvelle scène Harmony (*asset* ou *shot*), après suppression des *palettes* par défaut, importer / linker les *palettes* communes.  
  Pourquoi ne pas simplement attendre l'import des *assets* (TPLs) ?  
  En important les *palettes* communes avant tout import de TPL dans une scène, vous êtes sûr d'avoir la bonne source. Si après cet import des *palettes* communes, vous importez un TPL dans une scène et que vous vous apercevez qu'une ou plusieurs *palettes* communes sont dupliquées, cela vous permet d'identifier qu'il y a une erreur de protocole. 
  ![Palette import](palettes_import.webp)

  {{< alert icon="comment" >}}
  ***IMPORT* vs *LINK***
  + **SHOT** : **toujours** ***IMPORT***
  + **ASSET** : *IMPORT* = sécurisé / *LINK* = souplesse  
  + *Différence technique* > [Configuration des préférences](/posts/colour-palettes-antipollution-protocole/#%c3%a9tape-2--configuration-des-pr%c3%a9f%c3%a9rences)
  {{< /alert >}}


#### Les *Tool Presets*

  Pour chaque artiste depuis son poste avant tout travail : 
  + supprimer tous les *Tool Presets* précédents 
  + puis importer, avec le *Manage Tool Presets* les *Tool_Presets*.
  ![tool presets import](importToolPresets.webp)

  {{< alert icon="eye" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}
  **Ainsi les *Tool Presets* utiliseront les bonnes *palettes* définies dans la scène *commonPalettes_v00X*.**
  {{< /alert >}}

  L'opération n'est à faire qu'une seule fois, les *Tool_Presets* sont enregistrés sur la session de l'utilisateur, ici :
  | OS | Chemin |
  |---|---|
  | **Windows** | `C:\Users\[nom_utilisateur]\AppData\Roaming\Toon Boom Animation\Toon Boom Harmony [Édition]\full-[version]-pref\` |
  | **macOS** | `/Users/[nom_utilisateur]/Library/Preferences/Toon Boom Animation/Toon Boom Harmony [Édition]/full-[version]-pref/` |
  | **Linux** | `/home/[nom_utilisateur]/Toon Boom Animation/Toon Boom Harmony [Édition]/full-[version]-pref/` |


  <div class="mt-6">
 
  {{< alert icon="triangle-exclamation" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}
  **PENCIL TEXTURE ORIGINALE**  
  Si vous avez créé votre propre *pencil textures* depuis un logiciel tiers (fichier png, tga, tif, psd, etc.), et l'avez importée dans la scène *palette* communes, **partagez cette nouvelle texture uniquement en partageant la *palette* de cette scène, qui contient cette nouvelle *pencil texture*.**  
  {{< /alert >}}
  </div>

  <div class="mt-6">

  {{< alert icon="triangle-exclamation" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}
  **Ne JAMAIS partager DIRECTEMENT le fichier source !!!**  
  Sinon pour chaque import de ce fichier par un artiste, la nouvelle *pencil texture* aura une *colour ID* propre pour chaque artiste. Pollution garantie :scream: !
  {{< /alert >}}
  </div>

#### Exemple d'import propre
  Buildons le plan *sh200* pour la box-anim, issu de [Polo sans bobo](https://www.bigcompany.fr/polo-sans-bobo/) (© [Big Company](https://www.bigcompany.fr)) une production qui a suivi ce protocole. Ce plan comprend les 4 TPLs  : *pickaxe_v002*,  *julietteSummer_v025*, *sophieSummer_v031*, *seatBelt_v002*. Chacun des TPLs embarque sa propre *colour palette* ainsi que les seules *palettes* communes utiles. Toutes les *palettes* inutilisées ont été supprimées (le *node shadow* est désactivé afin de mieux visualiser les drawings *shadow* dans cet exemple).  
  ![tpl pickaxe](pickaxe-TPL.webp "pickaxe_v002.tpl | ©BigCompanyProd_2025")
  ![tpl JulietteSummer](JulietteSummer-TPL.webp "JulietteSummer_v025.tpl | ©BigCompanyProd_2025")
  ![tpl sophieSummer](sophieSummer-TPL.webp "sophieSummer_v031.tpl | ©BigCompanyProd_2025")
  ![tpl seatBelt](seatBelt-TPL.webp "seatBelt_v002.tpl | ©BigCompanyProd_2025")

  Regardons le plan sh200 une fois le build fait (import de tous les assets : TPL & background) :
  on peut voir dans la *node-view* les 4 TPLs importés (pickaxe_v002, julietteSummer_v025, seatBelt_v002, sophieSummer_v031).  
  On retrouve les 4 *palettes* communes (CUTTER, POLO_PENCIL_TEXT, RIG, SHADOW) et chaque *colour palette* associée à un TPL (julietteSummer, sophieSummer, pickaxe, seatBelt).  
  Les 4 TPLs utilisent pour leur *line* les 2 mêmes textures (T_Charcoal, T_Rough) de la *colour palette* POLO_PENCIL_TEXT. Les 2 personnages ont chacun un *Master Controller* (display : Dis_julietteSummer_MC et Dis_sophieSummer_MC) ; ils utilisent la même *colour palette* RIG et leur ombre au sol utilise la même *colour palette* SHADOW.  
  Toutes les *palettes* communes partagent leurs *colours* avec les TPLs qui en ont besoin. Pas de duplicata, pas de pollution !

  ![exemple import palettes](tpl-import.webp "Polo sans bobo | ©BigCompanyProd_2025")
  

### Étape 6 : Nettoyage des *TPLs*
  Avec Harmony 25.0.1 ou version antérieure, le nettoyage des *palettes* inutilisées des TPLs est **indispensable pour ne pas propager la pollution**, voir le chapitre [TPL](#tpl).  
  
  Par expérience la différence, entre un import TPL pollué dans une scène également polluée ET un import TPL propre (nombre de *colour* & *pencil texture* optimale) dans une scène propre, peut être un facteur 30, voire plus, voire beaucoup plus.  
  Le temps d'import d'un TPL passe alors d'une demi-minute à une seconde… pas négligeable 😊 

  Pour les *assets* toujours nettoyer votre scène avant de mettre en *Library* votre *asset*.
  Pour les autres TPLs générés au fur et à mesure (en anim, compo …), il n'y a pas d'autre choix que d'éditer chaque TPL et d'utiliser la fonction :  
  + Harmony 25 et version ultérieure : *File > Optimize > Optimize Palettes…* 
  + Harmony 24 et version antérieure : *File > Remove Unused Files…*   
  ![remove unused files](removeUnusedFiles.webp)
  + Option *Remove* supprime les *palettes* inutilisées de la view *colour*. La pollution disparait de l'interface mais est toujours présente sur le serveur.
  + Option *Delete File* supprime les *palettes* non utilisées de la view *colour* et du disque.
  
---

## Schéma du workflow

{{< mermaid >}}
  flowchart TD
  A("`**BITMAP TEXTURE**<br>.psd .png .tga …`")
  B("`**SCENE PALETTES&nbsp;COMMUNES**`")
  C("`**ASSET SCENE**`") --> CA[suppression palette&nbsp;par&nbsp;défaut]
  E("`**TOOL PRESET**`")
  D("`**SHOT SCENE**`")
  BH -- import --> CB
  A -- import --> BG
  B --> BC[suppression palette&nbsp;par&nbsp;défaut]
  BC --> BD[créer palettes <br> RIG, CUTTER <br> …]
  BD --> BG[créer palette PENCIL_TEXTURE]
  BG --> BH(<>)
  BG --> BI[créer tool preset]
  BI -- export --> E
  E -- import --> FB
  BH -- import --> DB
  CA --> CB[importer palettes&nbsp;communes]
  CB --> CD[nettoyer palettes harmony&nbsp;≤25.0.1]
  CD -- export --> CE("`**TPL**`")
  CE -- import -->DC
  F("`**UTILISATEURS**`")
  F --> FA[configuration preferences]
  FA --> FB[tool preset]
  D --> DA[suppression palette&nbsp;par&nbsp;défaut]
  DA --> DB[importer palettes&nbsp;communes]
  DB --> DC[build box]

  style A fill:#FF3300
  style B fill:#FF3300
  style C fill:#FF3300
  style D fill:#FF3300
  style E fill:#FF3300
  style F fill:#FF3300
  style CE fill:#FF3300

{{< /mermaid >}}


---

## Automatisation
  L'ensemble des opérations, bien que relativement simples, requiert de la vigilance.  
  Dans un flux de production des négligences arrivent inévitablement.  
  Je recommande fortement l'automatisation par script lors du build des scènes et sanity-check lors de la création des TPLs de toutes les opérations redondantes (suppression de la palette par défaut, import des palettes communes…).  
  Une fois en place, ces automatisations rendront le flux de production transparent, plus fluide, sûr et réduiront la charge mentale des artistes et techniciens.
