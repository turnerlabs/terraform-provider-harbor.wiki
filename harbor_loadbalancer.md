harbor_loadbalancer
===================

Provides information about the load balancer that Harbor manages for your Shipment Environment.

This data source can be useful in cases where you're not using the `harbor_shipment_env` resource to manage your shipment environment but still want to associate other types of Terraform resources with your Harbor load balancer.


# Example Usage

```hcl
provider "harbor" {
  credentials = "${file("~/.harbor/credentials")}"
}

data "harbor_loadbalancer" "main" {
  shipment    = "my-app"
  environment = "dev"
}

output "dns_name" {
  value = "${data.harbor_loadbalancer.main.dns_name}"
}

output "name" {
  value = "${data.harbor_loadbalancer.main.name}"
}

output "type" {
  value = "${data.harbor_loadbalancer.main.type}"
}

output "arn" {
  value = "${data.harbor_loadbalancer.main.arn}"
}

output "hosted_zone_id" {
  value = "${data.harbor_loadbalancer.main.hosted_zone_id}"
}
```

# Argument Reference

The following arguments are supported:

- [shipment]() - (Required)  This is the name of the parent Shipment.

- [environment]() - (Required)  This is the name of the environment.


# Attributes Reference

The following attributes are exported:

- [dns_name]() - This is the load balancer DNS that corresponds to your Shipment Environment.

- [name]() - This is the name of the load balancer that corresponds to your Shipment Environment.

- [type]() - This is the type of the load balancer that corresponds to your Shipment Environment.

- [arn]() - This is the ARN of the load balancer that corresponds to your Shipment Environment.

- [hosted_zone_id]() - This is the load balancer's hosted zone that corresponds to your Shipment Environment.