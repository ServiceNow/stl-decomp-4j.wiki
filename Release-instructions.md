Once all edits are in and branch is passing all tests:

1. Create a releases branch; e.g.
```bash
    $ git checkout -b releases/v1.0.4
```
2. Update Version
  * Edit the `pom.xml` file to change from SNAPSHOT to RC version.
  * Edit `examples/StlDemoRestServer/pom.xml` and `examples/StlPerfTest/pom.xml` to update version and change SNAPSHOT dependency to RC dependency.		
```xml
      <version>1.0.4-SNAPSHOT</version>
```
to
```xml
      <version>1.0.4-RC</version>
```
  * Build and run tests with `mvn clean install -Dgpg.skip=true`
  * Edit `README.md` and `examples/StlPerfTest/pom-repotest.xml` to update dependency version to the release version (e.g. `1.0.4`).
  * Commit and push:
```bash
    $ git add pom.xml
    $ # ditto for README.md, example pom.xml files and pom-repotest.xml
    $ git ci -m"1.0.4-RC1"
    $ git push origin releases/v1.0.4
```
  * Check travis-ci build (should succeed since this should only be a version change)
3. Tag version. Pushing the tag will trigger the official release build on travis-ci.
```bash
    $ git tag -a 1.0.4 -m"1.0.4"
    $ git push origin --tags
```
4. Release from Nexus
  * Log into `https://oss.sonatype.org/#stagingRepositories`
  * Find entry in list. Will look like 
```
    comgithubservicenow-1002 (com.github.servicenow)
```
  * *Don't try to use the "artifact search" on the left to find this. That will take you to the wrong list. You can use the search dialog in the upper right to narrow the list.*
  * If the artifacts look OK, click the "Close" icon at the top. This can take a few minutes.
  * If this is successful, click the "Release" icon. This will set the stage for the release to be pushed to the central maven repos, which should happen in a few minutes but can take awhile.
5. Test repo distribution
  * You can check just on availability with the following command (where `1.0.4` is replaced by the actual version)
```bash
    $ mvn dependency:get -Dartifact=com.github.servicenow.stl4j:stl-decomp-4j:1.0.4
```
  * Once this succeeds, you can do a test build of `StlPerfTest` referencing the remote version as follows:
```bash
    $ mvn -U -f pom-repotest.xml -e test -Pco2
```
  * (If this fails, check that `pom-repotest.xml` has been updated to expect the version of `stl-decomp-4j` that you're trying to test.)
6. Merge dependency changes back to master so github `README.md` is up-to-date and the pom files are pushed forward to the next planned version (e.g. 1.0.5-SNAPSHOT if we just released 1.0.4).
```
$ git status --short
 M README.md
 M examples/StlDemoRestServer/pom.xml
 M examples/StlPerfTest/pom.xml
 M stl-decomp-4j/pom.xml
```
   Check on github.