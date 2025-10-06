# 🧩 OpenTofu Installation Guide (Ubuntu/Linux)

## 📘 Overview

**OpenTofu** is an open-source Infrastructure-as-Code (IaC) tool, forked from HashiCorp's Terraform.  
It allows you to define, provision, and manage infrastructure safely and efficiently using code.

This guide explains how to **install OpenTofu**, verify the installation, and **launch an AWS EC2 instance** using it.

---

## ⚙️ 1. Prerequisites

Ensure your system has:
- Ubuntu 20.04+ / Linux x86_64
- `wget` and `unzip` utilities
- AWS credentials configured (`aws configure`)

Install prerequisites if missing:
```bash
sudo apt update
sudo apt install -y wget unzip
```

---

## 📥 2. Download OpenTofu Binary

Create a working directory:
```bash
mkdir ~/Desktop/opentofu
cd ~/Desktop/opentofu
```

Download the latest release (e.g., v1.10.0):
```bash
wget https://github.com/opentofu/opentofu/releases/download/v1.10.0/tofu_1.10.0_linux_amd64.zip
```

> 💡 You can always check for newer versions here:  
> https://github.com/opentofu/opentofu/releases

---

## 🗜️ 3. Extract and Install

Unzip the package:
```bash
unzip tofu_1.10.0_linux_amd64.zip
```

Move the binary to your system PATH:
```bash
sudo mv tofu /usr/local/bin/
```

---

## 🧩 4. Verify Installation

Check version:
```bash
tofu version
```

Expected output:
```
OpenTofu v1.10.0
on linux_amd64
```

Check installation path:
```bash
which tofu
```
Output:
```
/usr/local/bin/tofu
```

---

## 🧱 5. Initialize a Sample AWS Project

Create a demo directory:
```bash
mkdir ~/Desktop/tofu-aws-demo
cd ~/Desktop/tofu-aws-demo
```

Create `main.tf`:
```hcl
provider "aws" {
  region = "ap-south-1"
}

resource "aws_instance" "demo_ec2" {
  ami           = "ami-0dee22c13ea7a9a67"   # Ubuntu 22.04 (Mumbai)
  instance_type = "t2.micro"

  tags = {
    Name = "OpenTofu-EC2"
  }
}
```

---

## ⚙️ 6. Initialize OpenTofu

Run:
```bash
tofu init
```

This downloads the required AWS provider plugin and sets up the working directory.

---

## 🔍 7. Plan and Apply

Preview changes:
```bash
tofu plan
```

Apply the infrastructure:
```bash
tofu apply
```

Type `yes` to confirm.  
After a few seconds, your EC2 instance will be created.

---

## 🧹 8. Clean Up Resources

To destroy created infrastructure:
```bash
tofu destroy
```

---

## 🧠 Notes

| Command | Description |
|----------|--------------|
| `tofu init` | Initialize working directory |
| `tofu plan` | Show changes before applying |
| `tofu apply` | Apply and create infrastructure |
| `tofu destroy` | Tear down infrastructure |
| `tofu fmt` | Format configuration files |
| `tofu validate` | Validate configuration syntax |

---

## 🧩 Optional: Install via Snap

If you prefer an easier installation:
```bash
sudo snap install opentofu
```

Then verify:
```bash
opentofu version
```

---

## ⚖️ 9. Terraform vs OpenTofu (Quick Summary)

| Feature | Terraform | OpenTofu |
|----------|------------|----------|
| Owner | HashiCorp | Linux Foundation |
| License | BSL (restrictive) | MPL 2.0 (open-source) |
| Stability | Mature, widely used | New but stable |
| Cost | Paid for enterprise | Free & open |
| Ecosystem | Terraform Cloud | Community-driven |
| Command | `terraform` | `tofu` |

---

## 🏁 Summary

✅ Installed OpenTofu  
✅ Verified installation  
✅ Deployed AWS EC2 instance  
✅ Learned Terraform compatibility  

> **OpenTofu** = Fully open-source, Terraform-compatible, and community-driven infrastructure automation tool.

---

**Author:** Deepak Kushwaha  
**Last Updated:** October 2025  
**Version:** 1.10.0  
