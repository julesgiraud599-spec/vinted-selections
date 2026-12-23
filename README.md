# Vinted Manager : sélections et mises à jour

Ce dépôt est lu automatiquement par l'application Vinted Manager installée sur le PC.
Il ne contient **aucune donnée personnelle** : seulement des listes de produits SHEIN publics et les versions de l'application.

- `selections/` : la sélection du jour (5 articles SHEIN, liens et prix vérifiés à la date indiquée), au format JSON.
  - `index.json` : les dates disponibles ;
  - `AAAA-MM-JJ.json` : la sélection d'un jour ;
  - `latest.json` : la dernière sélection.
- `app/version.json` : la dernière version de l'application Windows (le paquet est publié dans les *Releases* de ce dépôt,
  avec son empreinte SHA-256, vérifiée avant installation).

Les prix SHEIN changent souvent et n'incluent pas la livraison. Les prix Vinted conseillés sont tirés des prix demandés
sur des annonces similaires : ce ne sont pas des prix de vente confirmés.
