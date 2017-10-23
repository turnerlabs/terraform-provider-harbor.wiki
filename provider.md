Harbor Provider
===============

The Harbor provider is used to interact with the resources supported by Harbor.  The provider needs to be configured with the proper credentials before it can be used.

### Example Usage

```
provider "harbor" {
  credentials = "${file("~/.harbor/credentials")}"
}

resource "harbor_shipment" "app" {
  # ...
}
```

### Authentication

The Harbor provider requires a temporary authentication token in the following format.

```
{
  "version": "v1",
  "username": "jritsema",
  "token": "rEEJplZ1Uw2U7wokwofKHrbgxWaW3asdf"
}
```

The easiest way to set this up is to use the [harbor-compose](https://github.com/turnerlabs/harbor-compose#authentication)  CLI tool's `login` command which will manage this file.  You can then use Terraform to load this file.

```
provider "harbor" {
  credentials = "${file("~/.harbor/credentials")}"
}
```

# Argument Reference

The following arguments are supported in the provider block:

- [credentials]() - (Required)  This is the temporary token.  It can be obtained using [harbor-compose](https://github.com/turnerlabs/harbor-compose#authentication)