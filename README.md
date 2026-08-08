# AWS VPC and EC2 Web Server

A cloud networking project built using Amazon VPC and Amazon EC2.

The project demonstrates the design and deployment of a custom AWS network with public and private subnets, internet and NAT connectivity, route table configuration, network security controls, and an Apache web server hosted on Amazon EC2.

## Architecture

![AWS VPC and EC2 Web Server Architecture](architecture/aws-vpc-ec2-web-server-architecture.png)


## Project Overview

This project implements a custom Amazon VPC architecture for hosting an internet-facing web server on Amazon EC2.

The VPC uses the `10.0.0.0/16` CIDR block and separates resources across public and private subnets. Public subnets provide network space for internet-facing resources through an Internet Gateway, while private subnets provide isolated network space for resources that do not require direct inbound internet access.

A NAT Gateway provides outbound internet connectivity for resources placed in private subnets without making those resources directly accessible from the internet.

An Amazon S3 Gateway Endpoint was also added to provide private connectivity between resources in the VPC and Amazon S3. Although it is not required by the current web server deployment, it provides infrastructure for future use cases such as application log storage, exported monitoring data, backups, or other project files.

The web server is deployed using an Amazon Linux 2023 EC2 instance running Apache HTTP Server. A dedicated security group permits inbound HTTP traffic on TCP port `80`, while outbound traffic is restricted to HTTP and HTTPS rather than allowing unrestricted outbound access.


## Technologies Used

- **Amazon VPC** – Isolated virtual network used to host the project infrastructure.
- **Amazon EC2** – Compute instance used to host the web server.
- **Amazon Linux 2023** – Operating system used by the EC2 instance.
- **Apache HTTP Server** – Web server used to serve the application over HTTP.
- **Internet Gateway** – Provides internet connectivity for resources in the public subnets.
- **NAT Gateway** – Provides outbound internet connectivity for resources in the private subnets.
- **Amazon VPC Route Tables** – Control routing for the public and private subnets.
- **Amazon VPC Security Groups** – Control inbound and outbound traffic for the EC2 web server.
- **Amazon S3 Gateway Endpoint** – Provides private connectivity between the VPC and Amazon S3.


## Implementation

### 1. Amazon VPC Deployment

The network was deployed using Amazon VPC in the `us-west-2` region. The VPC Wizard was used to create the initial VPC infrastructure, including public and private subnets, route tables, an Internet Gateway, and a NAT Gateway.

The VPC was configured with the following settings:

- **VPC:** `Lab VPC`
- **IPv4 CIDR:** `10.0.0.0/16`
- **IPv6:** Disabled
- **Tenancy:** Default
- **Initial public subnet:** `Public Subnet 1` – `10.0.0.0/24`
- **Initial private subnet:** `Private Subnet 1` – `10.0.1.0/24`
- **Public route table:** `Public Route Table`
- **Private route table:** `Private Route Table`
- **Internet Gateway:** Enabled
- **NAT Gateway:** Enabled
- **S3 Gateway Endpoint:** Enabled
- **DNS hostnames:** Enabled
- **DNS resolution:** Enabled

#### Network Configuration

The VPC was initially created with one public subnet and one private subnet. The public subnet uses a route to the Internet Gateway for internet connectivity, while the private subnet is separated from direct inbound internet access.

A NAT Gateway was provisioned to provide outbound internet connectivity for resources placed in the private subnet without requiring those resources to have public IP addresses.

#### S3 Gateway Endpoint

In addition to the core lab architecture, an Amazon S3 Gateway Endpoint was added to provide private connectivity between the VPC and Amazon S3 without requiring S3-bound traffic to traverse the public internet or NAT Gateway.

The endpoint provides infrastructure for future expansion, such as storing application logs, exported monitoring data, backups, or other application files in Amazon S3.

#### Deployment

After completing the configuration, the `Lab VPC` was created successfully with the initial public and private networking infrastructure, routing components, Internet Gateway, NAT Gateway, and S3 Gateway Endpoint.

Detailed deployment screenshots are available in the `screenshots/01-create-vpc/` directory.


### 2. Additional Subnet Deployment

The VPC was expanded by creating a second public subnet and a second private subnet in a second Availability Zone.

The purpose of the additional subnets was to extend the network across multiple Availability Zones, providing the network foundation for deploying highly available resources in the future. If resources are distributed across Availability Zones, an application can be designed to remain available if resources in one Availability Zone experience a failure.

The additional subnets were created inside the existing `Lab VPC` using non-overlapping CIDR blocks within the VPC's `10.0.0.0/16` address range.

The additional subnets were configured with the following settings:

- **Public Subnet 2:** `10.0.2.0/24`
- **Private Subnet 2:** `10.0.3.0/24`
- **VPC:** `Lab VPC`
- **IPv4 VPC CIDR:** `10.0.0.0/16`
- **Availability Zone selection:** No preference
- **IPv6:** Not configured

#### Public Subnet 2

`Public Subnet 2` was created using the `10.0.2.0/24` CIDR block to provide an additional public network segment in the VPC.

This subnet can be used for internet-facing resources deployed in a second Availability Zone as part of a highly available architecture.

#### Private Subnet 2

`Private Subnet 2` was created using the `10.0.3.0/24` CIDR block to provide an additional private network segment.

This subnet can be used for internal resources deployed in a second Availability Zone that should not receive direct inbound access from the internet.

#### Multi-AZ Network Design

Following the expansion, the `Lab VPC` contains four subnet CIDR ranges:

- **Public Subnet 1:** `10.0.0.0/24`
- **Private Subnet 1:** `10.0.1.0/24`
- **Public Subnet 2:** `10.0.2.0/24`
- **Private Subnet 2:** `10.0.3.0/24`

The additional public and private subnets extend the network design across multiple Availability Zones, providing the network foundation for future high-availability configurations such as load-balanced EC2 instances or Multi-AZ application components.

#### Verification

After creation, the additional subnets were successfully provisioned and displayed with an `Available` state in the Amazon VPC subnet inventory.

Detailed deployment screenshots are available in the `screenshots/02-create-additional-subnets/` directory.


### 3. Route Table and Subnet Associations

After creating the additional public and private subnets, the route table associations were updated so that each subnet uses the appropriate routing configuration.

Amazon VPC route tables determine where network traffic from a subnet is directed. The public subnets require the `Public Route Table` to provide internet connectivity through the Internet Gateway, while the private subnets use the `Private Route Table` to provide outbound internet connectivity through the NAT Gateway without exposing those subnets directly to the internet.

The subnet associations were configured as follows:

- **Public Route Table**
  - `Public Subnet 1` – `10.0.0.0/24`
  - `Public Subnet 2` – `10.0.2.0/24`

- **Private Route Table**
  - `Private Subnet 1` – `10.0.1.0/24`
  - `Private Subnet 2` – `10.0.3.0/24`

#### Public Route Table Association

`Public Subnet 2` was explicitly associated with the existing `Public Route Table`.

This ensures that both public subnets use the same public routing configuration, including the default route through the Internet Gateway for internet-bound traffic.

#### Private Route Table Association

`Private Subnet 2` was explicitly associated with the existing `Private Route Table`.

This ensures that both private subnets use the private routing configuration, where internet-bound traffic is directed through the NAT Gateway rather than directly through the Internet Gateway.

#### Routing Separation

After configuring the associations, the VPC maintains separate routing paths for public and private resources:

- Public subnet traffic can reach the internet through the **Internet Gateway**.
- Private subnet resources are not directly reachable from the internet.
- Private subnet outbound internet traffic can use the **NAT Gateway**.
- Both public subnets share the `Public Route Table`.
- Both private subnets share the `Private Route Table`.

This preserves the public/private network separation while extending the routing configuration to the additional subnets created for the multi-Availability Zone architecture.

#### Verification

The route table configuration was verified in the Amazon VPC console. Both the `Public Route Table` and `Private Route Table` showed two explicit subnet associations, confirming that all four project subnets were associated with their intended route tables.

Detailed configuration and verification screenshots are available in the `screenshots/03-associate-route-tables/` directory.


### 4. Web Security Group Configuration

A dedicated VPC security group was created to control network traffic for the EC2 web server.

Security groups act as stateful virtual firewalls for AWS resources. The `Web Security Group` was created inside the `Lab VPC` and configured to permit public HTTP access while restricting outbound connectivity to required web protocols.

The security group was configured with the following settings:

- **Security group name:** `Web Security Group`
- **Description:** `Enable HTTP access`
- **VPC:** `Lab VPC`

#### Inbound Traffic

The following inbound rule was configured:

- **Type:** HTTP
- **Protocol:** TCP
- **Port:** `80`
- **Source:** `0.0.0.0/0`
- **Description:** `Permit web requests`

This allows clients on the internet to send HTTP requests to the EC2 web server.

#### Outbound Traffic Hardening

Outbound connectivity was deliberately restricted rather than allowing unrestricted outbound traffic.

The following outbound rules were configured:

- **HTTP**
  - Protocol: TCP
  - Port: `80`
  - Destination: `0.0.0.0/0`

- **HTTPS**
  - Protocol: TCP
  - Port: `443`
  - Destination: `0.0.0.0/0`

This reduces the instance's outbound network exposure by limiting new outbound connections to standard HTTP and HTTPS traffic.

Restricting egress in this way provides an additional security control if the web server is compromised, since processes running on the instance cannot freely initiate connections using arbitrary destination ports.

#### Security Design

The resulting security group applies separate controls to inbound and outbound communication:

- Public web traffic is permitted through **HTTP on TCP port 80**.
- Outbound **HTTP on TCP port 80** is permitted.
- Outbound **HTTPS on TCP port 443** is permitted.
- Other new outbound connections are not permitted by the security group.
- Return traffic for permitted connections is automatically allowed because security groups are stateful.

This configuration follows a more restrictive outbound security model rather than relying on unrestricted egress.

#### Verification

The `Web Security Group` was created successfully inside the `Lab VPC` with one inbound permission entry and two outbound permission entries.

The security group is used to protect the EC2 web server deployed in the next stage of the project.

Detailed configuration and verification screenshots are available in the `screenshots/04-create-security-groups/` directory.


### 5. EC2 Web Server Deployment

An Amazon EC2 instance was deployed in the public network tier to host the web application.

The instance was launched in `Public Subnet 2` and assigned a public IPv4 address, allowing the web server to receive internet traffic through the VPC's Internet Gateway. The previously configured `Web Security Group` was attached to control inbound and outbound network access.

The EC2 instance was configured with the following settings:

- **Instance name:** `Web Server 1`
- **Operating system:** Amazon Linux 2023
- **Architecture:** 64-bit (x86)
- **Instance type:** `t3.micro`
- **VPC:** `Lab VPC`
- **Subnet:** `Public Subnet 2` – `10.0.2.0/24`
- **Public IPv4 address:** Enabled
- **Security group:** `Web Security Group`
- **Root storage:** 8 GiB EBS volume

#### Network Placement

`Web Server 1` was deployed into `Public Subnet 2`.

The subnet is associated with the `Public Route Table`, which provides a route to the Internet Gateway. Combined with the instance's public IPv4 address and the HTTP rule configured in the `Web Security Group`, this allows clients on the internet to access the web server over TCP port `80`.

#### Automated Web Server Configuration

EC2 user data was used to automatically configure the instance during its initial launch.

The bootstrap script installs Apache HTTP Server and the supporting packages required by the application, downloads the application files, extracts them into the Apache document root, and configures the HTTP service to start automatically.

```bash
#!/bin/bash
dnf install -y httpd wget unzip php
wget https://aws-tc-largeobjects.s3.us-west-2.amazonaws.com/CUR-TF-100-RESTRT-1/267-lab-NF-build-vpc-web-server/s3/lab-app.zip
mkdir -p /var/www/html
unzip lab-app.zip -d /var/www/html/
systemctl enable httpd
systemctl start httpd
```

Amazon Linux 2023 uses `dnf` for package management and `systemctl` for service management. The deployment therefore uses these commands rather than the older `yum`, `chkconfig`, and `service` commands.

#### Web Server Availability

After launch, the EC2 instance entered the `Running` state and successfully passed its EC2 status checks.

The application was then accessed using the instance's public DNS name. The successful HTTP response confirmed that:

- the EC2 instance was operational;
- Apache had been successfully installed and started by the user data script;
- the application files had been deployed to the web root;
- the public subnet routing configuration was functioning;
- the Internet Gateway provided the required internet path; and
- the `Web Security Group` permitted inbound HTTP traffic.

#### Verification

The deployed web application successfully returned the server metadata and current CPU load, confirming that the application was running on `Web Server 1` in `us-west-2a`.

Detailed deployment and verification screenshots are available in the `screenshots/05-create-webserver/` directory.


## Skills Demonstrated

- **Amazon VPC Design** – Designed and deployed a custom VPC using public and private subnets with non-overlapping CIDR ranges.
- **VPC Subnetting** – Created and configured public and private `/24` subnets within a `10.0.0.0/16` VPC address space.
- **AWS Route Tables** – Configured subnet associations to maintain separate routing paths for public and private network resources.
- **Internet and NAT Connectivity** – Configured an Internet Gateway for public connectivity and a NAT Gateway for outbound connectivity from private subnets.
- **Multi-AZ Network Design** – Extended the VPC with additional public and private subnets to provide a network foundation for future highly available workloads.
- **VPC Security Groups** – Configured stateful firewall rules to permit inbound HTTP traffic to the web server while controlling outbound connectivity.
- **Outbound Traffic Hardening** – Replaced unrestricted outbound access with explicit HTTP and HTTPS egress rules to reduce unnecessary network exposure.
- **Amazon S3 Private Connectivity** – Configured an S3 Gateway Endpoint to support private access to Amazon S3 and future use cases such as log storage, backups, and application files.
- **Amazon EC2 Deployment** – Launched and configured an Amazon Linux 2023 EC2 instance in a public subnet with public IPv4 connectivity.
- **Linux Web Server Administration** – Deployed and configured Apache HTTP Server on Amazon Linux 2023 using `dnf` and `systemctl`.
- **EC2 User Data Automation** – Automated package installation, application deployment, and Apache service configuration using an EC2 bootstrap script.
- **Cloud Network Validation** – Verified EC2 status checks, public DNS connectivity, HTTP access, subnet routing, and successful web application deployment.
