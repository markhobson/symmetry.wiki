To release a new version of Symmetry:

1. Tag the release:

        mvn release:clean release:prepare

    **Note:** Use Git Bash and not Cygwin under Windows due to path separator problems.

1. Build and deploy the release:

        mvn release:perform -Darguments=-Dgpg.passphrase=<passphrase>

    **Note:** This currently fails due to an aggregate Javadoc bug that requires artifacts installed prior to `release:perform`.  Workaround this by executing the following and then repeating the above:

        mvn clean install -f target/checkout/pom.xml

1. [Close and release the Nexus staging repository](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt)
1. Wait for sync to central (every two hours)
1. Announce on [mailing list](https://groups.google.com/d/forum/symmetry-users)