# Ansible Lab — Automatisation de configuration

Mini-lab pratique d'automatisation avec Ansible, pour apprendre la gestion de configuration à distance.

## Environnement

- Contrôleur Ansible : WSL2 Ubuntu
- Cible : conteneur Docker Ubuntu avec SSH (rastasheep/ubuntu-sshd)
- Connexion : SSH par clé (sans mot de passe)

## Contenu

- `inventory.ini` : inventaire déclarant la machine cible
- `playbook.yml` : playbook qui met à jour les paquets, installe curl et crée un fichier de test

## Exécution
