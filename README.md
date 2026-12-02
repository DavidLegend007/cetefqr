# Foire Internationale de Lomé : page QR code

Page unique, en paysage, qui présente :

- le **QR code** de cette page, https://davidlegend007.github.io/cetefqr/ : on le scanne pour l'ouvrir sur son téléphone ;
- deux boutons : **Ouvrir l'annuaire** (https://annuaire.cetef.tg) et **Ouvrir CETEF Map**, le plan interactif de la foire (https://plan.cetef.tg).

C'est un site statique : `index.html` et le dossier `assets/` (polices Poppins, logos, badge de la foire).
Rien à installer, aucune requête vers un autre site.

## Mettre en ligne avec GitHub Pages

Dans le dépôt : **Settings → Pages → Build and deployment → Source : Deploy from a branch**,
branche `main`, dossier `/ (root)`. L'adresse est ensuite `https://<compte>.github.io/cetefqr/`.

## Modifier

- Textes et boutons : directement dans `index.html`.
- Le QR code est l'image `assets/qr-page.png` : il mène à `https://davidlegend007.github.io/cetefqr/` (cette page). Pour le changer, remplacer l'image par un autre code (900 × 900 px) et vérifier avec un téléphone.
