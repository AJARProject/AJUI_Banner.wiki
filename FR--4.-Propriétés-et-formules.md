# Liste des propriétés
Une bannière possède un ensemble de propriétés qui vont permettre de définir sa représentation dans le formulaire hôte.

Dans ce chapitre, nous allons passer en revue les différentes propriétés existantes accessibles par une formule faisant office de Setter et également de Getter si on ne leur passe aucun paramètre.

Toutes les formules pourront être appelées au premier niveau de l’objet.

## Banner

Propriétés liées à la bannière se trouvant au deuxième niveau de l’objet : MyBanner.**banner**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **name** | string | AJUI_Banner_2use or AJUI_cr_2use | BannerName | - Nom de la bannière (string) | nom de la bannière si celle ci est de type windows ou nom du cornerRibbon s'il est du type cornerRibbon. |
| **bannerBGColor** | string | black:50 | BannerBGColor | - Couleur de fond (string) | Couleur de fond de la bannière. Il est possible de définir un taux d’opacité (%).<br>Voir valeur par défaut |
| **bannerHeight** | longint | 150 | BannerHeight | - Hauteur de la bannière (longint) | Hauteur de la bannière. |
| **bannerWidth** | longint | 400 | BannerWidth | - Largeur de la bannière (longint) | Largeur de la bannière. |
| **borderColor** | string | darkgray | BorderColor | - Couleur de bordure (string) | Couleur de la bordure de la bannière. |
| **borderSize** | longint | 0 | BorderSize | - Taille de bordure (longint) | longint	Largeur de la bordure de la bannière. |
| **cornerRadius** | longint | 15 | CornerRadius | - Arrondi des angles (longint) | Arrondi des angles de la bannière. |
| **position** | string | bottom-right | BannerPosition | - Position bannière "cornerRibbon"  (string) | Position de la bannière pour le type « cornerRibbon». Position possible :<br><br>top-left \| top-right \| bottom-left \| bottom-right |
| **type** | string | cornerRibbon | BannerType | - Type de bannière (string) | Type de bannière à utiliser. Type possible :<br><br>cornerRibbon \| window \| spinner \| windowSpinner |

<br>

## Text

Propriétés liées au contenu textuel se trouvant au deuxième niveau de l’objet  : MyBanner.**text**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **message** | string | AJUI Banner | Message | - Message de la bannière (string) | Message qui sera affiché dans la bannière. |
| **textColor** | string | White | TextColor | - Couleur du texte (string) | Couleur du texte du message. |
| **textFontName** | string | Arial | TextFontName | - Nom de la police (string) | Nom de la police. Certaines polices peuvent ne pas être compatible SVG. |
| **textFontSize** | longint | 32 | TextFontSize | - Taille de la police (longint) | Taille de la police. |
| **textFontStyle** | string | normal | TextFontStyle | - Style du texte (string) | Propriété SVG pouvant être appliqué au niveau du texte. Propriété possible :<br><br>normal \| italic \| oblique \| inherit |
| **textFontWeight** | string |bold | TextFontWeight | - Épaisseur du texte (string) | Propriété SVG pouvant être appliqué au niveau du texte. Propriété possible :<br><br>normal \| bold \| bolder \| lighter \| 100 \| 200 \| 300 \| 400 \| 500 \| 600 \| 700 \| 800 \| 900 \| inherit |

<br>

## Window

Propriétés liées à la fenêtre se trouvant au deuxième niveau de l’objet : MyBanner.**window**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **windowBGColor** | string | black:50 | WindowBGColor | - Couleur de fond (string) | Couleur de fond pour l’utilisation de la bannière « window ». Il est possible de définir un taux d’opacité (%). Voir valeur par défaut |
| **windowRef** | longint | 0 | WindowRef | - Référence de la fênetre du formulaire  (longint) | Référence au formulaire devant recevoir la bannière. La valeur 0 représente le formulaire courant. |

<br>

## Picture

Propriétés liées à l’image au deuxième niveau de l’objet : MyBanner.**picture**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **isPicture** | boolean | False | IsPicture | - utiliser une image ou du texte (boolean) | Si vrai, la bannière contient une image, si non la bannière contient un texte. Ne concerne que la bannière « window ». |
| **picturePath** | string | Chaîne vide | PicturePath | - Chemin de fichier dans les ressources (string) | Chemin de fichier de l’image à afficher. L’image doit se trouver dans le dossier ressources de l'application 4D et le chemin est toujours relatif. Exemple :<br><br>"Images/info.png" (utilisés la constante folder separator de 4D pour construire la chaîne de façon propre). |

<br>

## Spinner

Propriétés liées au « spinner » au deuxième niveau de l’objet  : MyBanner.banner.**spinner**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **scale** | real | 0.5 | SpinnerScale | - Échelle du « spinner »  (real) | Mise à l’échelle du « spinner » par rapport à la fenêtre ne s’applique pas pour le type « windowSpinner » car sa taille s’adaptera en fonction de la zone de texte. |
| **side** | string | right | WindowSpinnerSide | - Alignement du « spinner »  (string) | Alignement du « spinner » par rapport au texte. Valeur possible : left \| right |

<br>

## Ribbon

Propriétés liées au « ribbon » au deuxième niveau de l’objet : MyBanner.banner.**ribbon**

| Nom | Type |  Par défaut | Formule | Paramètres | Description |
| --- | :---: |  :---: | :---: | --- | --- |
| **targetName** | longint | Chaîne vide | RibbonTargetName | - Nom de l’objet de formulaire (string) |Nom de l’objet de formulaire qui recevra le ruban. |
| **TargetCoordinates** | object | 0 for each coordinate | RibbonTargetCoordinates | - Coordonnée gauche (longint)<br>- Coordonnée haut (longint)<br>- Coordonnée droit (longint)<br>- Coordonnée bas (longint) | Coordonnées d’une zone qui recevra le ruban. En mode Getter, la formule retourne un objet contenant les quatre coordonnées. |