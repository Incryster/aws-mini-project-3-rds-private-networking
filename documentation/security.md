# Security Design and Validation

## 1. Security Objectives

- Keep the RDS database off the public internet.
- Allow database access only from the application tier.
- Separate public entry, application, and database network tiers.
- Restrict administrative SSH access.
- Avoid storing credentials in source control.

## 2. Network Segmentation

The VPC uses separate subnet groups for public resources, private application resources, and private database resources. The RDS DB subnet group spans private subnets in two Availability Zones.

## 3. Security Group Design

| Security group | Intended purpose | Important rule |
|---|---|---|
| Web/bastion security group | Controlled administrative entry | SSH only from an approved administrator IP/CIDR |
| Application security group (`cloudtask-app-sg`) | Private application server | Allow required application traffic; allow SSH from the bastion security group |
| Database security group (`cloudtask-rds-sg`) | RDS MySQL | Allow TCP `3306` only from `cloudtask-app-sg` |

Use the actual configured application ports and administrator source CIDRs in the AWS console. Avoid opening SSH or MySQL to the entire internet.

## 4. RDS Protection

- RDS public accessibility is disabled.
- RDS is associated with a DB subnet group made from private subnets.
- The database security group limits inbound MySQL traffic to the application security group.
- No public inbound database rule is required for the application-to-database connection.

## 5. Bastion Host

The bastion host is the controlled SSH entry point for the private application instance. Restrict inbound SSH to a trusted source IP/CIDR and permit the application instance's SSH rule from the bastion security group rather than from the public internet.

## 6. Credentials

- Do not commit `.pem` private keys, passwords, database URLs, access keys, or tokens.
- Do not include real credentials in screenshots or documentation.
- Use a secure secret store or protected environment configuration for application database credentials.
- Rotate any credential that has been accidentally exposed.

## 7. Validation Evidence

The repository screenshots document the following checks:

- Bastion and private application EC2 instances are running.
- SSH access from the bastion to the private application instance works.
- MySQL client is installed.
- Network connectivity to the RDS endpoint is checked.
- Python database connector is installed.
- The Python database connection test succeeds.

## 8. Operational Cleanup

NAT Gateways, RDS Multi-AZ instances, and running EC2 instances can incur ongoing charges. Stop or delete resources that are no longer needed, after preserving any required project evidence and data.
