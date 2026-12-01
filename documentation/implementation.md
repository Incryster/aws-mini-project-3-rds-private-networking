# Implementation Notes

This document records the implementation sequence for the private RDS networking project.

## 1. Create the VPC

- Region: `ap-south-1`
- VPC CIDR: `10.0.0.0/16`
- Enable DNS resolution and DNS hostnames if required by the instances and RDS endpoint.

## 2. Create the Subnets

Create the public, private application, and private database subnets in `ap-south-1a` and `ap-south-1b` using the CIDR plan in [the architecture document](architecture/README.md).

Ensure that only the intended public subnet resources receive public IP addressing.

## 3. Configure Internet and Routing

- Attach an Internet Gateway to the VPC.
- Associate the public route table with the public subnets and add the default route to the Internet Gateway.
- Place the NAT Gateway in a public subnet and allocate an Elastic IP to it.
- Configure the private application route table's default route to the NAT Gateway, if private application resources require outbound internet access.
- Keep database subnet routing private; do not add a direct internet route to the database subnets.

## 4. Configure Security Groups

Use separate security groups for the bastion/web entry point, application server, and RDS database.

The database security group should allow inbound MySQL (`TCP 3306`) from the application security group only. Do not use `0.0.0.0/0` as the database source.

## 5. Create the RDS Database

- Engine: MySQL 8
- Database name: `cloudtask`
- Port: `3306`
- DB subnet group: private database subnets in two Availability Zones
- Public accessibility: disabled
- Deployment: Multi-AZ

Store credentials securely. Do not commit database usernames, passwords, connection strings, or secrets to Git.

## 6. Launch and Access EC2 Instances

- Launch the bastion host in a public subnet with a restrictive SSH ingress rule.
- Launch the application EC2 instance in a private application subnet.
- Permit SSH from the bastion security group to the application security group.
- Connect to the private instance through the bastion host.

## 7. Install Database Client and Connector

Install the MySQL command-line client on the private application instance to test database connectivity. Install the Python database connector used by the project.

## 8. Verify Connectivity

From the private application environment:

- Check DNS resolution of the RDS endpoint.
- Check network connectivity to the RDS endpoint on TCP `3306`.
- Test database authentication using securely supplied credentials.
- Run the Python connection test and confirm that the application can establish a database connection.

Do not place real passwords in shell history, screenshots, source files, or Git commits.
