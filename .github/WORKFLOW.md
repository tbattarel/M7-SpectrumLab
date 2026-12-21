# Workflow Git, CI/CD & Releases

## Hiérarchie des branches

- **`main`** (protégée) : code stable et état des releases publiées. Merge uniquement via Pull Request depuis `dev`.
- **`dev`** (protégée) : branche d'intégration continue du développement.
- **`feat/<nom>`**, **`fix/<nom>`**, **`ci/<nom>`**, **`docs/<nom>`** : branches de travail créées depuis `dev` puis fusionnées vers `dev`.

## Pipelines GitHub Actions

1. **CI (`.github/workflows/ci.yml`)** — déclenchée sur `push` (`dev`, `feat/**`, `fix/**`, `ci/**`, `docs/**`) et `pull_request` (`dev`, `main`) :
   - Compile les presets `Debug` et `Release` avec `arm-none-eabi-gcc`, `CMake` et `Ninja`.
   - Vérifie la génération des `.elf`, `.hex`, `.bin` et publie la taille mémoire (`arm-none-eabi-size`) dans le résumé du job.
2. **Release (`.github/workflows/release.yml`)** — déclenchée lors d'un merge sur `main` :
   - Détermine la version SemVer `vX.Y.Z` :
     - utilise le fichier `VERSION` s'il est supérieur au dernier tag `v*`,
     - sinon incrémente automatiquement le dernier tag selon les commits (`BREAKING CHANGE`/`#major` → `major`, `feat:`/`#minor` → `minor`, sinon `patch`).
   - Compile `Debug` et `Release` avec `-DFW_VERSION=X.Y.Z`.
   - Crée le tag `vX.Y.Z` et publie une **GitHub Release** contenant les binaires `.elf`, `.hex`, `.bin`, `SHA256SUMS.txt`, l'empreinte mémoire et le changelog automatique.
