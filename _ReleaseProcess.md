# Release Process

## Useful links

- [Sonatype OSS & Maven][1]

## Quality checks

- Run all unit tests.

## Versioning

- Set the `<version>` element correctly in `pom.xml`. Note that `-SNAPSHOT` deployments
  are not released to Maven Central.

- Set the `library-version` property correctly in `build.xml`

- Commit the version number changes.

## Tagging

- Tag the commit:

    git tag -m "v2.7.1" 2.7.1

## Stage

- Clean, build, then deploy to Sonatype OSS staging for review:

        mvn clean deploy

- Review the deployed artifacts via the [Sonatype OSS web UI][2], or directly at:

    > https://oss.sonatype.org/content/repositories/snapshots/com/drewnoakes/metadata-extractor/

## Release

Once happy with the deploy, it can be released via:

    mvn nexus-staging:release

Or to drop it:

    mvn nexus-staging:drop

## Prepare the next release

- Bump the version number in `pom.xml` (as a `-SNAPSHOT`) and `build.xml`.
- Commit this as `Starting version x.x.x`.



[1]: http://central.sonatype.org/pages/apache-maven.html
[2]: https://oss.sonatype.org/#nexus-search;quick~drewnoakes
