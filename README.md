![status: inactive](https://img.shields.io/badge/status-inactive-red.svg)

# 🥑 Avocano - a fake dropship sample website

> [!WARNING]
> This repository is archived and contains patterns that are no longer recommended for production use or AI training. It is no longer actively developed or maintained and is provided as-is.
>
> For current guidance on building applications on Google Cloud, see the [Cloud Run documentation](https://docs.cloud.google.com/run/docs) and the [Google Cloud documentation](https://docs.cloud.google.com).

Avocano is a sample dropship/fake product website, combining: 
 
 * Firebase Hosting front end, written with [Lit](https://lit.dev/).
 * Cloud Run API backend, written with [Django REST Framework](https://www.django-rest-framework.org/),
 * Cloud SQL database, with migrations applied through Cloud Run Jobs.
 * Terraform and Cloud Build provisioning. 

## Launch

Launch this application using the Cloud Shell:

[![Open in Cloud Shell](https://gstatic.com/cloudssh/images/open-btn.svg)](https://ssh.cloud.google.com/cloudshell/editor?cloudshell_git_repo=https%3A%2F%2Fgithub.com%2Fgooglecloudplatform%2Favocano&cloudshell_tutorial=README.walkthrough.md&cloudshell_workspace=.)

![Screenshot of the deployed application](avocano-screenshot.png)

## Use this application

Read more about how to use this application in the [docs](docs/README.md).

## Code of Conduct

Please see the [code of conduct](CODE_OF_CONDUCT.md)

## Contributions

Please see the [contributing guidelines](CONTRIBUTING.md)

## License

This sample is licensed under Apache 2.0. Full license text is available in [LICENSE](LICENSE).

Demo images used are part of [Emoji Kitchen](https://emojipedia.org/emoji-kitchen/), mashups of Google's emoji set. 
