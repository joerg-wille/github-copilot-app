# Homebrew Tap – GitHub Copilot App

Inoffizielles [Homebrew Cask](https://brew.sh) für die offizielle **[GitHub Copilot Desktop App](https://github.com/github/app)** – unterstützt macOS auf Intel (x64) und Apple Silicon (arm64).

Der Cask wird täglich automatisch per GitHub Actions aktualisiert, sobald eine neue Version unter [github/app/releases](https://github.com/github/app/releases) veröffentlicht wird.

---

## Installation via Tap

Falls du das offizielle `homebrew/homebrew-cask` Repository nicht nutzen möchtest oder kannst (z. B. weil der Cask noch nicht aufgenommen wurde), kannst du diesen Tap direkt verwenden.

### 1. Tap hinzufügen

```bash
brew tap joerg-wille/github-copilot-app https://github.com/joerg-wille/github-copilot-app
```

### 2. App installieren

```bash
brew install --cask github-copilot-app
```

### Aktualisieren

```bash
brew update && brew upgrade --cask github-copilot-app
```

### Deinstallieren (inkl. aller Konfigurationsdateien)

```bash
brew uninstall --zap --cask github-copilot-app
```

---

## Installation ohne Tap (offizielles homebrew-cask)

Damit alle Nutzer die App direkt per `brew install --cask github-copilot-app` installieren können – **ohne** zuerst einen Tap hinzuzufügen –, muss der Cask in das offizielle [Homebrew/homebrew-cask](https://github.com/Homebrew/homebrew-cask)-Repository aufgenommen werden.

### Anforderungen für einen offiziellen Homebrew Cask

Homebrew stellt strenge Anforderungen an neue Casks. Die App muss folgende Kriterien erfüllen:

- Die App muss auf einem öffentlich zugänglichen, stabilen Download-Link verfügbar sein (kein Login, kein Paywall).
- Die App muss für eine nennenswerte Nutzerbasis relevant sein (gemessen an GitHub-Stars, Downloads etc.).
- Der Cask darf keine Duplikate bestehender Formulas/Casks sein.
- `brew audit --cask --new github-copilot-app` darf keine Fehler ausgeben.

### Schritt-für-Schritt: Pull Request zum offiziellen homebrew-cask

```bash
# 1. homebrew-cask forken und lokal klonen
gh repo fork Homebrew/homebrew-cask --clone
cd homebrew-cask

# 2. Neuen Branch anlegen
git checkout -b add-github-copilot-app

# 3. Cask-Datei ins korrekte Unterverzeichnis kopieren
#    (offizielle Casks liegen nach Anfangsbuchstaben sortiert)
cp /pfad/zu/Casks/github-copilot-app.rb Casks/g/github-copilot-app.rb

# 4. Cask prüfen (Audit muss fehlerfrei durchlaufen)
brew audit --cask --new github-copilot-app

# 5. Cask testen
brew install --cask github-copilot-app
brew uninstall --cask github-copilot-app

# 6. Commit und Pull Request
git add Casks/g/github-copilot-app.rb
git commit -m "Add github-copilot-app cask"
gh pr create --repo Homebrew/homebrew-cask \
  --title "Add github-copilot-app" \
  --body "Adds a cask for the GitHub Copilot Desktop App."
```

> **Hinweis:** Homebrew-Maintainer überprüfen PRs manuell. Halte dich an die [Homebrew Cask Contribution Guidelines](https://github.com/Homebrew/homebrew-cask/blob/master/CONTRIBUTING.md).

---

## Anforderungen

- macOS mit installiertem [Homebrew](https://brew.sh)
- Unterstützte Architekturen: Intel (x64) und Apple Silicon (arm64)

## Lizenz

MIT – siehe [LICENSE](LICENSE)
