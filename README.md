# gcs-release-watch

Test stand-in for the [APX GCS](https://github.com/uavos/apx-gcs) releases. Publish a release
tagged `release-X.Y.Z` here to see the plugin repositories release a build for it, such as
[emip](https://github.com/Alexandr-one/emip) (real build against the GCS sources: X.Y.Z must be a
GCS release, or the version `main` of the GCS is at).

## How the plugins are notified

The [workflow](.github/workflows/notify.yml) runs when a release is published and uses
[release-notifier-action](https://github.com/gr2m/release-notifier-action) with a GitHub App:
every repository the App is installed on receives a `repository_dispatch` event of the type
`apx-gcs-release`. Its `client_payload` is the release event: `action` (`published`),
`release.tag_name`, `repository.full_name`. This repository keeps no list of plugins, a plugin
repository subscribes by installing the App and unsubscribes by removing it.

Setup, once:

1. Register a GitHub App (Settings, Developer settings, GitHub Apps, New GitHub App): webhook
   not active, repository permission `Contents: Read and write`, installable on any account when
   plugins of other owners are to be notified.
2. Generate a private key for the App. Add the repository secrets `APP_ID` (the App ID number)
   and `APP_PRIVATE_KEY` (the whole `.pem` file) here.
3. Install the App on the plugin repositories only (Only select repositories).

A plugin repository handles the event in its own workflow:

```yaml
on:
  repository_dispatch:
    types: [apx-gcs-release]
```

Notes: a release created by a workflow with the default `GITHUB_TOKEN` does not start this
workflow (GitHub does not chain such events), create it by hand or with a personal token. A
failed delivery to one repository is only a warning in the log of the run.
