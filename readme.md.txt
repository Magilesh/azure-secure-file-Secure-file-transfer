Secure File Transfer between Two Azure Virtual Machines

 Project Overview:

This project demonstrates secure file transfer between two Azure Virtual Machines (VMs) created in the same Virtual Network (VNet).
The connection between the VMs was established using SSH commands, and a text file was securely copied from VM1 to VM2 using SCP (Secure Copy Protocol).

Learning Objectives:

Understand how to establish connectivity between VMs in the same VNet

Configure SSH access securely without exposing credentials

Transfer files between VMs using SCP commands

Strengthen Azure networking and Linux command-line skills


steps Performed

Created two Linux Virtual Machines (VM1 and VM2) in the same Azure Virtual Network.

Configured NSG (Network Security Group) to allow inbound SSH traffic (Port 22).

Connected to VM1 using SSH from Git Bash:

ssh azureuser@<VM1_Public_IP>


Established secure SSH connection from VM1 to VM2 using private IP:

ssh azureuser@<VM2_Private_IP>


Copied a text file securely from VM1 to VM2 using SCP:

scp testfile.txt azureuser@<VM2_Private_IP>:/home/azureuser/


Verified the file transfer by accessing the text file in VM2:

cat testfile.txt




 Technologies Used:

Microsoft Azure

Azure Virtual Machines (Linux/Ubuntu)

Virtual Network (VNet)

SSH (Secure Shell)

SCP (Secure Copy Protocol)

Network Security Group (NSG)

📁 Folder Structure
Secure File Transfer between VMs/
│
├── screenshots/           # Screenshots of setup and commands
├── testfile.txt           # The transferred file
└── README.md              # Project documentation

 Outcome:

✅ Successfully established a secure connection between two Azure VMs
✅ Transferred files within the same VNet using SCP commands
✅ Gained practical knowledge of Azure networking and Linux-based secure connections