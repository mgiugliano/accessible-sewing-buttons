# [VERSION ACCESSIBLE POUR LECTEURS D'ÉCRAN (en anglais) : OUVRIR README-accessible.md](README-accessible.md)

[English](README.md) · [Italiano](README.it.md) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# Boutons tactiles à coudre (modèles 3D)

Une collection de boutons à coudre aux formes bien distinctes, conçus pour aider les personnes aveugles et malvoyantes à reconnaître au toucher leurs vêtements et leurs couleurs.

## Comment fonctionne le système tactile

Chaque forme représente une convention de votre choix, comme une couleur, un type de vêtement ou une association de tenues. Les bords sont chanfreinés et lissés : les boutons n'accrochent pas le tissu et sont agréables contre la peau. Les contours restent nets et faciles à distinguer du bout des doigts.

## Formes incluses

Tous les boutons font **2 mm d'épaisseur** et ont **deux trous de couture de 2 mm de diamètre chacun**. La taille dans le nom est la largeur par la hauteur totales du bouton, mesurées sur les fichiers STL. À cause du chanfrein, la face supérieure plane est environ 2 mm plus petite que la taille totale.

| Forme | Dossier et nom de fichier | Taille totale (mm) | Description | Modèle dans le cloud Fusion 360 |
| --- | --- | --- | --- | --- |
| Croix | `cross-20x20mm` | 20.0 x 20.0 | Quatre bras égaux. Facile à reconnaître même à travers un tissu fin. | https://a360.co/3XoFpfg |
| Fleur | `flower-24.1x23.5mm` | 24.1 x 23.5 | Pétales arrondis. Le plus grand bouton de la série. | https://a360.co/3Xra4Zl |
| Cercle | `circle-20mm` | Ø 20.0 | Bouton rond simple. | https://a360.co/3VuYHPv |
| Carré | `square-20x20mm` | 20.0 x 20.0 | Quatre côtés droits, angles vifs et bord chanfreiné. | https://a360.co/4jY0VQD |
| Étoile | `star-16.6x19.0mm` | 16.6 x 19.0 | Étoile à six branches. | https://a360.co/4ApeWwA |
| Triangle | `triangle-15.9x14.0mm` | 15.9 x 14.0 | Triangle équilatéral à trois angles. | https://a360.co/3VuYJXD |
| Trèfle | `clover-13.1x12.3mm` | 13.1 x 12.3 | Trois lobes arrondis. Le plus petit bouton de la série. | https://a360.co/4CLCDAT |
| Décagone | `decagon-19.0x19.9mm` | 19.0 x 19.9 | Dix côtés droits, proche d'un cercle mais avec un bord à facettes. | https://a360.co/4tFPAI8 |
| Hexagone | `hexagon-22.8x20.0mm` | 22.8 x 20.0 | Six côtés droits. 22,8 mm entre les angles opposés et 20,0 mm entre les côtés plats opposés. | https://a360.co/4tEfrR3 |

## Structure des dossiers et formats de fichiers

Chaque bouton a son propre dossier dans `/buttons`. Le dossier et ses fichiers portent le même nom, si bien que la forme et la taille apparaissent dans chaque nom de fichier.

```
buttons/
  cross-20x20mm/
    cross-20x20mm.f3d    source paramétrique pour Autodesk Fusion
    cross-20x20mm.stl    maillage prêt à trancher
    cross-20x20mm.3mf    fichier de projet avec orientation d'impression et réglages
  circle-20mm/
  ...
```

Les liens directs vers les modèles du cloud Fusion 360 figurent dans le tableau ci-dessus. Chaque lien ouvre le modèle de la forme indiquée sur la même ligne.

* `.f3d` : fichiers sources paramétriques pour Autodesk Fusion. Vous pouvez modifier la taille du contour, l'épaisseur et la taille des trous.
* `.stl` : maillages prêts à trancher.
* `.3mf` : fichiers de projet avec orientation d'impression et réglages déjà configurés.

## Recommandations d'impression 3D

* **Matériau** : le PETG ou l'ASA valent mieux que le PLA standard. Ils supportent le lavage en machine (jusqu'à 60°C) et la chaleur du sèche-linge sans se déformer.
* **Hauteur de couche** : 0,16 mm ou 0,20 mm, pour des surfaces lisses au toucher et peu d'effet d'escalier sur les bords chanfreinés.
* **Remplissage** : 100 %, pour une résistance maximale pendant la couture et l'usage quotidien.
* **Supports** : inutiles. Tous les modèles s'impriment à plat sur le plateau.
* **Trous de couture** : les trous font 2 mm de diamètre. Utilisez une aiguille et un fil qui passent facilement. Un trou de cette taille ne convient pas à la laine épaisse.
