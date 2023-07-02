## Workflows

Bitrise allows us to define workflows, grouping common steps what is useful because we can share steps between multiple workflows.

In this project, we have four workflows: setup, unit tests, deploy, and version.

### Setup

This workflows defines the initial steps to authenticate Bitrise to clone the repository, set the java version, and export the authentication token in build time. The diagram bellow show more details:

![Bitrise - setup workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/838dfb2f-ed12-48eb-8352-3cd258fddc3f)

### Unit tests

Unit tests workflow allow to run the lint checker, and run all unit tests. If any unit test fails, the entire workflow will fail as well.

![Bitrise - unitTests workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/472c7ebb-3df1-47da-a45a-537b8782b0ff)

### Deploy

The deploy workflow idea is to deploy an APK in our public website in Bitrise platform.

![Bitrise - deploy workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/aebff6bf-c805-445b-90e4-ef657b5582ab)

### Version

Version workflow will update the releases section in GitHub web page, putting the release description.

![Bitrise - version workflow](https://github.com/gabrielbmoro/MovieDB-Android/assets/9204234/1fd98389-45a4-4376-909f-bffe19041e7f)
