Once all edits are in and branch is passing all tests:

1. Create a releases branch; e.g. `git checkout -b releases/v1.0.0`
1. Update Version
  * Edit the `pom.xml` file to change from SNAPSHOT to RC version.
  * Commit and push:
```bash
    git add pom.xml
    git ci -m"1.0.0-RC1"
    git push origin releases/v1.0.0
```
  * Check travis-ci build (should succeed since this should only be a version change)
1. Tag version
```bash
    git tag -a 1.0.0 -m"1.0.0"
    git push origin --tags
```