harbor_shipment
===============

Provides a Harbor Shipment resource.  This is the parent resource to multiple [harbor_shipment_env](harbor_shipment_env) resources.

This resource can be imported from an existing shipment environment (see section below).  The [harbor-compose CLI tool](https://github.com/turnerlabs/harbor-compose/) can be used to generate a `main.tf` source file.  See the `terraform` and `generate` commands.


# Example Usage

```hcl
resource "harbor_shipment" "app" {
  shipment = "mss-project-app"
  group    = "mss"
}
```

# Argument Reference

The following arguments are supported:

- [shipment]() - (Required)  This is the name of the Shipment and must be unique.

- [group]() - (Required)  This is the group to which the Shipment belongs.  The group impacts who is authorized to make edits to all Environments within the Shipment.


# Import

Harbor Shipments can be imported using the Shipment name, e.g.
```bash
$ terraform import harbor_shipment.app mss-project-app
```