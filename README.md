# DevSecOps Java — Pipeline d'Intégration Continue Sécurisée

![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.16-brightgreen)
![Maven](https://img.shields.io/badge/Maven-3.10.0-blue)
[![DevSecOps](https://github.com/ImaneMekkaoui1/devsecops-java/actions/workflows/devsecops.yml/badge.svg)](https://github.com/ImaneMekkaoui1/devsecops-java/actions/workflows/devsecops.yml)
[![CodeQL](https://github.com/ImaneMekkaoui1/devsecops-java/actions/workflows/codeql.yml/badge.svg)](https://github.com/ImaneMekkaoui1/devsecops-java/actions/workflows/codeql.yml)

## Présentation et objectifs

Projet académique réalisé à l'**ENSET Mohammedia** (Université Hassan II de Casablanca) dans le cadre du **Master SDIA — Systèmes Distribués et Intelligence Artificielle** (Module : *Sécurité des applications*, 2026–2027).

L'objectif est de mettre en place un pipeline DevSecOps complet pour une API Spring Boot Java 21, intégrant :
- Des tests de sécurité automatisés (JUnit 5 / MockMvc) ;
- L'analyse de composition logicielle (SCA) et la détection de secrets avec **Trivy** ;
- L'analyse statique de sécurité (SAST) avec **CodeQL** ;
- Des **Security Gates** bloquant toute fusion vers `main` en cas de régression.

## Technologies utilisées

- **Langage & Runtime** : Java 21 (Eclipse Temurin)
- **Framework** : Spring Boot 3.5.16, Spring Security
- **Build & Tests** : Maven, JUnit 5, Spring Security Test (MockMvc)
- **CI/CD & Sécurité** : GitHub Actions, Trivy (`aquasecurity/trivy-action`), GitHub CodeQL (`github/codeql-action`)

## Architecture du pipeline

```mermaid
flowchart LR
    A[Push / Pull Request] --> B[ci-tests: mvn -B clean verify]
    A --> C[security-scan: Trivy vuln & secret]
    A --> D[CodeQL: SAST java-kotlin]
    B --> E{Security Gates sur main}
    C --> E
    D --> E
    E -->|Tous verts| F[Fusion autorisée]
    E -->|Échec| G[Fusion bloquée]
```

## Arborescence du projet

```text
devsecops-java/
├── .github/workflows/
│   ├── devsecops.yml
│   └── codeql.yml
├── src/
│   ├── main/java/ma/enset/devsecops/
│   │   ├── DevsecopsApplication.java
│   │   ├── ApiController.java
│   │   └── SecurityConfig.java
│   └── test/java/ma/enset/devsecops/
│       └── ApiSecurityTest.java
├── docs/
│   ├── screenshots/
│   └── evidence/
├── report/
│   ├── main.tex
│   └── Compte_Rendu_DevSecOps_Mekkaoui_Essoktani.pdf
├── pom.xml
├── .gitignore
├── CHECKLIST.md
├── VALIDATION_TP.md
└── README.md
```

## Installation et exécution

```bash
# Compiler le projet
mvn -B clean compile

# Lancer les tests de sécurité
mvn -B clean verify

# Démarrer l'application sur le port 8080
mvn spring-boot:run
```

## Endpoints REST et politique de contrôle d'accès

| Endpoint | Anonyme | `ROLE_USER` | `ROLE_ADMIN` |
|---|---|---|---|
| `GET /api/public` | `200 OK` | `200 OK` | `200 OK` |
| `GET /api/admin/report` | `401 Unauthorized` | `403 Forbidden` | `200 OK` |

## Vulnérabilités et corrections

| Type | Problème identifié | Correction appliquée |
|---|---|---|
| **Broken Access Control (OWASP A01)** | `.requestMatchers("/api/admin/**").authenticated()` autorisait tout utilisateur authentifié | Remplacement par `.hasRole("ADMIN")` dans `SecurityConfig.java` |
| **SCA (`CVE-2022-42889`, CRITICAL)** | Dépendance `org.apache.commons:commons-text:1.9` vulnérable (RCE par interpolation) | Suppression de la dépendance inutile dans `pom.xml` |

## Security Gates et stratégie de branches

- `main` : branche protégée (Pull Request obligatoire, `ci-tests`, `security-scan` et `analyze` requis, `enforce_admins: true`).
- `fix/admin-access` : branche de correction et d'intégration DevSecOps.
- `test/security-regression` : branche de test de régression (PR #2 bloquée par les Security Gates et fermée sans fusion).

## Compte rendu académique

- [Compte_Rendu_DevSecOps_Mekkaoui_Essoktani.pdf](report/Compte_Rendu_DevSecOps_Mekkaoui_Essoktani.pdf)

## Binôme

- **Imane MEKKAOUI**
- **Yazid ESSOKTANI**
