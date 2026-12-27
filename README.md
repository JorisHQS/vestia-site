# Vestia — Site beta testeurs

Site vitrine statique pour les beta testeurs de l'application **Vestia** (styliste IA personnel).

- Présentation de l'application et de ses fonctionnalités
- Notes de version (releases)
- Lien vers le formulaire de remontée de bugs / suggestions

## Hébergement

Hébergé via **GitHub Pages** → https://jorishqs.github.io/vestia-site/

Site mono-fichier : `index.html` (HTML + CSS dans la page, aucun build). Couleurs et polices reprises de l'app.

## Voir le site en local

Aucune installation nécessaire, il suffit de servir le dossier :

```bash
python3 -m http.server 8000
```

Puis ouvrez http://localhost:8000 dans votre navigateur.

Vous pouvez aussi simplement ouvrir `index.html` directement dans un navigateur
(double-clic ou `open index.html`), mais un serveur local évite d'éventuels
soucis liés au chargement de fichiers en `file://`.

## Mettre à jour les releases

Dans `index.html`, sous le commentaire `NOUVELLE VERSION`, copiez le premier bloc
`<details class="release" open>`, modifiez titre, numéro, date et puces, retirez `open`
de l'ancien premier bloc et supprimez le plus ancien (5 versions au total).

## Traduction

Le français est dans la page, l'anglais dans l'attribut `data-en` du même élément.
