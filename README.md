# nb-assistant-releases

Versions publiées de l'extension **nb-assistant**, lues par les sites pour leurs mises à jour.

- `info.json` : dernière version **stable** (sites clients).
- `info-test.json` : dernière version **test** (site de test).
- `releases/nb-assistant-<version>.zip` : archives signées (Ed25519) ; un site refuse toute archive non signée ou modifiée.
- `licenses/<empreinte du domaine>.txt` : clés de licence renouvelées, récupérées seules par les sites (une clé ne vaut que pour son domaine).

Fichiers produits par les scripts de publication du projet `nb-assistant` : ne pas les modifier à la main.
