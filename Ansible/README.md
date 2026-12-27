# Ansible Practical Test

Hands-on Ansible automation executed from an **AWS EC2 Control Node** (`ansible-control`) against **2 managed Linux nodes** (`node1` and `node2`) running Amazon Linux 2023[cite: 5].

---

## Connectivity Check (Ping)
Verified SSH and Ansible connectivity to both managed nodes using the inventory file.

```bash
ansible -i ~/inventory.ini managed_nodes -m ping
