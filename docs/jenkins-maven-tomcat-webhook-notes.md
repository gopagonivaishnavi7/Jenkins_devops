# Jenkins CI/CD Notes

## Build and test with Maven, deploy with Tomcat

These notes describe an end-to-end CI/CD flow using GitHub, Jenkins, Maven, Tomcat, GitHub webhooks, and AI-assisted code changes.

```text
Developer changes code
        |
        v
GitHub branch
        | webhook notification
        v
Jenkins
        |
        v
Maven build and unit tests
        |
        v
WAR file created
        |
        v
Deploy to Tomcat
        |
        v
Updated application is live
```

The complete flow is **Code -> Build -> Test -> Deploy**.

## 1. Jenkins server setup

An EC2 instance was launched for Jenkins. Jenkins pulls source code from GitHub, builds and tests it, and deploys the resulting application.

```bash
sudo -i
```

Switch to the root user so software can be installed.

```bash
yum install java-21-amazon-corretto -y
java -version
```

Install Java 21 Amazon Corretto, which Jenkins needs to run, and verify the installed version. `-y` automatically answers yes during installation.

After following the Jenkins installation instructions for Red Hat from [jenkins.io](https://www.jenkins.io/), install and start Jenkins:

```bash
yum install jenkins -y
systemctl start jenkins
systemctl status jenkins
yum install git -y
```

Git lets Jenkins pull source code from GitHub. Jenkins can then be opened at:

```text
http://<Jenkins-Server-Public-IP>:8080
```

During first-time setup, Jenkins requests the initial admin password. Read it from the path shown on the Jenkins setup screen, install the suggested plugins, create an account, and finish setup.

> **Security:** Never share Jenkins or Tomcat passwords in screenshots, notes, or public posts. Store credentials in Jenkins credentials rather than in source code.

## 2. Pipeline stages

```text
Code -> Build -> Test -> Deploy
```

The Code stage was completed earlier; this session focused on Build, Test, and Deploy.

## 3. What does build mean?

Before deploying, a build checks whether code compiles, dependencies are available, tests pass, and the application can be packaged. Maven packages this Java web application as a `.war` file.

```text
Compile -> Unit Test -> Package -> Dependencies
```

- **Compile:** Converts Java code and checks for errors.
- **Unit test:** Checks whether individual functions work correctly.
- **Package:** Combines application files into a `.war`, `.jar`, or `.ear` file.
- **Dependencies:** Downloads external libraries required by the application.

## 4. Build tools and package types

Build tools include Maven, Ant, and Gradle. Maven was used for this Java application.

| Package | Full form / use |
| --- | --- |
| JAR | Java Archive; usually created for Java applications. |
| WAR | Web Archive; created for Java web applications. |
| EAR | Enterprise Archive; created for J2EE enterprise applications. |

The artifact depends on the application's technology: Java applications generally create JARs, Java web applications create WARs, and J2EE applications can create EARs. Node.js uses npm and `node_modules`; Python uses modules and packages.

> **Note:** Clicking **Build Now** starts the entire Jenkins job or pipeline run. Maven performs the actual build inside that run.

## 5. Creating the Jenkins job

Create a **Freestyle Project** from **Jenkins -> New Item** (the example job name was `java-mini-project`).

In the job configuration, choose **Source Code Management -> Git**, paste the HTTPS URL of the Java project repository, and select the intended branch. The example used `*/master`.

Save and click **Build Now**. Jenkins pulls the selected branch into its workspace. Verify the workspace path in **Job -> Build Number -> Console Output**. The workspace files can be inspected on the server:

```bash
cd <workspace-path-from-console-output>
ll
```

The files are also available from **Jenkins Job -> Workspace**.

## 6. Maven configuration in Jenkins

Configure Maven in **Manage Jenkins -> Tools -> Maven installations -> Add Maven**. The example installation name was `maven-1`.

Then configure the job's build step:

```text
Job -> Configure -> Build Steps -> Add Build Step
    -> Invoke top-level Maven targets

Maven Version: maven-1
Goals:         clean install
```

- `clean` removes the old `target` folder and previous build files.
- `install` compiles the code, runs unit tests, downloads dependencies, packages the application, and installs the artifact in the local Maven repository.

The build produces a `.war` file in the workspace's `target` directory.

## 7. Tomcat application server

Apache Tomcat is commonly used to host Java web applications. In real projects, Jenkins and Tomcat usually run on separate servers:

- Server 1: Jenkins CI server
- Server 2: Application server with Tomcat

Launch a separate EC2 instance for the application server and configure network access intentionally. The example used port 8080.

Tomcat was installed using the setup instructions from a `tomcat.sh` file in a forked setup repository. After installation, open:

```text
http://<Application-Server-Public-IP>:8080
```

The Tomcat Manager login uses the configured Tomcat credentials. The application is not visible in Manager until Jenkins deploys its WAR file.

## 8. Deploy the WAR file from Jenkins to Tomcat

Install the **Deploy to container** plugin from **Manage Jenkins -> Plugins -> Available Plugins**.

Configure the job's post-build action:

```text
Job -> Configure -> Post-build Actions
    -> Add post-build action
    -> Deploy war/ear to a container
```

Example WAR/EAR file pattern:

```text
target/*.war
```

Example context path:

```text
my-application
```

The application is then accessed at:

```text
http://<Application-Server-IP>:8080/my-application
```

Select Tomcat as the container and add its username and password as a Jenkins credential (the example credential ID was `tomcat-credentials`). Set the Tomcat URL through port 8080, for example:

```text
http://<Application-Server-Public-IP>:8080
```

After saving and clicking **Build Now**, Jenkins pulls the source, builds and tests it with Maven, creates the WAR, and deploys it to Tomcat. Refresh Tomcat Manager to see the deployed application.

## 9. Manual deployment problem

The example changed UI text in `src/main/webapp/index.jsp` and committed the update to GitHub. The application did not change immediately because Jenkins had not run again. A new build and deployment updated it.

This prompted the question: how can Jenkins build automatically whenever code is committed?

## 10. Automation using GitHub webhooks

A webhook lets GitHub notify Jenkins when an event, such as a push, occurs.

```text
Code commit in GitHub
        |
        v
GitHub sends webhook notification
        |
        v
Jenkins job triggers
        |
        v
Build -> Test -> Deploy
        |
        v
Application updates
```

In **GitHub Repository -> Settings -> Webhooks -> Add webhook**, configure:

```text
Payload URL:  http://<Jenkins-Server-Public-IP>:8080/github-webhook/
Content type: application/json
```

In the Jenkins job, enable **Build Triggers -> GitHub hook trigger for GITScm polling**, then save. A subsequent push should trigger the job without manually clicking **Build Now**.

> **Security and operations:** Do not expose Jenkins broadly to the internet without appropriate access controls. Restrict webhook and server access to the required network paths, use HTTPS where available, and protect Jenkins credentials.

## 11. Integrating AI tools

An AI tool such as ChatGPT or Claude can assist with repository changes. A possible flow is:

```text
Prompt -> AI reviews repository -> proposes UI change
      -> review and merge change -> GitHub webhook
      -> Jenkins build and tests -> Tomcat deployment
```

Example prompt:

> Review the code in my GitHub repository. Make the UI more user-friendly while preserving existing functionality. Show me the changes for review before they are merged.

Review AI-generated code before merging it to the main branch, especially in real projects.

## 12. Summary

- Installed Jenkins on an EC2 instance with Java 21 and Git.
- Reviewed Code, Build, Test, and Deploy stages.
- Learned about compilation, unit testing, packaging, and dependencies.
- Reviewed Maven, Ant, Gradle, and JAR, WAR, and EAR artifacts.
- Created a Jenkins Freestyle job connected to a GitHub branch.
- Configured Maven and ran `clean install`.
- Verified the WAR in the `target` directory.
- Installed Tomcat on a separate application server.
- Configured Jenkins to deploy the WAR to Tomcat.
- Learned why code changes need a new build and deployment.
- Configured GitHub webhooks to trigger Jenkins automatically.
- Reviewed an AI-assisted code-change workflow.

The end-to-end flow is **GitHub commit -> webhook -> Jenkins -> Maven build and tests -> WAR deployment to Tomcat**.
