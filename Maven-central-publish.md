as part of trying to fix the Smartsheet SDK publish issue to Maven Central, as is my wont, is to start with documentation to track findings, steps, and, possibly, missteps, along the path to creating a thing or fixing a complex issue.  

# AI Overview
copied from Google's AI overview of `"how to push build artifact to maven central"` (as of 2025-09-21):

Publishing a build artifact to Maven Central requires several steps, primarily involving Sonatype's OSSRH (Open Source Software Repository Hosting) and GPG signing.
## One-Time Setup with Sonatype:
* Create a Sonatype JIRA Account: 
  * Register for an account on Sonatype's JIRA instance.
* Create a New Project Ticket: 
  * Submit a JIRA ticket to request a new project and define your Group ID. This ticket will be used to track your project's publication.
* Prove Domain Ownership: 
  * Verify ownership of the domain associated with your Group ID. This might involve setting up DNS records or other methods depending on your Group ID.

## GPG Key Setup:
* Install GnuPG: 
  * Download and install GnuPG to generate and manage your GPG keys.
* Generate a GPG Key: 
  * Create a new GPG key pair (public and private) for signing your artifacts.
* Distribute Public Key: 
  * Upload your public key to a public key server (e.g., hkp://pool.sks-keyservers.net) so users can verify your artifact signatures.

## Configure your Maven Project (`pom.xml`):
* Add Distribution Management: 
  * Include the `<distributionManagement>` section in your pom.xml to specify the Sonatype OSSRH repositories for snapshots and releases.
* Add Build Plugins:
  * Configure the `maven-source-plugin`, `maven-javadoc-plugin`, and `maven-gpg-plugin` to generate source and Javadoc JARs and sign your artifacts.
* Define Release Profile:
  * Create a Maven profile (e.g., release) that activates the GPG signing and deployment to OSSRH for releases.

## Configure Maven Settings (`settings.xml`):
* Add Server Credentials: 
  * Define server entries in your `settings.xml` with your Sonatype JIRA credentials for authentication when deploying to OSSRH.

## Deploying the Artifact:
* For Snapshots:
  * You can deploy snapshots to the Sonatype snapshot repository using mvn deploy.
* For Releases:
  * Prepare Release: 
    * Use `mvn release:prepare` to update versions, tag your SCM, and prepare for the release.
  * Perform Release: 
    * Use `mvn release:perform` to build the artifact, sign it with your GPG key, and deploy it to the Sonatype staging repository.
  * Release in OSSRH: 
    * Log into Sonatype's Nexus Repository Manager, find your staged release, and "Release" it to Maven Central. This process involves a final review and synchronization to Maven Central.

## Important Considerations:
* Passphrase Security: Keep your GPG key passphrase secure.
* Automated Builds: 
  * Consider using CI/CD tools like GitHub Actions or Azure Pipelines to automate the publishing process, securely managing GPG keys and credentials.

# Gradle-specific AI Overview
(some of this is repeated from the non-Gradle-specific version above; i tend to start with everything and then prune down via revisions).

## Prerequisites and Setup:
* Sonatype Account:
  * Create an account on Sonatype's JIRA. This account will be used for managing your releases on OSSRH (Sonatype's Open Source Software Repository Hosting).
* Claim Namespace (Group ID):
  * Request a group ID (e.g., com.yourdomain) on Sonatype JIRA and prove ownership of the domain associated with it. For GitHub-based projects, io.github.username can be used and verified via the project URL.
* GPG Key Pair:
  * Generate a GPG key pair for signing your artifacts. This is a mandatory security requirement for Maven Central. Publish your public key to a public key server.
* Credentials:
  * Store your Maven Central credentials (username and password) and GPG key information securely, typically in your user's home `gradle.properties` file or environment variables, avoiding direct inclusion in your project's `build.gradle` or version control.

## Gradle Project Configuration:
* Apply Plugins: 
  * In your `build.gradle` file, apply the `maven-publish` plugin and potentially the signing plugin.
```
    plugins {
        id 'java' // Or 'java-library', 'java-gradle-plugin', etc.
        id 'maven-publish'
        id 'signing'
    }
```
* Configure Publishing: 
  * Define your publication, including the group, artifact ID, and version. Configure the Maven Central repository URL and add signing.
```
    publishing {
        publications {
            mavenJava(MavenPublication) {
                from components.java // Or specific component if needed
                groupId = 'com.yourdomain'
                artifactId = 'your-library'
                version = '1.0.0'

                pom {
                    name = 'Your Library Name'
                    description = 'A brief description of your library'
                    url = 'https://github.com/yourusername/your-library'
                    licenses {
                        license {
                            name = 'The Apache License, Version 2.0'
                            url = 'http://www.apache.org/licenses/LICENSE-2.0.txt'
                        }
                    }
                    developers {
                        developer {
                            id = 'yourid'
                            name = 'Your Name'
                            email = 'your.email@example.com'
                        }
                    }
                    scm {
                        connection = 'scm:git:git://github.com/yourusername/your-library.git'
                        developerConnection = 'scm:git:ssh://github.com:yourusername/your-library.git'
                        url = 'https://github.com/yourusername/your-library'
                    }
                }
            }
        }
        repositories {
            maven {
                name = "OSSRH"
                url = uri("https://s01.oss.sonatype.org/service/local/staging/deploy/maven2/")
                credentials {
                    username = System.getenv("SONATYPE_USERNAME") ?: project.findProperty("sonatypeUsername")
                    password = System.getenv("SONATYPE_PASSWORD") ?: project.findProperty("sonatypePassword")
                }
            }
        }
    }

    signing {
        sign publishing.publications.mavenJava
    }
```
* Include Sources and Javadoc (Recommended).
```
    java {
        withSourcesJar()
        withJavadocJar()
    }
```
## Publishing and Release:
* Publish to OSSRH: 
  * Execute the Gradle task to publish your artifacts to the Sonatype OSSRH staging repository.
  * `./gradlew publish`
* Manage on Sonatype:
  * After successful publication, log in to the Sonatype Nexus Repository Manager (OSSRH) portal. Your artifacts will be in a "Staging" repository.
* Close and Release:
  * In OSSRH, close the staging repository to validate the artifacts. If validation is successful, you can then release the repository, which will synchronize your library to Maven Central.

## Important Considerations:
* Security:
  * Never commit sensitive information like GPG private keys or Sonatype credentials directly into your version control. Use environment variables or local gradle.properties files.
* Testing:
  * Before publishing to Maven Central, test your publication locally using `publishToMavenLocal`.
* Documentation:
  * Ensure your POM file contains accurate and complete metadata, including licenses, developers, and SCM information.
