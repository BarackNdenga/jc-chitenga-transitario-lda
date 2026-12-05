# JC CHITENGA TRANSITÁRIO, LDA — Site institutionnel

Site vitrine responsive en portugais, français et anglais. HTML, CSS et JavaScript sans framework ni dépendances de compilation. Les visuels de flotte proviennent du PDF fourni par le client.

## Démarrage / Arranque / Getting started

Le projet est servi en aperçu sur le port 3000. Pour le lancer manuellement : `python3 -m http.server 3000 --bind 0.0.0.0`. Ouvrir la racine dans un navigateur. Les fichiers du site sont `index.html`, `style.css` et `app.js`; les photographies sont dans `public/images/`.

## Contenu / Conteúdo / Content

Le sélecteur de langue propose PT, FR et EN. Les préférences sont mémorisées localement. Le formulaire de devis valide les champs et prépare un résumé à copier; il ne transmet pas de données à un serveur. Aucun numéro de téléphone ni email de contact n’était présent dans les documents reçus, donc le site ne les invente pas.

## Contribution / Contribuição / Contributing

Les corrections de contenu, traductions et améliorations accessibles sont les bienvenues. Garder le site sans dépendances inutiles, vérifier les trois langues et respecter `prefers-reduced-motion`. Pour ajouter des photos, placer les fichiers optimisés dans `public/images/` puis référencer un chemin local dans le HTML. Actualiser `TODO.md` si les exigences changent.

## Soutien / Suporte / Support

Pour une demande de modification ou d’assistance, transmettre le nom du fichier concerné, une description claire du résultat attendu et, si possible, une capture d’écran. Les informations de contact de l’entreprise pourront être ajoutées dès qu’un email/téléphone officiel sera communiqué. Aucune assistance ou soumission de devis n’est automatisée par cette version statique.

## Netlify

### Publicar pela interface Netlify
Descompacte `jcchitenga-netlify-ready.zip` e carregue a pasta extraída em **Netlify → Add new site → Deploy manually** (ou carregue o conteúdo dela na área de deploy manual). O `index.html` deve ficar na raiz do material publicado.

### Publicar ligando o repositório Git
Ligue o repositório à Netlify. A configuração `netlify.toml` já declara o comando de build e a pasta de publicação `dist`. A compilação copia os ficheiros estáticos e as fotografias; não requer dependências de frontend.

O formulário abre uma mensagem pré-preenchida na aplicação de email ou WhatsApp do visitante; o site não guarda os dados nem envia automaticamente sem confirmação. Configure o domínio próprio e os metadados sociais absolutos só depois de confirmar o domínio público.
