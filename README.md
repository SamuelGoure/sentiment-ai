# SentimentAI

API d'analyse de sentiment livrée par une chaîne DevOps complète : conteneurisation, pipeline CI/CD en 11 étapes, analyse de qualité et de sécurité, infrastructure as code et supervision.

**Stack** : Python 3.11, FastAPI, Pydantic, pytest, Docker, Jenkins, SonarQube, Trivy, Terraform, Prometheus, Grafana

> L'objectif du projet est la chaîne de livraison. Le modèle de classification est volontairement simple (règles par mots-clés) et peut être remplacé par un modèle entraîné sans modifier l'API ni le pipeline.

## L'API

| Méthode | Route | Description |
|---|---|---|
| `POST` | `/predict` | Analyse un texte et renvoie `POSITIVE`, `NEGATIVE` ou `NEUTRAL` avec un score de confiance |
| `GET` | `/health` | Vérification de l'état du service |
| `GET` | `/metrics` | Métriques Prometheus |

```bash
curl -X POST http://localhost:8080/predict \
  -H "Content-Type: application/json" \
  -d '{"text": "Ce produit est excellent !"}'
```

```json
{ "label": "POSITIVE", "score": 0.7, "text": "Ce produit est excellent !" }
```

Les entrées sont validées par Pydantic : un texte vide ou de plus de 5 000 caractères est rejeté avec une erreur 422.

## Pipeline CI/CD

Le [`Jenkinsfile`](Jenkinsfile) enchaîne 11 étapes à chaque commit :

| # | Étape | Rôle |
|:---:|---|---|
| 1 | Checkout | Récupération du code |
| 2 | Lint | Contrôle de style avec flake8 |
| 3 | IaC Validate | `terraform fmt` et `terraform validate` |
| 4 | Build & Test | Image Docker, tests pytest, **couverture minimale de 70 %** |
| 5 | SonarQube Analysis | Analyse statique de la qualité du code |
| 6 | Quality Gate | Blocage si le seuil de qualité n'est pas atteint |
| 7 | Security Scan | Scan de l'image avec Trivy (vulnérabilités HIGH et CRITICAL) |
| 8 | Push | Publication de l'image sur GitHub Container Registry |
| 9 | IaC Apply | Provisionnement de l'environnement de staging avec Terraform |
| 10 | Deploy Staging | Déploiement du conteneur |
| 11 | Smoke Test | Vérification du service déployé |

## Infrastructure as code

Le dossier [`infra/`](infra) décrit l'environnement de staging avec Terraform (provider Docker) : réseau dédié, image versionnée par le hash du commit, conteneur avec healthcheck et variables d'environnement.

## Supervision

Le dossier [`monitoring/`](monitoring) déploie Prometheus et Grafana. L'API expose des métriques HTTP et des métriques métier :

- `sentiment_predictions_total` : nombre de prédictions par label
- `sentiment_confidence_score` : score de confiance de la dernière prédiction
- `sentiment_prediction_duration_seconds` : durée des prédictions

Trois alertes sont configurées dans [`alerts.yml`](monitoring/alerts.yml) : latence P95 supérieure à 500 ms, taux d'erreurs 5xx supérieur à 5 % et score de confiance durablement bas.

## Lancer le projet

```bash
make build    # construit l'image Docker
make run      # démarre l'API sur http://localhost:8080
make test     # lance les tests dans le conteneur, avec couverture
make stop     # arrête les conteneurs
```

La documentation interactive de l'API est disponible sur `http://localhost:8080/docs`.

## Structure

```
src/          API FastAPI, schémas Pydantic, modèle
tests/        tests de l'API (pytest + TestClient)
infra/        Terraform : environnement de staging
monitoring/   Prometheus, Grafana, règles d'alerte
Jenkinsfile   pipeline CI/CD
```

## Auteur

**Samuel Gouré**, développeur full stack. [GitHub](https://github.com/SamuelGoure) | [LinkedIn](https://linkedin.com/in/samuel-goure)
