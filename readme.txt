# PrestaShop Deployment on AWS

A cloud deployment of [PrestaShop 8.1.7](https://www.prestashop.com/en) — an open-source e-commerce platform — hosted on Amazon Web Services using a two-tier architecture with separate application and database servers.

**Prepared by:** Israel BABATOMIWA Joshua  
**Date:** May 2026

---

## 🌐 Live URL

```
http://ec2-54-198-44-69.compute-1.amazonaws.com/prestashop/index.php
```

**Admin Panel:**
```
http://ec2-54-198-44-69.compute-1.amazonaws.com/prestashop/admin
```

---

## 🏗️ Architecture

```
Internet
    │
    ▼
┌─────────────────────────────────┐
│  EC2 Instance (t3.micro)        │
│  Ubuntu Server 24.04 LTS        │
│  Apache2 + PHP + PrestaShop     │
│  Public IP: 54.198.44.69        │
└────────────────┬────────────────┘
                 │ Port 3306 (internal)
                 ▼
┌─────────────────────────────────┐
│  RDS Instance (db.t3.micro)     │
│  MySQL — prestashop-db          │
│  Publicly Accessible: No        │
│  Region: us-east-1d             │
└─────────────────────────────────┘
```

> The database is hosted on a **completely separate server** from the application — satisfying the core architecture requirement.

---

## ⚙️ Stack

| Layer | Technology |
|---|---|
| Cloud Provider | Amazon Web Services (AWS Free Tier) |
| Region | US East — N. Virginia (`us-east-1`) |
| Application Server | EC2 t3.micro |
| Operating System | Ubuntu Server 24.04 LTS |
| Web Server | Apache2 |
| Runtime | PHP 8.x |
| E-commerce Platform | PrestaShop 8.1.7 |
| Database Server | Amazon RDS db.t3.micro |
| Database Engine | MySQL (Community) |

---

## 🚀 Deployment Steps

### 1. Launch EC2 Instance
- AMI: Ubuntu Server 24.04 LTS (64-bit x86)
- Instance type: `t3.micro`
- Security group inbound rules: ports `22`, `80`, `443` open to `0.0.0.0/0`

### 2. Launch RDS Instance
- Engine: MySQL
- Template: Free Tier
- Instance class: `db.t3.micro`
- Initial database name: `prestashop`
- Public access: **Disabled**
- Connected to EC2 via AWS automatic integration (auto-configures security groups)

### 3. Install Dependencies on EC2

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Apache, PHP and required extensions
sudo apt install apache2 php php-mysql php-curl php-gd php-intl \
php-mbstring php-xml php-zip php-bcmath unzip -y

# Enable URL rewriting
sudo a2enmod rewrite
sudo systemctl restart apache2
```

### 4. Download and Deploy PrestaShop

```bash
cd /tmp
wget https://github.com/PrestaShop/PrestaShop/releases/download/8.1.7/prestashop_8.1.7.zip

sudo unzip prestashop_8.1.7.zip -d /var/www/html/prestashop
sudo unzip /var/www/html/prestashop/prestashop.zip -d /var/www/html/prestashop/

sudo chown -R www-data:www-data /var/www/html/prestashop
sudo chmod -R 755 /var/www/html/prestashop
```

### 5. Run Web Installer

Navigate to:
```
http://<your-ec2-public-dns>/prestashop
```

On the **Database Configuration** screen enter:

| Field | Value |
|---|---|
| Server address | `<your-rds-endpoint>.rds.amazonaws.com` |
| Database name | `prestashop` |
| Login | `admin` |
| Tables prefix | `ps_` |

### 6. Post-Installation Cleanup

```bash
# Remove install directory (required for security)
sudo rm -rf /var/www/html/prestashop/install
```

---

## 🔐 Security Configuration

| Rule | Detail |
|---|---|
| RDS not publicly accessible | Database can only be reached from within the VPC |
| EC2-to-RDS security group | Auto-configured by AWS on port 3306 |
| Install folder removed | Prevents unauthorised reinstallation |
| SSH access | Port 22 open (restrict to your IP in production) |

---

## 💡 Key Configuration Decisions

**Why Ubuntu 24.04 LTS?**  
Most stable Free Tier-compatible LTS release available. Ubuntu 26.04 was too new; the 22.04 listing available only came bundled with SQL Server (paid).

**Why separate RDS instead of local MySQL?**  
Assignment requirement and cloud best practice. Isolating the database layer improves security and allows each tier to scale independently.

**Why Connect EC2 to RDS during creation?**  
AWS automatically sets up the VPC security group rules, reducing manual configuration steps and the risk of misconfiguration.

---

## ⚠️ Important Notes

- This deployment uses **AWS Free Tier** — stay within Free Tier limits to avoid charges
- **Stop instances after use** to preserve Free Tier hours:
  - EC2: Instance State → Stop
  - RDS: Actions → Stop temporarily
- The store URL uses HTTP (not HTTPS) — for production, attach an SSL certificate via AWS Certificate Manager and configure a domain

---

## 📁 Project Files

```
├── README.md                                          ← This file
└── PrestaShop_Documentation_Israel_BABATOMIWA_Joshua.docx  ← Full implementation report with screenshots
```

---

## 👤 Author

**Israel BABATOMIWA Joshua**  
Cybersecurity Professional | AWS Cloud Deployment  
May 2026