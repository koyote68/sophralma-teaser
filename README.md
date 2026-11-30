# sophralma-teaser
page teaser pour l'activité Sophralma

Page statique (HTML/CSS seuls, sans dépendance hormis les polices Google Fonts) qui présente Sophralma, « une sophrologie qui vous ressemble », l'activité de Magali Mouren à Carnoux-en-Provence et en visio.

## Contenu

- `index.html` : la page (s'adapte à l'ordinateur, la tablette et le téléphone), avec 3 modes d'affichage au choix de la visiteuse grâce aux pastilles en haut à droite : clair (par défaut), sombre sauge et sombre bleu. La page s'ouvre en sombre sauge si l'appareil est réglé en mode sombre, et retient le choix de la visiteuse.
- `assets/` :
  - `logo-sophralma-horizontal.svg` : logo or & sauge, signature « Une sophrologie qui vous ressemble »
  - `logo-sophralma-symbole.svg` : symbole lotus du séparateur de pied de page
  - `signature-m.svg` : signature manuscrite « M » affichée sur la page (version sauge & or sans étoile)
  - `logo-sophralma-horizontal-sombre-sauge.svg`, `logo-sophralma-horizontal-sombre-bleu.svg`, `signature-m-sombre-sauge.svg`, `signature-m-sombre-bleu.svg` : versions pour les modes sombres (nom et M éclaircis)
  - `signatures/` : les 4 versions finales de la signature « M », en SVG et PNG transparent : `signature-m-sans-etoile` (sauge & or, usage courant), `signature-m-sans-etoile-noir` (bas des dessins du livre de coloriage), `signature-m-avec-etoile` et `signature-m-avec-etoile-noir` (grands formats)
  - `photo-magali.jpg` : photo de la section « Qui suis-je »
  - `icone-individuel.svg`, `icone-collectif.svg`, `icone-huiles-essentielles.svg` (Aroma Touch), `icone-equipes.svg` : icônes des 4 cartes
  - `icone-mail.svg`, `icone-telephone.svg` : icônes de contact
  - `instagram.svg` : glyphe officiel Instagram (blanc) sur rond sauge clair, conforme aux règles de marque de Meta
- `favicon.svg`, `favicon.ico`, `apple-touch-icon.png` : favicon lotus

La page suit la charte graphique Sophralma.

## Avant la mise en ligne

- Rédiger la page des **mentions légales** (obligatoire), en attente des informations de la couveuse CoSens.
- Vérifier que la boîte **respire@sophralma.fr** reçoit bien les messages.

## Publication (pas encore activée)

1. Activer GitHub Pages : *Settings › Pages › Deploy from a branch*, branche `main`, dossier `/ (root)`.
2. Une fois le nom de domaine en place, l'ajouter dans *Settings › Pages › Custom domain* et configurer les DNS chez le fournisseur du domaine (enregistrements A vers les adresses IP de GitHub Pages pour le domaine principal, CNAME pour `www`).
3. Cocher *Enforce HTTPS* dès que le certificat est prêt.
