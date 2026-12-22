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

Resources: https://docs.ansible.com/projects/ansible/latest/getting_started/introduction.


-------------------------
Over with the crash course, now to the real Shit!

Getting started:

Ansible automates the mangement of remote Systems and it needs 2 Nodes and 1 Inventory.

1. Control Node
System to run ansible commands
2. Inventory
Describe your host deployments / list of managed nodes
3. Manged node
A remote system/host ansible controls

Resources: https://docs.ansible.com/projects/ansible/latest/getting_started/index.html

Inventory
https://docs.ansible.com/projects/ansible/latest/getting_started/get_started_inventory.html
https://docs.ansible.com/projects/ansible/latest/inventory_guide/intro_inventory.html