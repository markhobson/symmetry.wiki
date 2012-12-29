To release a new version of Symmetry:

1. Tag the release (use Git Bash and not Cygwin under Windows): `mvn release:clean release:prepare`
1. `git pull`
1. Workaround aggregate Javadoc bug that requires it installing prior to release:perform: `mvn clean install -f target/checkout/pom.xml`
1. Build and deploy the release: `mvn release:perform -Darguments=-Dgpg.passphrase=<passphrase>`
1. [Close and release the Nexus staging repository](https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide#SonatypeOSSMavenRepositoryUsageGuide-8a.ReleaseIt)
1. Wait for sync to central (every two hours)
1. Announce on [mailing list](https://groups.google.com/d/forum/symmetry-users)