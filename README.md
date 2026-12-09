# Génération procédurale d'arbres 3D (C++ / Qt)

Projet de majeure réalisé **en équipe** à **CPE Lyon**. Dépôt d'origine : [Maxlo24/Projet_Majeure_Arbre_3D](https://github.com/Maxlo24/Projet_Majeure_Arbre_3D).

Logiciel de création d'arbres basé sur les **L-systèmes** : l'utilisateur définit un alphabet, un axiome et des règles de réécriture, visualise l'arbre obtenu dans une interface Qt, puis l'exporte en modèle 3D au format **OBJ/MTL**, réutilisable dans Blender, Unity, etc.

## Fonctionnalités

- Moteur de L-système avec **règles stochastiques** (une probabilité par règle)
- Construction d'une structure arborescente (nœuds, branches) à partir de la phrase générée
- Rendu interactif de l'arbre dans une zone de dessin Qt
- Export du modèle 3D en `.obj` et `.mtl`, avec barre de progression
- Bibliothèque mathématique écrite pour le projet : vecteurs 2D/3D, matrices 3×3

## Structure

```
├── main.cpp, mainwindow.*     # Fenêtre principale Qt
├── render_area.*              # Rendu de l'arbre
├── L_system/                  # Alphabet, axiome, règles de réécriture
├── Tree/                      # Structure d'arbre (nœuds)
├── structure/                 # Choix de la structure de l'arbre
├── popup_Windows/             # Fenêtre de génération du modèle
└── 3D/                        # vec3, mat3, générateur OBJ/MTL
```

## Compiler

Prérequis : **Qt 5 ou 6** (module Widgets) et un compilateur C++.
Ouvrez les sources dans **Qt Creator** en créant un projet à partir des fichiers existants, puis compilez et lancez.

## Technologies

C++ · Qt · L-systèmes · Modélisation 3D · Format OBJ/MTL
