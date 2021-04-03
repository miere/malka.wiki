Below is the bare minimal terraform script needed to deploy Malka into your AWS account.

```terraform
# Configuration that can be turned into input variables
locals {
  aws_region = "us-east-1"
  kafka_cluster_name = "my_kafka_cluster"
  target_functions = [
    "my_lambda_function"
  ]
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

# Configure Malka
module "malka" {
  source  = "miere/malka/aws"
  version = "0.2.0"

  configuration = [{
    topic_name = "topic",
    topic_number_of_consumers = 1,
    consumer_configuration = {},
    target_functions = local.target_functions
  }]

  # Uncomment in case of Kafka cluster configured with TLS
  # kafka_brokers = [data.aws_msk_cluster.default.bootstrap_brokers_tls]
  # kafka_security_protocol = "plaintext"

  kafka_brokers = [data.aws_msk_cluster.default.bootstrap_brokers]
  kafka_security_protocol = "plaintext"

  subnet_ids = data.aws_subnet_ids.default.ids
  vpc_id = data.aws_vpc.default.id
}
```

## Overview
As we could notice in the above configuration, our [malta-terraform-module](https://github.com/miere/malka-terraform-module)
expects a few parameters (mostly infrastructure resources):
- The Id of the VPC we expect to deploy Malka
- The subnets IDs (from this VPC)
- The Kafka Broker URLs

In all cases, we explicitly fetched a reference to the required resources to avoid mistakes.

## Module Parameters
All module parameters are automatically documented by Hashicorp Terraform Registry once a new
version of this module is released. Please head to [this page](https://registry.terraform.io/modules/miere/malka/aws/latest?tab=inputs) for further details.

### Malka configuration
This section documents the `configuration` block. It defines how the Malka consumer will behave internally.

Each function target available on each _Malka configuration entry_ implies a new consumer group being internally deployed inside the Malka consumer. In practice, if you have two configurations with two target functions each we will end up with active 4 consumer groups.

|Variable|Description|Required|
|:-|:-|:-:|
|topic_name|The Kafka topic name to be consumed|`true`|
|topic_number_of_consumers|The number of parallel threads within a given consumer group|`true`|
|consumer_configuration|A map/dictionary containing the extra Kafka consumer entries. For further details, please check the options available at the [librdkafka documentation](https://github.com/edenhill/librdkafka/blob/master/CONFIGURATION.md).|`true`|
|target_functions|A list of strings containing the functions that will receive the consumed events|`true`|
