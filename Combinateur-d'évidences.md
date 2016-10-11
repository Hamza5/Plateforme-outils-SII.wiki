# Guide d'utilisation du *Combinateur d'évidences*

Cette page est une vue d'ensemble et un guide d'utilisation pour le **Combinateur d'évidences**. Les raccourcis du clavier pour chaque menu ou bouton sont indiqués entre parenthèses.

## Interface principale

L'interface principale se compose d'une barre de menus et de trois grand champs. Le menu *Fichier* (<kbd>Alt</kbd>+<kbd>F</kbd>) contient les opérations de base permettant de manipuler les fichiers des projets. Ces opérations sont la création d'un nouveau projet (<kbd>Ctrl</kbd>+<kbd>N</kbd>) (écraser les modifications courantes), l'ouverture d'un projet (<kbd>Ctrl</kbd>+<kbd>O</kbd>) ou même des résultats (<kbd>Ctrl</kbd>+<kbd>R</kbd>) sauvegardés dans des fichiers, et la sauvegarde du projet courant (<kbd>Ctrl</kbd>+<kbd>S</kbd>).

![Interface principale - Menu Fichier](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/Inetrface_principale_menu_fichier.jpg)

Le menu *Projet* contient les options qui serrent à ajouter, supprimer et modifier les éléments du projet courant.

![Interface principale - Projet](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/Inetrface_principale_menu_projet.jpg)

Le *Titre* (<kbd>Ctrl</kbd>+<kbd>T</kbd>) et la *Description* (<kbd>Ctrl</kbd>+<kbd>D</kbd>) du projet sont optionnels, ils serrent seulement à attacher des informations supplémentaires aux fichiers du projet et celui des résultats.

La *Méthode de fusion* est la formule qui sera utilisée pour combiner les masses affectées aux *Hypothèses* par les *Agents*. Quatre méthodes ont été implémentées :
  - Dempster-Shafer (choisie par défaut).
  - Dubois-Prade.
  - Smets.
  - Yager.

La *Méthode de décision* est la formule qui sera utilisée pour choisir l'hypothèse la plus probable à partir des résultats de la combinaison. Trois méthodes ont été implémentées :
  - Optimiste (choisie par défaut).
  - Pessimiste.
  - Pignistique.

Les premiers éléments à ajouter dans un projet sont les *États du monde*. Cet ensemble doit être exhaustif, c'est à dire qu'il doit contenir tous les valeurs possibles du problème. Pour ajouter un, il suffit d'utiliser l'option *Ajouter* à partir du sous-menu *États du monde* (<kbd>Ctrl</kbd>+<kbd>E</kbd>), ou à travers le menu contextuel sur le champ correspondant (<kbd>RMB</kbd>).

![Interface principale - Ajouter un état du monde](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/ajouter_etat.jpg)