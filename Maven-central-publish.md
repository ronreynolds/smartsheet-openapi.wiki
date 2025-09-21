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