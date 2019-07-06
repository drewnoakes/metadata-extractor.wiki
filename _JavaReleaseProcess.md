# Java Release Process

## Useful links

- [Sonatype OSS & Maven][1]

## Build PC set up

READ THIS: http://central.sonatype.org/pages/apache-maven.html

Can use Maven from IntelliJ, but need to install GPG.

Can also use Maven from Git Bash provided path is set correctly. That is something like:

    export PATH=$PATH:/c/Program\ Files\ \(x86\)/JetBrains/IntelliJ\ IDEA\ 2016.1/plugins/maven/lib/maven3/bin
    export PATH=$PATH:/c/Program\ Files/Java/jdk1.7.0_79/bin
    
Set the `JAVA_HOME` variable if necessary (must be at least 1.8):

    export JAVA_HOME="C:\Program Files\Java\jdk1.8.0_181"
    
If using JetBrains Toolbox, the path will be something more like:
 
    export PATH=$PATH:/c/users/drew/AppData/Local/JetBrains/Toolbox/apps/IDEA-U/ch-0/163.12024.16/plugins/maven/lib/maven3/bin

You can search for it via:

    find /c/users/drew/AppData/Local/JetBrains/Toolbox/apps/IDEA-U -name mav.cmd

Make sure to use Maven 3.

http://blog.sonatype.com/2010/01/how-to-generate-pgp-signatures-with-maven/

    gpg --gen-key
    gpg --list-keys
    gpg --list-secret-keys
    gpg --keyserver hkp://pgp.mit.edu --recv-keys <PUT_KEY_HERE>


## Quality checks

- Run all unit tests.

## Versioning

- Set the `<version>` element correctly in `pom.xml`. Note that `-SNAPSHOT` deployments
  are not released to Maven Central.

- Update the `<version>` element in `README.md`'s POM fragment

- Commit the version number changes.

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

## Tagging

- Tag the commit:

        git tag 2.10.1

## Push

    git push
    git push --tags

## Make GitHub release

https://github.com/drewnoakes/metadata-extractor/releases

- write release notes on [releases][4] page
- copy release notes to wiki's [ChangeLog][5]

## Prepare the next release

- Bump the version number in `pom.xml` (as a `-SNAPSHOT`) and `build.xml`.
- Commit this as `Starting version x.x.x`.

[1]: http://central.sonatype.org/pages/apache-maven.html
[2]: https://oss.sonatype.org/#nexus-search;quick~drewnoakes
[3]: http://search.maven.org/#search%7Cga%7C1%7Cdrewnoakes
[4]: https://github.com/drewnoakes/metadata-extractor/releases
[5]: https://github.com/drewnoakes/metadata-extractor/wiki/ChangeLog
