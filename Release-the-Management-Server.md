## Goals

Provide the information needed for someone in the role of release engineer or release manager to release and deploy Subutai Social's OSGi/Karaf based Management Server. A release from the Maven perspective implies:

* branching to a release branch
* upgrading all POM's in multiproject structure to next release version
* building, running unit tests, generating javadocs, and source jars and signing all deployables
* tagging the [subutai-io/base](https://github.com/subutai-io/base)
* pushing artifacts to Maven Central with signatures
* upgrading all POM's in multiproject structure to the next snapshot version
* merging changes back to master and dev branches

## Background

The maven-release-plugin is configured to deploy snapshot and release builds through the Sonatype OSS Repository Hosting service. Release builds deploy to the Maven Central Repository through Sonatype's OSSRH Nexus this way: snapshot releases are NOT deployed to Maven Central anymore. The gitflow branching convention is used for managing feature, hotfix, and release branches.

## Setup Requirements

The maven-release-plugin is configured to handle the deployment yet some additional maven, gpg, github, and OSSRH configuration will be required by the release manager to use this mechanism.

1. Create an account on [Sonatype's OSSRH JIRA](https://issues.sonatype.org/secure/Signup!default.jspa)
2. Contact akarasulu @ apache.org to request authorization to deploy to the subutai.io repository
3. Generate or import your gpg key which you will be using for release signing purposes. More information can be found [here](http://central.sonatype.org/pages/working-with-pgp-signatures.html).
4. All release managers should be using 2-factor authentication on the github. Please set this up on your github settings account. You can set it up [here](https://github.com/settings/security). You will need to generate a token for your github account to be configured in your maven `~/.m2/settings.xml` configuration file. You can do that [here](https://github.com/settings/tokens).
5. Log into the [OSSRH Nexus](https://oss.sonatype.org/#welcome) and create a security token for your user ID. The same credentials you used for creating your Sonatype JIRA account will be used. This token will also be set in your maven `~/.m2/settings.xml` file so the release plugin can use it to deploy to OSSRH.

### Maven Configuration Settings

Get your parameters from various sources listed above. Then apply to the settings.xml template below and put it into your .m2 directory. Replace the parameters (those like ${foo.bar} with the values collected in steps above.


```
<settings>
  <servers>
    <server>
      <id>ossrh</id>
      <username>${ossrh.nexus.username.token}</username>
      <password>${ossrh.nexus.token}</password>
    </server>
  </servers>

  <profiles>
    <profile>
      <id>subutai.release</id>
      <properties>
        <gpg.executable>gpg2</gpg.executable>
        <gpg.passphrase>${pgp.key.passphrase}</gpg.passphrase>
      </properties>
    </profile>

    <profile>
      <id>subutai.git</id>
      <properties>
        <gpg.executable>gpg2</gpg.executable>
        <gpg.passphrase>${gpg.key.passphrase}</gpg.passphrase>
        <subutai.git.username>${user.name}</subutai.git.username>
        <subutai.git.password>
          *********************************
        </subutai.git.password>
      </properties>
    </profile>
  </profiles>

  <activeProfiles>
    <activeProfile>subutai.git</activeProfile>
  </activeProfiles>
</settings>
```

## Release Steps

NOTE: We use dev instead of develop as the name of the development integration branch.

1. Execute `git checkout -b release-${next.release.version} dev`
2. Execute `mvn -DsubutaiRelease release:prepare` which should fail until we fix #341
3. Execute `mvn clean install` which will build all artifacts need with the new release version
4. Re-execute command 2 above, this time it will work (this is a workaround until we fix #341)
5. Execute `mvn -DsubutaiRelease release:perform`
6. Check the [OSSRH Nexus Repository](https://oss.sonatype.org/#nexus-search;quick~subutai)
7. Merge back to dev, then to master.

<!--
PARENT_PATH: /Developer Guides
ORIGIN: github
-->
