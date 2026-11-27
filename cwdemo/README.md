# cwdemo: demo services for IBM Concert Workflows use cases

Playbooks run from Ansible Automation Platform to prepare a RHEL server for Concert Workflows demos (DNS record, firewall rule, certificate renewal, disk remediation, just-in-time access), and the `cwdemo` tool the workflows call.

| Playbook | Purpose |
|---|---|
| `bootstrap.yml` | Installs the demo services. `cwdemo_preflight_only: true` checks everything and changes nothing |
| `run-tool.yml` | Runs one `cwdemo` command (`cw_run_id`, `cwdemo_argv`); the JSON result is the job artifact `cwdemo_result` |
| `uninstall.yml` | Removes everything the bootstrap added |

Safe to run on a server used for other demos:
- It never changes the version of an installed package (checked before and after).
- It never runs while dnf or rpm is running.
- It never touches repos, sshd or the default firewall zone, never starts firewalld, and never reboots.
- Its services return by themselves after a reboot.

Playbooks target the inventory group `cwdemo`. Lab-specific values (for example `cwdemo_fw_sources`) are set as inventory variables, not here.
