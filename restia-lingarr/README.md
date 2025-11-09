# restia-lingarr

Ce dépôt est un **Umbrel Community App Store**. Ajoute l'URL du repo dans *Umbrel → App Store → Community App Stores → Add repository*.

## Contenu
- `umbrel-app-store.yml` — métadonnées du store (`id: restia`).
- `restia-lingarr/umbrel-app.yml` — manifeste de l'app (ID = nom du dossier).
- `restia-lingarr/docker-compose.yml` — services Docker (`app_proxy` + `server`).
- `restia-lingarr/assets/icon.png` — icône.

## Rappels Umbrel
- L'**ID de l'app** doit **commencer** par l'ID du store (`restia-...`).
- `app_proxy.environment.APP_HOST` doit être `restia-lingarr_server_1` et `APP_PORT` le port interne (9876).
- Pas besoin d'exposer `ports:` côté hôte, Umbrel route tout seul.

## Post-installation (Lingarr)
Dans l'UI Lingarr: *Settings → Translation Service → OpenAI/Custom*
- Base URL: `https://api.mammouth.ai/v1`
- API Key: (ta clé)
- Modèle: `grok-4-fast` (ou `gpt-4.1`).
