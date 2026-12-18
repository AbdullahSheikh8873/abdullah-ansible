# abdullah-ansible

Configures the DevOps EC2 with Ansible (D3): Jenkins, Prometheus, Grafana, plus node_exporter on every server.

## Layout
- `site.yml` top-level playbook, `ansible.cfg`, `inventory/hosts.ini`, `group_vars/`
- Roles: `common` (Java, Git, rsync, AWS CLI v2, Terraform), `jenkins`, `prometheus`, `grafana`, `node_exporter`

## Design choices
- Jenkins, Prometheus, Grafana and node_exporter run as **systemd services from apt packages** (no Docker).
- Jenkins: setup wizard disabled, admin user created by an init Groovy script, plugins installed with the Jenkins CLI (git, pipeline, credentials-binding, ssh-agent, aws-credentials, github, prometheus).
- Grafana: the Prometheus data source and the Node Exporter Full dashboard (ID 1860) are provisioned by Ansible.
- Prometheus: scrape config and an alert rules file (InstanceDown, HighCPU) are templated; frontend/backend targets come from the inventory.

## Prerequisites (controller, WSL Ubuntu)
`sudo apt install -y ansible`, the SSH key `~/.ssh/abdullah-devops-key.pem`, and run from a folder inside WSL (not `/mnt/d`: Ansible ignores `ansible.cfg` in world-writable folders).

## Secrets (Ansible Vault)
```bash
cp group_vars/devops/vault.yml.example group_vars/devops/vault.yml
nano group_vars/devops/vault.yml            # vault_jenkins_admin_password, vault_grafana_admin_password
ansible-vault encrypt group_vars/devops/vault.yml
```

## Run
```bash
ansible-playbook site.yml --ask-vault-pass
ansible-playbook site.yml --ask-vault-pass      # second run: changed=0 (idempotent)
ansible-playbook site.yml --ask-vault-pass --tags prometheus,node_exporter   # after adding app hosts to the inventory
```

## Idempotency notes
A second run should report `changed=0`. Expected exceptions are listed here after testing.

## Variables / credentials (names only)
`vault_jenkins_admin_password`, `vault_grafana_admin_password`
