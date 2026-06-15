# Kick Out The Bad Things 👾

Un jeu de type **Space Invaders** développé en HTML, CSS et JavaScript (vanilla, sans framework).

> *« Get on the ship and help me to kick out the bad things. »*

Embarquez à bord du vaisseau et débarrassez-vous des « mauvaises choses » pour gagner !

## 🚀 Démo en ligne

Le jeu est jouable ici : **[https://kickouthebadthings.com/](https://kickouthebadthings.com/)**

## 🎮 Comment jouer

L'objectif est de détruire tous les virus à l'écran à l'aide du laser de votre vaisseau.

### Sur ordinateur

| Touche | Action |
| --- | --- |
| ⬅️ Flèche gauche | Déplacer le vaisseau vers la gauche |
| ➡️ Flèche droite | Déplacer le vaisseau vers la droite |
| Barre d'espace | Tirer |

### Sur mobile / tablette

Des commandes tactiles s'affichent automatiquement : les flèches gauche/droite pour se déplacer et le bouton de tir pour envoyer le laser.

Détruisez tous les virus pour **gagner**. Si un virus atteint votre vaisseau, c'est **perdu** !

## 🛠️ Technologies

- **HTML5** pour la structure
- **CSS3** pour le style et les animations (police personnalisée *Mister Pixel*)
- **JavaScript** (vanilla) pour la logique du jeu
- Design responsive (ordinateur et mobile)

## 📦 Lancer le projet en local

Aucune dépendance ni installation n'est nécessaire. Il suffit d'ouvrir le fichier `index.html` dans votre navigateur préféré :

```bash
# Cloner le dépôt
git clone https://github.com/ligolabs/space-invaders-html-js.git
cd space-invaders-html-js

# Puis ouvrir index.html dans le navigateur
```

> 💡 Astuce : pour un comportement identique à la production, vous pouvez aussi servir les fichiers via un petit serveur local, par exemple :
>
> ```bash
> python3 -m http.server 8000
> ```
>
> puis ouvrir [http://localhost:8000](http://localhost:8000).

## 📁 Structure du projet

```
.
├── index.html          # Page principale (accueil, jeu, écrans gagné/perdu)
├── assets/             # Images (vaisseau, virus, laser, logo)
├── css/
│   ├── stylesheet.css      # Feuille de style
│   ├── stylesheet.min.css  # Version minifiée
│   └── fonts/              # Police Mister Pixel
└── js/
    ├── sprite.js       # Gestion des sprites
    ├── game.js         # Logique du jeu
    └── *.min.js        # Versions minifiées
```

## 🎵 Bonus

Une fois la partie gagnée, vous pourrez écouter la chanson **« Bad Things »** de BCX : [écouter sur YouTube](https://youtu.be/zo4zFeqNdXw).

## 👥 Crédits

- **Designer / Client :** Clément Boucaux (BCX)
- **Développement :** Steven Dieu

Enjoy ! 🎉
