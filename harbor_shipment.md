harbor_shipment
===============

Provides a Harbor Shipment resource.  This is the parent resource to multiple [harbor_shipment_env](harbor_shipment_env) resources.


# Example Usage

```terraform
resource "harbor_shipment" "app" {
  shipment = "mss-project-app"
  group    = "mss"
}
```

# Argument Reference

The following arguments are supported:

- [shipment]() - (Required)  This is the name of the Shipment and must be unique.

- [group]() - (Required)  This is the group to which the Shipment belongs.  The group impacts who is authorized to make edits to all Environments within the Shipment.
