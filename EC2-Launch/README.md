# EC2 Instance Deployment

Automated EC2 deployment with CloudFormation.

## Deploy
```bash
aws cloudformation create-stack --stack-name ec2-dev --template-body file://templates.yaml --parameters file://examples/dev-parameters.json --capabilities CAPABILITY_NAMED_IAM
```
