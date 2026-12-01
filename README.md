# COALA-WEAR : site international coalawear.com

Ce repo sert **uniquement le site international** https://coalawear.com (14 langues, sans le français). Le site français est dans le repo [coala-blouse](https://github.com/Francois44200/coala-blouse).

| Site | Repo | Langues | Projet Netlify |
|---|---|---|---|
| https://blousecoala.fr | [`Francois44200/coala-blouse`](https://github.com/Francois44200/coala-blouse) | français uniquement | `blouse-coala` |
| https://coalawear.com | [`Francois44200/COALA-WEAR`](https://github.com/Francois44200/COALA-WEAR) | 14 langues, sans le français | `loquacious-daffodil-7e8fbc` |

Les deux sites sont en React 18 + TypeScript + Vite + Tailwind, déployés par Netlify à chaque merge sur `main`. Builder.io n'est plus utilisé : on travaille avec **Claude Code**. Les consignes que Claude Code suit sont dans [`CLAUDE.md`](CLAUDE.md).

---

## Installer Claude Code pour travailler sur ce projet (tuto)

Ce tuto est écrit pour un Mac. Les différences pour Windows sont signalées.

### 1. Ce qu'il faut avant de commencer

- **Un abonnement Claude payant** : Pro, Max, Team ou Enterprise. Le plan gratuit de claude.ai n'inclut pas Claude Code.
- **Un compte GitHub** avec accès aux deux repos (le compte `Francois44200` en est propriétaire).
- **macOS 13 ou plus récent** (Windows 10 version 1809 ou plus récent).

### 2. Installer les outils de développement

À faire une seule fois. Ouvrir l'application **Terminal** et taper les commandes une par une.

1. **Git** (outil de suivi des versions) :
   ```bash
   xcode-select --install
   ```
   Une fenêtre s'ouvre : cliquer sur « Installer ». Si Git est déjà là, la commande le dit.
2. **Node.js 22** (nécessaire pour construire le site) : télécharger la version **LTS** sur https://nodejs.org et lancer l'installeur. Vérifier ensuite :
   ```bash
   node -v
   ```
   Le numéro doit commencer par `v22` ou plus.
3. **pnpm** (gestionnaire de paquets utilisé par le projet) :
   ```bash
   npm install -g pnpm@10
   ```
4. **GitHub CLI** (permet à Claude Code d'ouvrir des pull requests) : télécharger l'installeur sur https://cli.github.com, puis se connecter :
   ```bash
   gh auth login
   ```
   Répondre : `GitHub.com`, `HTTPS`, `Yes`, `Login with a web browser`, puis suivre le navigateur.

> Windows : installer [Git for Windows](https://git-scm.com/download/win) (recommandé par la doc de Claude Code), Node.js LTS et GitHub CLI depuis les mêmes sites, puis `npm install -g pnpm@10` dans PowerShell.

### 3. Installer Claude Code

Deux possibilités. La première est la plus simple.

**A. L'application de bureau Claude (recommandé)**

1. Télécharger l'application Claude sur https://claude.ai/download et l'installer.
2. L'ouvrir et se connecter avec son compte Claude.
3. Cliquer sur l'onglet **Code** en haut de la barre latérale.

**B. Dans le Terminal**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Fermer le Terminal, en rouvrir un, et vérifier :

```bash
claude --version
```

> Windows (PowerShell) : `irm https://claude.ai/install.ps1 | iex`

Documentation officielle : https://code.claude.com/docs/en/setup et https://code.claude.com/docs/en/desktop-quickstart

### 4. Récupérer les deux repos

Choisir un dossier de travail (ici `~/Sites/coala`) et y cloner les deux repos côte à côte :

```bash
mkdir -p ~/Sites/coala && cd ~/Sites/coala
gh repo clone Francois44200/coala-blouse
gh repo clone Francois44200/COALA-WEAR
```

Puis, dans chacun des deux dossiers, installer les dépendances et vérifier que le site se construit :

```bash
cd ~/Sites/coala/coala-blouse
pnpm install
npm run build:client
```

La commande doit se terminer sans erreur (« prerendered … »). Faire de même dans `~/Sites/coala/COALA-WEAR`.

Pour voir le site sur sa machine : `npm run dev`, puis ouvrir http://localhost:8080 dans le navigateur (Ctrl+C pour arrêter).

Aucune clé ni variable d'environnement n'est nécessaire.

### 5. Ouvrir un repo dans Claude Code

**Toujours ouvrir le dossier d'un repo** (`coala-blouse` ou `COALA-WEAR`), pas le dossier parent `coala` : c'est ce qui fait lire à Claude Code le bon `CLAUDE.md` (périmètre du site, règles de travail, règles éditoriales).

- **Application de bureau** : onglet **Code**, choisir l'environnement **Local**, cliquer sur le sélecteur de dossier, « Open folder… », puis choisir `~/Sites/coala/coala-blouse` (ou `COALA-WEAR`).
- **Terminal** :
  ```bash
  cd ~/Sites/coala/coala-blouse
  claude
  ```
  À la première utilisation, Claude Code demande de se connecter : suivre le navigateur.

Premier message conseillé, pour vérifier que tout est en place :

> Lis CLAUDE.md, résume-moi en 5 lignes ce que sert ce repo et les règles de travail, puis vérifie que `npm run build:client` passe.

### 6. Comment on travaille (règles du projet)

Le détail est dans `CLAUDE.md`. L'essentiel :

1. **On ne pousse jamais directement sur `main`.** Chaque sujet a sa branche et sa pull request (PR). Il suffit de demander à Claude Code : « fais-le sur une branche et ouvre une PR ».
2. Netlify construit automatiquement une **deploy preview** pour chaque PR (lien dans la PR, sous la forme `deploy-preview-N--…netlify.app`). **On vérifie sur cette preview.**
3. **Le merge est fait par Fred**, après vérification. Une fois mergée, la PR est **publiée automatiquement** sur le site en production.
4. **On n'invente aucun contenu** : chiffres, témoignages, résultats, certifications, partenaires, prix. En cas de doute, Claude Code laisse un `TODO` et le signale.
5. Les boutons d'achat pointent uniquement vers https://shop.connectlink.fr (nouvel onglet), jamais vers l'adresse myshopify, jamais en iframe.
6. Le contenu français va dans `coala-blouse`, le contenu international dans `COALA-WEAR`. Une modification qui concerne les deux sites se fait dans les deux repos.
7. Les deux repos doivent rester **publics** : sur l'offre gratuite de Netlify, un repo privé bloque les builds (« unrecognized Git contributor »).

### 7. Commandes utiles dans Claude Code

| Commande | À quoi elle sert |
|---|---|
| `/help` | Liste des commandes |
| `/login` | Se connecter ou changer de compte |
| `/model` | Choisir le modèle |
| `/clear` | Repartir d'une conversation vide (nouveau sujet) |
| `/resume` | Reprendre une conversation précédente |
| `/usage` | Voir sa consommation |
| `/doctor` | Diagnostiquer un problème d'installation |
| `claude update` (dans le Terminal) | Mettre à jour Claude Code (l'installeur le fait aussi tout seul) |

### 8. En cas de problème

| Symptôme | Solution |
|---|---|
| `claude: command not found` | Fermer et rouvrir le Terminal. Sinon, lancer `/doctor` ou relancer l'installeur. |
| `pnpm: command not found` | `npm install -g pnpm@10` |
| La deploy preview échoue avec « unrecognized Git contributor » | Le repo est passé en privé : le remettre en public sur GitHub (Settings → General → Danger Zone). |
| Le site en ligne n'a pas changé après un merge | Dans Netlify, vérifier que la publication automatique n'est pas verrouillée (« Auto Publishing Locked ») et que le build a réussi. |
| Un formulaire n'envoie pas d'e-mail | Netlify → projet → Forms → Submission notifications : l'adresse doit être confirmée. |

### 9. À faire une fois (propriétaire du repo)

Protéger la branche `main` sur GitHub, dans chaque repo : **Settings → Branches → Add branch ruleset**, cible `main`, cocher « Require a pull request before merging » et « Block force pushes ». Cela évite qu'une erreur (humaine ou d'outil) écrase le site en production.
