# Chapitre 1 : Prérequis système et environnement Node.js

> Préparez votre environnement de développement avec les outils nécessaires.

## 🎯 Objectif

À la fin de ce chapitre, vous aurez :
- ✅ Node.js **v18+** installé
- ✅ npm **v9+** fonctionnel
- ✅ Git installé et configuré
- ✅ Éditeur de code prêt (VS Code recommandé)
- ✅ Terminal configuré

## 📋 Spécifications minimales

### Configuration matérielle

| Composant | Minimum | Recommandé |
|-----------|---------|------------|
| **CPU** | 2 cores | 4+ cores |
| **RAM** | 4 GB | 8+ GB |
| **Stockage** | 2 GB libre | 5+ GB libre |
| **OS** | Windows 10, macOS 10.15, Ubuntu 20.04 | Dernières versions |
| **Réseau** | 1 Mbps | 10+ Mbps |

### Logiciels requis

| Logiciel | Version | Obligatoire |
|----------|---------|-------------|
| **Node.js** | >= 18.0.0 | ✅ Oui |
| **npm** | >= 9.0.0 | ✅ Oui |
| **Git** | >= 2.30 | ✅ Oui |
| **VS Code** | Dernière | ⚠️ Recommandé |

## 🟢 Installation de Node.js

### Vérifier si Node.js est déjà installé

Ouvrez un terminal et exécutez :

```bash
node --version
npm --version
```

**Si vous voyez** :
```
v20.11.0
10.2.4
```
✅ **Node.js est installé !** Passez à [Git](#-installation-de-git).

**Si vous voyez** :
```
command not found: node
```
❌ **Node.js n'est pas installé.** Suivez les étapes ci-dessous.

### Windows

**Méthode 1 : Installateur officiel (recommandé)**

1. Visitez [nodejs.org](https://nodejs.org)
2. Téléchargez la version **LTS** (Long Term Support)
3. Exécutez l'installateur `.msi`
4. **Important** : Cochez "Automatically install necessary tools"
5. Redémarrez le terminal (PowerShell)

**Vérification** :
```powershell
node --version
npm --version
```

**Méthode 2 : Avec Chocolatey**

```powershell
# Installer Chocolatey d'abord si nécessaire
# Puis :
choco install nodejs-lts
```

### macOS

**Méthode 1 : Installateur officiel**

1. Visitez [nodejs.org](https://nodejs.org)
2. Téléchargez la version **LTS**
3. Exécutez le fichier `.pkg`
4. Suivez l'assistant d'installation

**Méthode 2 : Avec Homebrew (recommandé)**

```bash
# Installer Homebrew si nécessaire
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Installer Node.js
brew install node@20
```

**Vérification** :
```bash
node --version
npm --version
```

### Linux (Ubuntu/Debian)

**Méthode recommandée : NodeSource**

```bash
# Installer curl si nécessaire
sudo apt-get update
sudo apt-get install -y curl

# Ajouter le repository NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

# Installer Node.js
sudo apt-get install -y nodejs

# Vérifier
node --version
npm --version
```

**Alternative : NVM (Node Version Manager)**

```bash
# Installer NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Recharger le shell
source ~/.bashrc

# Installer Node.js
nvm install 20
nvm use 20

# Vérifier
node --version
```

## 🐙 Installation de Git

### Vérifier si Git est installé

```bash
git --version
```

**Si installé** : ✅ Passez à [Éditeur de code](#-éditeur-de-code).

### Windows

**Méthode 1 : Git for Windows**

1. Visitez [git-scm.com](https://git-scm.com/download/win)
2. Téléchargez l'installateur
3. Exécutez et suivez les étapes :
   - Éditeur : VS Code (si installé)
   - PATH environment : "Git from the command line and also from 3rd-party software"
   - HTTPS transport : "Use the OpenSSL library"
   - Line endings : "Checkout Windows-style, commit Unix-style"

**Méthode 2 : Chocolatey**

```powershell
choco install git
```

### macOS

**Avec Homebrew** :

```bash
brew install git
```

**Ou via Xcode Command Line Tools** :

```bash
xcode-select --install
```

### Linux

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install git

# Fedora
sudo dnf install git

# Arch
sudo pacman -S git
```

### Configuration initiale de Git

```bash
# Votre nom (visible dans les commits)
git config --global user.name "Votre Nom"

# Votre email
git config --global user.email "votre@email.com"

# Vérifier la config
git config --list
```

## 💻 Éditeur de code

### VS Code (recommandé)

**Pourquoi VS Code ?**
- ✅ Gratuit et open source
- ✅ Extensions pour TypeScript, React, Convex
- ✅ Terminal intégré
- ✅ IntelliSense et auto-complétion
- ✅ Git integration

**Installation** :

1. Visitez [code.visualstudio.com](https://code.visualstudio.com)
2. Téléchargez pour votre OS
3. Installez

**Extensions recommandées** :

Une fois VS Code installé, installez ces extensions :

```
1. ESLint (dbaeumer.vscode-eslint)
2. Prettier (esbenp.prettier-vscode)
3. TypeScript and JavaScript Language Features (builtin)
4. Convex (convex-dev.convex)
5. Tailwind CSS IntelliSense (bradlc.vscode-tailwindcss)
6. GitLens (eamodio.gitlens)
```

**Installation rapide** :

Ouvrez le terminal intégré de VS Code (`` Ctrl+` ``) et exécutez :

```bash
code --install-extension dbaeumer.vscode-eslint
code --install-extension esbenp.prettier-vscode
code --install-extension convex-dev.convex
code --install-extension bradlc.vscode-tailwindcss
code --install-extension eamodio.gitlens
```

### Alternatives

| Éditeur | Pros | Cons |
|---------|------|------|
| **WebStorm** | Puissant, refactoring avancé | Payant, lourd |
| **Sublime Text** | Léger, rapide | Moins de features out-of-the-box |
| **Vim/Neovim** | Ultra-efficace (avec config) | Courbe d'apprentissage élevée |
| **Cursor** | IA intégrée, basé sur VS Code | Plus récent, moins d'extensions |

## 🔧 Configuration du terminal

### Windows

**PowerShell (recommandé)**

1. Ouvrir PowerShell en tant qu'administrateur
2. Autoriser l'exécution de scripts :

```powershell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Windows Terminal (optionnel mais excellent)**

1. Installer depuis Microsoft Store : "Windows Terminal"
2. Configuration avec profils PowerShell/Git Bash

### macOS

**Terminal natif** est suffisant, mais **iTerm2** est excellent :

```bash
brew install --cask iterm2
```

### Linux

Le terminal par défaut est généralement parfait. Alternatives :
- **Terminator** : Multi-panels
- **Kitty** : GPU-accelerated
- **Alacritty** : Ultra-rapide

## ✅ Vérification complète de l'environnement

Exécutez ces commandes dans votre terminal :

```bash
# Node.js
node --version
# Attendu: v18.0.0 ou supérieur

# npm
npm --version
# Attendu: 9.0.0 ou supérieur

# Git
git --version
# Attendu: 2.30 ou supérieur

# Vérifier que npm fonctionne
npm --help
# Attendu: Affiche la documentation npm
```

**Checklist finale** :

- [ ] Node.js >= 18.0.0 ✅
- [ ] npm >= 9.0.0 ✅
- [ ] Git >= 2.30 ✅
- [ ] Git configuré (nom + email) ✅
- [ ] Éditeur de code installé ✅
- [ ] Terminal fonctionnel ✅

## 🐛 Troubleshooting

### `node: command not found`

**Solution** :
- Redémarrer le terminal après installation
- Vérifier le PATH :
  - Windows : `echo %PATH%` (doit contenir `C:\Program Files\nodejs`)
  - macOS/Linux : `echo $PATH` (doit contenir `/usr/local/bin`)

### `npm: command not found` (mais node fonctionne)

**Solution** :
```bash
# Réinstaller npm
npm install -g npm@latest
```

### Permission denied (macOS/Linux)

**Solution** :
```bash
# Changer ownership du dossier npm
sudo chown -R $(whoami) ~/.npm
sudo chown -R $(whoami) /usr/local/lib/node_modules
```

### Git SSL certificate problem

**Solution** :
```bash
git config --global http.sslVerify false
# (utiliser seulement temporairement, régler le problème de certificat ensuite)
```

## 🎓 Commandes utiles à connaître

### Node.js / npm

```bash
# Version de Node.js
node --version

# Exécuter un fichier JavaScript
node script.js

# Liste des packages installés globalement
npm list -g --depth=0

# Mettre à jour npm
npm install -g npm@latest

# Nettoyer le cache npm
npm cache clean --force
```

### Git

```bash
# Cloner un repository
git clone <url>

# Vérifier l'état
git status

# Ajouter des fichiers
git add .

# Committer
git commit -m "Message"

# Pousser vers remote
git push

# Tirer depuis remote
git pull
```

## ➡️ Prochaine étape

Votre environnement est maintenant prêt ! Passez au clonage et au lancement du projet Open Agent Builder.

**[Chapitre 2 : Cloner et lancer le projet →](02-cloner-projet.md)**

---

<div align="center">

**[← Sommaire](README.md)** | **[Suivant →](02-cloner-projet.md)**

</div>

