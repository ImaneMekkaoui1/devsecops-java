# Checklist de validation — Atelier DevSecOps avec Java

- [x] **Environnement** : Java 21 (`openjdk@21`), Maven 3.10.0, Git 2.50.1, GitHub CLI 2.106.1 authentifié (`ImaneMekkaoui1`), port 8080 libre.
- [x] **Étape 1 — Préparation et analyse** : Extraction et analyse de `pom.xml`, `ApiController.java`, `SecurityConfig.java`, `ApiSecurityTest.java`, `.github/workflows/devsecops.yml`, `.gitignore`.
- [x] **Étape 2 — Exécution locale** : Démarrage Spring Boot, tests `curl` sur `GET /api/public` (HTTP 200) et `GET /api/admin/report` (HTTP 401).
- [x] **Étape 3 — Tests avant correction** : Exécution de `mvn test` : 3 tests réussis, 1 échec attendu (`userCannotAccessAdmin` : 200 au lieu de 403, OWASP Broken Access Control).
- [x] **Étape 4 — Pipeline initial** : Dépôt Git initialisé uniquement dans `devsecops-java`, poussé sur `main` (`Initial DevSecOps project`), échec de `ci-tests` et réussite de `security-scan` confirmés.
- [x] **Étape 5 — Correction du contrôle d'accès** : Branche `fix/admin-access`, remplacement de `.authenticated()` par `.hasRole("ADMIN")`, 4/4 tests réussis (`mvn clean verify`), commit `Fix admin role authorization`, PR #1 créée.
- [x] **Étape 6 — SCA avec Trivy** : Ajout temporaire de `commons-text` 1.9 (`Lab: add vulnerable dependency`), détection de `CVE-2022-42889` (CRITICAL) par Trivy, suppression via `pom.xml.corrige` (`Remove vulnerable dependency`).
- [x] **Étape 7 — Secret Scanning** : Vérification de `.gitignore` et du scanner `secret` de Trivy, aucun secret exposé.
- [x] **Étape 8 — SAST avec CodeQL** : Intégration de `.github/workflows/codeql.yml` (`Add CodeQL static analysis`), exécution réussie, 0 alerte Code Scanning.
- [x] **Étape 9 — Security Gates** : Protection de `main` configurée (PR obligatoire, `ci-tests`, `security-scan`, `analyze`, `enforce_admins: true`).
- [x] **Étape 10 — Régression de sécurité** : Branche `test/security-regression`, réintroduction temporaire de `.authenticated()`, PR #2 bloquée (`mergeStateStatus: BLOCKED`), fermée sans fusion.
- [x] **Étape 11 — Validation finale** : Livrables (`README.md`, `CHECKLIST.md`, `VALIDATION_TP.md`, rapport LaTeX PDF), fusion de PR #1 vers `main`, vérification finale sur `main`.
