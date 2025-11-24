# 🚀 Ansible Multi-Server Automation Project

This project demonstrates how I automated the setup of multiple AWS EC2 Ubuntu servers using Ansible. The automation covers the full workflow — installing Ansible, SSH setup, inventory configuration, ad-hoc commands, and deploying Nginx + a static webpage. Everything from installation to deployment is documented here.

## 📌 Project Architecture

ansible-master: Control node running Ansible  
server-1: Serves default Nginx web page  
server-2: Serves default Nginx web page  
server-3: Hosts a custom static HTML webpage  

All servers are Ubuntu EC2 instances.

## 📌 1. Installing Ansible on the Control Node

sudo apt update  
sudo apt install -y software-properties-common  
sudo add-apt-repository --yes --update ppa:ansible/ansible  
sudo apt install -y ansible  
ansible --version  

## 📌 2. Creating SSH Key Directory

mkdir ~/keys  

## 📌 3. Uploading PEM Key From Local Machine to EC2

From Windows PowerShell:  
scp -i "ansible-master-key-demo.pem" ansible-master-key-demo.pem ubuntu@<PUBLIC_IP_OF_MASTER>:/home/ubuntu/keys  

Fix permissions:  
chmod 600 ~/keys/ansible-master-key-demo.pem  

## 📌 4. Configuring Ansible Inventory File

sudo nano /etc/ansible/hosts  

Add:

[servers]  
server_1 ansible_host=3.27.15.217  
server_2 ansible_host=3.27.16.127  

[prd]  
server_3 ansible_host=13.210.145.209  

[all:vars]  
ansible_user=ubuntu  
ansible_python_interpreter=/usr/bin/python3  
ansible_ssh_private_key_file=/home/ubuntu/keys/ansible-master-key-demo.pem  

## 📌 5. Fixing SSH Host Key Verification

Temporary:  
export ANSIBLE_HOST_KEY_CHECKING=False  

Permanent:  
echo 'export ANSIBLE_HOST_KEY_CHECKING=False' >> ~/.bashrc  
source ~/.bashrc  

## 📌 6. Testing Connectivity

ansible servers -m ping  
Expected: "ping": "pong"  

## 📌 7. Running Ad-Hoc Commands

ansible servers -a "free -h"  
ansible servers -a "uname -a"  
ansible servers -a "df -h"  
ansible servers -b -a "systemctl restart nginx"  

## 📌 8. Playbooks Used in This Project

All playbooks are included in the GitHub repository:
install_nginx_play.yml  
deploy_static_page_play.yml  
date_play.yml  
index.html  

(Playbook content intentionally excluded from README.)

## 📌 9. Static Webpage (index.html)

A modern HTML/CSS static webpage was deployed on server-3.  
This file is available in the repository as index.html.

## 📌 10. Deployment Results

Server 1 → Default Nginx page  
Server 2 → Default Nginx page  
Server 3 → Custom static HTML site deployed via Ansible  

## 📌 11. Repository Structure

ansible-multi-server-nginx-deployment/  
├── install_nginx_play.yml  
├── deploy_static_page_play.yml  
├── date_play.yml  
├── index.html  
└── README.md  

## 📌 What I Learned

- Installing and configuring Ansible  
- SSH key authentication for EC2  
- Creating and managing inventory groups  
- Running ad-hoc Ansible commands  
- Automating Nginx installation  
- Deploying static HTML content  
- Managing multiple servers with a single control node  
- Debugging SSH, key permissions, and Ansible issues 
