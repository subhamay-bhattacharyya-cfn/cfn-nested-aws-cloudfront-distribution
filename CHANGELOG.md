## [unreleased]

### 🚀 Features

- Add optional WebACLId parameter for AWS WAF integration in CloudFront distribution
## [Rel-002-20261231144114] - 2026-12-31

### 🚀 Features

- Add support for optional custom domains and CI origin bucket in CloudFront template

### 🐛 Bug Fixes

- Update rule conditions for ACM certificate and alternate domain names in CloudFront template

### 📚 Documentation

- Update CHANGELOG.md [skip ci]
## [Rel-001-20261211180957] - 2026-12-11

### 🚀 Features

- Refactor CloudFormation templates for CloudFront distribution
- Update parameters and template for CloudFront distribution to include Environment and CiSuffix
- Update CloudFormation template to support dynamic S3 bucket creation based on CiSuffix
- Update CloudFormation templates and parameters for CloudFront distribution

### 🐛 Bug Fixes

- Restore push and pull_request triggers in CI workflow

### 📚 Documentation

- Update CHANGELOG.md [skip ci]

### ⚙️ Miscellaneous Tasks

- Remove semantic release configuration and related scripts
