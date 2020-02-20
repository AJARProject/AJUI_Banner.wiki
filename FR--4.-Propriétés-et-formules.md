# Liste des propriétés
Une bannière possède un ensemble de propriétés qui vont permettre de définir sa représentation dans le formulaire hôte.

Dans ce chapitre, nous allons passer en revue les différentes propriétés existantes accessibles par une formule faisant office de Setter et également de Getter si on ne leur passe aucun paramètre.

Toutes les formules pourront être appelées au premier niveau de l’objet.

## Banner

Propriétés liées à la bannière se trouvant au deuxième niveau de l’objet : MyBanner.**banner**

| Formule | Description |
| --- | --- |
| **BannerName** -> string<br>_Par défaut_ : AJUI_Banner_2use or AJUI_cr_2use<br>_Paramètre_ :<br> * Nom de la bannière (string) | nom de la bannière si celle ci est de type windows ou nom du cornerRibbon s'il est du type cornerRibbon. |
| **BannerBGColor** -> string<br>_Par défaut_ : black:50<br>_Paramètre_ :<br> * Couleur de fond (string) | Couleur de fond de la bannière. Il est possible de définir un taux d’opacité (%).<br>Voir valeur par défaut |
| **BannerHeight** -> longint<br>_Par défaut_ : 150<br>_Paramètre_ :<br> * Hauteur de la bannière (longint) | Hauteur de la bannière. |
| **BannerWidth** -> longint<br>_Par défaut_ : 400<br>_Paramètre_ :<br> * Largeur de la bannière (longint) | Largeur de la bannière. |
| **BorderColor** -> string<br>_Par défaut_ : darkgray<br>_Paramètre_ :<br> * Couleur de bordure (string) | Couleur de la bordure de la bannière. |
| **BorderSize** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Taille de bordure (longint) | longint	Largeur de la bordure de la bannière. |
| **CornerRadius** -> longint<br>_Par défaut_ : 15<br>_Paramètre_ :<br> * Arrondi des angles (longint) | Arrondi des angles de la bannière. |
| **BannerPosition** -> string<br>_Par défaut_ : bottom-right<br>_Paramètre_ :<br> * Position bannière "cornerRibbon"  (string) | Position de la bannière pour le type « cornerRibbon». Position possible :<br><br>top-left \| top-right \| bottom-left \| bottom-right |
| **BannerType** -> string<br>_Par défaut_ : cornerRibbon<br>_Paramètre_ :<br> * Type de bannière (string) | Type de bannière à utiliser. Type possible :<br><br>cornerRibbon \| window \| spinner \| windowSpinner |

<br>

## Text

Propriétés liées au contenu textuel se trouvant au deuxième niveau de l’objet  : MyBanner.**text**

| Formule | Description |
| --- | --- |
| **Message** -> string<br>_Par défaut_ : AJUI Banner<br>_Paramètre_ :<br> * Message de la bannière (string) | Message qui sera affiché dans la bannière. |
| **TextColor** -> string<br>_Par défaut_ : white<br>_Paramètre_ :<br> * Couleur du texte (string) | Couleur du texte du message. |
| **TextFontName** -> string<br>_Par défaut_ : Arial<br>_Paramètre_ :<br> * Nom de la police (string) | Nom de la police. Certaines polices peuvent ne pas être compatible SVG. |
| **TextFontSize** -> longint<br>_Par défaut_ : 32<br>_Paramètre_ :<br> * Taille de la police (longint) | Taille de la police. |
| **TextFontStyle** -> string<br>_Par défaut_ : normal<br>_Paramètre_ :<br> * Style du texte (string) | Propriété SVG pouvant être appliqué au niveau du texte. Propriété possible :<br><br>normal \| italic \| oblique \| inherit |
| **TextFontWeight** -> string<br>_Par défaut_ : bold<br>_Paramètre_ :<br> * Épaisseur du texte (string) | Propriété SVG pouvant être appliqué au niveau du texte. Propriété possible :<br><br>normal \| bold \| bolder \| lighter \| 100 \| 200 \| 300 \| 400 \| 500 \| 600 \| 700 \| 800 \| 900 \| inherit |

<br>

## Window

Propriétés liées à la fenêtre se trouvant au deuxième niveau de l’objet : MyBanner.**window**

| Formule | Description |
| --- | --- |
| **WindowBGColor** -> string<br>_Par défaut_ : black:50<br>_Paramètre_ :<br> * Couleur de fond (string) | Couleur de fond pour l’utilisation de la bannière « window ». Il est possible de définir un taux d’opacité (%). Voir valeur par défaut |
| **WindowRef** -> longint<br>_Par défaut_ : 0<br>_Paramètre_ :<br> * Référence de la fênetre du formulaire  (longint) | Référence au formulaire devant recevoir la bannière. La valeur 0 représente le formulaire courant. |

<br>

## Picture

Propriétés liées à l’image au deuxième niveau de l’objet : MyBanner.**picture**

| Formule | Description |
| --- | --- |
| **IsPicture** -> boolean<br>_Par défaut_ : False<br>_Paramètre_ :<br> * utiliser une image ou du texte (boolean) | Si vrai, la bannière contient une image, si non la bannière contient un texte. Ne concerne que la bannière « window ». |
| **PicturePath** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Chemin de fichier dans les ressources (string) | Chemin de fichier de l’image à afficher. L’image doit se trouver dans le dossier ressources de l'application 4D et le chemin est toujours relatif. Exemple :<br><br>"Images/info.png" (utilisés la constante folder separator de 4D pour construire la chaîne de façon propre). |

<br>

## Spinner

Propriétés liées au « spinner » au deuxième niveau de l’objet  : MyBanner.banner.**spinner**

| Formule | Description |
| --- | --- |
| **SpinnerScale** -> real<br>_Par défaut_ : 0.5<br>_Paramètre_ :<br> * Échelle du « spinner »  (real) | Mise à l’échelle du « spinner » par rapport à la fenêtre ne s’applique pas pour le type « windowSpinner » car sa taille s’adaptera en fonction de la zone de texte. |
| **WindowSpinnerSide** -> string<br>_Par défaut_ : right<br>_Paramètre_ :<br> * Alignement du « spinner »  (string) | Alignement du « spinner » par rapport au texte. Valeur possible : left \| right |

<br>

## Ribbon

Propriétés liées au « ribbon » au deuxième niveau de l’objet : MyBanner.banner.**ribbon**

| Formule | Description |
| --- | --- |
| **RibbonTargetName** -> string<br>_Par défaut_ : chaîne vide<br>_Paramètre_ :<br> * Nom de l’objet de formulaire (string) |Nom de l’objet de formulaire qui recevra le ruban. |
| **RibbonTargetCoordinates** -> object<br>_Par défaut_ : 0 pour chaque coordonnée<br>_Paramètre_ :<br> * Coordonnée gauche (longint)<br> * Coordonnée haut (longint)<br> * Coordonnée droit (longint)<br> * Coordonnée bas (longint) | Coordonnées d’une zone qui recevra le ruban. En mode Getter, la formule retourne un objet contenant les quatre coordonnées. |