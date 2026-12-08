# sds-flux-config

## Flux

    `GitOps` leverages Git as the single source of truth to define every part of a cloud-native system. `Flux`is a tool for keeping Kubernetes clusters in sync with sources of configuration (like Git repositories and OCI artifacts), and automating updates to configuration when there is new code to deploy. Flux v2 is constructed with the GitOps Toolkit, a set of composable APIs and specialized tools for building Continuous Delivery on top of Kubernetes.

Please follow [cnp-flux-config](https://github.com/hmcts/cnp-flux-config) for documentation as both repos use `Flux` tool.

## Jenkins GitHub Apps

Jenkins GitHub App credentials are configured in [apps/jenkins/jenkins/jenkins.yaml](apps/jenkins/jenkins/jenkins.yaml). App IDs and private-key secrets are supplied through Jenkins/JCasC variables.

| Jenkins credential | Usage |
| --- | --- | --- |
| `hmcts-jenkins-sds` | Retrieves the SDS `Infrastructure` and `Pipeline` Jenkins shared libraries and checks out `sds-jenkins-config` for the SDS seed job |
| `hmcts-jenkins-sds-2` | Secondary SDS GitHub App credential |
| `hmcts-jenkins-sds-3` | Tertiary SDS GitHub App credential |
| `hmcts-jenkins-allowed-branches` | Checks allowed library branches |
| `hmcts-jenkins-tag-verification` | Verifies library tags |
| `hmcts-jenkins-ssh-tf-fallback` | SSH-to-HTTPS fallback for Terraform module downloads |

## Encrypting Secrets With Sops

Secrets can be stored in this repository but they must be encrypted using the SOPS tool.

[Click here for info on how to setup SOPS](docs/secrets-sops-encryption.md).

## Preventing commit of secrets

To prevent unencrypted secrets being committed to this repository, a pre-commit hook has been provided via `.pre-commit-config.yaml`

To install it, run `brew install pre-commit` and then `pre-commit install` on macOS or Linux (with homebrew).

On the first commit after installing, `pyyaml` will be downloaded and installed to parse the yaml files in the repo.

This will take a bit longer than normal to install but future commits should take place at the normal speed.

This hook will also run as a github action to ensure bypass has not occurred.

The action can be found at [sops-secrets](.github/workflows/sops-secrets.yml)
