# CESIZen

Application web de prévention du stress et de santé mentale, réalisée pendant ma formation Concepteur Développeur d'Applications au CESI d'Arras.

> Projet de formation terminé, qui n'est plus maintenu.

## Fonctionnalités

- **Diagnostic de stress** fondé sur l'échelle de Holmes et Rahe, avec score, niveau de risque et historique
- **Informations** : articles, vidéos et PDF classés par catégorie, avec recherche
- **Compte** : inscription, profil, réinitialisation du mot de passe, suppression
- **Administration** : utilisateurs, contenus, statistiques et journaux

## Stack

| Partie | Technologies |
|---|---|
| Front | Angular 21, Angular Material, RxJS |
| Back | Java 21, Spring Boot 3.5, Spring Security, JPA |
| Données | MariaDB 11, Liquibase |
| Tests | JUnit, Playwright |
| CI et sécurité | GitHub Actions, Trivy, Dependabot |
| Supervision | Prometheus, Grafana, Loki, Alloy, OpenCanary |

## Architecture

```text
Navigateur → Nginx + Angular → API Spring Boot → MariaDB
Conteneurs → cAdvisor → Prometheus → Grafana
Logs       → Alloy    → Loki       → Grafana
```

## Lancer le projet

Prérequis : Docker et Docker Compose.

```bash
git clone https://github.com/DamBKZ/CESIZEN.git
cd CESIZEN
docker compose up -d --build
```

- Application : http://localhost:4200
- API : http://localhost:8081

Les identifiants de `compose.yml` sont réservés au développement local.

## Sécurité

- Access token JWT et refresh token en cookie HttpOnly
- Protection CSRF du rafraîchissement et de la déconnexion
- Mots de passe hachés avec BCrypt, routes d'administration protégées par rôle

## Documentation

- [Backend](cesizen-back/README.md) · [Frontend](cesizen-front/README.md)
- [Déploiement](docs/deployment/plan-deploiement.md)
- [Sécurité](docs/security/plan-securisation.md)
- [Maintenance](docs/maintenance/gestion-anomalies.md)

## Auteur

Damien Baczkiewicz · [Portfolio](https://www.damien-bkz.fr/)
