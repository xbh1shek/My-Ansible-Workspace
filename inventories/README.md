# Inventory

The default inventory is the `amazon.aws.aws_ec2` dynamic inventory plugin in `aws_ec2.yml`. It includes only running EC2 instances tagged `ManagedBy=ansible`.

The plugin creates groups from `Environment` and `Role` tags (for example, `environment_staging` and `role_web`). It connects to the private IP and defaults to `ec2-user`; set an `AnsibleUser` tag for images with a different default account. Confirm that the controller can route to the target subnet and that the approved authentication method is configured.

Use the standard AWS credential chain and configure `AWS_REGION` or `AWS_DEFAULT_REGION`. Test the inventory with `ansible-inventory --graph` before running a playbook.


# What is Ansible Inventory

An inventory tells Ansible which managed hosts to automate and how they are
organized. It can also provide connection details and variables for hosts or
groups.

Ansible can read static inventory files or use dynamic inventory plugins to
discover hosts from sources such as AWS. This project uses an AWS EC2 dynamic
inventory in [`inventories/aws_ec2.yml`](./inventories/aws_ec2.yml).

## Inventory file locations

Ansible can use a configured default inventory or one provided explicitly with
`-i`:

```sh
ansible-inventory -i inventory.ini --graph
```

The default system inventory is commonly `/etc/ansible/hosts`. This repository
sets its default inventory in `ansible.cfg`.

## Static inventory formats

Static inventories are useful when the host list is known and maintained
manually. Ansible supports INI and YAML formats.

### INI example

Save as `inventory.ini`:

```ini
# A host outside any named group belongs to "ungrouped".
192.0.2.10

[webservers]
web1 ansible_host=192.0.2.50 http_port=80
web2 ansible_host=192.0.2.51 http_port=443

[databases]
db1 ansible_host=192.0.2.60

# A parent group can contain other groups.
[production:children]
webservers
databases

[production:vars]
ansible_user=ubuntu
```

### YAML example

Save as `inventory.yml`:

```yaml
all:
  hosts:
    utility1:
      ansible_host: 192.0.2.10
  children:
    production:
      vars:
        ansible_user: ubuntu
      children:
        webservers:
          hosts:
            web1:
              ansible_host: 192.0.2.50
              http_port: 80
            web2:
              ansible_host: 192.0.2.51
              http_port: 443
        databases:
          hosts:
            db1:
              ansible_host: 192.0.2.60
```

The inventory names (`web1`, `db1`) are aliases used by Ansible.
`ansible_host` supplies the address Ansible connects to. Use unique aliases for
each host.

## Organizing hosts and variables

- Every inventory includes the built-in `all` group. Hosts that are not in
  another group are also members of `ungrouped`.
- Group hosts by the ways you operate them, such as function (`webservers`,
  `databases`), environment (`staging`, `production`), or location.
- Keep larger sets of variables in `group_vars/` and `host_vars/` instead of
  putting everything in the inventory. Protect secrets with Ansible Vault or
  another approved secrets manager; do not commit credentials or private keys.
- Use dynamic inventory when hosts change frequently. Cloud inventory plugins
  can query the provider and group hosts by their metadata or tags.

## Useful commands

Display the inventory group hierarchy:

```sh
ansible-inventory -i inventory.yml --graph
```

Show the hosts and resolved inventory variables:

```sh
ansible-inventory -i inventory.yml --list
```

Check connectivity to the `webservers` group:

```sh
ansible -i inventory.ini webservers -m ping
```

For this repository's AWS inventory, inspect discovered hosts with:

```sh
ansible-inventory -i inventories/aws_ec2.yml --graph
```
