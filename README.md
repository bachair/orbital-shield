# 🛰️ ORBITAL SHIELD — Space DataOps & Cybersecurity Monitoring Platform

Plateforme de surveillance d'une constellation de satellites en 3D, avec un pipeline de données complet (streaming + batch) et une partie cybersécurité auditée et corrigée.

Projet réalisé en module **Ingénierie des Pipelines et DataOps** — Université Abdelmalek Essaâdi / EST Tétouan.
Encadrant : **Pr. Jamal EL ABDELKHALKI**.

🏆 **Meilleur projet du module** Ingénierie des Pipelines et DataOps.

📣 Post LinkedIn de présentation : https://www.linkedin.com/feed/update/urn:li:share:7542388065802162176/

## Ce que fait la plateforme

- **Streaming** Apache Kafka : télémétrie, commandes et audit dans 3 topics, 3 consumer groups indépendants.
- **Batch** Apache Airflow : 4 DAGs (météo NOAA, référentiel, monitoring, backfill) et une architecture Medallion Bronze / Silver / Gold.
- **Qualité des données** : Data Contracts, Quarantine, idempotence, UPSERT et détection des mesures manquantes.
- **Détection d'incidents sans ML** : panne technique, cyber suspecté, tempête solaire (données NOAA réelles), perte de connexion, panne de pipeline.
- **Mission Control** (React / Three.js + FastAPI) : la Terre et 5 satellites en 3D, la flotte en direct.
- **DataOps Center** : pipelines, qualité, streaming (lag Kafka, fraîcheur < 3 s) et infrastructure.

## Partie cybersécurité (GRP CASI — Sara CHMILI & Bouchra MAKHLOUFI)

Audit du dépôt, de la chaîne CI/CD, des conteneurs, de la configuration et de l'API : **16 contrôles (S1–S16)**, 8 outils (gitleaks, zizmor, actionlint, pip-audit, npm audit, hadolint, trivy, pytest) et 2 lots de correctifs.

Corrections livrées :

- clé d'exemple trouvée dans l'historique Git par gitleaks → allowlist ciblée, 0 fuite sur 41 commits ;
- conteneurs non-root (backend uid 10001, frontend uid 1000), `no-new-privileges`, `read_only`, `cap_drop: ALL` ;
- 6 en-têtes de sécurité côté backend et 4 côté frontend (CSP, HSTS, X-Frame-Options…) ;
- limite de débit : 10 échecs de connexion → 429 avec `Retry-After` ;
- job `security` dans GitHub Actions : gitleaks, pip-audit, npm audit, hadolint et trivy à chaque push.

Résultats : **16/16 vérifications dynamiques PASS**, 0 fuite de secret, 21 tests pytest verts. Deux écarts documentés (Kafka sans ACL, PostgreSQL sans SSL), acceptés pour un MVP local avec un plan de production.

## Équipe

| Groupe | Membres |
| --- | --- |
| GRP IDBI (plateforme DataOps — équipe 1) | Salsabil EL KHLOUF, Abdelmonime AHAITOUR, Ahmed BOUHLAL |
| GRP CASI (audit & cybersécurité — équipe 2) | Sara CHMILI, Bouchra MAKHLOUFI |

## Contenu du dépôt

- `linkedin/post-linkedin.txt` — post de présentation du projet sur LinkedIn
- `linkedin/commentaire.txt` — premier commentaire (démarche sécurité en 4 étapes)
- `linkedin/commentaire-meilleur-projet.txt` — deuxième commentaire publié (meilleur projet + lien du dépôt)
- `docs/INSTRUCTIONS-EQUIPE1.md` — application des correctifs (bloc 1 et bloc 2)
- `README.md` — ce fichier

## Liens

- Post LinkedIn : https://www.linkedin.com/feed/update/urn:li:share:7542388065802162176/
- Dépôt du code : `x-moneim/orbital_shield` (privé)

## Remerciements

Merci à notre encadrant, le Professeur Jamal EL ABDELKHALKI, pour cette belle initiative créative, sa confiance et ses conseils. Merci à l'équipe 1 — Salsabil, Abdelmonime et Ahmed : on a énormément appris et profité de leurs retours. Et merci à Sara pour ce beau travail d'équipe. 🙏
