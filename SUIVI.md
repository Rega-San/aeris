# Suivi AERIS

## Réparation et revalidation — 15 décembre 2026

### Cause et correction

L’ancien serveur Next.js renvoyait réellement HTTP 500 dans `src/app/globals.css` : `Cannot find module .../frontend/node_modules/@tailwindcss/turbopack/dist/index.js`. Le fichier existait pourtant et un processus Node neuf le résolvait. L’intervention précédente avait exécuté `npm ci` sans arrêter le serveur. Son redémarrage seul a rétabli HTTP 200, avant tout nettoyage : l’erreur de résolution persistait dans l’ancien processus après le remplacement des dépendances, et ne provenait pas du CSS.

Les serveurs AERIS ont ensuite été arrêtés et l’absence d’écoute sur 3000/4000 vérifiée. Les anciens caches `.next`, `frontend/.next` et `frontend/frontend/.next` ont été mis à l’écart dans `.local/recovery-20261215/`, sans effacement de sources ou de données. `npm --prefix frontend ci` et `npm --prefix backend ci` ont réussi, sans modifier les lockfiles, avec zéro vulnérabilité signalée. Aucun changement de version, de design, de fonctionnalité ou d’architecture pendant cette réparation. Environnement : Node 25.8.1, npm 11.11.0, Next.js 16.4.6, Tailwind et son chargeur Turbopack 4.3.3 ; les Dockerfiles et la CI utilisent Node 22.

### Audit des changements

Les « 46 changements » évoqués ne sont plus en attente : le commit précédent `65fca2c` contient exactement 47 chemins, soit 42 fichiers d’un ancien artefact retirés du suivi Git (toujours présents localement), le workflow, `.gitignore`, le lockfile frontend et les deux documents. Le workflow vérifie les fichiers non vides et conserve l’artefact 90 jours ; l’exclusion de l’ancien téléchargement est utile. Le lockfile ne change que `cross-spawn` et `minimatch`, corrections transitives de sécurité déjà publiées ; les versions Next.js/Tailwind ne changent pas. Ces modifications sont conservées. Les manifestes, sources et ressources frontend, sources backend et Compose sont inchangés depuis `d58b42a`. Au début de cette reprise, seuls README et SUIVI étaient modifiés ; leurs ajouts ont été conservés.

### Résultats réellement observés

| Vérification | Résultat de cette reprise |
| --- | --- |
| `npm run build` | Backend TypeScript et export statique Next.js réussis |
| `npm run typecheck` et `npm run lint` | Réussis |
| `npm test` | 15/15 réussis, aucun test désactivé |
| `npm run test:e2e` sur 3000 | 8/8 réussis avec les simulations réseau des tests existants |
| `npm run test:stack` et `npm run test:api` | Santé API/DB, écriture/lecture réelles ; cinq villes HTTP 200, ville inconnue 404, entrées invalides 400 |
| `npm run test:live` sur 3000 | 2/2 réussis : recherches réelles, prévisions, carte, navigation mobile et absence d’erreur JavaScript bloquante sur le parcours desktop |
| Vérification visuelle | Captures desktop/mobile inspectées : styles, météo, cinq prévisions et carte affichés ; sources visuelles inchangées. Pas de référence historique pixel à pixel disponible |
| `docker compose config --quiet` | Réussi |
| `docker compose up --build -d --wait` | Deux images reconstruites ; frontend, backend et DB healthy |
| `AERIS_URL=http://localhost:8080 npm run test:api` | Cinq villes et erreurs attendues validées via Nginx |
| `AERIS_URL=http://localhost:8080 npm run test:e2e` puis `npm run test:live` avec la même variable | 8/8 puis 2/2 réussis sur les nouvelles images |
| Persistance | `test:stack`, `docker compose restart`, `docker compose up -d --wait`, puis `check-persistence.mjs` sur 8080 : ligne 17 Marseille, date `2026-12-15T12:19:06.056Z`, identique après redémarrage |
| Nginx et image finale | `nginx -t` réussi ; HTML présent ; Node et `/app/node_modules` absents |
| Audit Git | Aucun artefact généré interdit suivi ; exclusions actives ; 133 blobs historiques contrôlés par motifs, sans signature sensible détectée ; aucune garantie exhaustive sur les secrets |

Incidents intermédiaires : les premiers tests réels ont échoué avec HTTP 504. Une requête directe vers le géocodage Open-Meteo expirait aussi après 30 secondes ; DNS public et local concordaient. Le fournisseur est ensuite redevenu accessible, et les mêmes tests non modifiés ont réussi en natif et sous Docker. Les installations Docker ont également pris environ cinq minutes. Aucun délai applicatif ni test n’a été modifié pour masquer ces incidents.

Le frontend reste démarré sur http://localhost:3000, le backend sur http://localhost:4000 et la stack Docker sur http://localhost:8080. Le volume PostgreSQL et la base native sont préservés. Les tests ajoutent des recherches dans l’historique.

### CI et publication de la reprise

Le workflow existant est conservé : push de branches hors tags, un job `ubuntu-latest`, `contents: read`, Node 22, `npm ci` et `npm run build` dans `frontend`, contrôles de l’export puis artefact `aeris-frontend-build` durant 90 jours. Aucun déploiement ou build Docker dans la CI. Dépôt public confirmé : [Rega-San/aeris](https://github.com/Rega-San/aeris), branche `main`, GitHub CLI authentifié.

Commit de validation `64f341e9e762e3c07432a27f52f97168fb49406d` publié après les tests locaux. [Exécution 49538964763](https://github.com/Rega-San/aeris/actions/runs/49538964763) réussie, chaque étape contrôlée avec `gh run view --json conclusion,headSha,url,jobs`. Artefact `aeris-frontend-build`, ID `16880140802`, 403 141 octets compressés, téléchargé avec `gh run download 49538964763 --repo Rega-San/aeris --name aeris-frontend-build --dir .local/ci-artifacts/49538964763`. Les 42 fichiers sont non vides ; HTML d’accueil et 404, JS, CSS et ressources référencées dans les HTML sont présents. L’API annonce une expiration le 15 mars 2027 à 12:22:37 UTC, soit 90 jours. Le téléchargement authentifié confirme l’accès à l’artefact. Seuls README et SUIVI sont modifiés par cette reprise ; aucun fichier source ajouté ou supprimé.

## Vérification CI — 15 décembre 2026

- Dépôt confirmé : [Rega-San/aeris](https://github.com/Rega-San/aeris), public, branche `main`, GitHub Actions activé ; authentification GitHub CLI opérationnelle. État initial propre.
- Workflow existant conservé : un job Ubuntu, Node 22, push sur toutes les branches hors tags, permissions `contents: read`, `npm ci` puis `npm run build` dans `frontend/`. Ajout du rejet de tout fichier vide dans l’export ; rétention portée à 90 jours. Aucun déploiement ni build/publication Docker ajouté.
- [frontend/package-lock.json](frontend/package-lock.json) : corrections transitives ciblées `cross-spawn` 7.0.6 → 7.1.2 et `minimatch` 11.0.9 → 11.0.13. Les manifestes, Next.js et React restent identiques. Deux alertes npm initiales (critique et faible), puis zéro vulnérabilité après correction et réinstallation.
- Ancien téléchargement `verification-artefact/` retiré du suivi Git avec `git rm -r --cached -- verification-artefact`, sans suppression locale ; exclusion ajoutée au [.gitignore](.gitignore). Aucun historique réécrit.
- Vérifications locales réelles sous Node 25.8.1/npm 11.11.0 : `npm --prefix frontend ci`, `npm --prefix backend ci`, `npm --prefix frontend run build`, `npm run lint`, `npm run typecheck` réussis ; `npm test` : 15/15. Lockfiles acceptés par `npm ci` ; backend : zéro vulnérabilité.
- Export vérifié : 42 fichiers non vides, `index.html`, `404.html`, JavaScript et CSS dans `_next/static/`. Le contrôle utilisé est celui du workflow.
- `npm run test:e2e` initial bloqué par un serveur Next.js existant (port 3000, réponse HTTP 500). Sans interrompre ce processus, lancement de `PREVIEW_PORT=3101 node scripts/preview.mjs`, puis `AERIS_URL=http://127.0.0.1:3101 npm run test:e2e` : 8/8 réussis sur le build statique, avec réponses réseau simulées par les tests existants. Les tests live et Docker/PostgreSQL n’ont pas été relancés pendant cette intervention.
- `node scripts/audit-public.mjs` : 128 blobs historiques contrôlés, aucune signature sensible détectée ; fichiers d’environnement, dépendances et builds ignorés. Ce contrôle par motifs ne garantit pas la détection de tout secret. `git diff --check` et diagnostics éditeur sans erreur.
- Publication : commit `65fca2cef929eb8b4d9d4a5855045cf750325f0f` poussé sur `origin/main`. [Exécution 49535800381](https://github.com/Rega-San/aeris/actions/runs/49535800381) : succès de toutes les étapes sous Node 22, contrôlé avec `gh run watch 49535800381 --repo Rega-San/aeris --exit-status` et `gh run view`.
- Artefact `aeris-frontend-build`, ID `16875429371`, 403 139 octets compressés, non expiré ; expiration réelle annoncée par l’API : **2027-03-15T12:04:42Z** (90 jours). `gh run download 49535800381 --repo Rega-San/aeris --name aeris-frontend-build --dir .local/ci-artifacts/49535800381` exécuté ; 42 fichiers non vides vérifiés, dont `index.html`, `404.html`, JS/CSS et ressources `_next/static/`. Procédure complète dans le [README](README.md#retrouver-le-résultat-et-télécharger-lartefact).
- Dépôt public accessible sans authentification par HTTP ; exécution et artefact accessibles avec GitHub CLI authentifié. Aucun changement de design, de fonctionnalité, de backend, PostgreSQL, Docker, Compose ou Nginx. Les résultats du 27 novembre ci-dessous sont historiques.

## Exercice CI — 27 novembre 2026

- Analyse : frontend dans `frontend/`, Next.js 16.4.6, React 19.3.0, npm et lockfile dédié ; `next build` produit `frontend/out/` grâce à `output: "export"`. Aucun workflow préexistant. Dépôt `https://github.com/Rega-San/aeris.git`, branche `main`, état initial propre.
- Ajout de [.github/workflows/ci.yml](.github/workflows/ci.yml) : push toutes branches, Ubuntu, Node 22, installation reproductible, build, contrôle HTML/JS/CSS et artefact `aeris-frontend-build` conservé 14 jours.
- Ajout de la section pédagogique CI au [README](README.md). Aucun changement aux sources, dépendances, Dockerfiles, Compose ou base de données.
- Vérifications locales : YAML analysé avec Ruby/Psych, déclencheur et chemin d’artefact contrôlés ; aucun diagnostic éditeur ; build Next.js réussi avec Node 25.8.1 local (la CI utilisera Node 22) ; `docker compose config --quiet` réussi. Pas de nouveau test fonctionnel Docker complet pour cette modification documentaire et CI.
- Publication : commit `9c710e36f248de6e2a35f0c4112c9c7a613ae688` poussé sur `origin/main`. [Exécution 45980429614](https://github.com/Rega-San/aeris/actions/runs/45980429614) consultée via GitHub CLI : succès, toutes les étapes réussies, y compris `npm ci`, build sous Node 22, vérification et publication.
- Artefact distant `aeris-frontend-build` : ID `15188742652`, 403 137 octets, non expiré au contrôle, expiration annoncée le 11 décembre 2026 à 10:15 UTC. Téléchargement réellement effectué via `gh run download` dans `.local/ci-artifacts/45980429614/` (ignoré par Git) ; `index.html`, `404.html` et `_next/static/` présents. Les trois étapes du professeur sont validées.
- Le contrôle local des fichiers HTML/JS/CSS et `git diff --check` ont réussi. Les fichiers Docker/Compose sont identiques à leur version avant intervention. Les validations historiques ci-dessous concernent le TP Docker du 25 novembre, pas cette nouvelle CI.

## Historique — 25 novembre 2026

## 1. État actuel

| Élément | Statut | Explication |
| --- | --- | --- |
| Frontend | Validé | Export Next.js servi par Nginx ; 8 tests UI et 2 parcours réels Chrome réussis. |
| Backend | Validé | 15 tests réussis, types vérifiés, API réelle accessible via Nginx. |
| PostgreSQL | Validé | SELECT 1, insertion et lecture réelles ; même ligne après redémarrage Compose. |
| Docker multi-stage | Validé | Build Node → Nginx réussi ; HTML présent, Node et node_modules absents de l’image finale. |
| Docker Compose | Validé | Trois services sains après build, démarrage et redémarrage. |
| Communication entre services | Validé | Navigateur → Nginx → Express → PostgreSQL et Open-Meteo vérifiés. |
| Documentation | Validé | README pédagogique, suivi, audit et matrice mis à jour. |
| GitHub | Validé | [Rega-San/aeris](https://github.com/Rega-San/aeris), public, branche main publiée ; Compose téléchargé sans authentification. |

L’application reste démarrée sur http://localhost:8080. Le conteneur temporaire du TP1 a été arrêté. Docker Desktop doit rester actif pour utiliser Compose.

## 2. Travail déjà réalisé avant cette intervention

L’architecture `frontend/`, `backend/`, `database/` était déjà présente, mais non commitée. Recherche de villes, météo actuelle, cinq jours de prévisions, carte Leaflet, navigation responsive et historique partagé étaient implémentés. Les Dockerfiles multi-stage, le proxy Nginx, les healthchecks, le volume PostgreSQL et les scripts de vérification existaient. Les preuves du 23 novembre concernent surtout l’exécution native ; elles sont conservées comme historique, sans être présentées comme des tests Docker.

L’audit initial a distingué :

- Présent et désormais vérifié : sources, compilation statique, API, SQL paramétré et interface.
- Présent mais à vérifier au départ : images, réseau Compose, Nginx, volume et comportement en panne.
- Incomplet : suivi de reprise, définitions pédagogiques Docker, dépannage et publication.
- À corriger : lint des caches imbriqués ; documentation annonçant Docker non testé et publication non autorisée ; liens vers deux preuves inexistantes.
- À développer : aucune fonctionnalité métier supplémentaire nécessaire aux TP.

## 3. Modifications effectuées pendant cette intervention

| Fichier | Action et raison |
| --- | --- |
| [frontend/eslint.config.mjs](frontend/eslint.config.mjs) | Exclusions récursives des builds : un ancien cache imbriqué provoquait 29 erreurs sans concerner les sources. |
| [scripts/audit-public.mjs](scripts/audit-public.mjs) | Ajout du contrôle des blobs de l’historique HEAD et des signatures AWS ; les versions supprimées sont aussi publiées par Git. |
| [README.md](README.md) | Démarrage rapide, définitions image/conteneur/multi-stage, rôles des configurations, dépannage, résultats Docker actuels et nom de dépôt `aeris`. |
| [SUIVI.md](SUIVI.md) | Créé pour retrouver les décisions, tests et étapes de reprise. |
| [docs/VALIDATION.md](docs/VALIDATION.md) | Matrice finale avec les trois statuts demandés et des preuves concrètes. |
| [docs/AUDIT.md](docs/AUDIT.md) | Ajout d’un bilan daté pour distinguer l’ancienne migration de cette finalisation. |
| [docs/proofs/README.md](docs/proofs/README.md) | Retrait des liens vers les preuves 11 et 12 absentes ; lien vers les résultats actuels. |
| [docs/proofs/13-docker-final.txt](docs/proofs/13-docker-final.txt) | Créé : transcription synthétique des résultats effectivement obtenus. |
| Preuves textuelles historiques | Espaces de fin de ligne et retours chariot nettoyés pour réussir `git diff --cached --check`, sans changer les résultats. |

Aucun fichier source renommé ou supprimé pendant cette intervention. La migration des sources de la racine vers le frontend était déjà dans le dossier de travail ; elle est incluse dans le commit final. Les cinq SVG de démonstration de Next.js sont inutilisés mais inoffensifs ; ils sont conservés. Les caches locaux et la base native restent ignorés, sans suppression de données. Aucune technologie ajoutée, aucun changement visuel ou fonctionnalité métier supprimée.

## 4. Tests réalisés

Toutes les commandes partent de la racine. Pour les commandes `AERIS_URL=…`, la cible est la stack Docker sur `http://localhost:8080`.

| Commande | Résultat attendu | Résultat réel | Statut |
| --- | --- | --- | --- |
| `docker info` avant démarrage | Moteur accessible | Socket absent | Échoué, puis résolu par `docker desktop start` |
| `npm run typecheck` | Aucune erreur de types | Code 0, types backend et frontend vérifiés | Réussi |
| `npm run lint` initial | Aucun problème | 29 erreurs dans un ancien cache imbriqué | Échoué, corrigé |
| `npm run lint` après correction | Aucun problème | Code 0 | Réussi |
| `npm test` | Tests backend réussis | 15/15 | Réussi |
| `docker compose config --quiet` | Configuration valide | Code 0 | Réussi |
| `docker compose up --build -d --wait` | Images construites, services sains | Deux images construites, trois services healthy ; étapes backend déjà en cache | Réussi |
| `AERIS_URL=http://localhost:8080 npm run test:stack` | Santé DB, météo et historique | SELECT 1, Marseille enregistrée et relue | Réussi |
| `AERIS_URL=http://localhost:8080 npm run test:api` | 5 villes, erreurs prévues | 200 pour les cinq villes, 404 inconnue, 400 entrées invalides | Réussi |
| `AERIS_URL=http://localhost:8080 npm run test:e2e` | UI déterministe | 8/8 ; réponses fournisseur simulées dans ces seuls tests | Réussi |
| `AERIS_URL=http://localhost:8080 npm run test:live` | Parcours Chrome avec vraies données | 2/2 ; carte, recherches, mobile et historique | Réussi |
| `docker compose restart` puis `docker compose up -d --wait` | Retour à trois services sains | Trois services healthy | Réussi |
| `AERIS_URL=http://localhost:8080 node scripts/check-persistence.mjs` | Même identifiant et date | Ligne 13, Marseille, `2026-11-25T09:25:40.292Z` retrouvée | Réussi |
| `docker compose exec -T db … psql … SELECT …` | Lecture SQL indépendante | Lignes 13 Marseille, 12 Londres, 11 Paris | Réussi |
| `docker compose exec -T frontend … nginx -t …` | Config valide, HTML présent, Node et node_modules absents | Code 0 pour tous les contrôles | Réussi |
| `docker run --rm -d --name aeris-tp1-check -p 127.0.0.1:8081:80 aeris-frontend:local` puis `curl` | Frontend seul accessible | Premier curl trop précoce : code 52 ; après démarrage, `/healthz` = ok et `/` = HTTP 200 | Réussi après attente |
| `docker compose stop db` puis `AERIS_URL=http://localhost:8080 node scripts/check-db-outage.mjs` | Panne explicitement signalée | DB/historique 503, météo 200 avec historySaved=false | Réussi |
| `docker compose start db` puis `docker compose up -d --wait` | Récupération | Trois services healthy | Réussi |
| `node scripts/audit-public.mjs` | Aucun artefact interdit ni signature sensible | 17 blobs historiques contrôlés avant commit, exclusions actives | Réussi dans les limites d’un contrôle de motifs |

Les commandes SQL et d’inspection complètes se trouvent dans le [README](README.md). La persistance a été testée par redémarrage, pas par suppression du volume. Les tests sont une observation datée : Open-Meteo et OpenStreetMap peuvent être indisponibles ultérieurement.

## Publication vérifiée

`gh repo create Rega-San/aeris --public --source=. --remote=origin --push` a créé le dépôt et envoyé main (réussi). `gh repo view Rega-San/aeris --json url,visibility,defaultBranchRef` confirme PUBLIC et main (réussi). `curl --fail https://raw.githubusercontent.com/Rega-San/aeris/main/compose.yaml` reçoit le fichier sans authentification (réussi). Commit applicatif : `fb0b871`, suivi d’un commit documentaire. Historique conservé, aucun push forcé. Le contrôle `git diff --cached --check` a d’abord détecté des espaces dans les preuves historiques ; il réussit après nettoyage.

## 5. Travail restant

- Aucun travail obligatoire restant pour les exigences fournies ; dépôt publié et vérifié.
- Facultatif : conserver des captures de la démonstration pour le rendu du cours, selon [SCREENSHOTS.md](docs/SCREENSHOTS.md).
- Aucun ajout de CRUD ou de service nécessaire aux exigences fournies.

## 6. Comment reprendre le projet lors de ma prochaine session

1. Ouvrir ce dossier, lire ce suivi puis la [matrice](docs/VALIDATION.md).
2. Démarrer Docker Desktop. Conserver `.env` existant ; sur une autre machine, copier `.env.example` vers `.env`.
3. Exécuter `docker compose up --build -d --wait` et `docker compose ps`.
4. Ouvrir http://localhost:8080, rechercher une ville et vérifier son historique.
5. Pour une démonstration automatique : `AERIS_URL=http://localhost:8080 npm run test:stack` (Node installé et dépendances locales via `npm run setup` pour les autres tests).
6. Si besoin, lire `docker compose logs --tail=100` et le dépannage du README.
7. Après une modification des sources, relancer le build Compose et les contrôles concernés. Mettre à jour ce suivi avec les résultats réels.
8. Arrêter avec `docker compose down` sans `-v` pour conserver la base.

Pour expliquer le projet : le navigateur reçoit des fichiers statiques de Nginx ; ses appels `/api/` sont relayés à Express ; Express appelle Open-Meteo et enregistre les recherches dans PostgreSQL. Le volume garde ces recherches indépendamment de la vie des conteneurs.
