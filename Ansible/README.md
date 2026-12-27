# Ansible Practical Test

Hands-on Ansible automation executed from an **AWS EC2 Control Node** (`ansible-control`) against **2 managed Linux nodes** (`node1` and `node2`) running Amazon Linux 2023.

---

## Project Structure

```text
ansible/
├── README.md
├── requirements.yml
├── q1_apache.yml
├── q2_users.yml
├── q3_packages.yml
├── q4_custom_index.yml
├── q5_disk_usage.yml
├── q6_os_webserver.yml
├── q7_users_vars_play.yml
├── q8_apache_custom.yml
├── q9_external_vars.yml
├── q10_register.yml
├── q11_firewall.yml
├── q12_aws_ec2.yml
├── q13_users_groups_collection.yml
├── q14_aws_s3.yml
├── Screenshots/
│   ├── Ping_Nodes.png
│   ├── Q1.png
│   ├── Q2.png
│   ├── Q3.png
│   ├── Q4.png
│   ├── Q5.png
│   ├── Q6.png
│   ├── Q7.png
│   ├── Q8.png
│   ├── Q9.png
│   ├── Q10.png
│   ├── Q11.png
│   ├── Q12.png
│   ├── Q12-Output.png
│   ├── Q13.png
│   ├── Q14.png
│   ├── Q14-Output.png
│   └── Q15.png
├── vars/
│   ├── q7_users_vars.yml
│   └── q9_packages_services.yml
└── q15_project/
    ├── ansible.cfg
    ├── inventory.ini
    ├── requirements.yml
    ├── vars/
    │   └── project_vars.yml
    ├── files/
    │   └── index.html
    └── site.yml
```

---

## Connectivity Check (Ping)

Verified SSH and Ansible connectivity to both managed nodes using the inventory file.

```bash
ansible -i ~/inventory.ini managed_nodes -m ping
```

![Ansible Ping](Screenshots/Ping_Nodes.png)

---

## Section 1 – Ansible Playbooks

### 1. Install and Enable Apache HTTP Server (`q1_apache.yml`)
Installs `httpd` and ensures the service is started and enabled at boot on both managed nodes.

![Q1 Apache](Screenshots/Q1.png)

### 2. Create Three Users with Different Login Shells (`q2_users.yml`)
Creates `devuser1` (`/bin/bash`), `devuser2` (`/bin/sh`), and `svcuser3` (`/sbin/nologin`).

![Q2 Users](Screenshots/Q2.png)

### 3. Install Common Utility Packages (`q3_packages.yml`)
Installs `git`, `vim`, `wget`, and `tree` (`curl-minimal` is preinstalled on Amazon Linux 2023).

![Q3 Packages](Screenshots/Q3.png)

### 4. Configure Apache with Custom `index.html` (`q4_custom_index.yml`)
Deploys a custom landing page displaying the hostname and restarts `httpd` via handler.

![Q4 Custom Index](Screenshots/Q4.png)

### 5. Check Disk Utilization (`q5_disk_usage.yml`)
Runs `df -h` on managed nodes and saves each report to the control node using `delegate_to: localhost`.

![Q5 Disk Usage](Screenshots/Q5.png)

---

## Section 2 – Ansible Variables

### 6. OS-Based Web Server Installation (`q6_os_webserver.yml`)
Uses variables to map `RedHat` (`httpd`) and `Debian` (`apache2`) web servers dynamically.

![Q6 OS Webserver](Screenshots/Q6.png)

### 7. Create Five Users from External Variable File (`q7_users_vars_play.yml`)
Creates `engineering`, `operations`, and `security` groups and five users (`alice`, `bob`, `charlie`, `diana`, `eve`) defined in `vars/q7_users_vars.yml`.

![Q7 Users Vars](Screenshots/Q7.png)

### 8. Apache with Custom Port and Document Root (`q8_apache_custom.yml`)
Configures Apache to listen on port `8080` with document root `/var/www/custom_site` and a custom `index.html`.

![Q8 Apache Custom](Screenshots/Q8.png)

### 9. Install Packages and Services via External Variable File (`q9_external_vars.yml`)
Installs packages and enables `httpd` and `chronyd` using `vars/q9_packages_services.yml`.

![Q9 External Vars](Screenshots/Q9.png)

### 10. Registered Variables (`q10_register.yml`)
Captures `uptime` output using `register` and prints it with `ansible.builtin.debug`.

![Q10 Register](Screenshots/Q10.png)

---

## Section 3 – Ansible Collections

### 11. Manage Firewall Rules (`q11_firewall.yml`)
Uses `ansible.posix.firewalld` to allow `http` and `https` traffic permanently and immediately.

![Q11 Firewall](Screenshots/Q11.png)

### 12. Launch AWS EC2 Instance (`q12_aws_ec2.yml`)
Uses `amazon.aws.ec2_instance` to launch a new `t2.micro` EC2 instance (`i-0f1b6b26e4e042d78`) in `ap-south-1`.

![Q12 EC2 Playbook](Screenshots/Q12.png)
![Q12 EC2 Output](Screenshots/Q12-Output.png)

### 13. Manage Users, Groups, and Sysctl (`q13_users_groups_collection.yml`)
Creates the `ops` group and `opsuser`, and configures `net.ipv4.ip_forward` via `ansible.posix.sysctl`.

![Q13 Users Groups Collection](Screenshots/Q13.png)

### 14. Manage AWS S3 Bucket (`q14_aws_s3.yml`)
Uses `amazon.aws.s3_bucket` to create `ved-ansible-practical-bucket-2026` in `ap-south-1`.

![Q14 S3 Playbook](Screenshots/Q14.png)
![Q14 S3 Output](Screenshots/Q14-Output.png)

### 15. Complete Automation Project (`q15_project/`)
Combines collections, external variables, and playbooks to install Apache and `firewalld`, create three project users (`appuser1`, `appuser2`, `appuser3`), open ports `80/tcp` and `443/tcp`, deploy `index.html`, and restart the web server on both managed nodes.

![Q15 Complete Project](Screenshots/Q15.png)

---

## Execution

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook q1_apache.yml
ansible-playbook q2_users.yml
ansible-playbook q3_packages.yml
ansible-playbook q4_custom_index.yml
ansible-playbook q5_disk_usage.yml
ansible-playbook q6_os_webserver.yml
ansible-playbook q7_users_vars_play.yml
ansible-playbook q8_apache_custom.yml
ansible-playbook q9_external_vars.yml
ansible-playbook q10_register.yml
ansible-playbook q11_firewall.yml
ansible-playbook q12_aws_ec2.yml
ansible-playbook q13_users_groups_collection.yml
ansible-playbook q14_aws_s3.yml
ansible-playbook q15_project/site.yml
```
