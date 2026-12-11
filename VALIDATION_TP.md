# Validation du TP — Atelier DevSecOps avec Java

- **Établissement** : ENSET Mohammedia — Université Hassan II de Casablanca
- **Filière** : Master SDIA (2026–2027)
- **Binôme** : Imane MEKKAOUI et Yazid ESSOKTANI
- **Dépôt GitHub** : https://github.com/ImaneMekkaoui1/devsecops-java

## Tableau de synthèse des contrôles

| Contrôle | Outil | Problème détecté | Résultat final |
|---|---|---|---|
| Security Testing | JUnit / MockMvc | `userCannotAccessAdmin` retournait HTTP 200 au lieu de 403 (OWASP Broken Access Control) | 4/4 tests réussis après passage à `.hasRole("ADMIN")` |
| SCA | Trivy (`vuln`) | `CVE-2022-42889` (CRITICAL) sur `org.apache.commons:commons-text:1.9` | 0 vulnérabilité HIGH/CRITICAL après suppression de la dépendance |
| Secret Scanning | Trivy (`secret`) | Aucun secret exposé | Succès (0 secret détecté) |
| SAST | CodeQL (`java-kotlin`) | Aucune alerte détectée | Succès (0 alerte Code Scanning) |
| Security Gates | GitHub Branch Protection | Régression simulée sur PR #2 (`test/security-regression`) | Fusion bloquée (`BLOCKED`), PR #2 fermée sans fusion |

## Preuves conservées (`docs/evidence/`)

- `01-environnement.txt` : Vérification Java 21, Maven 3.10.0, Git, GitHub CLI.
- `02-application-demarrage.txt` : Log de démarrage Spring Boot.
- `03-endpoint-public.txt` / `04-endpoint-admin.txt` : Réponses `curl` (200 et 401).
- `05-tests-avant-correction.txt` : Échec initial de `userCannotAccessAdmin`.
- `06-pipeline-initial-echec.txt` : Run GitHub Actions `48828937849` (`ci-tests` en échec).
- `08-tests-apres-correction.txt` : `mvn clean verify` avec 4/4 tests réussis.
- `10-trivy-dependance-vulnerable.txt` : Détection de `CVE-2022-42889` par Trivy (run `48829205590`).
- `15-security-gates.json` : Configuration réelle de la protection de `main`.
- `16-regression-tests-echec.txt` : Échec local de `userCannotAccessAdmin` sur `test/security-regression`.
- `17-pull-request-bloquee.txt` : Statut `BLOCKED` de la PR #2 et échec de `ci-tests`.
