## Workflows

Bitrise allows us to define workflows, grouping common steps what is useful because we can share steps between multiple workflows.

In this project, we have three workflows: setup, unit tests, and deploy. If you are interest in this configuration, please take a look [here](https://app.bitrise.io/app/4aa44eea-43cf-4a4d-8996-5ed6f48d9512).

### Setup

This workflow defines the initial steps to authenticate Bitrise to clone the repository, set the java version, and export the API authentication token in build time. The diagram bellow show more details:

![Bitrise - setup workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/838dfb2f-ed12-48eb-8352-3cd258fddc3f)

### Unit tests

Unit tests workflow allows to run the lint checker, and run all unit tests. If a unit test fails, the entire workflow will fail as well.

![Bitrise - unitTests workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/e750da15-a2d3-4840-9495-5b8368aa34fd)

Triggers when a PR opens.

### Deploy

First, we have a step called _File Downloader_, which one downloads the keystore file in the build machine. In the second step, the build happens generating some artifacts including the APK.

The deploy workflow main idea is to deploy an APK in our public website in Bitrise platform, and send a build to the Firebase App Distribution where it is very easy to compare the latest version with previous versions.

![Bitrise - deploy workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/7bdf30d5-d427-4b7f-ae61-a12cb044f3ff)

Triggers when a PR is merged or a commit is made in the base branch.

### Tips

If you have any problems to install apps using Firebase App Distribution, you should take a look in your Google Play Protect settings.