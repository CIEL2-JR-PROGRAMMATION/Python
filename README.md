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
