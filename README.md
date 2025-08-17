#  Ubuntu 24.04 AMI Builder with Packer

This repository contains a Packer template to build a Customize Ubuntu 24.04 (Noble Numbat) Amazon Machine Image (AMI) using Ansible and shell provisioning.

---

##  Features

- Builds Customized Ubuntu 24.04 AMI using the latest official Canonical image
- Uses spot instances for cost efficiency
- Provisions system with Ansible roles

---

##  Requirements

- [Packer](https://www.packer.io/downloads)
- AWS credentials with permission to create EC2 instances and AMIs


---

## Variables

| Variable              | Description                                      |
|-----------------------|--------------------------------------------------|
| `region`              | AWS region to build the AMI                      |
| `vpc_id`              | VPC ID for the instance                         |
| `subnet_id`           | Subnet ID for the instance                      |
| `destination_regions` | Comma-separated list of regions to copy the AMI |
| `aws_access_key`      | AWS access key                                  |
| `aws_secret_key`      | AWS secret key                                  |
| `ami_name`            | Base name for the resulting AMI                 |

---

##  Usage

1. Clone the repository and Place Variables in vars.json file.

      Example: 

```json
{
  "region": "us-east-1",
  "vpc_id": "vpc-xxxxxxxx",
  "subnet_id": "subnet-xxxxxxxx",
  "destination_regions": "us-east-1,us-west-2",
  "aws_access_key": "YOUR_ACCESS_KEY",
  "aws_secret_key": "YOUR_SECRET_KEY",
  "ami_name": "my_customized_ubuntu_24.04"
}
```

2. Run ShellScript  

```bash
./build.sh
``` 
