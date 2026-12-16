# Guideme web

Web build of the Guideme ski touring app (Valle d'Aosta), served with GitHub
Pages at https://marci6.github.io/guideme-web/. On iPhone open it in Safari
and choose Share → Add to Home Screen.

This repository holds only the compiled site. It is rebuilt from the app
source with:

```sh
flutter build web --release --no-web-resources-cdn \
  --base-href /guideme-web/ --dart-define-from-file=config/mapbox.json
```

Data: avalanche bulletin Regione Autonoma Valle d'Aosta / AINEVA (CC BY 4.0),
EAWS micro-regions (CC0), Copernicus DEM GLO-30, slope tiles from the Valle
d'Aosta 2 m DTM (CC BY 4.0), maps © Mapbox © OpenStreetMap contributors.
Planning aid only: it does not say whether a slope is safe.
