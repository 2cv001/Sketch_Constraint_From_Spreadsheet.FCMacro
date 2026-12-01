[Traduction en Français plus bas](#sketch-constraint-from-spreadsheet-français)

Have a look to the wiki https://wiki.freecad.org/Macro_sketchConstraintFromSpreadsheet

# Sketch Constraint From Spreadsheet

The macro quickly links a sketch constraint, or a property of an object (Length of a Pad...), to a spreadsheet cell, using the alias of the cell (or its address, e.g. `C2`). When the cell changes, the constraint or the property follows.

It can also create the aliases of the cells automatically, from the text written next to them, with a formula if needed.

The macro is multilingual, currently supporting English and French. The language used is the one you selected in your FreeCAD preferences.

## Usage

1. Select what to link: elements in the sketch being edited (see *Linking a sketch constraint*), or a property of an object (see *Linking a property of an object*).
2. Select a cell in a spreadsheet (steps 1 and 2 in any order).
3. Run the macro, from the spreadsheet or from the sketch. From the sketch, the cell selected in the last active spreadsheet is used (shown in the report view).

The constraint or the property gets an expression such as `<<datas>>.Length` (alias) or `<<datas>>.C2` (no alias).

### Empty cell

If the cell is empty (sketch only), it gets the current value of the sketch: the constraint is created without moving anything. Handy to draw first and set up the spreadsheet afterwards.

### Undo

One Ctrl+Z cancels what the macro did (in a sketch: alias, cell and constraint; for a property: the link).

## Try it on the example project

Open [Example_Plate_EN.FCStd](exemples/Example_Plate_EN.FCStd) (folder `exemples`; French version: [Exemple_Plaque_FR.FCStd](exemples/Exemple_Plaque_FR.FCStd)): a plate with a chamfer and two holes, driven by the spreadsheet `datas`. Only the length is already linked, as an example: you make the other links yourself.

To have the spreadsheet and the sketch on the screen at the same time:
1. double-click the spreadsheet `datas` in the tree to open it;
2. double-click `Sketch` to open it in edit mode;
3. in the FreeCAD menu, choose *Windows > Tile*.

Column C of the spreadsheet recalls what to try. For each try: select what is written, then the value cell (column *Value*) on the left of the comment, and run the macro. The names in italics are the buttons of the macro dialog.

### In sketch edit mode

- **Width**: the left line → *Constrain Vertical Dist*.
- **Hole diameter**: the edge of a hole → *Diameter*.
- **Distance from the edge of a circle**: the edge of a hole and the left line, cell `Hole to edge`.
- **Angle**: the chamfer line and the horizontal axis (or the bottom line), cell `Chamfer angle`.
- **Empty cell**: the chamfer line and the empty cell of `Chamfer length` → *Constrain Distance*: the cell gets the current length (21.21).

### Without sketch edit mode

Leave the sketch, select the object in the tree, then the property in the property view.
- **Thickness**: the Pad and its *Length*, cell `Thickness`; then look at the expression put in the property.
- **Turn the plate**: the Sketch and *Attachment Offset > Angle*, cell `Attachment offset > Angle`: the plate turns by 45°.
- **Without choosing the property**: click a face of the plate in the 3D view, then the cell `Thickness`: the macro proposes the main properties of the Pad, *Length* preselected: press Enter.

To test the macro on many kinds of objects (PartDesign, Part, Draft, sketches attached or not), open [TestObjects.FCStd](exemples/TestObjects.FCStd): its spreadsheet `datas` has a length, an angle, a number without unit, a text, a boolean and an empty cell.
- **Move the plate**: the Sketch and *Attachment Offset > Position > x*, cell `Attachment offset > Position > x`: the plate moves by 20 mm. This cell has no alias yet: with *automatic aliases* checked (the default), the macro creates it from the text on the left.

### Formulas

In sketch edit mode.
- **Hole spacing**: the centers of the 2 holes, cell `Hole spacing = x*2` → *Constrain Horizontal Dist*: the holes are 2 × 20 = 40 mm apart.

## Linking a sketch constraint

Open the sketch in edit mode, select the elements (see below), select the cell, and run the macro.

### What you can select in the sketch

| Selection | Constraint |
|---|---|
| 1 line | dialog: horizontal, vertical or aligned distance, angle with the X or Y axis |
| 2 points (vertices, centers of circles, origin) | dialog: horizontal, vertical or aligned distance |
| 1 point and 1 axis | horizontal or vertical distance, no dialog |
| 1 point and 1 line | distance from the point to the line |
| 2 lines | angle between the lines (cell in degrees) |
| 1 axis and 1 line | angle with the axis (cell in degrees) |
| 1 circle | dialog: radius or diameter |
| 1 arc | dialog: radius, diameter, opening angle, or distance between its 2 ends |
| 1 constraint | the existing constraint is linked to the cell |

### Circles: the selection decides

A circle selected by its **edge** gives a distance from its edge (to a point, a line, an axis or the edge of another circle). Select its **center** to measure from the center. If the edge crosses the other object, the macro refuses: such a distance has no meaning.

### Radius or diameter

The button chosen by Enter is *Radius* if the alias of the cell starts with `radius` or `rayon`, else *Diameter* (the tooltip of the buttons recalls it).

### External geometry

External geometry (from another sketch, or edges of a Pad...) can be selected: if only external objects are selected, the constraint is a reference one.

### Options of the dialog box

- **Conflict detection**: if the new constraint makes the sketch fail, the macro offers to delete it.
- **Diameter in spreadsheet gives a radius in sketch**: the value is divided by 2 (useful for revolutions).
- **Automatic aliases** (see below).

## Linking a property of an object

Select **one object** in the tree (Pad, Pocket, Body, a sketch...), select the property in the property view, select the cell, and run the macro. This also works while a sketch is in edit mode, as long as nothing is selected in the sketch.

### What you can select in the tree and the property view

| Property selected | The cell must contain |
|---|---|
| a number with a unit (*Length* of a Pad, *Angle* of a Revolution...) | a number; if the cell has a unit, the same kind (a length for a length, an angle for an angle) |
| a sub-item (*Placement > Position > x*, *Placement > Angle*...) | the same: select the sub-item itself |
| a number without a unit (*Occurrences* of a pattern...) | a number |
| a check box (*Reversed*, *Midplane*...) | 0 for unchecked, any other number for checked. **Strongly discouraged** (see below) |
| a list (*Type* of a Pad...) | one of the texts of the list, or its number (0 for the first one). The text is the internal English name, with the same upper and lower case (`Two sides`), whatever the language of FreeCAD; otherwise the macro refuses and shows the accepted texts. **Strongly discouraged** (see below): the number or the text may change with another FreeCAD version |
| a text (*String* of a ShapeString, *Text* of a Draft text...) | anything: the expression is `str(<<datas>>.alias)`, so a number cell gives its text (`25.0 mm`, `5`) |
| anything else | left to FreeCAD, which refuses the link if it is not possible |

### Refused

The macro refuses, with a message:
- a greyed (read only) property;
- a row that has sub-items (*Placement*, *Position*): select one of its sub-items (*x*, *y*, *z*...);
- an empty cell, a text for a number, a length for an angle...

### Check boxes and lists

Linking them is strongly discouraged, and the macro asks for confirmation:
- once linked, the check box or the list of the property view no longer has any effect, and does not let you remove the link;
- if the cell is cleared or moved, the property stays locked;
- for a list, the cell gives the number of the choice (0 = first) or its text, which may change with another FreeCAD version.

To remove the link later, run the macro again with this property selected: it offers to remove the link. Or type in the Python console the command shown by the macro (`App.getDocument(...).getObject(...).setExpression('...', None)`).

### Already linked property

The macro offers to replace the link by the selected cell, or to remove it. To remove a link, no spreadsheet needs to be open.

### If the link makes the recompute fail

The macro offers to go back.

### No property selected (object clicked in the 3D view...)

Outside sketch edit mode, if no property is selected in the property view (for example you clicked a face of the object, or the whole object, in the 3D view, then the cell), the macro proposes the main properties of the object, the main one first: *Length* for a Pad or a Pocket, *Angle* for a Revolution, *Diameter* for a Hole, *Radius* for a Fillet, *String* for a ShapeString, the offset of the plane for a sketch or a datum plane... Press Enter to link the main one, or choose another one.
- Read only or hidden properties are not proposed (ex *Length2* of a Pad of type *Length*).
- Properties that do not suit the cell (a text for a length...) are greyed; hover over them to know why.
- Only one property left (ex *Radius* of a Fillet): it is linked without a dialog box.
- An object the macro does not know: all its editable properties are proposed, by group.
- In a Body, a click in the 3D view selects the visible feature (the *Tip*), not always the one that made the face: the macro then proposes the main properties of all the features of the Body, from the last one to the first one (*Draft*, *Thickness*, then *AdditiveBox*...), each under its name. To link one feature only, click it in the tree.
- Object clicked in the 3D view **and** a property selected in the property view: the macro asks which one to link, the property of the property view first and preselected (Enter keeps it). With the object clicked in the tree, the property of the property view is linked directly.

## Creating the objects automatically

If you run the macro in a new document, it offers to create what is missing: the document, a spreadsheet, a text document, a body and a sketch (on the plane of your choice), and to create the aliases automatically from a given cell. With *Open the spreadsheet and the sketch side by side* checked (the default), it then opens the spreadsheet, puts the sketch in edit mode and shows them side by side (*Windows > Tile*), so that you can start.

<img src="images/SketchConstraintFromSpreadsheet2302.png" alt="Objects creation">

<img src="images/SketchConstraintFromSpreadsheet7.gif" alt="Objects creation">

## Creating the aliases automatically

Write the names in a column, and the values in the column on the right:

| | A | B |
|---|---|---|
| 1 | Length | 120 |
| 2 | Hole diameter | 8 |

Select the cells of the names (A1:A2), and run the macro without anything selected in the sketch (or with no sketch being edited), then confirm: the cells of the values get the aliases `Length` and `HoleDiameter`. Accents and invalid characters are removed or replaced (`é` → `e`, `@` → `a`...).

In the dialog box, *Texts for automatic aliases in this cell and below* creates them each time a constraint or a property is linked, starting from the given cell.

## Formula in the text

To give the constraint or the property a number computed from the cell, write a formula in the text, after `=`. In this formula, `x` stands for the number typed in the cell on the right of the text. For example, with 7 in the cell:

| Text | Alias created | The constraint or property gets |
|---|---|---|
| `Radius = x*2+10` | `Radius_f__x__mul_2_plu_10` | 7 × 2 + 10 = 24 |
| `Center distance = (x+1)/2` | `CenterDistance_f__lp__x__plu_1_rp__div_2` | (7 + 1) / 2 = 4 |
| `Side = x - 1,5` | `Side_f__x__les_1_pt_5` | 7 − 1.5 = 5.5 |

Instead of `x`, you can write `X`, or the word `value` (English), `valeur` (French) or `wert` (German), alone or between `#` as in Jeedom (`#value#`). The formula may contain numbers (decimal point or comma), `+ - * /` and parentheses; write `2*x`, not `2x`. Without a valid formula, the whole text gives the name of the alias, as before.

If you change the formula, the alias changes when the aliases are created again. To apply the new formula, run the macro again on each constraint or property that uses it: select the constraint (or the property in the property view) and the cell, and run the macro; for a property, choose *Replace by the selected cell* when the macro says it is already linked.

Aliases with a formula typed by hand (`Radius_f__mul_2`, key words `_mul_ _div_ _plu_ _les_ _lp_ _rp_ _pt_ _x_`) still work.

## Installation

With the FreeCAD Addon Manager, or download `Sketch_Constraint_From_Spreadsheet.FCMacro` (branch `main`) into your macro folder.

---

# Sketch Constraint From Spreadsheet (Français)

Voir aussi le wiki https://wiki.freecad.org/Macro_sketchConstraintFromSpreadsheet

La macro lie rapidement une contrainte de sketch, ou une propriété d'un objet (Longueur d'une Protrusion...), à une cellule de tableur, en utilisant l'alias de la cellule (ou son adresse, par ex. `C2`). Quand la cellule change, la contrainte ou la propriété suit.

Elle peut aussi créer automatiquement les alias des cellules, à partir du texte écrit à côté, avec une formule si besoin.

La macro est multilingue, actuellement en anglais et en français. La langue utilisée est celle choisie dans les préférences de FreeCAD.

## Utilisation

1. Sélectionnez ce qu'il faut lier : des éléments du sketch en cours d'édition (voir *Lier une contrainte de sketch*), ou une propriété d'un objet (voir *Lier une propriété d'un objet*).
2. Sélectionnez une cellule dans un tableur (étapes 1 et 2 dans n'importe quel ordre).
3. Lancez la macro, depuis le tableur ou depuis le sketch. Depuis le sketch, c'est la cellule sélectionnée dans le dernier tableur actif qui est utilisée (affichée dans la vue rapport).

La contrainte ou la propriété reçoit une expression du type `<<datas>>.Longueur` (alias) ou `<<datas>>.C2` (sans alias).

### Cellule vide

Si la cellule est vide (sketch seulement), elle reçoit la valeur actuelle du sketch : la contrainte est créée sans rien déplacer. Pratique pour dessiner d'abord et paramétrer le tableur ensuite.

### Annuler

Un seul Ctrl+Z annule ce que la macro a fait (dans un sketch : alias, cellule et contrainte ; pour une propriété : le lien).

## Essayer sur le projet d'exemple

Ouvrez [Exemple_Plaque_FR.FCStd](exemples/Exemple_Plaque_FR.FCStd) (dossier `exemples` ; version anglaise : [Example_Plate_EN.FCStd](exemples/Example_Plate_EN.FCStd)) : une plaque avec un chanfrein et deux trous, pilotée par le tableur `datas`. Seule la longueur est déjà liée, à titre d'exemple : vous faites les autres liens vous-même.

Pour avoir à la fois le tableur et le sketch à l'écran :
1. double-cliquez sur le tableur `datas` dans l'arbre pour l'ouvrir ;
2. double-cliquez sur `Sketch` pour l'ouvrir en mode édition ;
3. dans le menu de FreeCAD, choisissez *Fenêtres > Fenêtres en mosaïque*.

La colonne C du tableur rappelle quoi essayer. Pour chaque essai : sélectionnez ce qui est indiqué, puis la cellule de valeur (colonne *Valeur*) à gauche du commentaire, et lancez la macro. Les noms en italique sont les boutons de la fenêtre de la macro.

### En mode édition du sketch

- **Largeur** : la ligne de gauche → *Contrainte verticale*.
- **Diamètre des trous** : le bord d'un trou → *Diamètre*.
- **Distance depuis le bord d'un cercle** : le bord d'un trou et la ligne de gauche, cellule `Trou au bord`.
- **Angle** : la ligne du chanfrein et l'axe horizontal (ou la ligne du bas), cellule `Angle chanfrein`.
- **Cellule vide** : la ligne du chanfrein et la cellule vide de `Longueur chanfrein` → *Contrainte alignée* : la cellule reçoit la longueur actuelle (21,21).

### Sans être en mode édition du sketch

Sortez du sketch, sélectionnez l'objet dans l'arbre, puis la propriété dans la vue des propriétés.
- **Épaisseur** : la Protrusion et sa *Longueur*, cellule `Épaisseur` ; regardez ensuite l'expression placée dans la propriété.
- **Tourner la plaque** : le Sketch et *Décalage d'attachement > Angle*, cellule `Décalage d'attachement > Angle` : la plaque tourne de 45°.
- **Sans choisir la propriété** : cliquez une face de la plaque dans la vue 3D, puis la cellule `Épaisseur` : la macro propose les propriétés principales de la Protrusion, *Longueur* présélectionnée : appuyez sur Entrée.

Pour tester la macro sur de nombreux types d'objets (PartDesign, Part, Draft, sketchs attachés ou non), ouvrez [TestObjects.FCStd](exemples/TestObjects.FCStd) : son tableur `datas` contient une longueur, un angle, un nombre sans unité, un texte, un booléen et une cellule vide.
- **Déplacer la plaque** : le Sketch et *Décalage d'attachement > Position > x*, cellule `Décalage d'attachement > Position > x` : la plaque se déplace de 20 mm. Cette cellule n'a pas encore d'alias : avec les *alias automatiques* cochés (par défaut), la macro le crée à partir du texte de gauche.

### Formules

En mode édition du sketch.
- **Entraxe des trous** : les centres des 2 trous, cellule `Entraxe trous = x*2` → *Contrainte horizontale* : les trous sont à 2 × 20 = 40 mm.

## Lier une contrainte de sketch

Ouvrez le sketch en mode édition, sélectionnez les éléments (voir ci-dessous), sélectionnez la cellule, et lancez la macro.

### Ce que l'on peut sélectionner dans le sketch

| Sélection | Contrainte |
|---|---|
| 1 ligne | fenêtre : distance horizontale, verticale ou alignée, angle avec l'axe X ou Y |
| 2 points (sommets, centres de cercles, origine) | fenêtre : distance horizontale, verticale ou alignée |
| 1 point et 1 axe | distance horizontale ou verticale, sans fenêtre |
| 1 point et 1 ligne | distance du point à la ligne |
| 2 lignes | angle entre les lignes (cellule en degrés) |
| 1 axe et 1 ligne | angle avec l'axe (cellule en degrés) |
| 1 cercle | fenêtre : rayon ou diamètre |
| 1 arc | fenêtre : rayon, diamètre, angle d'ouverture, ou distance entre ses 2 extrémités |
| 1 contrainte | la contrainte existante est liée à la cellule |

### Cercles : c'est la sélection qui décide

Un cercle sélectionné par son **bord** donne une distance depuis son bord (à un point, une ligne, un axe ou au bord d'un autre cercle). Sélectionnez son **centre** pour mesurer depuis le centre. Si le bord coupe l'autre objet, la macro refuse : une telle distance n'a pas de sens.

### Rayon ou diamètre

Le bouton choisi par Entrée est *Rayon* si l'alias de la cellule commence par `rayon` ou `radius`, sinon *Diamètre* (l'infobulle des boutons le rappelle).

### Géométries externes

Les géométries externes (d'un autre sketch, ou arêtes d'une Protrusion...) peuvent être sélectionnées : si seuls des objets externes sont sélectionnés, la contrainte est une contrainte de référence.

### Options de la fenêtre

- **Détection des conflits** : si la nouvelle contrainte met le sketch en échec, la macro propose de la supprimer.
- **Diamètre dans le tableur donne un rayon dans le sketch** : la valeur est divisée par 2 (utile pour les révolutions).
- **Alias automatiques** (voir plus bas).

## Lier une propriété d'un objet

Sélectionnez **un objet** dans l'arbre (Protrusion, Cavité, Corps, un sketch...), sélectionnez la propriété dans la vue des propriétés, sélectionnez la cellule, et lancez la macro. Cela marche aussi quand un sketch est en mode édition, à condition que rien ne soit sélectionné dans le sketch.

### Ce que l'on peut sélectionner dans l'arbre et la vue des propriétés

| Propriété sélectionnée | La cellule doit contenir |
|---|---|
| un nombre avec unité (*Longueur* d'une Protrusion, *Angle* d'une Révolution...) | un nombre ; si la cellule a une unité, de même nature (une longueur pour une longueur, un angle pour un angle) |
| un sous-élément (*Placement > Position > x*, *Placement > Angle*...) | idem : sélectionnez le sous-élément lui-même |
| un nombre sans unité (*Occurrences* d'une répétition...) | un nombre |
| une case à cocher (*Inversé*, *Symétrique au plan*...) | 0 pour décochée, tout autre nombre pour cochée. **Fortement déconseillé** (voir plus bas) |
| une liste (*Type* d'une Protrusion...) | l'un des textes de la liste, ou son numéro (0 pour le premier). Le texte est le nom interne anglais, avec les mêmes majuscules et minuscules (`Two sides` et non `Deux côtés`), quelle que soit la langue de FreeCAD ; sinon la macro refuse et affiche les textes acceptés. **Fortement déconseillé** (voir plus bas) : le numéro ou le texte peut changer avec une autre version de FreeCAD |
| un texte (*String* d'une Forme de texte, *Text* d'un texte Draft...) | n'importe quoi : l'expression est `str(<<datas>>.alias)`, une cellule numérique donne donc son texte (`25.0 mm`, `5`) |
| autre chose | laissé à FreeCAD, qui refuse le lien s'il n'est pas possible |

### Refusés

La macro refuse, avec un message :
- une propriété grisée (en lecture seule) ;
- une ligne qui a des sous-éléments (*Placement*, *Position*) : sélectionnez l'un de ses sous-éléments (*x*, *y*, *z*...) ;
- une cellule vide, un texte pour un nombre, une longueur pour un angle...

### Cases à cocher et listes

Les lier est fortement déconseillé, et la macro demande confirmation :
- une fois liée, la case à cocher ou la liste de la vue des propriétés n'a plus d'effet, et ne permet pas de supprimer le lien ;
- si la cellule est effacée ou déplacée, la propriété reste bloquée ;
- pour une liste, la cellule donne le numéro du choix (0 = premier) ou son texte, qui peuvent changer avec une autre version de FreeCAD.

Pour supprimer le lien plus tard, relancez la macro avec cette propriété sélectionnée : elle propose de supprimer le lien. Ou tapez dans la console Python la commande indiquée par la macro (`App.getDocument(...).getObject(...).setExpression('...', None)`).

### Propriété déjà liée

La macro propose de remplacer le lien par la cellule sélectionnée, ou de le supprimer. Pour supprimer un lien, aucun tableur n'a besoin d'être ouvert.

### Si le lien fait échouer le recalcul

La macro propose de revenir en arrière.

### Aucune propriété sélectionnée (objet cliqué dans la vue 3D...)

Hors mode édition d'un sketch, si aucune propriété n'est sélectionnée dans la vue des propriétés (par exemple vous avez cliqué une face de l'objet, ou l'objet entier, dans la vue 3D, puis la cellule), la macro propose les propriétés principales de l'objet, la principale en premier : *Longueur* pour une Protrusion ou une Cavité, *Angle* pour une Révolution, *Diamètre* pour un Perçage, *Rayon* pour un Congé, *String* pour une Forme de texte, le décalage du plan pour un sketch ou un plan de référence... Appuyez sur Entrée pour lier la principale, ou choisissez-en une autre.
- Les propriétés en lecture seule ou masquées ne sont pas proposées (ex *Length2* d'une Protrusion de type *Dimension*).
- Les propriétés qui ne conviennent pas à la cellule (un texte pour une longueur...) sont grisées ; survolez-les pour savoir pourquoi.
- Une seule propriété possible (ex *Rayon* d'un Congé) : elle est liée sans boîte de dialogue.
- Un objet que la macro ne connaît pas : toutes ses propriétés modifiables sont proposées, par groupe.
- Dans un Corps, un clic dans la vue 3D sélectionne la fonction visible (la *Tip*), pas toujours celle qui a créé la face : la macro propose alors les propriétés principales de toutes les fonctions du Corps, de la dernière à la première (*Dépouille*, *Épaisseur*, puis *Cube additif*...), chacune sous son nom. Pour ne proposer qu'une fonction, cliquez-la dans l'arbre.
- Objet cliqué dans la vue 3D **et** propriété sélectionnée dans la vue des propriétés : la macro demande laquelle lier, la propriété de la vue des propriétés en premier et présélectionnée (Entrée la garde). Avec l'objet cliqué dans l'arbre, la propriété de la vue des propriétés est liée directement.

## Créer les objets automatiquement

Si vous lancez la macro dans un nouveau document, elle propose de créer ce qui manque : le document, un tableur, un document texte, un corps et un sketch (sur le plan de votre choix), et de créer automatiquement les alias à partir d'une cellule donnée. Avec *Ouvrir le tableur et le sketch côte à côte* coché (par défaut), elle ouvre ensuite le tableur, met le sketch en mode édition et les affiche côte à côte (*Fenêtres > Fenêtres en mosaïque*), pour que vous puissiez commencer.

<img src="images/SketchConstraintFromSpreadsheet2302.png" alt="Création des objets">

## Créer les alias automatiquement

Écrivez les noms dans une colonne, et les valeurs dans la colonne de droite :

| | A | B |
|---|---|---|
| 1 | Longueur | 120 |
| 2 | Diamètre trou | 8 |

Sélectionnez les cellules des noms (A1:A2), et lancez la macro sans rien sélectionner dans le sketch (ou sans sketch en édition), puis confirmez : les cellules des valeurs reçoivent les alias `Longueur` et `DiametreTrou`. Les accents et les caractères non valides sont retirés ou remplacés (`é` → `e`, `@` → `a`...).

Dans la fenêtre, *Textes pour alias automatiques dans cette cellule et en dessous* les crée à chaque liaison d'une contrainte ou d'une propriété, à partir de la cellule indiquée.

## Formule dans le texte

Pour donner à la contrainte ou à la propriété un nombre calculé à partir de la cellule, écrivez une formule dans le texte, après `=`. Dans cette formule, `x` représente le nombre saisi dans la cellule à droite du texte. Par exemple, avec 7 dans la cellule :

| Texte | Alias créé | La contrainte ou la propriété reçoit |
|---|---|---|
| `Rayon = x*2+10` | `Rayon_f__x__mul_2_plu_10` | 7 × 2 + 10 = 24 |
| `Entraxe = (x+1)/2` | `Entraxe_f__lp__x__plu_1_rp__div_2` | (7 + 1) / 2 = 4 |
| `Cote = x - 1,5` | `Cote_f__x__les_1_pt_5` | 7 − 1,5 = 5,5 |

À la place de `x`, vous pouvez écrire `X`, ou le mot `valeur` (français), `value` (anglais) ou `wert` (allemand), seul ou entre `#` comme dans Jeedom (`#valeur#`). La formule peut contenir des nombres (point ou virgule décimale), `+ - * /` et des parenthèses ; écrivez `2*x`, pas `2x`. Sans formule valable, tout le texte donne le nom de l'alias, comme avant.

Si vous changez la formule, l'alias change quand les alias sont recréés. Pour appliquer la nouvelle formule, relancez la macro sur chaque contrainte ou propriété qui l'utilise : sélectionnez la contrainte (ou la propriété dans la vue des propriétés) et la cellule, et lancez la macro ; pour une propriété, choisissez *Remplacer par la cellule sélectionnée* quand la macro indique qu'elle est déjà liée.

Les alias avec une formule tapée à la main (`Rayon_f__mul_2`, mots-clés `_mul_ _div_ _plu_ _les_ _lp_ _rp_ _pt_ _x_`) fonctionnent toujours.

## Installation

Avec le gestionnaire d'extensions de FreeCAD (Addon Manager), ou téléchargez `Sketch_Constraint_From_Spreadsheet.FCMacro` (branche `main`) dans votre dossier de macros.
