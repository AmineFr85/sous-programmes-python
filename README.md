# 🐍 Résumé — Les Sous-Programmes en Python

> Cours interactif sur les notions fondamentales des sous-programmes en Python (fonctions, procédures, paramètres, tableaux).

> Public cible : les élèves des lycées tunisiens

> Simulation : https://aminefr85.github.io/sous-programmes-python/

---

## 📚 Table des matières

1. [Importation de la bibliothèque numpy](#1-importation-de-la-bibliothèque-numpy)
2. [Définition d'une fonction](#2-définition-dune-fonction)
3. [Définition d'une procédure](#3-définition-dune-procédure)
4. [Entête de définition](#4-entête-de-définition)
5. [Paramètres formels](#5-paramètres-formels)
6. [Paramètres effectifs](#6-paramètres-effectifs)
7. [Variable locale](#7-variable-locale)
8. [Variables globales](#8-variables-globales)
9. [Programme principal](#9-programme-principal)
10. [Déclaration d'un tableau](#10-déclaration-dun-tableau)

---

## 1. Importation de la bibliothèque numpy

La bibliothèque **numpy** contient plusieurs fonctions, y compris **`array`** qui nous permet de déclarer des tableaux.

Un tableau est un objet qui contient un **nombre fini** de valeurs de **mêmes types**.

---

## 2. Définition d'une fonction

La définition d'un module se fait par le mot clé **`def`**.

Puisque ce module contient un **`return`** à la fin, il est considéré comme une **fonction**.

```python
def ma_fonction(parametre):
    # corps de la fonction
    return resultat
```

---

## 3. Définition d'une procédure

La définition d'un module se fait par le mot clé **`def`**.

Puisque ce module **ne contient pas** de `return` à la fin, il est considéré comme une **procédure**.

```python
def ma_procedure(parametre):
    # corps de la procédure
    # pas de return
```

---

## 4. Entête de définition

C'est l'entête de définition d'un module. L'entête contient :
- Le **nom** du module
- Les différentes **paramètres formels** (Entrées)

```python
def nom_module(param1, param2, ...):
```

---

## 5. Paramètres formels

Les noms de paramètres formels ne sont pas intéressants en eux-mêmes, mais plutôt :
- Le ***nombre*** de paramètres
- L'***ordre des types*** de ces paramètres

qui **doivent être en accord avec les paramètres effectifs**.

---

## 6. Paramètres effectifs

Les valeurs de ces paramètres vont **remplacer** les paramètres formels lors de l'appel.

**Exemple :**

Le professeur de Mathématiques vous propose la fonction suivante :

> Soit **f(x) = x²** puis il vous demande de calculer **f(2)**

- **`x`** : est dit *paramètre formel* — le nom ne change rien au fonctionnement de `f`
- **`2`** : est dit *paramètre effectif* — le changement de cette valeur implique un changement de résultat de `f`

---

## 7. Variable locale

Une variable locale est une variable **déclarée à l'intérieur** d'un module. Elle n'est accessible que dans ce module et n'est pas visible depuis l'extérieur.

```python
def ma_fonction():
    variable_locale = 10  # visible uniquement ici
    return variable_locale
```

---

## 8. Variables globales

Tout objet précédé par le mot **`global`** devient globale et sera **connu par tous les autres modules ainsi que le programme principal**.

```python
compteur = 0  # variable globale

def incrementer():
    global compteur
    compteur += 1
```

---

## 9. Programme principal

Le **programme principal** (ou *programme appelant*) est le programme **maestro** : c'est celui qui fait appel aux autres modules et qui organise l'envoi et la réception des données entre les différentes parties du programme.

Cet acheminement des informations entre PP et modules s'appelle **passage de données**.

On distingue **deux modes de passage** :

### 📌 Passage par valeur
Le programme appelant envoie une **copie** de la valeur du paramètre effectif au module appelé. Toute modification apportée à cette valeur **ne concerne plus** le programme appelant.

> **Exemple :** L'enseignant distribue les feuilles du TP. Les feuilles du TP ne sont pas à remettre — dans ce cas, elles sont passées **par valeur**.

### 📌 Passage par variable (par adresse)
Le programme appelant envoie non seulement la valeur du paramètre effectif, mais aussi **l'adresse** du paramètre lui-même. Alors toute modification dans le programme appelé **affecte** le programme appelant.

> **Exemple :** L'enseignant distribue les feuilles de l'examen. Les feuilles de l'examen sont à remettre à l'enseignant — dans ce cas, elles sont passées **par adresse (ou par variable)**.

---

## 10. Déclaration d'un tableau

Pour déclarer un tableau avec `numpy`, on utilise la syntaxe suivante :

```python
t = array( [type] * taille_max )
```

### Exemples

| Description | Code |
|---|---|
| Tableau de 24 degrés de température en Tunisie | `t = array( [int] * 24 )` |
| Tableau de 30 noms d'élèves | `t = array( [str] * 30 )` |
| Tableau de 26 alphabets | `t = array( [str()] * 26 )` |
| Tableau de 10 booléens | `t = array( [bool] * 10 )` |

> **Remarque :** On a déclaré ici un tableau de 20 réels au maximum avec `array( [float] * 20 )`.

---

## 📝 Résumé des concepts clés

| Concept | Description |
|---|---|
| `def` | Mot clé pour définir un module (fonction ou procédure) |
| **Fonction** | Module avec `return` à la fin |
| **Procédure** | Module sans `return` à la fin |
| **Paramètre formel** | Variable dans la définition du module |
| **Paramètre effectif** | Valeur passée lors de l'appel du module |
| **Variable locale** | Accessible uniquement dans le module |
| **Variable globale** | Accessible par tous les modules (`global`) |
| **Passage par valeur** | Copie de la valeur — l'original n'est pas modifié |
| **Passage par adresse** | Référence à la variable — l'original peut être modifié |

---

*Cours créé avec iSpring — Python sous-programmes*                                                             
**Amine Farjallah**
