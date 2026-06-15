# Licorne

Petit projet C++ d'introduction à la programmation orientée objet : une classe `licorne` avec un attribut `nom` et une méthode `manger()`.

## Structure du projet

```
.
├── main.cpp       # Point d'entrée du programme
├── licorne.h      # Déclaration de la classe licorne
└── licorne.cpp    # Implémentation de la classe licorne
```

## Prérequis

- Un compilateur C++ (g++ via MinGW-w64 / MSYS2 sur Windows, ou g++ déjà installé sur Linux/macOS)

## Compilation

```bash
g++ main.cpp licorne.cpp -o licorne.exe
```

## Exécution

```bash
./licorne.exe
```

Sur Windows (PowerShell) :

```powershell
.\licorne.exe
```

## Fonctionnement

Le programme crée une instance de `licorne` (nommée "Matteo" par défaut) et appelle sa méthode `manger()`, qui affiche :

```
Je mange
```

## Auteur

Loric
