# certbot-lambda

Running Certbot on AWS Lambda.

Inspired by [Deploying EFF's Certbot in AWS Lambda](https://arkadiyt.com/2018/01/26/deploying-effs-certbot-in-aws-lambda/).

## Features

- Supports wildcard certificates (Let's Encrypt ACME v2).
- Uploads certificates to specified Amazon S3 bucket.
- Works with CloudWatch Scheduled Events for certificate renewal.
- Use Terraform to deploy to AWS (See [terraform folder](terraform)).

## How to archive zip file for lambda function
```bash
./package.sh
```

## How to update dependencies

Direct dependencies (including any extra DNS plugins) are listed in `requirements.in`.
`requirements.txt` is generated from it. Use the same Python version as `package.sh`
and the `lambda_runtime` Terraform variable.

```bash
python3.15 -m venv venv
venv/bin/pip install pip-tools
venv/bin/pip-compile --upgrade --strip-extras --no-emit-trusted-host -o requirements.txt requirements.in
```

## How to test against Let's Encrypt staging

Deploy a separate test function, with its own Terraform state and S3 prefix, and set:

```hcl
lambda_custom_environment = {
  CERTBOT_SERVER = "https://acme-staging-v02.api.letsencrypt.org/directory"
}
```
