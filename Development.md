The branch structure of Accompanist has been built to the following:

- `main` branch is the main branch and always builds off a tagged Compose/UI version (i.e. v0.1.0-dev13).
- `snapshot` is the same as `main`, plus any (potential) updates to build against a Compose SNAPSHOT build.

## Feature work
All feature work should be done in a feature branch based on `main`. All commits to `main` need to be manually merged into `snapshot`.

## Updating to a Compose SNAPSHOT build 
If you need to use a SNAPSHOT build which is more recent to the one currently being used in `snapshot`, you can update by doing the following:

1) Create a new branch based off `snapshot`.

```
git checkout snapshot && git pull
git checkout -b new-snapshot
```

2) Update the SNAPSHOT version number. This is set in the `UI` object in [`dependencies.kt`](https://github.com/chrisbanes/accompanist/blob/snapshot/buildSrc/src/main/java/dev/chrisbanes/accompanist/buildsrc/dependencies.kt#L54).

3) In Android Studio, perform a Gradle Sync and fix any potential API changes from the new snapshot. Run the tests (`./gradlew connectedCheck`) and run the sample to make sure it works.

4) Update the library version to include the new snapshot number. This is set in the `VERSION_NAME` property in [`gradle.properties`](https://github.com/chrisbanes/accompanist/blob/snapshot/gradle.properties). _Only change the snapshot number, not the version number._

> Example: if the current version is `0.1.6.ui-6589751-SNAPSHOT`, and we're now using the snapshot from build `7000000`, you should update it to `0.1.6.ui-7000000-SNAPSHOT`.

5) Once happy, commit the changes and push the branch to GitHub. Create a pull request (remember to change the PR's base branch to `snapshot`).
