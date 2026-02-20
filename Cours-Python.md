# Présentation de Python:

Python est un langage de programmation interprété, multiparadigme et multiplateformes. Il favorise la programmation impérative structurée, fonctionnelle et orientée objet. Il est doté d'un typage dynamique fort, d'une gestion automatique de la mémoire par ramasse-miettes et d'un système de gestion d'exceptions.

[Mémento Python 3](https://scouv.lisn.upsaclay.fr/python-memento/memento-python3-fr-latest.pdf)

# Installation IDE

Tout d'abord il faut en choisir un. J'ai pris VS Code. Maintenant on lance l’installateur et on suis les instructions, cocher "Ajouter à PATH" (Windows) pour un accès facile. Si nous utilisons VS Code nous allons avoir besoins des extensions Python: on peut les retrouvés dans l'onglet dédiés au extensions en cherchant "Python" dans la barre de recherche.

# Création du Compte Github

Pour s'inscrire à Github il faut une adresse email valide, un Mot de passe (au moins 15 caractères, avec majuscules, chiffres et symboles) et un Nom d’utilisateur. Il reste plus que à vérifier son adresse email.

# Exemples de Programme

Voir onglet Code `USB SCAN.py`

# Programmation objet

LES RAISON DE LA PROGRAMMATION OBJET

La programmation orientée objet (POO) organise le code en "objets" qui regroupent des données et des actions liées. Cela permet de mieux structurer le code, de le rendre plus facile à réutiliser et à étendre.

Explication simple de programmation objet : c'est comme un model de CV auquel chacun apporte ca variante de ce même model

La programmation objet regroupe les donné et les actions

EXEMPLE RAPIDE
```
class Chien: def init(self, nom, age):
    self.nom = nom
    self.age = age

    def aboyer(self):
        print(f"{self.nom} dit: Woof!")
```

# Utilisation
```
rex = Chien("Rex", 3) 
max = Chien("Max", 5)

rex.aboyer() # Rex dit: Woof! 
max.aboyer() # Max dit: Woof! 
print(f"{rex.nom} a {rex.age} ans") # Rex a 3 ans
```