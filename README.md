# Ansible Automation: Apache and Nginx Deployment

Ansible playbooks that install Apache and Nginx on Ubuntu VMs, deploy a static website (ChigariGO pages), and uninstall both servers.

## Lab setup

| VM | Role | IP |
|----|------|----|
| ansible-server | Control node | 192.168.203.200 |
| node1 | Managed node | 192.168.203.201 |
| node2 | Managed node | 192.168.203.202 |

## Prerequisites

On every VM:

```bash
sudo apt-get update -y
sudo apt-get install openssh-server -y
sudo systemctl enable --now ssh
```

On the control node, install Ansible:

```bash
sudo apt install software-properties-common -y
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible -y
```

Set up passwordless SSH from the control node:

```bash
ssh-keygen -t rsa
ssh-copy-id munireddy@192.168.203.201
ssh-copy-id munireddy@192.168.203.202
```

## Files

| File | Purpose |
|------|---------|
| `custom_inventory.ini` | Target hosts |
| `deploy_apache_app.yml` | Deploy the website on Apache (port 80) |
| `deploy_nginx_app.yml` | Deploy the website on Nginx (port 100) |
| `uninstall_apache_app.yml` | Remove Apache and its files |
| `uninstall_nginx_app.yml` | Remove Nginx and its files |
| `website/` | Website files to deploy |

## Usage

```bash
ansible -i custom_inventory.ini -m ping all
ansible-playbook -i custom_inventory.ini deploy_apache_app.yml --ask-become-pass
ansible-playbook -i custom_inventory.ini deploy_nginx_app.yml --ask-become-pass
ansible-playbook -i custom_inventory.ini uninstall_apache_app.yml --ask-become-pass
ansible-playbook -i custom_inventory.ini uninstall_nginx_app.yml --ask-become-pass
```

Only node1 is active in the inventory, so the site is served from node1 and not from node2.

## Results

Apache on port 80:

![Apache](screenshots/apache-port-80.png)

Nginx on port 100:

![Nginx](screenshots/nginx-port-100.png)
