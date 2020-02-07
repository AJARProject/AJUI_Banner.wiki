# Qu’est-ce que AJUI Banner ?

**AJUI_Banner** est basé sur une idée originale proposée lors d'une formation faite par l'expert 4D Olivier Deschanels de 4D SAS, que nous avons implémeté sous forme de composant 4D. 

**AJUI_Banner** est un composant développé dans le langage 4D. Son utilisation est destinée aux développeurs 4D. Il permet de générer des bannières dans le contexte d’un formulaire.

Le but de ce composant est de permettre aux développeurs 4D d’enrichir leur interface de façon simple et rapide en automatisant la génération d’éléments visuelles permettant de fournir clairement et rapidement des informations aux utilisateurs.

Le composant permet de générer une instance d’objet bannière donnant accès aux différentes propriétés qui lui sont associées. Celles-ci peuvent être manipulées à l’aide de formule intégrées également à cette instance (nous reviendrons dessus sur le chapitre concernant les propriétés et le chapitre de prise en main). L’appel de la génération de l’image ce fait également à partir de l’objet. La création des images se fait à l’aide des méthodes SVG disponibles dans 4D.

L’image est ensuite associée à une variable image dans le formulaire cible et elle sera finalement correctement placée en fonction du type de bannière choisit.
