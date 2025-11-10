# 🚀 Terraform User Data Demonstration

This project demonstrates how to use **Terraform** to provision an **AWS EC2 instance** running **Nginx** with a custom HTML page deployed using **user_data**.  
It also includes essential networking components like a VPC, subnet, route table, and security groups.

---

## 🧠 Project Overview

Terraform automates the setup of the following AWS resources:
- **VPC** – Creates an isolated virtual network.
- **Subnet** – Defines a public subnet within the VPC.
- **Internet Gateway & Route Table** – Allows internet access for instances.
- **Security Group** – Enables inbound SSH (port 22) and HTTP (port 80) access.
- **EC2 Instance** – Launches an Ubuntu instance with Nginx installed and serves a custom HTML page.

The Nginx server hosts an `index.html` file (included in this repo) that demonstrates how to deploy content using `user_data`.

---

## 🧩 Project Structure

Terraform_Project/
│
├── main.tf                # Main infrastructure configuration (VPC, EC2, Security Group)
├── variables.tf           # Variables such as region, instance type, and key name
├── provider.tf            # AWS provider configuration
├── outputs.tf             # Useful outputs like instance public IP and web URL
├── index.html             # Custom HTML file served by Nginx
├── .gitignore             # Files and folders excluded from version control
└── README.md              # Project documentation

---

## ⚙️ Prerequisites

Make sure you have the following installed and configured:
- [Terraform](https://developer.hashicorp.com/terraform/downloads) (v1.5 or later)
- [AWS CLI](https://aws.amazon.com/cli/) configured with valid credentials (`aws configure`)
- An existing **EC2 Key Pair** in AWS (`key_name` must match)

---

## 🚀 Usage

### 1️⃣ Initialize Terraform
```bash
terraform init

2️⃣ Review the plan
terraform plan

3️⃣ Apply the configuration
terraform apply

Type yes when prompted.
After a few minutes, Terraform will deploy:


A new VPC and subnet


A running EC2 instance with Nginx installed


A security group with SSH/HTTP access



🌐 Access the Web Server
After deployment, Terraform will output:


Instance Public IP


Web URL


You can visit the web page in your browser:
http://<instance_public_ip>

You should see the custom HTML page defined in index.html.

🧹 Cleanup
To destroy all resources and avoid AWS charges:
terraform destroy

Type yes when prompted.

📁 Notes


The .gitignore file ensures local Terraform files (.terraform/, *.tfstate, etc.) are not pushed to GitHub.


The HTML file is injected into Nginx automatically using Terraform’s user_data script.


This project is intended for demonstration and learning purposes.



✨ Author
Sheikh Shadaab (shadaab-29)
🔗 GitHub Repository

🛡️ License
This project is open source under the MIT License.

---

