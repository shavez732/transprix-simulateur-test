# TransPrix — Simulateur test

Prototype séparé, sans modification des fichiers de production.

## Ce que cette version réutilise

- Les bases `douala.js` et `yaounde.js` du dépôt TransPrix.
- Le parseur de lieux et les catégories de `app/js/data.js`.
- Le moteur `app/js/engine.js` : tarifs officiels, calculs OSRM et Valhalla, alternatives et sélection de la distance la plus courte renvoyée par chaque moteur.
- Le résolveur de liens existant : `https://mapu.retiolus.net/unshortener?link=...`.
- L'ouverture Google Maps avec les coordonnées du départ et de l'arrivée.

Les modules sont chargés depuis le dépôt public `shavez732/transprix-douala` via jsDelivr. Le simulateur n'embarque donc pas une copie divergente des règles tarifaires : il utilise les fichiers actuels de TransPrix.

## Lancement

1. Décompresser ce ZIP.
2. Ouvrir `index.html` via un petit serveur HTTP (pas en `file://`), par exemple :
   `python -m http.server 8000`
3. Ouvrir `http://localhost:8000/transprix-simulateur-test/` si le dossier est placé à la racine du serveur, ou l'URL correspondante selon son emplacement.

Une connexion Internet est nécessaire pour les modules TransPrix, les limites OSM/Overpass, les services de calcul d'itinéraire et le résolveur de liens.

## Recherche géographique

Les suggestions sont construites à partir des lieux de la base TransPrix et filtrées par point-dans-polygone. Les polygones sont chargés à la demande depuis les relations administratives OpenStreetMap correspondantes, via Overpass. En cas d'indisponibilité des limites, les suggestions restent bloquées (pas de repli silencieux sur un cercle ou une boîte englobante).

**Important :** les limites OpenStreetMap sont des données contributives. Elles doivent être comparées et validées avec les polygones administratifs de référence avant de considérer la restriction comme juridiquement officielle ou exhaustive.

## Limites connues à cette version

- Le résolveur de liens identifie le lieu puis le rattache à un lieu de la base TransPrix (nom identique ou proximité maximale de 250 m). Un lien résolu vers un lieu absent de la base est refusé plutôt que de calculer avec une coordonnée approximative.
- Les appels Overpass, OSRM, Valhalla et le résolveur dépendent de services tiers en ligne.
- Cette interface reproduit l'expérience visuelle d'un écran d'itinéraire, mais n'intègre pas la page privée de Google Maps. Le bouton final ouvre Google Maps avec le trajet prérempli.
- Ce prototype utilise les moteurs et les barèmes de TransPrix tels qu'ils existent dans le dépôt au moment du chargement.
