# azure-linux-ssh-lab

# Azure Linux SSH Lab

## Overview
In this lab, I created and configured a Linux virtual machine in Microsoft Azure and connected to it remotely using SSH through PowerShell.

This project helped me understand the basics of:
- Cloud virtual machines
- Linux environments
- SSH remote access
- Basic Linux commands
- Azure infrastructure setup

---

## Azure Configuration

- Resource Group: UK West
- VM Region: UK West
- Operating System: Ubuntu Server 22.04 LTS
- Authentication Method: Username and Password
- Remote Access: SSH (Port 22)

---

## SSH Connection

I connected to the VM using PowerShell with the SSH command provided by Azure.
<img width="1246" height="971" alt="Screenshot 2026-05-11 120720" src="https://github.com/user-attachments/assets/4bdd1823-3348-47ba-b17e-629842af824c" />
<img width="1111" height="1011" alt="Screenshot 2026-05-11 120311" src="https://github.com/user-attachments/assets/0e3ee1d7-6ab9-48b4-b633-5d6ff57580a3" />
<img width="897" height="153" alt="Screenshot 2026-05-11 114226" src="https://github.com/user-attachments/assets/ef2582bf-0b13-4017-8c26-bf861b8c804a" />
<img width="1228" height="927" alt="Screenshot 2026-05-11 113633" src="https://github.com/user-attachments/assets/e8878c08-59e7-4663-b6f6-90baf9fb1f58" />


---

## Resource Cleanup

After completing the lab, I properly shut down and cleaned up all Azure resources to avoid unnecessary cloud charges.

Actions performed:
- Stopped the virtual machine
- Deleted the virtual machine
- Deleted the resource group and associated resources

This helped me understand the importance of cloud resource management and cost control in Azure environments.
