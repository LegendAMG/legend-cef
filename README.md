# legend-cef

Moteur de LegendBrowser : CEF officiel, compilé depuis les sources avec les décodeurs H.264, AAC et HEVC que les versions officielles n'incluent pas. Aucun correctif n'est ajouté.

## Compiler

1. Mettre la version voulue dans `CEF_VERSION` (noms de https://cef-builds.spotifycdn.com/index.html).
2. Actions > Build CEF > Run workflow, plateforme `windows64`.

La compilation dure environ une journée sur les serveurs de GitHub, puis publie l'archive et son empreinte SHA-256 dans les Releases.

## Origine et licences

Scripts repris de [KodeinKoders/BoCEFwPC](https://github.com/KodeinKoders/BoCEFwPC) (MIT, voir `LICENSE`), dans la variante [187DK/cortex-cef-codecs](https://github.com/187DK/cortex-cef-codecs).

H.264, AAC et HEVC sont couverts par des brevets dans de nombreux pays : toute personne qui distribue ces binaires est responsable des licences correspondantes.
