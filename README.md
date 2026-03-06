# Ansible Role: mise

Ce rôle Ansible installe et configure [mise](https://mise.jdx.dev/) (anciennement rtx), un gestionnaire de versions universel pour les langages et outils de développement.

## Requirements

- Debian/Ubuntu (testé sur Debian)
- Ansible >= 2.9
- Accès sudo sur le serveur cible
- **IMPORTANT** : Le répertoire home de l'utilisateur **NE DOIT PAS** être monté avec l'option `noexec`
- Commande `findmnt` disponible (paquet `util-linux`)

## Role Variables

### Variables par défaut

```yaml
# État du package mise (present, latest)
mise_package_state: present

# Correspondance shell -> fichier de configuration
mise_shell_configs:
  bash: .bashrc
  zsh: .zshrc
  fish: .config/fish/config.fish

# Liste des utilisateurs à configurer
mise_users: []
```

### Configuration des utilisateurs

La variable `mise_users` permet de définir les utilisateurs et leurs outils :

```yaml
mise_users:
  - name: www-data           # Nom de l'utilisateur
    tools:
      - name: node            # Nom de l'outil (node, python, ruby, etc.)
        version: "18.0.0"     # Version à installer
        global: true          # Définir comme version globale (défaut: true)
      - name: python
        version: "3.11.0"
        global: false         # Version locale uniquement
```

**Paramètres disponibles :**
- `name` (requis) : Nom de l'utilisateur système
- `tools` (requis) : Liste des outils à installer
  - `name` : Nom de l'outil (voir [plugins disponibles](https://mise.jdx.dev/plugins.html))
  - `version` : Version exacte ou `latest`
  - `global` : Si `true`, définit comme version par défaut (défaut: `true`)

## Dependencies

Aucune dépendance externe.

## Example Playbook

### Exemple simple

```yaml
---
- hosts: webserver
  roles:
    - role: mise
      mise_users:
        - name: www-data
          tools:
            - name: node
              version: "18.0.0"
              global: true
```

### Exemple avec plusieurs utilisateurs et outils

```yaml
---
- hosts: servers
  roles:
    - role: mise
      mise_users:
        # Utilisateur web
        - name: www-data
          tools:
            - name: node
              version: "18.0.0"
              global: true
        
        # Utilisateur Python
        - name: python-app
          tools:
            - name: python
              version: "3.11.0"
              global: true
            - name: python
              version: "3.12.0"
              global: false
```

### Exemple avec host_vars

**Fichier** : `host_vars/webserver/mise.yml`
```yaml
---
mise_users:
  - name: www-data
    tools:
      - name: node
        version: "18.0.0"
        global: true
```

**Playbook** : `playbooks/webserver.yml`
```yaml
---
- hosts: webserver
  roles:
    - { role: mise, tags: ['mise'] }
```

## Tags

- `mise` : Toutes les tâches
- `mise:install` : Installation de mise uniquement
- `mise:install:dependencies` : Installation des dépendances
- `mise:install:gpg` : Ajout de la clé GPG
- `mise:install:repo` : Ajout du dépôt APT
- `mise:install:package` : Installation du package mise
- `mise:configure` : Configuration des utilisateurs uniquement
- `mise:configure:users` : Configuration de tous les utilisateurs
- `mise:configure:user:*` : Configuration spécifique d'un utilisateur

## Utilisation

### Installation uniquement

```bash
ansible-playbook playbook.yml --tags mise:install
```

### Configuration des utilisateurs uniquement

```bash
ansible-playbook playbook.yml --tags mise:configure
```

### Vérification en mode dry-run

```bash
ansible-playbook playbook.yml --tags mise --check --diff
```

## Fonctionnalités

✅ **Installation automatique** de mise depuis le dépôt officiel  
✅ **Configuration du shell** (bash, zsh, fish) avec activation automatique  
✅ **Installation d'outils** pour plusieurs utilisateurs  
✅ **Configuration globale** des versions par défaut  
✅ **Détection du noexec** avec avertissement et échec si détecté  
✅ **Idempotence** : ne modifie que ce qui est nécessaire  
✅ **Cache APT** : 24h pour éviter des mises à jour inutiles

## Détection des problèmes

Le rôle vérifie automatiquement si le répertoire home est monté avec `noexec` et **échoue** si c'est le cas, car mise ne peut pas fonctionner correctement dans cette configuration.

Pour vérifier manuellement :
```bash
findmnt -n -o OPTIONS --target /home/user
```

Si `noexec` est présent, vous pouvez remonter le système de fichiers par exemple :
```bash
# Temporaire
mount -o remount,exec /home

# Permanent : modifier /etc/fstab
```

## Troubleshooting

### Permission denied lors de l'installation
- **Cause** : Répertoire home monté en `noexec`
- **Solution** : Remonter sans `noexec` (voir section ci-dessus)

## Notes importantes

- Le rôle utilise `su -l` pour charger l'environnement complet de l'utilisateur
- Les outils sont installés dans `~/.local/share/mise/installs/`
- La configuration globale est dans `~/.config/mise/config.toml`
- Le cache APT est valide pendant 24h pour améliorer les performances

## License

MIT

## Author Information

**Liens utiles :**
- [Documentation officielle de mise](https://mise.jdx.dev/)
- [Liste des plugins disponibles](https://mise.jdx.dev/plugins.html) ou `mise search`
- [Configuration de mise](https://mise.jdx.dev/configuration.html)
