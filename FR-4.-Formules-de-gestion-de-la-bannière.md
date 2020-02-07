L’instance de bannière contient trois formules permettant de gérer le cycle de vie d’une bannière.

* **DrawBanner ( )** : cette formule permet de lancer la génération de la bannière en se basant sur les propriétés et rendre l’objet de formulaire image recevant celle-ci visible.
* **HideBanner ( )** : Cette méthode permet de cacher l’objet de formulaire image lié à l’instance. Elle exécutera également la formule « StopSpinner » en fonction du type de bannière de l’instance.
* **StopSpinner ( )** : cette formule permet d’interrompre l’animation du « spinner » à l’aide d’un drapeau stocké dans le Storage de 4D. Elle décharge également l’objet de formulaire image afin d’éviter des effets de bord.
 
:warning: Les « Spinners » utilisent un drapeau stocké dans le Storage 4D. Faites attentions à ne pas supprimer inopinément cette propriété : Storage.AJUIB_spinner.activate
