# JC CHITENGA TRANSITÁRIO, LDA — Site institutionnel

Site vitrine responsive en portugais, français et anglais. Le portugais est la langue par défaut. HTML, CSS et JavaScript sans framework ni dépendances de compilation. Les visuels de flotte proviennent du PDF fourni par le client; la galerie documentaire reprend les quatre photos du document Word transmis.

## Démarrage / Arranque / Getting started

Le projet est servi en aperçu sur le port 3000. Pour le lancer manuellement : `python3 -m http.server 3000 --bind 0.0.0.0`. Ouvrir la racine dans un navigateur. Les fichiers du site sont `index.html`, `style.css` et `app.js`; les photographies sont dans `public/images/`.

## Contenu / Conteúdo / Content

Le sélecteur de langue propose PT, FR et EN. La couverture présente les 21 provinces d’Angola ainsi que les sept pays de la région, et identifie explicitement les transports interprovinciaux. Une galerie dédiée présente les quatre photos jointes, avec textes alternatifs localisés. Le formulaire permet de choisir une province ou un pays en origine et en destination. Il prépare une demande dans l’application email ou WhatsApp du visiteur; aucune donnée n’est stockée ni envoyée sans confirmation. Les coordonnées affichées sont celles communiquées par l’entreprise.

## Contribution / Contribuição / Contributing

Les corrections de contenu, traductions et améliorations accessibles sont les bienvenues. Garder le site sans dépendances inutiles, vérifier les trois langues et respecter `prefers-reduced-motion`. Les quatre photos de la galerie sont dans `public/images/operations/`; pour en ajouter, placer les fichiers optimisés dans `public/images/` et référencer un chemin local dans le HTML. La liste des provinces est conservée dans `index.html` et réutilisée par le formulaire via `app.js`; synchroniser ces deux usages lors d’une éventuelle mise à jour administrative. Actualiser `TODO.md` et `requirements.md` si les exigences changent.

## Soutien / Suporte / Support

Pour une demande de modification ou d’assistance, transmettre le nom du fichier concerné, une description claire du résultat attendu et, si possible, une capture d’écran. Les coordonnées officielles disponibles sur le site sont `info@jcchitengatransitario.com`, `info@jcchitengatransitariolda.com` et `+244 921 935 688`. Aucune assistance ni soumission de devis n’est automatisée par cette version statique.

## Netlify

### Publier via l’interface Netlify

Décompresser `jcchitenga-netlify-ready.zip` puis charger le contenu extrait dans **Netlify → Add new site → Deploy manually**. Le fichier `index.html` doit rester à la racine du contenu publié.

### Publier en reliant le dépôt Git

Lier le dépôt à Netlify. La configuration `netlify.toml` déclare déjà la commande de build et le dossier de publication `dist`. La compilation copie les fichiers statiques et les photographies; aucune dépendance frontend n’est requise.

Le formulaire ouvre une demande préremplie dans l’application email ou WhatsApp du visiteur; le site ne stocke pas ses données et ne transmet aucun message sans confirmation. Configurez un domaine personnalisé et des métadonnées sociales absolues uniquement après avoir confirmé le domaine public.
