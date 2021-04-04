Below is the bare minimal terraform script needed to deploy Malka into your AWS account.

```terraform
# Main configuration. Some of them could be turned into input variables.
locals {
  aws_region = "us-east-1"
  kafka_cluster_name = "my_kafka_cluster"
  target_functions = [
    "my_lambda_function"
  ]

  # The Malka JSON configuration
  malka_conf = [{
    topic_name = "topic",
    target_functions = ["user_deleted"]
  }]
}

# Configure AWS provider
provider "aws" {
  version = "~> 2.0"
  region = local.aws_region
}

# Fetch reference to VPC and Subnet
data "aws_vpc" "default" { default = true }
data "aws_subnet_ids" "default" { vpc_id = data.aws_vpc.default.id }

# Fetch reference to your MSK cluster
data "aws_msk_cluster" "default" {
  cluster_name = local.kafka_cluster_name
}

# Deploying Malka
module "malka" {
  source  = "miere/malka/aws"
  version = "0.2.0"

  configuration = jsonencode(local.malka_conf)

  # Uncomment in case of Kafka cluster configured with TLS
  # kafka_brokers = [data.aws_msk_cluster.default.bootstrap_brokers_tls]
  # kafka_security_protocol = "plaintext"

  kafka_brokers = [data.aws_msk_cluster.default.bootstrap_brokers]
  kafka_security_protocol = "plaintext"

  # Uncomment to resize Malka's ECS Tasks
  # cpu = 256
  # memory = 512

  # Network configuration
  subnet_ids = data.aws_subnet_ids.default.ids
  vpc_id = data.aws_vpc.default.id
}
```

## Overview
As we could notice in the above configuration, our [malta-terraform-module](https://github.com/miere/malka-terraform-module)
on a few infrastructure resources (aside from [Malka's JSON configuration](https://github.com/miere/malka/wiki/How-Malka's-Consumes-Messages%3F#the-json-configuration-structure)):
- The Id of the VPC we expect to deploy Malka
- The subnets IDs (from this VPC)
- The Kafka Broker URLs

In all cases, we explicitly fetched a reference to the required resources to avoid mistakes.

## Module Parameters
All module parameters are automatically documented by Hashicorp Terraform Registry once a new
version of this module is released. Please head to [this page](https://registry.terraform.io/modules/miere/malka/aws/latest?tab=inputs) for further details.

One of the parameters refers to Malka's JSON configuration file. You can find further details [here](https://github.com/miere/malka/wiki/How-Malka's-Consumes-Messages%3F#the-json-configuration-structure).
