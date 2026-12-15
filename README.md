# Composite Github Actions for CSP 

**Composite CSP Collection** is a curated library of reusable GitHub Actions composite actions for automating Cloud Service Provider (CSP) workflows—starting with AWS—without duplicating boilerplate YAML. Each action encapsulates common cloud deployment and operations tasks (such as executing commands over AWS SSM and syncing build artifacts via S3) using short-lived OIDC credentials, structured logging, and strict error handling.

## List of Current Composite CSP Collection:- 

- **AWS**
    - [ssm-run](aws/ssm-run/README.md) 
    - [ssm-s3-sync](aws/ssm--s3--sync/README.md)
- **GCP**
- **Azure**

## Q/A?

__What Are Composite GitHub Actions?__

- A Composite GitHub Action (runs.using: "composite") is a reusable action defined in an action.yml file that bundles multiple workflow steps—such as shell commands, scripts, and other actions—into a single uses: step. Think of it like a reusable function for your CI/CD pipelines: you define inputs, logic, and outputs once, share them across repositories, and keep your workflow files clean without needing Node.js or Docker.


## License

This project is licensed under the [MIT License](./LICENSE).
