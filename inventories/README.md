# Inventory

The default inventory is the `amazon.aws.aws_ec2` dynamic inventory plugin in `aws_ec2.yml`. It includes only running EC2 instances tagged `ManagedBy=ansible`.

The plugin creates groups from `Environment` and `Role` tags (for example, `environment_staging` and `role_web`). It connects to the private IP and defaults to `ec2-user`; set an `AnsibleUser` tag for images with a different default account. Confirm that the controller can route to the target subnet and that the approved authentication method is configured.

Use the standard AWS credential chain and configure `AWS_REGION` or `AWS_DEFAULT_REGION`. Test the inventory with `ansible-inventory --graph` before running a playbook.
