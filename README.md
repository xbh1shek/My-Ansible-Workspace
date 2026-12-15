# AWS Ansible Operations

A production-minded Ansible starter for provisioning AWS EC2 instances and managing Linux hosts. It includes AWS dynamic inventory, a reusable host baseline, an Nginx web-server example, and a serialized package-patching workflow.

## What is included

- **AWS EC2 provisioning** with required inputs, environment tags, and no embedded credentials.
- **AWS EC2 dynamic inventory** scoped to instances managed by this project.
- **Linux baseline** for supported Debian-family and Red Hat-family hosts.
- **Nginx role and playbook** for a simple managed HTTP site.
- **Rolling patch playbook** that updates one host at a time and does not reboot automatically.
- **Ansible configuration, collection requirements, and lint configuration.**

## Prerequisites

Run Ansible from Linux, macOS, or WSL. Native Windows is not a supported Ansible controller.

Install Ansible and the required collections:

```bash
python3 -m pip install --user ansible ansible-lint boto3 botocore
ansible-galaxy collection install -r requirements.yml
```

Configure AWS credentials using an AWS profile, environment variables, or an attached IAM role. Do not put access keys in inventory or playbooks. The identity used for inventory and provisioning needs the relevant EC2 read/write permissions; prefer narrowly scoped IAM policies and short-lived credentials.

Select the AWS region with `AWS_REGION`/`AWS_DEFAULT_REGION` or the AWS CLI configuration. The dynamic inventory uses the standard AWS credential chain.

## Inventory

`inventories/aws_ec2.yml` discovers running EC2 instances tagged `ManagedBy=ansible`. It groups them by `Environment` and `Role`, and connects using their private IP addresses. Make sure the controller can reach those addresses (for example, from a VPN, bastion, or VPC-connected runner).

Check discovered hosts and groups:

```bash
ansible-inventory -i inventories/aws_ec2.yml --graph
ansible-inventory -i inventories/aws_ec2.yml --list
```

The inventory filter is intentionally scoped. Tag instances with `ManagedBy=ansible`, `Environment=production` (or another environment), and `Role=web` to target the included web playbook. Use SSM or another approved access path if SSH is not appropriate; this starter does not configure SSH access or security groups.

## Provision an EC2 instance

1. Prepare a VPC, subnet, and security group in AWS first. Restrict inbound access in the security group to approved sources; do not expose SSH to the internet.
2. Copy `playbooks/vars/ec2.example.yml` to `playbooks/vars/ec2.local.yml` and set real values. The local filename is ignored by Git.
3. Review the AMI, region, instance type, subnet, security groups, environment, and cost before running:

```bash
ansible-playbook playbooks/provision_ec2.yml \
  -e @playbooks/vars/ec2.local.yml \
  --check
ansible-playbook playbooks/provision_ec2.yml \
  -e @playbooks/vars/ec2.local.yml
```

The playbook enforces the configured count for instances matching the `Name`, `ManagedBy`, `Environment`, and `Role` tags. **If more matching instances exist than `instance_count`, `exact_count` can terminate the excess instances.** Use a unique `instance_name`, review the matching AWS instances and the count before running, and do not repurpose a name used by another workload. AWS check mode is not a guarantee of a complete infrastructure plan; review the inputs and AWS-side effects before the real run. Do not use the example placeholder values.

## Configure and operate hosts

The examples target groups formed by the AWS inventory plugin. For example, `Environment=production` and `Role=web` produce `environment_production` and `role_web`.

Configure the web group:

```bash
ansible-playbook -i inventories/aws_ec2.yml playbooks/web.yml --limit environment_staging
```

Patch hosts one at a time during an approved maintenance window:

```bash
ansible-playbook -i inventories/aws_ec2.yml playbooks/patch.yml \
  --limit environment_staging
```

The patch playbook updates packages but does not reboot hosts. Review application health and reboot requirements separately. Use `--check --diff` to preview supported changes; check mode cannot predict every package-manager or cloud-side effect.

Run the baseline against all discovered managed instances:

```bash
ansible-playbook -i inventories/aws_ec2.yml playbooks/site.yml \
  --limit environment_staging
```

## Validation

```bash
ansible-playbook -i localhost, --syntax-check playbooks/site.yml
ansible-playbook -i localhost, --syntax-check playbooks/web.yml
ansible-playbook -i localhost, --syntax-check playbooks/patch.yml
ansible-playbook -i localhost, --syntax-check playbooks/provision_ec2.yml
ansible-lint
```

## Before production use

- Replace example inventory filters and role defaults only after agreeing on your tagging, access, and package policies.
- Pin the Ansible and collection versions in your execution environment for repeatable runs.
- Run from a controlled CI runner or management host; protect credentials and limit job permissions.
- Test changes in a non-production account/environment, review diffs, and use `--limit` for staged rollout.
- Add organization-specific SSH/SSM access, monitoring, backups, application deployment, and change approval as needed. This starter does not create VPCs, security groups, IAM roles, or key pairs.
