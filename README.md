# Foire Internationale de Lomé : page QR code

Page unique, en paysage, qui présente :

- le **QR code** de l'annuaire officiel de la foire, https://annuaire.cetef.tg ;
- deux boutons : **Ouvrir l'annuaire** (https://annuaire.cetef.tg) et **Ouvrir CETEF Map**, le plan interactif de la foire (https://plan.cetef.tg).

C'est un site statique : `index.html` et le dossier `assets/` (polices Poppins, logos, badge de la foire).
Rien à installer, aucune requête vers un autre site.

## Mettre en ligne avec GitHub Pages

Dans le dépôt : **Settings → Pages → Build and deployment → Source : Deploy from a branch**,
branche `main`, dossier `/ (root)`. L'adresse est ensuite `https://<compte>.github.io/cetefqr/`.

## Modifier

- Textes et boutons : directement dans `index.html`.
- Le QR code est un dessin vectoriel (SVG) écrit dans `index.html`. Pour changer l'adresse qu'il contient :

  ```bash
  pip install segno
  python -c "import segno; print(segno.make('https://annuaire.cetef.tg/', error='m').svg_inline(border=0, scale=1, dark='#1b1f23', light=None, omitsize=True))"
  ```

  puis remplacer l'ancien `<svg ...>` du bloc `.qr-card` par le résultat, et vérifier le code avec un téléphone.
