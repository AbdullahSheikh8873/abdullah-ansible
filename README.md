# abdullah-ansible

Configures the servers with Ansible (D3 and D5): Jenkins, Prometheus and Grafana on the DevOps EC2, and node_exporter on all three servers (DevOps, frontend, backend). Running the playbook twice changes nothing the second time (idempotent).

Related repos: `abdullah-infra` (servers), `abdullah-frontend`, `abdullah-backend`. See the architecture diagram in `abdullah-infra/docs/architecture.png`.

## Layout
- `site.yml` top-level playbook, `ansible.cfg`, `inventory/hosts.ini`, `group_vars/`
- Roles: `common` (Java 21, Git, rsync, AWS CLI v2, Terraform), `jenkins`, `prometheus`, `grafana`, `node_exporter`
- `roles/grafana/files/node-exporter-full-dashboard.json` the exported Grafana dashboard (CPU, memory, disk, network per server)

## Design choices
- Jenkins, Prometheus, Grafana and node_exporter run as **systemd services from apt packages** (no Docker).
- Jenkins: setup wizard disabled, admin user created by an init Groovy script, plugins installed with the Jenkins CLI (git, pipeline, pipeline-stage-view, credentials-binding, ssh-agent, aws-credentials, github, prometheus).
- Prometheus: scrape config and alert rules are templated. Scrape jobs are built from the inventory groups (devops, frontend, backend). Alerts: `InstanceDown` (target down for 1 minute) and `HighCPU` (above 80% for 5 minutes).
- Grafana: the Prometheus data source and the Node Exporter Full dashboard (ID 1860) are provisioned by Ansible. Pick the server with the **Job** dropdown.
- The app servers allow SSH only from the DevOps EC2, so Ansible reaches them through it (`ProxyCommand` in `inventory/hosts.ini`).

## Prerequisites (controller, WSL Ubuntu)
- `sudo apt install -y ansible`
- SSH key `~/.ssh/abdullah-devops-key.pem`
- Run from a folder inside WSL, not `/mnt/d` (Ansible ignores `ansible.cfg` in world-writable folders)
- Update the IPs in `inventory/hosts.ini` (DevOps EC2 from the AWS CLI script, frontend/backend from `terraform output`)

## Secrets (Ansible Vault)
```bash
cp group_vars/devops/vault.yml.example group_vars/devops/vault.yml
nano group_vars/devops/vault.yml     # set the two passwords below
ansible-vault encrypt group_vars/devops/vault.yml
echo '<your vault password>' > .vault_pass && chmod 600 .vault_pass   # .vault_pass is gitignored
```
`vault.yml` is committed **encrypted** only.

## How to run
```bash
ansible-playbook site.yml                                   # everything
ansible-playbook site.yml                                   # second run: changed=0
ansible app -m ping                                         # frontend + backend reachable?
ansible-playbook site.yml --tags prometheus,node_exporter   # after adding app hosts to the inventory
```
(Add `--ask-vault-pass` if you do not use `.vault_pass`.)

## Monitoring check (D5)
- Prometheus: `http://<devops-ip>:9090/classic/targets` shows devops, frontend, backend and prometheus all UP.
- Grafana: `http://<devops-ip>:3000`, dashboard **Node Exporter Full**.
- Alert test: `ansible frontend-ec2 -b -m systemd -a "name=prometheus-node-exporter state=stopped"`. The frontend target goes DOWN and `InstanceDown` fires after about a minute. Start the service again with `state=started`.

## Variables and credentials (names only)
`vault_jenkins_admin_password`, `vault_grafana_admin_password`
