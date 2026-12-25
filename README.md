# Portfolio — Moussa Ndao

Portfolio personnel de **Moussa Ndao**, développeur Mobile Flutter & Full Stack.

Disponible sur : [moussandao.dev](https://moussandao.dev)

## Stack

- HTML5 / CSS3 (design system custom)
- JavaScript vanilla (animations, reveal au scroll, thème clair/sombre)
- Aucun framework — 100% statique, ultra-rapide

## Langues

Le site est disponible en **français** et en **anglais**.

- La langue est choisie automatiquement d'après les langues du navigateur (première préférence parmi `fr` / `en` ; anglais si aucune des deux).
- Le bouton `EN` / `FR` de la barre de navigation permet de changer ; le choix est mémorisé.
- On peut forcer une langue par l'URL : `?lang=fr` ou `?lang=en`.

Le HTML est rédigé en français. Les traductions sont dans l'objet `EN` du script en bas de `index.html` : la clé est le texte français tel qu'il apparaît dans la page. **Quand on modifie un texte français, il faut mettre à jour la clé correspondante**, sinon ce texte restera en français dans la version anglaise.

## Structure

```
portfolio/
├── index.html              # Page unique du portfolio
├── photo-moussa.jpg        # Photo de profil
├── CV_Moussa_Ndao.pdf      # CV téléchargeable
├── CNAME                   # Domaine personnalisé (moussandao.dev)
└── .nojekyll               # Sert le site en statique (pas de build Jekyll)
```

## Déploiement

Hébergé sur **GitHub Pages** avec domaine personnalisé.

1. Push sur la branche `main`
2. Settings → Pages → Source : `Deploy from a branch` → branche `main`, dossier `/ (root)`
3. Le fichier `CNAME` applique automatiquement le domaine personnalisé

## Contact

- Email : moussandaodevpro@gmail.com
- LinkedIn : [Moussa Ndao](https://www.linkedin.com/in/moussa-ndao-61b1222b7)
- GitHub : [MoussaNdaodev](https://github.com/MoussaNdaodev)
