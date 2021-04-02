![Malka - AWS Deployment Infrastructure](https://user-images.githubusercontent.com/521936/113404444-e730c080-93f3-11eb-8755-fa32b8d3982a.png)

The suggested AWS Deployment infrastructure spin's up the following AWS components/services:
1. An Elastic Container Service cluster and service named `malka-<ENVIRONMENT>`
2. The created service will contain a single task containing the [malka-consumer container](https://hub.docker.com/r/miere/malka-consumer).
3. It will ensure that the AWS Lambda functions exists
4. Will created an IAM Role named `malka-<ENVIRONMENT>` and attach an IAM Policy (with the same name) to it.
5. The create policy will grant `lambda:InvokeFunction` permission to the container.

The deployment script is written using terraform modules.