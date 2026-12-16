# Carte des artisans adhérents BTP 83

Carte interactive des entreprises adhérentes de la Fédération du Bâtiment et des Travaux Publics du Var.

Sur la page, on indique sa commune (« J'habite »), le métier recherché (« je cherche ») et un rayon de 5 à 30 km. Les adhérents correspondants s'affichent sur la carte du Var avec leurs coordonnées.

- `index.html` : la page (Leaflet, aucune étape de compilation)
- `data/entreprises.json` : les 666 adhérents de l'annuaire (données au 15/09/2026)
- `data/communes.json`, `data/var.json` : contours des communes et du département (source : france-geojson)
- `logo.png` : logo de la Fédération

Chaque entreprise est placée au centre de sa commune.

Pour mettre le site en ligne avec GitHub Pages : Settings → Pages → Source « Deploy from a branch », branche `main`, dossier `/ (root)`.
