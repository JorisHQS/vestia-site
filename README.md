# Vestia — Site beta testeurs

Site vitrine statique pour les beta testeurs de l'application **Vestia** (styliste IA personnel).

- Présentation de l'application et de ses fonctionnalités
- Notes de version (releases)
- Lien vers le formulaire de remontée de bugs / suggestions

## Hébergement

Hébergé via **GitHub Pages** → https://jorishqs.github.io/vestia-site/

Site mono-fichier : `index.html` (HTML + Tailwind CDN, aucun build).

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

Dans `index.html`, section `<!-- RELEASE TEMPLATE -->`, copiez un bloc `<li>`
et modifiez le numéro de version, la date et le contenu.
