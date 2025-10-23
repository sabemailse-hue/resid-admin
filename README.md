
# resid-admin (Decap CMS)

Ce dépôt héberge l'admin GCC ReSID (Decap CMS) et les fichiers JSON consommés par le chatbot.

## Dossiers
- `admin/` : UI CMS (index.html + config.yml)
- `data/`  : JSON exposés publiquement
- `_headers` : en-têtes Netlify pour CORS et pas de cache sur /data/*

## Déploiement
1. Poussez ce dossier sur GitHub.
2. Créez un site Netlify "New site from Git" ciblant ce dépôt.
3. (Simple) Activez **Netlify Identity** puis **Git Gateway** pour autoriser l'assistante à se connecter sans GitHub.
4. Ouvrez `/admin/` et éditez les fichiers.

## Sécurité
- Pensez à protéger l'accès à `/admin/` via Identity (invite only).
- Les JSON sous `/data` sont publics (lecture seule) pour le chatbot.
