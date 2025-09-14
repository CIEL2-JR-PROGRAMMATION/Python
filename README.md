# 🐍 Tutoriel : Coder en Python avec Visual Studio Code

## 📋 Prérequis

Avant de commencer, assurez-vous d'avoir :
- Un ordinateur sous Windows, macOS ou Linux
- Une connexion internet pour télécharger les logiciels

---

## 📥 Étape 1 : Installation de Python

### Windows
1. Allez sur [python.org](https://python.org/downloads/)
2. Téléchargez la dernière version de Python
3. **Important** : Cochez "Add Python to PATH" lors de l'installation
4. Vérifiez l'installation en ouvrant le terminal et tapant :
```bash
python --version
```

### macOS
```bash
# Avec Homebrew (recommandé)
brew install python

# Ou téléchargez depuis python.org
```

### Linux (Ubuntu/Debian)
```bash
sudo apt update
sudo apt install python3 python3-pip
```

---

## 📥 Étape 2 : Installation de Visual Studio Code

1. Allez sur [code.visualstudio.com](https://code.visualstudio.com/)
2. Téléchargez la version pour votre système d'exploitation
3. Installez VS Code en suivant les instructions

---

## 🔌 Étape 3 : Installation de l'Extension Python

1. **Ouvrez VS Code**
2. **Cliquez sur l'icône Extensions** (4 carrés) dans la barre latérale gauche
3. **Recherchez "Python"** dans la barre de recherche
4. **Installez l'extension Python** développée par Microsoft (la plus populaire)

### Extensions recommandées supplémentaires :
- **Python Docstring Generator** - Génère automatiquement la documentation
- **Pylance** - Support avancé du langage Python (généralement installé avec l'extension Python)
- **Python Indent** - Améliore l'indentation automatique
- **autoDocstring** - Génération automatique de docstrings

---

## 📁 Étape 4 : Créer votre Premier Projet Python

### 1. Créer un dossier de projet
```bash
# Dans le terminal/invite de commandes
mkdir mon_projet_python
cd mon_projet_python
```

### 2. Ouvrir le projet dans VS Code
- **Option 1** : `Fichier` → `Ouvrir le dossier` → Sélectionner votre dossier
- **Option 2** : Dans le terminal :
```bash
code .
```

### 3. Créer votre premier fichier Python
1. **Clic droit** dans l'explorateur de fichiers VS Code
2. **Nouveau fichier** → `hello.py`
3. **Écrivez votre premier code** :

```python
# hello.py
print("Bonjour, monde !")

# Variables
nom = "Python"
version = 3.12

print(f"J'apprends {nom} version {version}")

# Fonction simple
def saluer(nom):
    return f"Salut {nom} !"

print(saluer("Développeur"))
```

---

## ▶️ Étape 5 : Exécuter votre Code Python

### Méthode 1 : Bouton Play
1. **Ouvrez votre fichier** `hello.py`
2. **Cliquez sur le triangle** ▶️ en haut à droite
3. Le résultat s'affiche dans le terminal intégré

### Méthode 2 : Terminal intégré
1. **Ouvrez le terminal** : `Terminal` → `Nouveau terminal`
2. **Tapez** :
```bash
python hello.py
```

### Méthode 3 : Raccourcis clavier
- **F5** : Exécution avec débogage
- **Ctrl+F5** : Exécution sans débogage

---

## 🐛 Étape 6 : Utiliser le Débogueur

### Configuration du débogage
1. **Placez un point d'arrêt** en cliquant à gauche du numéro de ligne
2. **Appuyez sur F5** ou allez dans `Exécuter` → `Démarrer le débogage`
3. **Choisissez "Python File"** dans le menu déroulant

### Fonctionnalités du débogueur :
- **F10** : Exécuter ligne par ligne
- **F11** : Entrer dans une fonction
- **F5** : Continuer l'exécution
- **Variables** : Voir les valeurs en temps réel
- **Console de débogage** : Tester du code pendant l'exécution

---


# 🐛 Exercices de Débogage Python avec VS Code

## 🎯 Objectif
Apprendre à utiliser le débogueur de VS Code avec des exercices pratiques simples.

---

## 📋 Préparation

1. **Ouvrez VS Code** et créez un nouveau dossier `exercices_debug`
2. **Assurez-vous** que l'extension Python est installée
3. **Créez** les fichiers d'exercices ci-dessous

---

## 🔧 Exercice 1 : Premiers Pas avec le Débogueur

### Code à déboguer
```python
# exercice1.py
def calculer_moyenne(notes):
    total = 0
    for note in notes:
        total += note
    moyenne = total / len(notes)
    return moyenne

# Test
notes_eleve = [15, 12, 18, 14, 16]
resultat = calculer_moyenne(notes_eleve)
print(f"La moyenne est : {resultat}")
```

### 🎯 Mission
1. **Placez un point d'arrêt** sur la ligne `total = 0`
2. **Lancez le débogage** (F5)
3. **Observez** les variables dans le panneau "Variables"
4. **Avancez** ligne par ligne (F10) et regardez comment `total` évolue

### ✅ Correction / Points d'observation
- **Point d'arrêt** : Le programme s'arrête avant l'exécution de la ligne
- **Variables** : Vous voyez `notes` avec la liste complète
- **Évolution** : `total` passe de 0 à 15, 27, 45, 59, puis 75
- **Résultat** : La moyenne calculée est 15.0

---

## 🔧 Exercice 2 : Débogage d'une Fonction avec Bug

### Code à déboguer
```python
# exercice2.py
def calculer_factorielle(n):
    if n == 0:
        return 1
    resultat = 1
    for i in range(n):  # BUG ICI !
        resultat = resultat * i
    return resultat

# Tests
print(f"Factorielle de 5 : {calculer_factorielle(5)}")
print(f"Factorielle de 0 : {calculer_factorielle(0)}")
print(f"Factorielle de 3 : {calculer_factorielle(3)}")
```

### 🎯 Mission
1. **Exécutez** le programme normalement d'abord
2. **Constatez** que les résultats sont incorrects (0 au lieu de 120 pour 5!)
3. **Placez un point d'arrêt** dans la boucle `for`
4. **Déboguez** et observez les valeurs de `i` et `resultat`
5. **Identifiez et corrigez** le bug

### ✅ Correction
**Problème identifié** : `range(n)` va de 0 à n-1, et multiplier par 0 donne 0

**Code corrigé** :
```python
def calculer_factorielle(n):
    if n == 0:
        return 1
    resultat = 1
    for i in range(1, n + 1):  # Correction : commencer à 1
        resultat = resultat * i
    return resultat
```

**Observation pendant le débogage** :
- `i` commence à 0 → `resultat` devient 0
- Solution : `range(1, n + 1)` pour aller de 1 à n

---

## 🔧 Exercice 3 : Débogage avec Conditions

### Code à déboguer
```python
# exercice3.py
def trouver_plus_grand(liste_nombres):
    plus_grand = liste_nombres[0]
    position = 0
    
    for i in range(len(liste_nombres)):
        if liste_nombres[i] > plus_grand:
            plus_grand = liste_nombres[i]
            position = i
    
    return plus_grand, position

# Tests
nombres = [3, 7, 2, 9, 1, 8, 5]
valeur, pos = trouver_plus_grand(nombres)
print(f"Plus grand nombre : {valeur} à la position {pos}")

# Test avec liste vide (va planter !)
# liste_vide = []
# trouver_plus_grand(liste_vide)
```

### 🎯 Mission
1. **Déboguez** le fonctionnement normal avec la liste `nombres`
2. **Placez un point d'arrêt conditionnel** : 
   - Clic droit sur le point d'arrêt → "Modifier le point d'arrêt"
   - Condition : `liste_nombres[i] > plus_grand`
3. **Observez** seulement quand un nouveau maximum est trouvé
4. **Testez** avec la liste vide (décommentez la ligne)

### ✅ Correction / Points d'observation

**Fonctionnement normal** :
- Position 0 : `plus_grand = 3`
- Position 1 : `7 > 3` → `plus_grand = 7, position = 1`
- Position 3 : `9 > 7` → `plus_grand = 9, position = 3`
- etc.

**Protection contre liste vide** :
```python
def trouver_plus_grand(liste_nombres):
    if not liste_nombres:  # Vérification ajoutée
        return None, -1
    
    plus_grand = liste_nombres[0]
    position = 0
    
    for i in range(len(liste_nombres)):
        if liste_nombres[i] > plus_grand:
            plus_grand = liste_nombres[i]
            position = i
    
    return plus_grand, position
```

---

## 🔧 Exercice 4 : Débogage d'une Fonction Récursive

### Code à déboguer
```python
# exercice4.py
def fibonacci(n):
    print(f"Calcul fibonacci({n})")  # Pour suivre les appels
    
    if n <= 1:
        return n
    else:
        return fibonacci(n-1) + fibonacci(n-2)

# Test
resultat = fibonacci(5)
print(f"Fibonacci(5) = {resultat}")
```

### 🎯 Mission
1. **Placez un point d'arrêt** sur la ligne `if n <= 1:`
2. **Déboguez** et observez la **pile d'appels** (Call Stack)
3. **Suivez** comment les appels récursifs s'empilent
4. **Observez** les valeurs de retour qui remontent

### ✅ Correction / Points d'observation

**Pile d'appels observée** :
```
fibonacci(5)
├── fibonacci(4)
│   ├── fibonacci(3)
│   │   ├── fibonacci(2)
│   │   │   ├── fibonacci(1) → retourne 1
│   │   │   └── fibonacci(0) → retourne 0
│   │   └── fibonacci(1) → retourne 1
│   └── fibonacci(2)
│       ├── fibonacci(1) → retourne 1
│       └── fibonacci(0) → retourne 0
└── fibonacci(3) (déjà calculé ci-dessus)
```

**Observations importantes** :
- La pile d'appels montre tous les appels en cours
- Les variables locales `n` sont différentes pour chaque appel
- Les valeurs remontent de la pile vers le résultat final

---

## 🔧 Exercice 5 : Débogage d'une Classe Simple

### Code à déboguer
```python
# exercice5.py
class CompteBancaire:
    def __init__(self, solde_initial):
        self.solde = solde_initial
        self.historique = []
    
    def deposer(self, montant):
        self.solde += montant
        self.historique.append(f"Dépôt: +{montant}")
    
    def retirer(self, montant):
        if montant <= self.solde:
            self.solde -= montant
            self.historique.append(f"Retrait: -{montant}")
            return True
        else:
            print("Solde insuffisant !")
            return False
    
    def afficher_solde(self):
        print(f"Solde actuel : {self.solde}€")

# Test
compte = CompteBancaire(100)
compte.deposer(50)
compte.retirer(30)
compte.retirer(200)  # Devrait échouer
compte.afficher_solde()
```

### 🎯 Mission
1. **Placez des points d'arrêt** dans les méthodes `deposer` et `retirer`
2. **Déboguez** et observez l'objet `self` dans les variables
3. **Suivez** l'évolution de `self.solde` et `self.historique`
4. **Observez** le comportement lors du retrait impossible

### ✅ Correction / Points d'observation

**Évolution de l'objet** :
- Début : `self.solde = 100`, `self.historique = []`
- Après dépôt : `self.solde = 150`, `self.historique = ["Dépôt: +50"]`
- Après retrait : `self.solde = 120`, `self.historique = ["Dépôt: +50", "Retrait: -30"]`
- Retrait impossible : `self.solde` reste 120, pas d'ajout à l'historique

**Amélioration possible** :
```python
def retirer(self, montant):
    if montant <= self.solde:
        self.solde -= montant
        self.historique.append(f"Retrait: -{montant}")
        return True
    else:
        self.historique.append(f"Tentative retrait échouée: -{montant}")  # Ajout
        print("Solde insuffisant !")
        return False
```

---

## 🎓 Techniques de Débogage Apprises

### 1. Points d'arrêt basiques
- **Clic** dans la marge gauche
- **F9** pour basculer un point d'arrêt

### 2. Points d'arrêt conditionnels
- **Clic droit** → "Modifier le point d'arrêt"
- **Condition** : `variable > valeur`

### 3. Navigation dans le débogueur
- **F10** : Ligne suivante (step over)
- **F11** : Entrer dans une fonction (step into)
- **Shift+F11** : Sortir de la fonction (step out)
- **F5** : Continuer

### 4. Observations importantes
- **Variables** : Panneau de gauche
- **Pile d'appels** : Voir la séquence d'appels
- **Console de débogage** : Tester du code en cours d'exécution

---

## 💡 Conseils pour Bien Déboguer

1. **Commencez simple** : Un point d'arrêt au début
2. **Observez les données** : Vérifiez les valeurs des variables
3. **Suivez le flux** : Ligne par ligne pour comprendre
4. **Testez vos hypothèses** : Utilisez la console de débogage
5. **Points d'arrêt stratégiques** : Placez-les avant les problèmes suspectés

---

**🎉 Félicitations ! Vous maîtrisez maintenant les bases du débogage avec VS Code !**

*Le débogage est une compétence essentielle - plus vous pratiquez, plus vous devenez efficace pour identifier et résoudre les problèmes.*

## 📦 Étape 7 : Gestion des Packages avec pip

### Installation de packages
```bash
# Dans le terminal VS Code
pip install requests
pip install matplotlib
pip install pandas
```

### Créer un fichier requirements.txt
```txt
# requirements.txt
requests==2.31.0
matplotlib==3.7.2
pandas==2.0.3
```

### Installer depuis requirements.txt
```bash
pip install -r requirements.txt
```

---

## 🐍 Étape 8 : Environnements Virtuels

### Créer un environnement virtuel
```bash
# Windows
python -m venv venv

# macOS/Linux
python3 -m venv venv
```

### Activer l'environnement virtuel
```bash
# Windows
venv\Scripts\activate

# macOS/Linux
source venv/bin/activate
```

### Sélectionner l'interpréteur dans VS Code
1. **Ctrl+Shift+P** → Tapez "Python: Select Interpreter"
2. **Choisissez** l'interpréteur de votre environnement virtuel

---

## ⚙️ Étape 9 : Configuration VS Code pour Python

### Fichier settings.json
Créez `.vscode/settings.json` dans votre projet :

```json
{
    "python.defaultInterpreterPath": "./venv/bin/python",
    "python.linting.enabled": true,
    "python.linting.pylintEnabled": true,
    "python.formatting.provider": "black",
    "python.formatting.blackArgs": ["--line-length", "79"],
    "editor.formatOnSave": true,
    "editor.rulers": [79],
    "files.autoSave": "afterDelay"
}
```

---

## 🛠️ Étape 10 : Outils de Développement Avancés

### Linting (vérification du code)
```bash
pip install pylint flake8 black
```

### Formatage automatique
- **Ctrl+Shift+I** : Formater le document
- **Ou** activez le formatage automatique à la sauvegarde

### Tests unitaires
```python
# test_example.py
import unittest

class TestExample(unittest.TestCase):
    def test_addition(self):
        self.assertEqual(2 + 2, 4)
    
    def test_soustraction(self):
        self.assertEqual(5 - 3, 2)

if __name__ == '__main__':
    unittest.main()
```

**Exécuter les tests** : `Terminal` → `python -m unittest test_example.py`

---

## 📊 Exemple Projet Complet

Créons un petit projet d'analyse de données :

### Structure du projet
```
mon_projet/
├── venv/
├── data/
│   └── ventes.csv
├── src/
│   ├── __init__.py
│   ├── analyser.py
│   └── visualiser.py
├── tests/
│   └── test_analyser.py
├── requirements.txt
└── main.py
```

### Code d'exemple

```python
# src/analyser.py
import pandas as pd

def charger_donnees(fichier):
    """Charge les données depuis un fichier CSV."""
    return pd.read_csv(fichier)

def calculer_statistiques(df):
    """Calcule les statistiques de base."""
    return {
        'total_ventes': df['montant'].sum(),
        'moyenne': df['montant'].mean(),
        'max': df['montant'].max(),
        'min': df['montant'].min()
    }

# main.py
from src.analyser import charger_donnees, calculer_statistiques

def main():
    # Charger les données
    df = charger_donnees('data/ventes.csv')
    
    # Analyser
    stats = calculer_statistiques(df)
    
    # Afficher les résultats
    print("📊 Statistiques des ventes:")
    for cle, valeur in stats.items():
        print(f"{cle}: {valeur:.2f}")

if __name__ == "__main__":
    main()
```

---

## 🎯 Raccourcis Clavier Essentiels

| Raccourci | Action |
|-----------|--------|
| **Ctrl+Shift+P** | Palette de commandes |
| **Ctrl+`** | Ouvrir/fermer le terminal |
| **F5** | Démarrer le débogage |
| **Ctrl+F5** | Exécuter sans débogage |
| **Ctrl+Shift+I** | Formater le code |
| **Ctrl+Space** | Autocomplétion |
| **F12** | Aller à la définition |
| **Shift+F12** | Trouver toutes les références |
| **Ctrl+/** | Commenter/décommenter |

---

## 🚀 Conseils et Bonnes Pratiques

### 1. Organisation du code
- **Un fichier par classe** principale
- **Dossiers séparés** pour les tests, données, etc.
- **Noms explicites** pour les fichiers et fonctions

### 2. Documentation
```python
def calculer_moyenne(nombres):
    """
    Calcule la moyenne d'une liste de nombres.
    
    Args:
        nombres (list): Liste de nombres
        
    Returns:
        float: La moyenne des nombres
        
    Raises:
        ValueError: Si la liste est vide
    """
    if not nombres:
        raise ValueError("La liste ne peut pas être vide")
    return sum(nombres) / len(nombres)
```

### 3. Gestion des erreurs
```python
try:
    resultat = fonction_risquee()
except ValueError as e:
    print(f"Erreur de valeur : {e}")
except Exception as e:
    print(f"Erreur inattendue : {e}")
finally:
    print("Nettoyage terminé")
```

---

## 🔧 Dépannage Courant

### Problème : Python non reconnu
**Solution** : Vérifiez que Python est dans le PATH système

### Problème : Extension Python ne fonctionne pas
**Solution** : 
1. Redémarrez VS Code
2. Vérifiez l'interpréteur Python sélectionné
3. Réinstallez l'extension si nécessaire

### Problème : Modules non trouvés
**Solution** :
1. Vérifiez l'environnement virtuel actif
2. Installez le module : `pip install nom_module`
3. Vérifiez le PYTHONPATH

---

## 🎓 Ressources Supplémentaires

- **Documentation VS Code** : [code.visualstudio.com/docs/python](https://code.visualstudio.com/docs/python/python-tutorial)
- **Documentation Python** : [docs.python.org](https://docs.python.org/)
- **PEP 8 (Style Guide)** : [pep8.org](https://pep8.org/)
- **Real Python** : [realpython.com](https://realpython.com/)

---

**🎉 Félicitations ! Vous êtes maintenant prêt à développer en Python avec VS Code !**

*N'hésitez pas à expérimenter et à explorer les nombreuses fonctionnalités de cet excellent éditeur.*
