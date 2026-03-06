# Examples de configuration mise

## Configuration basique - Un utilisateur, un outil

```yaml
mise_users:
  - name: www-user
    tools:
      - name: node
        version: "11.5.0"
        global: true
```

## Configuration avancée - Plusieurs utilisateurs et outils

```yaml
mise_users:
  # Utilisateur web avec Node.js ancien
  - name: www-user
    tools:
      - name: node
        version: "11.5.0"
        global: true
      - name: yarn
        version: "1.22.19"
        global: true
  
  # Utilisateur pour applications Python
  - name: www-python
    tools:
      - name: python
        version: "3.9.0"
        global: true
      - name: python
        version: "3.11.0"
        global: false
  
  # Utilisateur pour développement Ruby
  - name: www-ruby
    tools:
      - name: ruby
        version: "2.7.0"
        global: true
      - name: bundler
        version: "2.3.0"
        global: true
```

## Configuration avec version latest

```yaml
mise_users:
  - name: www-data
    tools:
      - name: node
        version: "latest"
        global: true
```

## Outils supportés par mise

Mise supporte de nombreux langages et outils :

- Node.js : `node`
- Python : `python`
- Ruby : `ruby`
- PHP : `php`
- Go : `go`
- Rust : `rust`
- Java : `java`
- Terraform : `terraform`
- kubectl : `kubectl`
- Et beaucoup d'autres... (la liste est disponible en faisant un `mise search`)

## Playbook complet

```yaml
---
- hosts: mon_server
  
  roles:
    - role: mise
      mise_users:
        - name: www-user
          tools:
            - name: node
              version: "11.5.0"
              global: true
```

## Utilisation en ligne de commande

```bash
# Installer uniquement mise (sans configuration utilisateur)
ansible-playbook playbooks/mon_server.yml --tags mise:install

# Configurer uniquement les utilisateurs (mise déjà installé)
ansible-playbook playbooks/mon_server.yml --tags mise:configure

# Tout installer et configurer
ansible-playbook playbooks/mon_server.yml --tags mise
```
