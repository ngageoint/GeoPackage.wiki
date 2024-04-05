
<p>This page documents the steps required to get your artifact into <a href="http://search.maven.org/" class="external">The Central Repository</a> through <a href="http://central.sonatype.org/" class="external">Sonatype</a>.  The Sonatype guide is located <a href="http://central.sonatype.org/pages/ossrh-guide.html" class="external">here</a>.  Note that there is already an account set up for <strong>mil.nga</strong>, so you need to gain access to the existing project (instead of creating a new Sonatype project).</p>

<a name="JIRA-Account"></a>
<h2>JIRA Account<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#JIRA-Account" class="wiki-anchor"></a></h2>

<p>Create a <a href="https://issues.sonatype.org/secure/Signup!default.jspa" class="external">Sonatype JIRA Account</a></p>

<a name="Sonatype-Nexus-Professional"></a>
<h2>Sonatype Nexus Professional<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Sonatype-Nexus-Professional" class="wiki-anchor"></a></h2>

<p>After creating your account, you should be able to log into <a href="https://oss.sonatype.org/" class="external">Sonatype Nexus Professional</a>. This is where you will be able to see released and staged artifacts that you have uploaded.  Note that when using Maven artifacts can be Released automatically.  When using Gradle, artifacts must be pushed from the Staging Repository into Releases.</p>

<h2>JIRA Ticket<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#JIRA-Ticket" class="wiki-anchor"></a></h2>

<p>Create a <a href="https://issues.sonatype.org/secure/CreateIssue.jspa?issuetype=21&amp;pid=10134" class="external">JIRA Ticket</a> to gain access to the <strong>mil.nga</strong> group, noting that you need your account to be authorized to the existing project</p>

<h2>PGP Key<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#PGP-Key" class="wiki-anchor"></a></h2>

<p>Artifacts must be signed with a PGP key. Follow the <a href="http://central.sonatype.org/pages/working-with-pgp-signatures.html" class="external">Sonatype PGP page</a> or the steps below:</p>


<ul>
<li>Download and install <a href="http://www.gnupg.org/download/" class="external">GPG</a></li>
<li>Create Key, using defaults is fine. Use your name and email address, empty comment is fine:<br><pre>gpg --gen-key
</pre></li>
<li>List Keys to verify your key was created:<br><pre>gpg --list-keys
</pre></li>
<li>Note your key id using <a href="http://central.sonatype.org/pages/working-with-pgp-signatures.html#listing-keys" class="external">this example</a></li>
<li>Export key as armored ascii:<br><pre>gpg -a --export &lt;email&gt;@&lt;address&gt;.com &gt; mykey.asc
</pre></li>
<li>Paste the full text key in mykey.asc to one or more keyserver sites trusted by Sonatype<br><a class="external" href="http://keyserver.ubuntu.com/">http://keyserver.ubuntu.com/</a><br><a class="external" href="https://pgp.mit.edu/">https://pgp.mit.edu/</a></li>
<li>If you need to delete your key for some reason, delete the private and public key:<br><pre>gpg --delete-secret-key "Your Name”
gpg --delete-key "Your Name" 
</pre></li>
</ul>

<h2>Build<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Build" class="wiki-anchor"></a></h2>

<h3>POM<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#POM" class="wiki-anchor"></a></h3>

<p>Your Maven or Gradle build should provide a POM file, either as a Maven pom.xml file or a generated pom through a Gradle build.gradle script.  Your POM file must provide <a href="http://central.sonatype.org/pages/requirements.html#sufficient-metadata" class="external">sufficient metadata</a></p>

<h3>Source and Javadoc<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Source-and-Javadoc" class="wiki-anchor"></a></h3>

<p>You should configure your Maven or Gradle build to build and include the source code and Javadoc.  See the example links below.</p>

<h2>Maven<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Maven" class="wiki-anchor"></a></h2>

<p>The Sonatype Maven guide is located <a href="http://central.sonatype.org/pages/apache-maven.html" class="external">here</a>.</p>

<h3>settings.xml<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#settingsxml" class="wiki-anchor"></a></h3>

<p>You will need a ~/.m2/settings.xml file with your GPG and JIRA information.</p>

<pre>&lt;settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" 
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
      xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                          http://maven.apache.org/xsd/settings-1.0.0.xsd"&gt;  
  &lt;servers&gt;
    &lt;server&gt;
      &lt;id&gt;gpg.passphrase&lt;/id&gt;
      &lt;passphrase&gt;GPG_PASSWORD&lt;/passphrase&gt;
    &lt;/server&gt;
    &lt;server&gt;
      &lt;id&gt;ossrh&lt;/id&gt;
      &lt;username&gt;JIRA_USERNAME&lt;/username&gt;
      &lt;password&gt;JIRA_PASSWORD&lt;/password&gt;
    &lt;/server&gt;
  &lt;/servers&gt;
&lt;/settings&gt;
</pre>

<h3>Example<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Example" class="wiki-anchor"></a></h3>

<p>For a Maven example, see one of the GeoPackage pom.xml files:<br><a class="external" href="https://github.com/ngageoint/geopackage-wkb-java/blob/master/pom.xml">https://github.com/ngageoint/geopackage-wkb-java/blob/master/pom.xml</a><br><a class="external" href="https://github.com/ngageoint/geopackage-core-java/blob/master/pom.xml">https://github.com/ngageoint/geopackage-core-java/blob/master/pom.xml</a><br><a class="external" href="https://github.com/ngageoint/geopackage-java/blob/master/pom.xml">https://github.com/ngageoint/geopackage-java/blob/master/pom.xml</a></p>

<h3>Publish<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Publish" class="wiki-anchor"></a></h3>

<p>To publish the artifacts to the central repository, run the Maven deploy command</p>


<pre>mvn clean deploy
</pre>

<h2>Gradle<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Gradle" class="wiki-anchor"></a></h2>

<p>The Sonatype Gradle guide is located <a href="http://central.sonatype.org/pages/gradle.html" class="external">here</a>.</p>

<h3>gradle.properties<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#gradleproperties" class="wiki-anchor"></a></h3>

<p>You will need properties in your ~/.gradle/gradle.properties file with your GPG and JIRA information.</p>

<pre>ossrhUsername=JIRA_USERNAME
ossrhPassword=JIRA_PASSWORD

signing.keyId=GPG_KEY_ID
signing.password=GPG_PASSWORD
signing.secretKeyRingFile=/Users/USER_NAME/.gnupg/secring.gpg
</pre>

<h3>Example<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Example-2" class="wiki-anchor"></a></h3>

<p>For a Maven example, see the GeoPackage Android build.gradle file:<br><a class="external" href="https://github.com/ngageoint/geopackage-android/blob/master/geopackage-sdk/build.gradle">https://github.com/ngageoint/geopackage-android/blob/master/geopackage-sdk/build.gradle</a></p>

<h3>Publish<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Publish-2" class="wiki-anchor"></a></h3>

<p>Using the example build.gradle, change the <em>remotePublish</em> variable to <strong>true</strong>.  Then run the <em>uploadArchives</em> Gradle task.</p>

<h3>Release<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Release" class="wiki-anchor"></a></h3>

<p>Follow the <a href="http://central.sonatype.org/pages/releasing-the-deployment.html" class="external">Sonatype releasing the deployment</a> instructions or the steps below:</p>

<ul>
<li>Log into <a href="https://oss.sonatype.org/" class="external">Sonatype Nexus Professional</a> and find the new repository under Staging Repositories.</li>
<li>Click on the repository and verify things look correct</li>
<li>Click Close when the repository is selected</li>
<li>Once the repository has successfully processed, click Release to release it</li>
</ul>

<h2>Post Release<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Post-Release" class="wiki-anchor"></a></h2>

<p>From the <a href="http://central.sonatype.org/pages/ossrh-guide.html#releasing-to-central" class="external">Sonatype guide</a>:</p>

<p>"Upon release, your component will be published to Central: this typically occurs within 10 minutes, though updates to "search:https://search.maven.org/ can take up to two hours."</p>

<ul>
<li>You should immediately be able to see your artifacts in <a href="https://oss.sonatype.org/" class="external">Sonatype Nexus Professional</a></li>
<li>After some time, you should be able to <a href="http://repo1.maven.org/maven2/mil/nga/" class="external">browse to your artifact</a>.  At this time it should be usable by other libraries.</li>
<li>After a few hours, your artifact should show up in a <a href="http://search.maven.org/#search|ga|1|mil.nga" class="external">search</a>.</li>
</ul>

<p>Update your pom.xml or build.gradle versions as needed so the next release is correct and doesn't override the version in the repository.</p>

<a name="Java-Libraries"></a>
<h2>Java Libraries<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Java-Libraries" class="wiki-anchor"></a></h2>

Recommended steps for releasing a Java Maven repository

* Update any dependencies needed in `pom.xml`
* Update `CHANGELOG.md` with release version, URL, date, and changes made
* Update `README.md` with new release version
* Update `docs/index.html` with new release version
* Verify build and run tests
   * `mvn clean install`
* Commit all changes to sub branch (such as `develop`)
* Verify GitHub Actions workflows pass for sub branch
* Merge sub branch to `master` branch
* Verify GitHub Actions workflows pass for `master` branch
* Publish the library
   * `mvn clean deploy`
* Update the Javadoc
   * Grab the `<library>-<version>-javadoc.jar` from the deploy build or Maven Central Repository
   * Replace the Javadoc under `docs/docs/api` and commit to `master`
      * `jar -xvf <library>-<version>-javadoc.jar`
* Create a new GitHub release for the version using previous versions as a template
   * Attach the Maven Central Repository artifacts to the release
      * `<library>-<version>-javadoc.jar`
      * `<library>-<version>-sources.jar`
      * `<library>-<version>.jar`
      * `<library>-<version>.pom`
   * If the library has standalone jar(s) and/or utilities, retrieve them from the GitHub Actions workflow and attach
      * `<library>-<version>-standalone.jar`
      * `<name>.zip`
* Set up the next version
   * Update the `pom.xml` next version
   * Add the next version to `CHANGELOG.md`
   * Commit to `master`
   * Merge `master` down to development branch such as `develop`

<a name="Android-Libraries"></a>
<h2>Android Libraries<a href="https://redmine.devops.geointservices.io/projects/mobile-apps/wiki/The_Central_Repository#Android-Libraries" class="wiki-anchor"></a></h2>

Recommended steps for releasing an Android Maven repository

* Update any dependencies needed in `build.gradle` and `<name>/build.gradle`
* Update `CHANGELOG.md` with release version, URL, date, and changes made
* Update `README.md` with new release version
* Update `docs/index.html` with new release version
* Verify build and run tests in Android Studio
* Commit all changes to sub branch (such as `develop`)
* Verify GitHub Actions workflows pass for sub branch
* Merge sub branch to `master` branch
* Verify GitHub Actions workflows pass for `master` branch
* Publish the library
   * Run the `publish` gradle task
   * Log into [Sonatype](https://oss.sonatype.org/)
   * Go to [Staging Repositories](https://oss.sonatype.org/#stagingRepositories) and `Refresh`
   * View and `Close` the published repository
   * Wait for the Repository to close and then `Release` it w/ `Automatically Drop` enabled
* Update the Javadoc
   * Grab the `<library>-<version>-javadoc.jar` from Sonatype or Maven Central Repository
   * Replace the Javadoc under `docs/docs/api` and commit to `master`
      * `jar -xvf <library>-<version>-javadoc.jar`
* Create a new GitHub release for the version using previous versions as a template
   * Attach the Maven Central Repository artifacts to the release
      * `<library>-<version>-javadoc.jar`
      * `<library>-<version>-sources.jar`
      * `<library>-<version>.aar`
      * `<library>-<version>.pom`
      * `<library>-<version>.module`
   * If the library has an apk, retrieve from the GitHub Actions workflow and attach
      * `<name>.apk`
* Set up the next version
   * Update the `<name>/build.gradle` next version
   * Add the next version to `CHANGELOG.md`
   * Commit to `master`
   * Merge `master` down to development branch such as `develop`