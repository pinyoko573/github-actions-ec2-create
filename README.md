# Demo GitHub Actions - Creating an EC2 instance
A simple example to get started on GitHub Actions with AWS


OpenID Connect (rather than AWS Secrets) is used to authenticate to AWS resources, so no secrets are stored in the GitHub repository.

## Details
When an issue is opened, a Security Group (along with an ingress rule) and an EC2 instance are created.
Both of these resources are tagged with the pair `actor:${{ github.actor }}-${{ github.event.issue.number }}`.

When an issue is closed, the Security Group and EC2 Instance are located and terminated by using the tag.

[Issue example](https://github.com/pinyoko573/github-actions-ec2-create/issues/1)

[Workflows](https://github.com/pinyoko573/github-actions-ec2-create/actions)

## Instructions
1. [Configure AWS Credentials step 1 to 3](https://github.com/aws-actions/configure-aws-credentials?tab=readme-ov-file). For permission policy, attach `AmazonEC2FullAccess`
2. Fork this repository, edit the Role ARN and AWS Region in the workflow files
3. Open/close an issue