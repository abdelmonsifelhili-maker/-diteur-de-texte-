# Mini Projet Python : Création d'un éditeur de texte (Partie 1)

## Description
Ce projet est un mini éditeur de texte développé en Python utilisant **Tkinter**.  
Le projet permet de créer, ouvrir, modifier et sauvegarder des fichiers texte via une interface graphique simple.

---

## Structure du projet

porjet/
│
├── library/ # Répertoire des modules et classes
│ └── init.py # Fichier vide indiquant un module Python
│ └── library.py # Contient toutes les classes nécessaires au système
│
└── main.py # Fichier principal pour démarrer le système

yaml
Copier le code

### Fichiers principaux

- **library.py** : contient la classe `Win` qui gère la fenêtre principale, les menus et les actions (nouveau fichier, ouvrir, enregistrer, copier, couper, coller, etc.).
- **main.py** : crée une instance de la classe `Win` et lance l'application.

---

## Fonctionnalités

- Création d'un nouveau fichier
- Ouvrir un fichier existant
- Sauvegarder un fichier
- Sauvegarder sous un nouveau nom
- Copier, couper et coller du texte
- Menu Aide et Outils (préférences et informations sur l'application)

---

## Prérequis

- Python 3.x installé sur votre machine
- Tkinter (généralement inclus avec Python)

---

## Installation et exécution

1. Cloner le dépôt ou télécharger les fichiers.
2. Ouvrir un terminal dans le dossier du projet (`porjet`).
3. Exécuter le projet avec :

```bash
python main.py
Structure des menus
.Fichier

Nouveau

  .Ouvrir

  .Enregistrer

  .Enregistrer sous

  .Quitter

.Édition

  .Annuler / Rétablir

  .Copier / Couper / Coller

.Outils

  .Préférences

.Aide

  .À propos


