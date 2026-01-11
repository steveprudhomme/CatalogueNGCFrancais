# Catalogue NGC en Français

Ce dépôt met à disposition une version traduite en français du célèbre catalogue astronomique NGC (New General Catalogue), destinée aux astronomes amateurs et aux passionnés d'observation du ciel profond francophones.

## À propos du catalogue NGC

Le **New General Catalogue of Nebulae and Clusters of Stars** (ou **NGC**) est l'un des catalogues les plus complets et les plus célèbres dans le domaine de l'astronomie amateur.

### Historique
Compilé par l'astronome **John Louis Emil Dreyer** et publié pour la première fois en **1888**, le NGC est une extension majeure des travaux de catalogage entrepris par William Herschel et son fils John Herschel. Contrairement au catalogue Messier qui ne contient que 110 objets, le NGC recense **7 840 objets** du ciel profond.

### Contenu
Le catalogue couvre l'ensemble de la sphère céleste et répertorie une grande variété d'objets, notamment :
* Des galaxies ;
* Des nébuleuses (planétaires, diffuses, obscures) ;
* Des amas d'étoiles (ouverts et globulaires).

## Contenu du fichier

Le fichier principal de ce dépôt (format Excel/CSV) contient les données astronomiques essentielles pour chaque objet, avec une traduction des termes techniques. Vous y trouverez les colonnes suivantes :

* **N° Objet** : L'identifiant officiel NGC (ex: 224 pour la galaxie d'Andromède).
* **Nom** : Autres désignations courantes (ex: UGC, MCG).
* **Type** : La nature de l'objet traduite en français (Galaxie, Amas ouvert, etc.).
* **Constellation** : Le nom de la constellation en français.
* **Magnitude** : La luminosité apparente de l'objet.
* **Infos** : Une traduction des descriptions visuelles codifiées par Dreyer (ex: "Très faible, petite, ronde").
* **Coordonnées** : Ascension Droite (AD) et Déclinaison (Déc) pour le pointage des télescopes.

## Origine des données et Traduction

Ce fichier est une traduction et une adaptation des listes compilées pour les télescopes NexStar. L'objectif est de rendre ces descriptions accessibles sans nécessiter la maîtrise des abréviations anglophones originales utilisées par Dreyer.

### Génération
La traduction a été effectuée automatiquement à l'aide d'un script Python conçu pour interpréter et traduire les données brutes.
Le code source de ce générateur est disponible ici :
[https://github.com/steveprudhomme/CatalogueNGCFrancais](https://github.com/steveprudhomme/CatalogueNGCFrancais)

### Référence (Source originale)

Les données brutes utilisées pour générer cette version française proviennent du **NexStar Resource Site**. Conformément aux normes de l'APA (UQAM), voici la référence de la source originale :

Swanson, M. (s. d.). *The entire NGC list, including Dreyer's descriptions* [Jeu de données]. NexStar Resource Site. https://www.nexstarsite.com/Book/DSO.htm