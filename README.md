# Auth Service

> This repository is part of the open source project ILM. You can find more information about the project, including the [contribution guide](https://github.com/OmniTrustILM/.github/blob/main/CONTRIBUTING.md), in the [OmniTrustILM](https://github.com/OmniTrustILM) organization.

`Auth` service is designed as a central service for managing access control to different resources and related actions and objects, and identify users based on identification token.

`Auth` service offers the following functionality:
- identification of user
- management of roles
- management of users and their roles membership
- management of resources and related actions
- management of role permissions for specific resources and related actions
- issuing authorization tokens

User can belong to multiple roles and permissions are merged in this case from all assigned roles.

> **Note**
> The authorization is performed by the OPA. The `Auth` service manages users, roles, and associated permissions that can be assigned to users.

## Authentication flow

Users can be identified based on identification token provided in this order:
1. X.509 certificate   
2. JSON ID
3. Username of system user

After successful identification, user details with its merged role permissions is returned. If none of the above specified data is present, user is identified as **anonymous** user with limited permissions.

### X.509 certificate

See [Client certificate authentication](https://docs.otilm.com/docs/certificate-key/installation-guide/deployment/client-certificate-authentication) for certificate sign-in and gateway configuration.

### JSON ID

When identifying user with JSON ID, it is decoded and must conform to the required structure.
Username specified in the JSON ID is used as unique information based on which user is identified.

`Auth` service can be further configured to create user or role, if it does not exist.

### Username of system user

Username is used only for internal identification of system users to elevate permissions and perform actions that are otherwise subject to authorization. This is not exposed for the external systems.

## Authorization

This service does not evaluate permissions.
The authorization is controlled by the [Open Policy Agent](https://www.openpolicyagent.org/). For more information, refer to [ILM Documentation](https://docs.otilm.com/docs/certificate-key/concept-design/architecture/access-control/overview).

## Docker container

`Auth` service is provided as a Docker container. Use the `hub.omnitrustregistry.com/ilm/auth:tagname` to pull the required image from the repository. It can be configured using the following environment variables:

| Variable                    | Description                                                                                        | Required                                           | Default value |
|-----------------------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------|---------------|
| `AUTH_DB_CONNECTION_STRING` | Connection string for database access                                                              | ![](https://img.shields.io/badge/-YES-success.svg) | `N/A`         |
| `AUTH_CREATE_UNKNOWN_USERS` | Unknown user with username specified in JSON authentication token will be created                  | ![](https://img.shields.io/badge/-NO-red.svg)      | `false`       |
| `AUTH_CREATE_UNKNOWN_ROLES` | Unknown role with name specified in JSON authentication token will be created and assigned to user | ![](https://img.shields.io/badge/-NO-red.svg)      | `false`       |
| `SYNC_POLICY` | `create-only` - create users and roles based on previous variables, changes in token not reflected in already existing user.<br />`sync-data` - user's properties and roles are synced with the user data present in token | ![](https://img.shields.io/badge/-NO-red.svg)      | `create-only`       |

## Helm chart

The Helm chart `auth-service` is in [`deploy/charts/auth-service`](deploy/charts/auth-service) and is published to `oci://hub.omnitrustregistry.com/ilm-helm/auth-service`. Its [README](deploy/charts/auth-service/README.md) describes the installation and the parameters.

A push to `main` publishes the chart when it changed and its version ends in `-develop`. A pull request that changes the chart must have such a version, unless it is a release, see [Helm chart versioning](https://github.com/OmniTrustILM/.github/blob/main/CONTRIBUTING.md#helm-chart-versioning).

## Release

The image and the chart are released together, by one tag:

1. Create a branch whose name starts with `release`, such as `release/1.9.0`. The chart test accepts a release version only from such a branch.
2. Set the new version in `src/Auth/Auth.csproj` (`Version`), in `deploy/charts/auth-service/Chart.yaml` (`version` and `appVersion`), in `deploy/charts/auth-service/values.yaml` (`image.tag`) and in the `image.tag` row of the chart's README.
3. Merge the pull request and create the release with the tag `1.9.0` on the merge commit. The tag publishes the image and the chart in two separate workflows, `Publish Docker image` and `Publish Chart`, so check that both runs passed.

To release a change of the chart alone, remove only the `-develop` suffix from the chart's `version`, for example `1.9.0-1-develop` becomes `1.9.0-1`, in a pull request from a `release*` branch, and tag the merge commit with that version. The tag also builds the image `1.9.0-1` from the same commit and moves the image tag `latest` to it, including application changes that are not released yet.
