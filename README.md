# content-bridge-releases

Versions publiées de l'extension **content-bridge**, lues par les sites pour leurs mises à jour.

- `info.json` : dernière version **stable** (sites clients).
- `info-test.json` : dernière version **test** (site de test).
- `releases/content-bridge-<version>.zip` : archives signées (Ed25519) ; un site refuse toute archive non signée ou modifiée.
- `licenses/<empreinte du domaine>.txt` : clés de licence renouvelées, récupérées seules par les sites (une clé ne vaut que pour son domaine).

Fichiers produits par les scripts de publication de l'extension : ne pas les modifier à la main.
