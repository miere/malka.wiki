![Malka - AWS Deployment Infrastructure](https://user-images.githubusercontent.com/521936/113404444-e730c080-93f3-11eb-8755-fa32b8d3982a.png)

The suggested AWS Deployment infrastructure spin's up the following AWS components/services:
1. An **Elastic Container Service** cluster and service named `malka-<ENVIRONMENT>`
2. The created service will contain a single task containing the [malka-consumer container](https://hub.docker.com/r/miere/malka-consumer).
3. It will ensure that the **AWS Lambda** functions exist
4. Will created an **IAM Role** named `malka-<ENVIRONMENT>` and attach an **IAM Policy** (with the same name) to it.
5. The create policy will grant `lambda:InvokeFunction` permission to the container.
6. Your configuration will be turned into a JSON file and embedded into a custom Docker image.
7. Your custom Docker image will be uploaded to **ECR**.
8. The newly created image will be deployed as a **Fargate** task.

The deployment script is written using terraform. The important things you must bear in mind:
- The heavy-weight lifting is isolated in an [external terraform module](https://github.com/miere/malka-terraform-module).
- All you need is to import it into your terraform script.
- The host machine that will perform the deployment needs to have a local docker daemon available so a new image, generated from your configuration, can be uploaded to AWS ECR.
- It was only tested with Terraform 0.13. It should work with the most recent version though.