# 🔐 Private RDS Networking Using Amazon VPC, EC2 and Amazon RDS

**AWS Cloud Networking & Security Project | VPC · EC2 · RDS MySQL · Private Subnets · Bastion Host · NAT Gateway · Security Groups**

Designed and implemented a secure AWS network architecture hosting an application server and a private Amazon RDS MySQL database.

Configured a multi-tier VPC with public, private application, and private database subnets across two Availability Zones.

Used a bastion host for controlled SSH access to the private application server and configured security groups to allow database connectivity exclusively from the application tier.

## Project Overview

- **AWS Region:** `ap-south-1` (Mumbai)
- **VPC CIDR:** `10.0.0.0/16`
- **Availability Zones:** `ap-south-1a`, `ap-south-1b`
- **Database Engine:** MySQL 8
- **Database Name:** `cloudtask`
- **Database Port:** `3306`
- **Database Accessibility:** Private
- **Deployment:** Multi-AZ

## Architecture

![Private RDS Networking Architecture](architecture/architecture-diagram.png)

**Network Flow:**

Internet → Internet Gateway → Public Subnet → Bastion Host → Private Application EC2 → Private RDS MySQL

**Security Flow:**

- Public and private network tiers are separated using VPC subnets.
- Bastion host provides controlled SSH access to the private application server.
- Application EC2 connects to RDS through private networking.
- RDS security group allows MySQL traffic only from the application security group.
- RDS public accessibility is disabled.

## Project Screenshots

<details>
<summary><strong>1. VPC and Network Configuration</strong></summary>

Created a custom VPC and configured public, private application, and private database subnets across two Availability Zones.

**Network Configuration:**

- VPC CIDR: `10.0.0.0/16`
- Public subnets for internet-facing network resources.
- Private application subnets for EC2 workloads.
- Private database subnets for Amazon RDS.
- Internet Gateway attached to the VPC.
- NAT Gateway configured for private subnet outbound internet access.
- Public and private route tables configured.

**VPC Details:**

![VPC Details](screenshots/01-vpc-networking/01-vpc-details.png)

**Database Subnet 1:**

![Database Subnet 1](screenshots/01-vpc-networking/02-existing-db-subnet-1.png)

**Database Subnet 2:**

![Database Subnet 2](screenshots/01-vpc-networking/03-existing-db-subnet-2.png)

**Public Subnet:**

![Public Subnet](screenshots/01-vpc-networking/04-public-subnet.png)

**Private Application Subnet:**

![Private Application Subnet](screenshots/01-vpc-networking/05-private-app-subnet.png)

**Internet Gateway:**

![Internet Gateway](screenshots/01-vpc-networking/06-internet-gateway.png)

**NAT Gateway:**

![NAT Gateway](screenshots/01-vpc-networking/07-nat-gateway.png)

**Public Route Table:**

![Public Route Table](screenshots/01-vpc-networking/08-public-route-table.png)

**Private Application Route Table:**

![Private Application Route Table](screenshots/01-vpc-networking/09-private-app-route-table.png)

</details>

<details>
<summary><strong>2. Security Groups Configuration</strong></summary>

Created separate security groups for the bastion/web entry point, application server, and database.

**Security Group Design:**

- Web/Bastion Security Group: Controls administrative SSH access.
- Application Security Group: Controls private application server traffic.
- Database Security Group: Restricts MySQL access to the application security group.

**Web Security Group:**

![Web Security Group](screenshots/02-security-groups/01-web-security-group.png)

**Application Security Group:**

![Application Security Group](screenshots/02-security-groups/02-app-security-group.png)

**Database Security Group:**

![Database Security Group](screenshots/02-security-groups/03-db-security-group.png)

The database security group permits inbound TCP traffic on port `3306` only from the application security group.

</details>

<details>
<summary><strong>3. Amazon RDS MySQL Configuration</strong></summary>

Created an Amazon RDS MySQL database deployed within private database subnets.

**Database Configuration:**

- Engine: MySQL 8
- Database Name: `cloudtask`
- Port: `3306`
- DB Subnet Group: Private database subnets.
- Public Accessibility: Disabled.
- Deployment: Multi-AZ.

**DB Subnet Group:**

![DB Subnet Group](screenshots/03-rds-database/01-db-subnet-group.png)

**RDS Configuration:**

![RDS Configuration](screenshots/03-rds-database/02-rds-configuration.png)

**RDS Instance Available:**

![RDS Available](screenshots/03-rds-database/03-rds-available.png)

</details>

<details>
<summary><strong>4. EC2 Bastion Host and Private Application Server</strong></summary>

Launched a bastion host in a public subnet and a private application EC2 instance in a private subnet.

**EC2 Configuration:**

- Bastion host deployed in a public subnet.
- Application server deployed in a private application subnet.
- SSH access to the application server permitted through the bastion host.
- Private application server is not directly exposed to the internet.

**Bastion Security Group:**

![Bastion Security Group](screenshots/04-ec2-application/01-bastion-security-group.png)

**Bastion Instance Running:**

![Bastion Instance](screenshots/04-ec2-application/02-bastion-instance-running.png)

**Private Application Server Running:**

![Application Server](screenshots/04-ec2-application/03-app-server-running.png)

**SSH Access from Bastion to Private Application Server:**

![Bastion to Private App SSH](screenshots/04-ec2-application/05-bastion-to-private-app-ssh.png)

</details>

<details>
<summary><strong>5. Database Network Connectivity</strong></summary>

Installed the MySQL client on the private application server and tested network connectivity to the RDS database endpoint.

**MySQL Client Installation:**

![MySQL Client](screenshots/05-database-connectivity/01-mysql-client-installed.png)

**RDS Network Connectivity:**

![RDS Network Connectivity](screenshots/05-database-connectivity/02-rds-network-connectivity.png)

</details>

<details>
<summary><strong>6. Application-Level Database Connection and Security Testing</strong></summary>

Installed the Python MySQL connector and tested application-level connectivity with the private RDS database.

**Python Connector Installation:**

![Python Connector](screenshots/06-security-testing/01-python-connector-installed.png)

**Successful RDS Database Connection:**

![RDS Connection Success](screenshots/06-security-testing/08-rds-connection-success.png)

Verified that the application environment can establish a connection to the RDS database through private networking.

</details>

## What I Built

- Created a custom Amazon VPC.
- Configured public and private subnets across two Availability Zones.
- Attached an Internet Gateway.
- Configured a NAT Gateway.
- Created public and private route tables.
- Configured separate security groups for the bastion, application, and database tiers.
- Created a private DB subnet group.
- Deployed an Amazon RDS MySQL database.
- Disabled public accessibility for RDS.
- Launched a bastion EC2 instance.
- Launched a private application EC2 instance.
- Established SSH connectivity through the bastion host.
- Installed the MySQL client on the application server.
- Tested RDS network connectivity.
- Installed the Python database connector.
- Verified successful application-level database connectivity.

## Security Architecture

The project follows network segmentation and least-privilege access principles.

**Security Configuration:**

| Component | Security Implementation |
|---|---|
| VPC | Isolated AWS network |
| Public Subnets | Controlled public network access |
| Application Subnets | Private application workloads |
| Database Subnets | Private RDS deployment |
| Bastion Host | Controlled SSH entry point |
| Application Security Group | Restricts application server traffic |
| Database Security Group | Allows MySQL only from application SG |
| RDS | Public accessibility disabled |

**Database Security:**

- Database deployed in private subnets.
- No public database access.
- MySQL port `3306` restricted to the application security group.
- Separate security groups for each network tier.
- Administrative access through the bastion host.

## Testing Results

| Test | Result |
|---|---|
| VPC configuration | Successful |
| Public and private subnet configuration | Verified |
| Internet Gateway | Configured |
| NAT Gateway | Configured |
| Route table configuration | Verified |
| Bastion EC2 instance | Running |
| Private application EC2 instance | Running |
| Bastion-to-private-app SSH | Successful |
| MySQL client installation | Verified |
| RDS network connectivity | Verified |
| Python connector installation | Verified |
| Application-to-RDS connection | Successful |
| RDS public accessibility | Disabled |

## Technologies

`AWS VPC` `Amazon EC2` `Amazon RDS` `MySQL 8` `Security Groups` `Internet Gateway` `NAT Gateway` `Route Tables` `Bastion Host` `Private Subnets` `Python` `Linux`

## Repository Structure

```text
aws-mini-project-3-rds-private-networking/
│
├── architecture/
│   └── architecture-diagram.png
│
├── documentation/
│   ├── implementation.md
│   └── security.md
│
├── screenshots/
│   ├── 01-vpc-networking/
│   ├── 02-security-groups/
│   ├── 03-rds-database/
│   ├── 04-ec2-application/
│   ├── 05-database-connectivity/
│   └── 06-security-testing/
│
└── README.md
```

## Key Learning Outcomes

- Understanding AWS VPC networking and subnet segmentation.
- Configuring public and private route tables.
- Understanding Internet Gateway and NAT Gateway functionality.
- Deploying EC2 instances in public and private subnets.
- Using a bastion host for secure administrative access.
- Deploying Amazon RDS in private database subnets.
- Configuring security groups for tier-based access control.
- Understanding private application-to-database communication.
- Testing MySQL connectivity from an application server.
- Establishing application-level database connectivity using Python.

---

**Note:** Never commit database passwords, private SSH keys, access keys, or other sensitive credentials to the repository.
