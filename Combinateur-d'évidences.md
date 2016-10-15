# Guide d'utilisation du *Combinateur d'évidences*

Cette page est une vue d'ensemble et un guide d'utilisation pour le **Combinateur d'évidences**. Les raccourcis du clavier pour chaque menu ou bouton sont indiqués entre parenthèses.

## Interface principale

L'interface principale se compose d'une barre de menus et de trois grand champs. Le menu *Fichier* (<kbd>Alt</kbd>+<kbd>F</kbd>) contient les opérations de base permettant de manipuler les fichiers des projets. Ces opérations sont la création d'un nouveau projet (<kbd>Ctrl</kbd>+<kbd>N</kbd>) (écraser les modifications courantes), l'ouverture d'un projet (<kbd>Ctrl</kbd>+<kbd>O</kbd>) ou même des résultats (<kbd>Ctrl</kbd>+<kbd>R</kbd>) sauvegardés dans des fichiers, et la sauvegarde du projet courant (<kbd>Ctrl</kbd>+<kbd>S</kbd>).

![Interface principale - Menu Fichier](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/Inetrface_principale_menu_fichier.jpg)

Le menu *Projet* contient les options qui serrent à ajouter, supprimer et modifier les éléments du projet courant.

![Interface principale - Projet](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/Inetrface_principale_menu_projet.jpg)

## Création du projet

### Titre et description

Le *Titre* (<kbd>Ctrl</kbd>+<kbd>T</kbd>) et la *Description* (<kbd>Ctrl</kbd>+<kbd>D</kbd>) du projet sont optionnels, ils serrent seulement à attacher des informations supplémentaires aux fichiers du projet et celui des résultats.

### Méthodes de fusion et décision

La *Méthode de fusion* est la formule qui sera utilisée pour combiner les masses affectées aux *Hypothèses* par les *Agents*. Quatre méthodes ont été implémentées :
  - Dempster-Shafer (choisie par défaut).
  - Dubois-Prade.
  - Smets.
  - Yager.

La *Méthode de décision* est la formule qui sera utilisée pour choisir l'hypothèse la plus probable à partir des résultats de la combinaison. Trois méthodes ont été implémentées :
  - Optimiste (choisie par défaut).
  - Pessimiste.
  - Pignistique.

### États du monde

Les premiers éléments à ajouter dans un projet sont les *États du monde*. Cet ensemble doit être exhaustif, c'est à dire qu'il doit contenir tous les valeurs possibles du problème. Pour ajouter un, il suffit d'utiliser l'option *Ajouter* à partir du sous-menu *États du monde* (<kbd>Ctrl</kbd>+<kbd>E</kbd>), ou à travers le menu contextuel sur le champ correspondant (<kbd>RMB</kbd>).

![Interface principale - Ajouter un état du monde](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/ajouter_etat.jpg)

### Hypothèses

Ensuite, il faut ajouter tous les *Hypothèses* qui seront par la suite utilisées par les *Agents*. Une hypothèse est une combinaison des états du monde. Pour ajouter une, il suffit de choisir au moins un état du monde (maintenir la touche <kbd>Ctrl</kbd> enfoncée pour choisir plusieurs), et *Ajouter* une hypothèse à travers le sous-menu *Hypothèses* (<kbd>Ctrl</kbd>+<kbd>H</kbd>), ou bien par le menu contextuel sur leur champ.

![Interface principale - Hypothèses](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/ajouter_hypothese.jpg)

### Agents

La dernière et la plus importante étape c'est la création des experts ou des *Agents* qui permettent d'affecter des masses aux hypothèses générées précédemment. Afin d'ajouter un, il faut utiliser l'option *Ajouter* du sous-menu *Agents* (<kbd>Ctrl</kbd>+<kbd>A</kbd>), ou en utilisant le menu contextuel sur le dernier champ.

![Interface principale - Ajouter un agent](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/ajouter_agent.jpg)

Chaque agent doit avoir un nom et un niveau de fiabilité qui représente le degré de confiance attribué a cet agent. L'agent peut aussi être activé ou non. Un agent désactivé est équivalent à un agent de fiabilité égal à 0, mais la désactivation accélère les calculs.

Par la suite, il faut au moins *Affecter une hypothèse* à cet agent. Un dialogue s'ouvre permettant de sélectionner l'hypothèse et sa masse pour cet agent.

![Interface principale - Affecter une masse](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/affecter_masse.jpg)

Après avoir ajouter tous les agents, il faut *Enregistrer* (<kbd>Ctrl</kbd>+<kbd>S</kbd>) le projet avant de lancer la résolution. Le programme demandera de ce faire même si vous aurez oublié.

![Interface principale - Enregistrer](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/Enregistrer.jpg)

Le fichier sauvegardé prend obligatoirement l’extension `.dsti.xml`.

## Résolution du problème

Il est possible, après avoir *Ouvrir* (<kbd>Ctrl</kbd>+<kbd>O</kbd>) un fichier d'un projet, de lancer le programme de résolution pour trouver une solution pour le problème donné selon les paramètres spécifiés dans le projet. Pour ce faire, il faut utiliser l'action *Calculer* (<kbd>Ctrl</kbd>+<kbd>K</kbd>) à partir du menu *Projet*.

![Dialogue d'attente](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/Dialogue_attente.jpg
)

Une telle fenêtre devrait s'afficher pendant que le programme fait les calculs. Dès que le calcul se termine, cette fenêtre disparaîtra et une autre s'affichera pour présenter les résultats.

![Dialogue des résultats](https://github.com/Hamza5/Plateforme-outils-SII/blob/master/pictures/Dialogue_resultats.jpg)

En même temps, un fichier portant le même nom avec l'extension `.dsto.xml` sera créé dans le même répertoire contenant ces résultats.