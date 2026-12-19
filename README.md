# moiz-ansible

Configures the DevOps EC2 (Jenkins, Prometheus, Grafana) and installs Docker and node_exporter on the app servers.

## Roles

| Role | What it does |
|---|---|
| `common` | Java, Git, AWS CLI, Terraform, swap on small servers |
| `jenkins` | Jenkins, plugins, users, credentials and the three pipeline jobs, all as code |
| `docker` | Docker for builds and for running the apps |
| `prometheus` | Scrape configuration and alert rules |
| `grafana` | Prometheus data source, dashboard, instructor viewer account |
| `node_exporter` | Server metrics on port 9100 |

Prometheus, Grafana, Jenkins and node_exporter all run as systemd services. The dashboard JSON is `roles/grafana/files/servers.json`.

## Prerequisites

- Ansible with the `amazon.aws`, `ansible.posix` and `community.general` collections, plus `boto3`
- AWS credentials that can describe EC2 instances (the inventory finds servers by tag)
- `~/.ssh/moiz-devops-key.pem`, created by the `moiz-infra` script
- The vault password in `~/.config/moiz-hackathon/vault-pass`

## How to run

```bash
ansible-playbook site.yml --limit devops   # before Terraform has run
ansible-playbook site.yml --limit app      # after the infra pipeline
```

A second run reports `changed=0`.

## Secrets

Stored encrypted in `group_vars/devops/vault.yml`:

- `vault_jenkins_admin_password`
- `vault_jenkins_instructor_password`
- `vault_db_password`
- `vault_grafana_admin_password`
- `vault_grafana_instructor_password`

View them with `ansible-vault view group_vars/devops/vault.yml`.

## Alerts

`InstanceDown` (30 seconds), `HighCPU` (above 80% for 5 minutes) and `DiskAlmostFull` (above 85%). To test the first one, run `sudo systemctl stop prometheus-node-exporter` on a server and open `:9090/classic/alerts` (the Ubuntu package ships only the classic web UI).
