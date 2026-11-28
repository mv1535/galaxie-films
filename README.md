# Galaxie des films et des séries 1990–2026

Deux cartes 3D où chaque étoile est un film (index.html) ou une série (series.html) sortis entre 1990 et 2026.

- **Direction** : les genres TMDB. Un film à plusieurs genres se place entre leurs rayons.
- **Distance au centre** : l’année, de 1990 au cœur à 2026 au bout du rayon.
- **Éclat** : la notoriété (nombre de votes TMDB).
- **Placement par ressemblance** (au choix) : les films qui partagent des mots-clés se regroupent.

Pages en ligne :
- Films : https://mv1535.github.io/galaxie-films/
- Séries : https://mv1535.github.io/galaxie-films/series.html

## Utilisation

Ouvrez la page et collez votre clé API TMDB (gratuite, dans les paramètres de votre compte TMDB). La clé reste dans votre navigateur et n’est envoyée qu’à TMDB.

Si un fichier `films.json` (ou `series.json`) se trouve à côté de la page, elle l’affiche sans clé. Pour le créer : chargez les titres avec votre clé, réglez la notoriété minimale, puis cliquez sur « Exporter ». Seuls les titres au-dessus du seuil sont exportés.

## Crédits

Données et affiches : [TMDB](https://www.themoviedb.org/). Ce produit utilise l’API TMDB mais n’est ni approuvé ni certifié par TMDB.
