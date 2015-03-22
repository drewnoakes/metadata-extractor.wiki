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

- Review the deployed artifacts via the [Sonatype OSS web UI][2].

## Release

Once happy with the deploy, it can be released via:

    mvn nexus-staging:release

Or to drop it:

    mvn nexus-staging:drop

After a time, it will appear on [Maven Central][3].

## Push

    git push
    git push --tags

## Make GitHub release

https://github.com/drewnoakes/metadata-extractor/releases

- create .zip bundle using ant task `dist-binaries`
- write release notes on [releases][4] page, attach .zip file, publish
- copy release notes to wiki's [ChangeLog][5]

## Prepare the next release

- Bump the version number in `pom.xml` (as a `-SNAPSHOT`) and `build.xml`.
- Commit this as `Starting version x.x.x`.

## Announce release on mailing list

TODO

[1]: http://central.sonatype.org/pages/apache-maven.html
[2]: https://oss.sonatype.org/#nexus-search;quick~drewnoakes
[3]: http://search.maven.org/#search%7Cga%7C1%7Cdrewnoakes
[4]: https://github.com/drewnoakes/metadata-extractor/releases
[5]: https://github.com/drewnoakes/metadata-extractor/wiki/ChangeLog
