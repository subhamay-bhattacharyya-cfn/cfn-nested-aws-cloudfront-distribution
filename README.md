# CloudFormation Nested Stack Template :  CloudFront Distribution

<!-- Row 1: Status - Most Important -->
[![Release](https://img.shields.io/github/v/release/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution?label=Release)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution/releases)&nbsp;[![Release Workflow](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution/actions/workflows/ci.yaml/badge.svg)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution/actions/workflows/ci.yaml)&nbsp;[![Issues](https://img.shields.io/github/issues/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution/issues)&nbsp;[![Last Commit](https://img.shields.io/github/last-commit/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution/commits)

<!-- Row 2: Code Quality -->
[![Top Language](https://img.shields.io/badge/Languages-YAML-blue)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)&nbsp;[![Commits](https://img.shields.io/github/commit-activity/t/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution/commits)

<!-- Row 3: Tech Stack -->
[![CloudFormation](https://img.shields.io/badge/CloudFormation-IaC-orange?logo=amazonaws&logoColor=white)](https://aws.amazon.com/cloudformation/)&nbsp;[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=anthropic&logoColor=white)](https://claude.ai/)

<!-- Row 4: Repository Info -->
[![Files](https://img.shields.io/github/directory-file-count/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)&nbsp;[![Repo Size](https://img.shields.io/github/repo-size/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)&nbsp;[![Release Date](https://img.shields.io/github/release-date/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution)](https://github.com/subhamay-bhattacharyya-cfn/cfn-nested-aws-cloudfront-distribution/releases)

<!-- Row 5: Custom Metrics -->
[![Custom Endpoint](https://img.shields.io/endpoint?url=https://gist.githubusercontent.com/bsubhamay/afbe99191e9ad64b76530399a6a8fe20/raw/cfn-nested-aws-cloudfront-distribution.json)](https://gist.github.com/subhamay-bhattacharyya/afbe99191e9ad64b76530399a6a8fe20)

---

This repository contains a nested CloudFormation template that creates a CloudFront distribution in front of an existing S3 origin bucket. The bucket stays private: CloudFront reads it through Origin Access Control (OAC), and the bucket policy allows only that distribution.

## Overview

This is a **nested stack template** designed to be invoked from a parent/root CloudFormation stack. The template is stored in this repository and should be uploaded to an S3 bucket for reference by parent stacks.

## Template File

- **`cloudformation/template.yaml`** — Nested template for the CloudFront distribution, OAC, origin bucket policy, optional CI origin bucket, and optional custom domains
- **`cloudformation/parameters.json`** — Parameter values used by CI
- **`cloudformation/stack-config.json`** — Stack name, template file, and parameter file used by CI

## Template Features

- ✅ CloudFront distribution in front of an existing S3 origin bucket
- ✅ Origin Access Control (sigv4) — the bucket stays private
- ✅ Bucket policy grants `s3:GetObject` only to this distribution
- ✅ Redirect HTTP to HTTPS
- ✅ HTTP/2 and HTTP/3, IPv6 enabled
- ✅ Managed `CachingOptimized` cache policy with compression
- ✅ Distribution `Name` tag and comment for easy identification
- ✅ Optional custom domain names with an ACM certificate (SNI only, TLS 1.2+); the CloudFront default certificate is used otherwise
- ✅ Optional CI origin bucket, created per `CiSuffix`, for unique CI/CD deployments
- ✅ Optional AWS WAF web ACL attached to the distribution via `WebACLId`

## Parameters

| Parameter | Type | Default | Description |
| ----------- | ------ | --------- | ------------- |
| `ProjectName` | String | — | Project name used as the prefix for the distribution name (required; lowercase letters, numbers, hyphens; max 20 characters) |
| `DistributionBaseName` | String | `cdn` | Base name for the distribution |
| `Environment` | String | `devl` | Deployment environment |
| `CiSuffix` | String | `""` | Optional CI suffix for unique CI/CD deployments. When set, the template creates a CI origin bucket and uses it as the origin; `OriginBucketName` and `OriginBucketRegion` are ignored |
| `Description` | String | `""` | Free-text comment shown as the distribution description in the console |
| `OriginBucketName` | String | — | Name of the existing S3 bucket used as the origin (required unless `CiSuffix` is set) |
| `OriginBucketRegion` | String | — | Region of the existing S3 origin bucket (required unless `CiSuffix` is set) |
| `DefaultRootObject` | String | `index.html` | Object returned when the root URL is requested |
| `PriceClass` | String | `PriceClass_100` | `PriceClass_100`, `PriceClass_200`, or `PriceClass_All` |
| `AlternateDomainNames` | CommaDelimitedList | `""` | Optional custom domain names (CNAMEs) for the distribution, comma-separated. Requires `AcmCertificateArn` |
| `AcmCertificateArn` | String | `""` | Optional ACM certificate ARN in `us-east-1` covering `AlternateDomainNames`. Empty uses the CloudFront default certificate |
| `WebACLId` | String | `""` | Optional AWS WAF web ACL for the distribution. Use the WAFv2 web ACL ARN (`arn:aws:wafv2:us-east-1:<account>:global/webacl/<name>/<id>`, CLOUDFRONT scope) or a WAF Classic web ACL ID. Empty attaches no web ACL |

## Outputs

- `DistributionId` — ID of the CloudFront distribution
- `DistributionDomainName` — Domain name of the distribution; use this URL to access the site
- `AlternateDomainNameList` — Comma-separated custom domain names attached to the distribution (only when `AlternateDomainNames` is set)

## Custom Domains

Leave `AlternateDomainNames` and `AcmCertificateArn` empty to keep the default CloudFront certificate and `*.cloudfront.net` address.

To serve a custom domain over HTTPS:

1. Request or import an ACM certificate **in `us-east-1`** (CloudFront only accepts certificates from that region) that covers each domain, and validate it.
2. Pass the domains and certificate ARN:

   ```bash
   aws cloudformation deploy \
     --template-file cloudformation/template.yaml \
     --stack-name cfn-cloudfront-distribution-devl \
     --parameter-overrides \
       ProjectName=myproject \
       OriginBucketName=my-origin-bucket \
       OriginBucketRegion=us-east-1 \
       AlternateDomainNames=www.example.com,example.com \
       AcmCertificateArn=arn:aws:acm:us-east-1:123456789012:certificate/EXAMPLE-ID \
     --region us-east-1
   ```

3. Create a DNS record (CNAME, or an ALIAS record for a zone apex) for each domain that points to `DistributionDomainName`.

The template sets `SslSupportMethod: sni-only` and `MinimumProtocolVersion: TLSv1.2_2021` when a certificate is supplied. Setting domain names without a certificate fails the stack through a template rule.

The site is served only through CloudFront. The S3 website endpoint is not exposed.

## Web ACL (AWS WAF)

To filter viewer traffic with AWS WAF, pass a web ACL through `WebACLId`. Leave it empty to attach no web ACL.

- **WAFv2 (recommended):** use the web ACL ARN. It must use the `CLOUDFRONT` scope and be created in `us-east-1`, for example `arn:aws:wafv2:us-east-1:123456789012:global/webacl/my-acl/EXAMPLE-ID`.
- **WAF Classic:** use the web ACL ID.

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-cloudfront-distribution-devl \
  --parameter-overrides \
    ProjectName=myproject \
    OriginBucketName=my-origin-bucket \
    OriginBucketRegion=us-east-1 \
    WebACLId=arn:aws:wafv2:us-east-1:123456789012:global/webacl/my-acl/EXAMPLE-ID \
  --region us-east-1
```

The template validates the format only. It does not check that the web ACL exists or has the right scope, so CloudFormation reports a bad ID or ARN when it creates the distribution.

## Usage

### 1. Upload the Template to S3

```bash
aws s3 cp cloudformation/template.yaml s3://your-cfn-bucket/templates/cloudfront-distribution.yaml
```

### 2. Reference from Parent Stack

In your parent/root CloudFormation template:

```yaml
CloudFrontNestedStack:
  Type: AWS::CloudFormation::Stack
  Properties:
    TemplateURL: https://s3.amazonaws.com/your-cfn-bucket/templates/cloudfront-distribution.yaml
    Parameters:
      ProjectName: myproject
      DistributionBaseName: cdn
      Environment: !Ref Environment
      Description: Marketing site distribution
      OriginBucketName: !Ref OriginBucketName
      OriginBucketRegion: us-east-1
    Tags:
      - Key: Environment
        Value: !Ref Environment

Outputs:
  DistributionDomainName:
    Value: !GetAtt CloudFrontNestedStack.Outputs.DistributionDomainName
```

### 3. Deploy Using AWS CLI

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name cfn-cloudfront-distribution-devl \
  --parameter-overrides \
    ProjectName=myproject \
    OriginBucketName=my-origin-bucket \
    OriginBucketRegion=us-east-1 \
    Environment=devl \
  --region us-east-1
```

Get the site address from the stack outputs:

```bash
aws cloudformation describe-stacks \
  --stack-name cfn-cloudfront-distribution-devl \
  --query 'Stacks[0].Outputs[?OutputKey==`DistributionDomainName`].OutputValue' \
  --output text
```

## CI Origin Bucket

When `CiSuffix` is set, the template creates the origin bucket instead of using an existing one:

- **Name:** `{ProjectName}-cfn-ci-{AccountId}-{Environment}-{Region}-{CiSuffix}`
- **Versioning:** enabled
- **Public access:** fully blocked
- **Website configuration:** index document set to `DefaultRootObject`. The distribution still uses the REST endpoint, not the website endpoint.
- **Deletion:** CloudFormation cannot delete a non-empty bucket. Empty the bucket, including all object versions, before deleting the stack.

## Naming Convention

The distribution `Name` tag and the OAC name are generated from the parameters:

```bash
{ProjectName}-{DistributionBaseName}-{Environment}-{AWS::Region}
```

Example: `myproject-cdn-devl-us-east-1`

The OAC name appends `-oac` to this pattern. When `CiSuffix` is set, `-{CiSuffix}` is appended to both the `Name` tag and the OAC name.

## Requirements and Gotchas

- **Existing origin bucket:** Without `CiSuffix`, the bucket must already exist. This template does not create it. With `CiSuffix`, this bucket is not used.
- **Index object:** Upload the default root object (for example `index.html`) to the bucket. Without it, requests return `AccessDenied`, because the bucket policy grants only `s3:GetObject`.
- **Customer managed KMS keys:** If the bucket encrypts objects with an SSE-KMS key, add a statement to that key's policy allowing `cloudfront.amazonaws.com` to perform `kms:Decrypt`, conditioned on the distribution ARN (`AWS:SourceArn`). Without it, requests return `AccessDenied`. The template cannot add this, because the key policy is outside the stack.
- **Bucket policy replacement:** When `CiSuffix` is empty, the template creates an `AWS::S3::BucketPolicy` on the existing origin bucket. This replaces the bucket's entire existing policy, so any other statements are removed on deploy. When `CiSuffix` is set, the policy targets the CI bucket the template creates.
- **Origin endpoint:** The origin uses the S3 REST endpoint, which OAC requires. Do not switch it to the S3 website endpoint.
- **Custom domains:** Each alternate domain name must not already be attached to another CloudFront distribution, or the stack fails. The certificate must be in `us-east-1` and must cover every alternate domain name.
- **Web ACL scope:** CloudFront only accepts web ACLs with the `CLOUDFRONT` scope, which live in `us-east-1`. A web ACL from another region or with the `REGIONAL` scope is rejected when the distribution is created or updated.

## Best Practices Implemented

- ✅ Origin kept private with Origin Access Control
- ✅ Optional AWS WAF web ACL for filtering viewer traffic
- ✅ HTTPS-only viewer access
- ✅ Distribution naming and tagging for environment isolation
- ✅ TLS 1.2+ (`TLSv1.2_2021`) with SNI-only certificates when custom domains are configured

## License

MIT
