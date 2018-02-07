harbor_shipment_env
===================

Provides a Harbor Shipment Environment resource.  An environment represents a load balancer backed by a set of containers.

When creating a `harbor_shipment_env`, the provider deploys a default container image.  Use the [harbor-compose CLI tool](https://github.com/turnerlabs/harbor-compose/) to deploy your actual application image and environment variables (specified by a docker-compose.yml file).

This resource can be imported from an existing shipment environment (see section below).  The [harbor-compose CLI tool](https://github.com/turnerlabs/harbor-compose/) can be used to generate a `main.tf` source file.  See the `terraform` and `generate` commands.


# Example Usage

```hcl
resource "harbor_shipment_env" "dev" {
  shipment    = "${harbor_shipment.app.id}"
  environment = "dev"
  barge       = "digital-sandbox"
  replicas    = 4
  monitored   = false

  container {
    name = "mss-project-app"

    port {
      protocol    = "http"
      public_port = 80
      value       = 5000
      healthcheck = "/health"
    }
  }
}
```

# Argument Reference

The following arguments are supported:

- [shipment]() - (Required)  This is the name of the parent Shipment and can reference the harbor_shipment resource if specified in the same script.

- [environment]() - (Required)  This is the name of the environment.  Changes involve downtime.

- [barge]() - (Required)  This is the logical cluster on which this environment is hosted.  Changes involve downtime.

- [replicas]() - (Required)  This is the number of backend containers behind the load balancer.

- [monitored]() - (Required)  This value determines whether or not automatic monitoring is enabled for this Shipment Environment.

- [loadbalancer]() - (Optional)  This value determines what type of load balancer you want.  Valid items are `default`, `alb`, or `elb`. Defaults to `default`.  Changes involve downtime.

- [iam_role]() - (Optional) AWS IAM Role ARN to be assumed by the containers for permissions to accessing cloud resources 


Containers (`container`) support the following:

- [name]() - (Required)  This is the name of the container.  It must be unique to this Shipment Environment and is ideally globally unique to avoid image catalog collisions.

- [primary]() - (Optional)  This defaults to true and is only required when you're adding additional containers.  Changes involve downtime.

Ports (`port`) support the following:

- [protocol]() - (Optional)  This is protocol for this port.  Possible values are http, https, or tcp.  Changes involve downtime.

- [public_port]() - (Optional)  The front-end port on the load balancer.  Defaults to 80. It must be unique per environment.  Changes involve downtime.

- [value]() - (Required)  The back-end port on the load balancer.  This is port that the container listens on.  It must be unique per container.  Changes involve downtime.

- [public]() - (Optional)  Whether or not your load balancer is public or internal.  Changes involve downtime.

- [healthcheck]() - (Optional)  This is the platform http health check URL path and is only required when `protocol` is `http`.  There can only be 1 healthcheck port per container.  Changes involve downtime.

- [healthcheck_timeout]() - (Optional)  This value determines the number of seconds after which the platform health check (or liveness probe) times out. Default is 1 second. *Use caution when increasing this value as it could cause increased application downtime in the case of container crashes.

- [healthcheck_interval]() - (Optional)  This value determines how often (in seconds) the platform 
health check (or liveness probe) is performed. Default is 10 seconds. Value must be > `healthcheck_timeout`. *Use caution when increasing this value as it could cause increased application downtime in the case of container crashes.

- [enable_proxy_protocol]() - (Optional)  Only valid when protocol is tcp.  If true, this port will forward client-information to the container.  Read [AWS docs](http://docs.aws.amazon.com/elasticloadbalancing/latest/classic/enable-proxy-protocol.html) here.  Changes involve downtime.

- [ssl_management_type]() - (Optional)  Only valid when protocol is https.  Valid options are `acm` or `iam`.

- [ssl_arn]() - (Optional)  The ARN of the [AWS certificate](http://docs.aws.amazon.com/acm/latest/userguide/gs-acm-manage.html).  Changes involve downtime.

- [private_key]() - (Optional)  The private key associated with your certificate.  Changes involve downtime.

- [public_key_certificate]() - (Optional)  The public key associatred with your certificate.  Changes involve downtime.

- [certificate_chain]() - (Optional)  The certificate chain associated with your certificate.  Changes involve downtime.


Log Shipping (`log_shipping`) is a Harbor feature that allow your container's stdout to be shipped off to a third-party logging service. `log_shipping` supports the following attributes:

- [provider]() - (Required)  Which provider to use to send logs. Possible values are: logzio, elasticsearch, aws-elasticsearch, sqs, loggly 

- [endpoint]() - (Required)  Provider-specific endpoint.

- [aws_access_key]() - (Optional)  aws access key (required by aws-elasticsearch and sqs providers)

- [aws_secret_key]() - (Optional)  aws secret key (required by aws-elasticsearch and sqs providers)

- [aws_region]() - (Optional)  aws region (required by aws-elasticsearch provider)

- [aws_elasticsearch_domain_name]() - (Optional)  elastic search domain name (required by aws-elasticsearch provider)

- [sqs_queue_name]() - (Optional)  sqs queue name (required by sqs provider)



# Attributes Reference

The following attributes are exported:

- [dns_name]() - This is the friendly DNS name that Harbor attaches to your Shipment Environment.

- [lb_name]() - This is the name of the load balancer that corresponds to your Shipment Environment.

- [lb_type]() - This is the type of the load balancer that corresponds to your Shipment Environment.

- [lb_arn]() - This is the ARN of the load balancer that corresponds to your Shipment Environment.

- [lb_dns_name]() - This is the load balancer DNS that corresponds to your Shipment Environment.

- [lb_dns_name]() - This is the hosted zone id of the load balancer that corresponds to your Shipment Environment.

- [build_token]() - This is the token that can be used to automate deployments to your Shipment Environment.


# Import

Harbor Shipments can be imported using the id which corresponds to the Shipment and Environment names, e.g.
```bash
$ terraform import harbor_shipment_env.dev mss-project-app::dev
```