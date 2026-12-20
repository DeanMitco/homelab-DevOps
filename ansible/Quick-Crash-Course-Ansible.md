Ansible is an open-source tool for automation. This let's you automate virtually any task.

use cases for Ansible:
- Eliminate repetition and simplify workflows
- Manage and maintain system configuration
- Continuously deploy complex software
- Perform zero-downtime rolling updates

Ansible uses human-readable scripts for example "yaml". These "playbooks" automate tasks. The script contains the declaration of the desired local/remote state of a system.

Ansibles automation is designed around the following principles:

- Agent-less architecture
    Low maintenance overhead by avoiding the installation of additional software across IT infrastructure.
- Simplicity
    YAML syntax for code. Ansible is decentralized by using SSH with existing OS credentials to access remote machines.
- Scalability and flexibility
    Scale systems you automate through a modular design
    design supports:
        operating systems
        cloud platforms
        network devices
- Idempotence and predictability
    The system state of the playbook does not change even if the playbook runs multiple times.

Resources: https://docs.ansible.com/projects/ansible/latest/getting_started/introduction.html 