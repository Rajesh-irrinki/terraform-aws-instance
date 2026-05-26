# Terraform AWS Instance 

This module is developed for creating the EC2 instance in AWS cloud

## Inputs 
* ami_id - (Required) string type, User must provide AMI ID for creating instance
* instance_type - (optional) string type, instance_type is optional default value is t3.micro. User can override the default value
* environment - (Required) string type, User must provide the environment type.
* sg_ids - (Required) list of strings, user must provide the list of security group ids for creating the instance
* project - (Required) string type, user must provide the project name
* tags - (optional) map type, use can provide required tags to attach with instance

## Outputs
* instance_id - ID of the created instance
* public_ip - public IP address of created instance
* private_ip - private IP address of created instance