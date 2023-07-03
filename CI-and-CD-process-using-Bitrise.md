## Workflows

Bitrise allows us to define workflows, grouping common steps what is useful because we can share steps between multiple workflows.

In this project, we have four workflows: setup, unit tests, deploy, and version.

### Setup

This workflow defines the initial steps to authenticate Bitrise to clone the repository, set the java version, and export the API authentication token in build time. The diagram bellow show more details:

![Bitrise - setup workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/838dfb2f-ed12-48eb-8352-3cd258fddc3f)

### Unit tests

Unit tests workflow allows to run the lint checker, and run all unit tests. If a unit test fails, the entire workflow will fail as well.

Triggers when a PR opens.

![Bitrise - unitTests workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/e750da15-a2d3-4840-9495-5b8368aa34fd)

### Deploy

The deploy workflow idea is to deploy an APK in our public website in Bitrise platform.

Triggers when a PR is merged or a commit is made in the base branch.

![Bitrise - deploy workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/b58553fb-5205-4d53-93af-1761d4b42340)

### Version

Version workflow will update the releases section in GitHub web page, putting the release description.

Triggers when a new tag is pushed to the server.

![Bitrise - version workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/ee53c23e-0950-4bbf-bb9f-ae0c9e7cf523)

