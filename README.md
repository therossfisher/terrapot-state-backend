# cloud-siem-state-backend

Bootstrap infrastructure for Terraform remote state, used by [cloud-siem](https://github.com/therossfisher/cloud-siem).

## What this creates

One S3 bucket (`cloud-siem-tfstate-rossfisher-is-cool`) with:
- Versioning enabled (recover previous state if a bad apply corrupts it)
- Server-side encryption (KMS)
- All public access blocked

## Why this is a separate repo

This bucket's own Terraform state must stay **local** — it can't store its
state inside the bucket it's creating (chicken-and-egg). Keeping it in its
own repo, applied once, keeps it fully separate from cloud-siem's normal
destroy/apply cycle, so it's never accidentally torn down.

## Lifecycle

Apply once. Do not run `terraform destroy` here casually — this bucket is
meant to persist indefinitely, unlike everything in the main cloud-siem repo.

## Recovery if local state is ever lost

The bucket itself is durable in AWS regardless of this machine. If
`terraform.tfstate` here is lost, re-associate Terraform with the existing
resources:

```bash
terraform import aws_s3_bucket.tfstate cloud-siem-tfstate-rossfisher-is-cool
terraform import aws_s3_bucket_versioning.tfstate cloud-siem-tfstate-rossfisher-is-cool
terraform import aws_s3_bucket_server_side_encryption_configuration.tfstate cloud-siem-tfstate-rossfisher-is-cool
terraform import aws_s3_bucket_public_access_block.tfstate cloud-siem-tfstate-rossfisher-is-cool
```

Then run `terraform plan` and confirm it reports zero changes.

## Usage from cloud-siem

Add this to cloud-siem's Terraform config to point it at this bucket:

```hcl
terraform {
  backend "s3" {
    bucket       = "cloud-siem-tfstate-rossfisher-is-cool"
    key          = "cloud-siem/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```
