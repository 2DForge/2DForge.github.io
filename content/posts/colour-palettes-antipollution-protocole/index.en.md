---
date: '2026-11-30T10:09:09+01:00'
draft: false
title: "Harmony colour palettes: an&nbsp;anti-pollution&nbsp;tutorial"
tags: ['toon boom', 'harmony']
categories: ['Pipeline', 'Colour Palettes']
keywords: ['2D animation', 'pipeline', 'colour palettes', 'anti-pollution', 'toon boom' ]
description: 'Toon Boom Harmony: a production-proven protocol to prevent colour palette pollution (duplicates, TPLs, pencil textures) and lighten the load on your server.'
summary: 'Harmony allows very open management of colour palettes but, without fine control, "colour palette" pollution can quickly become apocalyptic! This pollution directly affects software performance, and also the server that indexes every colour palette file. Here is a protocol to fix it.'
featureimage: 'featured.webp'
showHero: true
heroStyle: 'background'
layoutBackgroundBlur: true
showTableOfContents: true
upcoming: false
---

{{< lead >}}
Harmony offers a very open approach to managing *palettes* (*colour* & *pencil texture*), but without fine-grained control, *palette* pollution can quickly turn apocalyptic! Here is a production-proven protocol to fix it.
{{< /lead >}}

## Summary

{{< steps >}}
{{< step number="!!" title="Pollution can get very expensive" >}}
  Pollution of the *palette-library* folder hurts Harmony's performance, and the files it generates can pile up to enormous volumes on the server. 
  {{< /step >}}
{{< step number="1" title="Switch to Harmony 25.1" >}}
  From this version on, Harmony optimises *palettes* when a TPL (template, .tpl file) is created.
  {{< /step >}}
{{< step number="2" title="Configure your preferences" >}}
  Although they have no effect on pollution, the *Template* preferences improve *palette* management and prevent related issues.
  {{< /step >}}
{{< step number="3" title="Delete the default *palettes*" >}}
  Always delete the *palettes* (*colour* & *pencil textures*) created by default.
  {{< /step >}}
{{< step number="4" title="Create a single source for the common *palettes* and *Tool Presets*" >}}
  Create a single source scene for all the *palettes* shared across *assets* and *shots*. Create the *Tool Presets* from that scene.
  {{< /step >}}
{{< step number="5" title="PROPERLY share the common *palettes* and *Tool Presets*" >}}
  How you share these common *palettes* and *Tool Presets* is the first key to preventing pollution.
  {{< /step >}}
{{< step number="6" title="Always clean up *TPLs* (if Harmony 25.0.1 or earlier)" >}}
  Cleaning up the *palettes* in *TPLs* is the second key to preventing pollution.
  {{< /step >}}
{{< /steps >}}


## The pollution
It shows up as a large number of duplicate *colours* and *pencil textures*, and as unused *palettes* embedded in TPLs. This *palette* pollution has a direct impact on Harmony's performance when editing a scene, whatever the department. It also affects the server, which indexes every *palette* .plt file as well as every *pencil texture* .tga file. Over the iterations of each shot, the server can accumulate a significant number of completely useless files.

## Example and consequences in numbers

### Polluted scene
In this screenshot (a scene from a real production), the *palette-library* folder that holds all the *palettes* contains **973 files** (.plt and .tga), 46 *pencil texture* folders and 1 hidden .deleted folder, i.e. 1,020 items, for **510 MB**. Each of the 46 folders contains several .tga files used for the *pencil textures* (even though, in the end, only one is used :grimacing:). A large share of the files are duplicates or unused. 
![palette-library folder of the polluted scene](pollution-palettes-exemple.webp)

Let's extrapolate from this figure the space the *palette-library* folders would take up on the server for a 52-episode TV series (150 shots on average), assuming every shot has the same level of pollution (file count and size), and that the pipeline copies each Harmony scene for every iteration (12) between the first build and the approved final comp take. We get **47.7 TB** (52 × 150 × 12 × 510 MB) and **91 million files** (52 × 150 × 12 × 973). All of that just to store *palettes*. I hope your server is beefy!  

> *Polluted Harmony scene: 6,626 files (in total) / 4.5 GB.*  

{{< stats >}}
{{< stat value="11%" label="Size" >}}510 MB / 4.5 GB<br>1 scene{{< /stat >}}
{{< stat value="15%" label="Files" >}}973 / 6,626<br>1 scene{{< /stat >}}
{{< stat value="47.7 TB 91 M" label="Total" >}} TV series, 52 ep{{< /stat >}}
{{< /stats >}}


### Cleaned-up scene

Now let's clean this Harmony scene of its unused *palettes* (File > Remove Unused Files), and here is what we get: **18 files** (17 .plt + 1 .tga + 1 *pencil texture* folder + 1 hidden .deleted folder = 20 items) for **9.4 MB**.  
**That is a 98% reduction in both file size and file count**.  

![palette-library folder of the cleaned-up scene](palettes-clean.webp)

Let's extrapolate from this new figure the space the *palette-library* folders would take up on the server for the same TV series. We now get **0.88 TB** (52 × 150 × 12 × 9.4 MB) and **1.7 million files** (52 × 150 × 12 × 18). That's much better. The server will thank you, and production and IT can sleep soundly :wink:.  

> *Cleaned-up Harmony scene: 5,671 files (in total) / 4 GB*  

{{< stats >}}
{{< stat value="0.24%" label="Size" >}}9.4 MB / 4 GB<br>1 scene{{< /stat >}}
{{< stat value="0.32%" label="Files" >}}18 / 5,671<br>1 scene{{< /stat >}}
{{< stat value="0.88 TB 1.7 M" label="Total" >}} TV series, 52 ep{{< /stat >}}
{{< /stats >}}

{{< lead >}}
Even though the example is extreme (but not necessarily unrealistic), the goal is to show that *palette* pollution is not something to take lightly. 
{{< /lead >}}

<div class="mt-6">
{{< alert icon="triangle-exclamation" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}

The **curative solution** (**File > Remove Unused Files**) exists, but it has to be run and re-run regularly, takes development time if you want to automate it, and uses computing resources and execution time that are better saved.<br> **A preventive [protocol](/en/posts/colour-palettes-antipollution-protocole/#the-protocol) is far more worthwhile!**
{{< /alert >}}
</div>

---

## The root of the evil

### Colour ID & naming

Here is the mechanism you need to understand to make sense of colour management problems. In Harmony, every *colour* you create gets its own ID. This means you can create as many colours as you like with the same name and the same RGBA value. Harmony treats each of these "identical" colours as a unique colour and indexes them accordingly.  
![Colour info](colour_params.webp)
By creating 4 Harmony scenes with default settings and inspecting the *palette-library* folder, you can see that the 5 colours created by default (Black/White/Red/Green/Blue) each have their own ID; only the *colour* Vectorize Line has an identical ID. The default *Pencil Textures*, for their part, have an identical ID. Finally, every palette has its own unique name (here *NewScene1* + *NewScene1_pencil_texture*, *NewScene2* + *NewScene2_pencil_texture*, *NewScene3* + *NewScene3_pencil_texture*, *NewScene4* + *NewScene4_pencil_texture*).

![palette-library folder - colour ID](colourID.webp)
![palette-library folder - texture ID](textureID.webp)

### TPL

With Harmony 25.0.1 or earlier, when an element is placed in the *Library* (TPL), all the palettes containing the *colours* & *pencil textures* of the scene the TPL came from are indexed, even if the element only uses a tiny fraction of those *colours* & *pencil textures*. If you put in the *Library* an element that uses 1 palette taken from a scene that has 32 palettes, then the TPL will contain those 32 palettes.

{{< alert icon="bell" >}}
  **From Harmony 25.1 onwards, Toon Boom changed the behaviour when a TPL is created: it is finally optimised [(here)](/en/posts/colour-palettes-antipollution-protocole/#step-1-switch-to-harmony-251).** 
{{< /alert >}}


### Example

With Harmony 25.0.1 or earlier, let's create 1 *asset* from each of the scenes *NewScene2*, *NewScene3* and *NewScene4*, put them in the Library (.tpl), then import these TPLs into *NewScene1*: 
![NewScene1_colour_palette](NewScene1_1.webp "NewScene1: colour palette")
![NewScene2_colour_palette](NewScene1_2.webp "NewScene2: colour palette")
![NewScene3_colour_palette](NewScene1_3.webp "NewScene3: colour palette")
![NewScene4_colour_palette](NewScene1_4.webp "NewScene4: colour palette")
![NewScene1_pencil_texture_palette](NewScene1_1text.webp "NewScene1: pencil texture palette")
![NewScene2_pencil_texture_palette](NewScene1_2text.webp "NewScene2: pencil texture palette")
![NewScene3_pencil_texture_palette](NewScene1_3text.webp "NewScene3: pencil texture palette")
![NewScene4_pencil_texture_palette](NewScene1_4text.webp "NewScene4: pencil texture palette")

We can see that every palette from every TPL has been imported. Yet every *colour* and *pencil texture* is strictly identical in RGBA value and bitmap. That gives us 3 duplicates of each *colour* and *pencil texture*!

Now let's repeat the same import after giving the TPLs' palettes the same name: *default* and *pencil texture*:
![NewScene1_colour_palette](NewScene1_1rename.webp "Palette: default")
![NewScene1_pencil_texture_palette](NewScene1_1rename2.webp "Palette: pencil_texture")

We can see that every *colour* from the TPLs ends up in the same *default* palette, but the *Vectorize Line* *colour* appears there only once! Likewise, in the *pencil texture* palette, each texture appears only once.  
What happened? During the import, Harmony identified each *colour* by the *palette name* / *colour ID* pair. If the pair is identical, Harmony doesn't re-import the *colour*. Since, by default, the *Vectorize Line* *colour* and every default *pencil texture* share the same *colour ID*, and since they are listed in a palette with an identical name, they were imported only once.  
The default colours (*Black*/*White*/*Red*/*Green*/*Blue*) sit in a palette with the same name, *default*, but since they don't share the same *colour ID*, they were all imported into the same *default* palette.

<div class="mt-6">

{{< alert icon="bell" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}**The key takeaway: a *colour* is not duplicated on import if its *palette_name* / *colour ID* pair is identical to one already present in the scene.**
{{< /alert >}}

</div>

### Cost of a TPL import

Taking our polluted example scene again, its 74 *palettes* contain **1,189 *palette_name* / *colour ID* entries**.

Let's import into this scene a TPL whose pollution is **248 entries**: with Harmony 25.0.1 or earlier, that is what happens to a TPL created from a scene that polluted. Harmony then has to compare the TPL's entries with those of the scene. The number of operations depends on Toon Boom's algorithm, which we don't know:
+ if Harmony compares every pair of entries, this could, hypothetically, go up to **294,872 operations** (1,189 x 248);
+ if it looks up each *palette_name* / *colour ID* pair directly (lookup table), it will be in the order of **1,437 operations** (1,189 + 248).

Once cleaned up, this scene has only 17 *palettes* for **181 entries**, and the cleaned-up TPL contains only 5 *palettes* for **31 entries**.

Here are the operation counts for three import combinations:

| Scene | TPL | All pairs (n x m) | Direct lookup (n + m) |
|---|---|---|---|
| Polluted (1,189) | Polluted (248) | 294,872 | 1,437 |
| Polluted (1,189) | Cleaned-up (31) | 36,859 (8 times fewer) | 1,220 (1.2 times fewer) |
| Cleaned-up (181) | Cleaned-up (31) | 5,611 (52.6 times fewer) | 212 (6.8 times fewer) |

Whatever the algorithm, the gain goes in the same direction: between the polluted situation and the cleaned-up situation, Harmony has **6.8 to 52.6 times fewer operations** to perform.

From experience, a TPL import time can drop from 30 seconds to 1 second between a polluted and a cleaned-up situation.

---

## The protocol

{{< alert icon="fire" >}}
**This protocol should be put in place FROM THE START OF THE DESIGN DEPARTMENT, because that is where the origin of the pollution is created!**
{{< /alert >}}


### Step 1: Switch to Harmony 25.1

  This version of Harmony introduces a new behaviour:  
  newly created TPLs no longer contain every palette in the scene's palette list; they include only the palettes used by the drawings in the TPL!  
  [Official release notes (General)](https://docs.toonboom.com/help/harmony-25/premium/release-notes/harmony/harmony-25-1-release-notes.html)  
  
 {{< alert icon="heart" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}
  **TPL clean-up is no longer needed.  
  Harmony now does it automatically.  
  For that reason alone, upgrading is worth it!** :rocket:
  {{< /alert >}}  
  

### Step 2: Configuring preferences
  The *Template* > *Paste* / *Drag & Drop* setting has no effect on pollution but, depending on the value you choose, it will spare you other *palette* management headaches.
  This setting defines how Harmony behaves when you copy/paste or click/drag from the *Library* or between 2 Harmony scenes.
  
  ![Harmony 25 preferences: Templates](Harm27_pref.webp "Harmony 25 and later")
  ![Harmony 24 preferences: Templates](Harm24_pref.webp "Harmony 24 and earlier")

  ***Copy palettes if they do not exist*** is the setting's default value. With this value, the *palettes* are tied to the scene into which you click/drag an element or a TPL.  
  + 1 > it prevents any *colour* change by an artist from impacting the whole production and every new render.
  + 2 > it makes it much simpler to share scenes with remote artists on a standalone workstation.  

  {{< alert >}}
  For **SHOT** scenes (box/layout/posing/anim/comp departments), enforce this setting: ***Copy palettes if they do not exist***
  {{< /alert >}}
  
  With the ***Link to original palettes*** value, Harmony creates a "link" to the source scene whenever you click/drag an element or a TPL. If the source scene's *palettes* are modified afterwards, the *palettes* of the element / TPL are updated in every scene where it is used. This update works both ways: *palettes* modified in a scene (where the element or TPL was imported) will modify the *palettes* of the source scene.  
  But beware: *LINK* prevents neither pollution nor the inflation in the number of .plt and .tga files.  
  *LINK* is not a real link: the .plt and .tga files are still copied into the *palette-library* folder AND their updates are automated. The links to the *palettes* (absolute path) are listed in the *PALETTE_LIST* file.
  ![PALETTE_LIST file](palette-link.webp "PALETTE_LIST file")

  
  {{< alert >}}
  For ***ASSET*** scenes, ***LINK*** can be useful during the design development phase, since the art direction is still evolving.  
  {{< /alert >}}

  Once the assets' design has been approved, there should be no more *palette* changes in production. If it does happen (and it often does early in a production), it is preferable to edit the .plt and .tga files with a script to propagate the change across several .stage / .xstage files.


### Step 3: Deleting the default *palettes*
  As soon as you create a new scene, whether for an *asset* or a *shot*, always delete the *colour* & *pencil texture* palettes created by default.  
  ![Deleting the default palettes (colours & textures)](palette_suppression.webp)

  {{< alert icon="bell">}}
  **There is only one exception: the scene that serves as the source for the *pencil textures*, if you decide to use one or more of the existing default *pencil textures*.**
  {{< /alert >}}

  If you need to use one or more of the existing default *pencil textures*, delete all the unused *pencil textures* and rename the *pencil textures* palette following the production's *naming convention*.
  <br>
  And if you accidentally deleted the *pencil textures palette* when you wanted to use one of the default textures, you can always restore them > [tutorial](https://docs.toonboom.com/help/harmony-27/premium/drawing/recovering-default-pencil-texture-palette.html)

  
### Step 4: Creating a source scene for the common *palettes* and&nbsp;*Tool&nbsp;Presets*

#### Common *palettes*
  In a 2D cut-out workflow, many *colours* are shared across assets and scenes: those for the *Master Controllers*, the *Handles*, the *pencil textures*, the *mattes*, etc.  
  From your source scene, create the *palettes* that gather these shared colours; example below:  
  For the production *Polo sans bobo* | *© Big Company*, a Harmony scene named *commonPalettes_v001* was created, gathering the 4 *palettes* shared across *assets*: CUTTER, POLO_PENCIL_TEXT, RIG, SHADOW. This scene was updated several times, up to v003, to cover emerging needs.

  ![CUTTER palette](similar_palettes_1.webp "CUTTER palette for all mattes (rig/comp)")
  ![Pencil texture palette](similar_palettes_2.webp "POLO_PENCIL_TEXT palette for the pencil textures used for the assets' line")
  ![RIG palette](similar_palettes_3.webp "RIG palette for the colours of all Master Controllers")
  ![SHADOW palette](similar_palettes_4.webp "SHADOW palette for the colour of all assets' ground shadows")

#### *Tool Presets*
  If a project calls for freehand drawing tools (*pencil*, *brush*, *eraser*) for annotations, but above all **for redrawing by designers or animators, it is essential to create *Tool Presets* to avoid another source of pollution** (the *pencil* / *brush* / *eraser* tools use *colours* and sometimes *pencil textures*).  

  Still from your source scene, create your *Tool Presets*.  
  Example with 3 *Tool Presets*: 1 for redrawing (pencil + texture), 2 for annotations (pencil + colour). Use the *Tool Properties* & *Pencil Properties* to configure your *Tool Presets*. Use the *New Tool Preset* function to save them.

  ![New Tool Preset](toolPreset_new.webp "To create a Tool Preset > Tool Bar = Tool Presets")

  The first *Tool Preset*, POLO_LINE (for redrawing) = preset Fixed Thickness 2 + texture T_Charcoal (palette = POLO_PENCIL_TEXT) => Save this *Tool Preset* without a *Colour*
  {{< gallery >}}
    <img src="toolPreset_1.webp" class="grid-w66" />
    <img src="toolPreset_new1.webp" class="grid-w33" />
  {{< /gallery >}}

  The second *Tool Preset*, Annotation_RTK = preset Pencil 2 + colour C_cutter1 (palette CUTTER) + texture = none => Save this *Tool Preset* with a *Colour*
  {{< gallery >}}
    <img src="toolPreset_2.webp" class="grid-w66" />
    <img src="toolPreset_new2.webp" class="grid-w33" />
  {{< /gallery >}}

  The third *Tool Preset*, Annotation_NOTES = preset Pencil 2 + colour C_cutter4 (palette CUTTER) + texture = none => Save this *Tool Preset* with a *Colour*
  {{< gallery >}}
    <img src="toolPreset_3.webp" class="grid-w66" />
    <img src="toolPreset_new3.webp" class="grid-w33" />
  {{< /gallery >}}

  Your 3 *Tool Presets* are now set up:
  {{< gallery >}}
    <img src="toolPreset_icon1.webp" class="grid-w33" />
    <img src="toolPreset_icon2.webp" class="grid-w33" />
    <img src="toolPreset_icon3.webp" class="grid-w33" />
  {{< /gallery >}}

  Export your 3 saved *Tool Presets* (*Manage Tool Presets*).  
  Beware: you can't name the export :grimacing:!  
  Save the *Tool Presets* in a folder named *Tool_Presets_v001*, so you can make updates *Tool_Presets_v002*, *Tool_Presets_v003*… and keep archives of your *Tool_Presets*.
  ![tool presets export](exportToolPresets.webp "Export of the 3 Tool Presets: POLO_LINE, Annotation_RTK, Annotation_NOTES")


### Step 5: PROPERLY sharing the common *palettes* and&nbsp;*Tool&nbsp;Presets*

#### The common *palettes*

  As soon as you create a new Harmony scene (*asset* or *shot*), after deleting the default *palettes*, import / link the common *palettes*.  
  Why not simply wait for the *assets* (TPLs) to be imported?  
  By importing the common *palettes* before any TPL is imported into a scene, you can be sure you have the right source. If, after importing the common *palettes*, you import a TPL into a scene and notice that one or more common *palettes* have been duplicated, that tells you there is a protocol error. 
  ![Palette import](palettes_import.webp)

  {{< alert icon="comment" >}}
  ***IMPORT* vs *LINK***
  + **SHOT**: **always** ***IMPORT***
  + **ASSET**: *IMPORT* = safe / *LINK* = flexibility  
  + *Technical difference* > [Configuring preferences](/en/posts/colour-palettes-antipollution-protocole/#step-2-configuring-preferences)
  {{< /alert >}}

  http://localhost:1313/en/posts/colour-palettes-antipollution-protocole/#step-2-configuring-preferences

#### The *Tool Presets*

  For each artist, from their own workstation and before any work: 
  + delete all the previous *Tool Presets* 
  + then import the *Tool_Presets* using *Manage Tool Presets*.
  ![tool presets import](importToolPresets.webp)

  {{< alert icon="eye" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}
  **That way, the *Tool Presets* will use the right *palettes*, defined in the *commonPalettes_v00X* scene.**
  {{< /alert >}}

  This only needs to be done once; the *Tool_Presets* are saved in the user's session, here:
  | OS | Path |
  |---|---|
  | **Windows** | `C:\Users\[username]\AppData\Roaming\Toon Boom Animation\Toon Boom Harmony [Edition]\full-[version]-pref\` |
  | **macOS** | `/Users/[username]/Library/Preferences/Toon Boom Animation/Toon Boom Harmony [Edition]/full-[version]-pref/` |
  | **Linux** | `/home/[username]/Toon Boom Animation/Toon Boom Harmony [Edition]/full-[version]-pref/` |


  <div class="mt-6">
 
  {{< alert icon="triangle-exclamation" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}
  **ORIGINAL PENCIL TEXTURE**  
  If you have created your own *pencil texture* in third-party software (png, tga, tif, psd file, etc.) and imported it into the common *palettes* scene, **share this new texture only by sharing that scene's *palette*, which contains the new *pencil texture*.**  
  {{< /alert >}}
  </div>

  <div class="mt-6">

  {{< alert icon="triangle-exclamation" cardColor="#C60071" iconColor="#1d3557" textColor="#f1faee" >}}
  **NEVER share the source file DIRECTLY!!!**  
  Otherwise, every time an artist imports that file, the new *pencil texture* will end up with a *colour ID* unique to each artist. Guaranteed pollution :scream:!
  {{< /alert >}}
  </div>

#### Example of a clean import
  Let's build shot *sh200* for the box-anim, from [Polo sans bobo](https://www.bigcompany.fr/polo-sans-bobo/)(© [Big Company](https://www.bigcompany.fr)), a production which has followed this protocol. This shot includes 4 TPLs: *pickaxe_v002*, *julietteSummer_v025*, *sophieSummer_v031*, *seatBelt_v002*. Each TPL carries its own *colour palette* along with only the common *palettes* it actually needs. All unused *palettes* have been deleted (the *shadow node* is disabled just to make the *shadow* drawings easier to see in this example).  
  ![pickaxe TPL](pickaxe-TPL.webp "pickaxe_v002.tpl | ©BigCompanyProd_2025")
  ![JulietteSummer TPL](JulietteSummer-TPL.webp "JulietteSummer_v025.tpl | ©BigCompanyProd_2025")
  ![sophieSummer TPL](sophieSummer-TPL.webp "sophieSummer_v031.tpl | ©BigCompanyProd_2025")
  ![seatBelt TPL](seatBelt-TPL.webp "seatBelt_v002.tpl | ©BigCompanyProd_2025")

  Let's look at shot *sh200* once the build is done (import of all assets: TPLs & background):  
  in the *node view* you can see the 4 imported TPLs (pickaxe_v002, julietteSummer_v025, seatBelt_v002, sophieSummer_v031).  
  You can find the 4 common *palettes* (CUTTER, POLO_PENCIL_TEXT, RIG, SHADOW) and each TPL's own *colour palette* (julietteSummer, sophieSummer, pickaxe, seatBelt).  
  The 4 TPLs use the same 2 textures (T_Charcoal, T_Rough) from the POLO_PENCIL_TEXT *colour palette* for their *line*. The 2 characters each have a *Master Controller* (display: Dis_julietteSummer_MC and Dis_sophieSummer_MC); they use the same RIG *colour palette*, and their ground shadows use the same SHADOW *colour palette*.  
  All the common *palettes* share their *colours* with the TPLs that need them. No duplicates, no pollution!

  ![palette import example](tpl-import.webp "Polo sans bobo | ©BigCompanyProd_2025")
  

### Step 6: Cleaning up *TPLs*
  With Harmony 25.0.1 or earlier, cleaning the unused *palettes* out of TPLs is **essential to avoid spreading pollution**; see the [TPL](#tpl) chapter.  
  
  From experience, the difference between importing a polluted TPL into an equally polluted scene AND importing a clean TPL (optimal number of *colours* & *pencil textures*) into a clean scene can be a factor of 30, even more, even far more.  
  TPL import time then drops from half a minute to one second… not negligible 😊 

  For *assets*, always clean up your scene before putting your *asset* in the *Library*.
  For the other TPLs generated along the way (in anim, comp …), you have no choice but to edit each TPL and use the function:  
  + Harmony 25 and later: *File > Optimize > Optimize Palettes…* 
  + Harmony 24 and earlier: *File > Remove Unused Files…*   
  ![remove unused files](removeUnusedFiles.webp)
  + The *Remove* option removes the unused *palettes* from the *colour* view. The pollution disappears from the interface but is still present on the server.
  + The *Delete File* option removes the unused *palettes* from the *colour* view and from the disk.
  
---

## Workflow diagram

{{< mermaid >}}
  flowchart TD
  A("`**BITMAP TEXTURE**<br>.psd .png .tga …`")
  B("`**COMMON PALETTES&nbsp;SCENE**`")
  C("`**ASSET SCENE**`") --> CA[delete default&nbsp;palettes]
  E("`**TOOL PRESET**`")
  D("`**SHOT SCENE**`")
  BH -- import --> CB
  A -- import --> BG
  B --> BC[delete default&nbsp;palettes]
  BC --> BD[create palettes <br> RIG, CUTTER <br> …]
  BD --> BG[create PENCIL_TEXTURE palette]
  BG --> BH(<>)
  BG --> BI[create tool preset]
  BI -- export --> E
  E -- import --> FB
  BH -- import --> DB
  CA --> CB[import common&nbsp;palettes]
  CB --> CD[clean palettes Harmony&nbsp;≤25.0.1]
  CD -- export --> CE("`**TPL**`")
  CE -- import -->DC
  F("`**USERS**`")
  F --> FA[set up preferences]
  FA --> FB[tool preset]
  D --> DA[delete default&nbsp;palettes]
  DA --> DB[import common&nbsp;palettes]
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

## Automation
  All of these operations, though relatively simple, require vigilance.  
  In a production flow, oversights inevitably happen.  
  I strongly recommend scripting all the repetitive operations (deleting the default palettes, importing the common palettes…), run at scene build time, with a sanity check when TPLs are created.  
  Once in place, these automations will make the production flow transparent, smoother and safer, and will reduce the mental load on artists and technicians.
