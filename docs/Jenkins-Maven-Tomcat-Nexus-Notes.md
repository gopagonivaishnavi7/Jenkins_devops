# Jenkins CI/CD + Maven + Tomcat + Nexus - My Learning Notes

> My DevOps learning journey notes. Simple language, step by step.
> Repository: https://github.com/gopagonivaishnavi7/Jenkins_devops.git

## 1. Yesterday: Code -> Build -> Test -> Deploy

```text
Code -> Build -> Test -> Deploy
GitHub   Maven   Unit Test   Tomcat (Application Server)
         Jenkins does this automatically
```

- **Code**: Developer writes code and pushes to GitHub.
- **Build**: Jenkins takes code and Maven builds it.
- **Test**: Unit tests run. If test fails, build fails.
- **Deploy**: WAR file is deployed to Tomcat application server.

### What if deploy fails? Troubleshoot?
If new application fails in production:
- Users cannot use application -> **downtime**
- Downtime -> **business impact** -> client will not listen to excuses
- First step is NOT troubleshoot for hours. First step is **rollback**.

## 2. Rollback - Very Important Concept

**Rollback means getting back to previous working version.**

Example:
```text
war1 -> working good
war2 -> working good
war3 -> deployed to app server -> FAILED
```
Now we want to go back to war2 immediately.

Question: **Do we have previous version with us?**
- Yesterday answer was **NO**. We did not store old WAR files anywhere.
- We cannot use Git commands to get old WAR, because Git stores code, not built WAR file.
- New code creates new WAR. Old WAR is overwritten / lost.

So we need to **store every WAR file in one place**.

## 3. Artifact and Nexus

Technically, built WAR/JAR files are called **Artifacts**.

To store artifacts, companies use tools like:
- **Nexus**
- **JFrog Artifactory**
- **Amazon S3** (object storage)

We are using **Nexus** to store every WAR file.

New flow with Nexus:
```text
Code -> Build -> Test -> Artifact stored in Nexus -> Deploy
                              war1
                         Nexus -> war2
                              war3 -> app server
                              war4 -> if fail, rollback to war3/war2
```

Advantages:
- Every version is stored safely
- Rollback to previous version is possible
- Less downtime
- Same artifact can be deployed again anytime

## 4. How WAR File is Generated? Maven

After building and testing, we get a WAR file. Maven builds source code and generates WAR.

| Command | Explanation beside command |
|---|---|
| `mvn compile` | Only compiles code. Creates `target` folder. |
| `mvn test` | Compile + run unit tests. Test reports generated in `target`. |
| `mvn package` | Compile + test + package. WAR file created in `target`. |
| `mvn install` | Compile + test + package + install dependencies / artifact to local Maven repo. |
| `mvn clean` | Deletes `target` folder completely. Cleaning previous resources. |
| `mvn clean install` | First delete old target, then fresh compile, test, package, install. |

### Why clean?
We are not building for first time. Previous `target` files should be deleted, otherwise old files may mix with new files. Clean deletes previous target, then fresh build happens.

Order is fixed:
```text
compile -> test -> package -> install
```
If you run `mvn package`, Maven automatically does compile and test first.
If you run `mvn install`, Maven automatically does compile, test, package first.

## 5. How to Identify Project Type?

From Git repo files we can figure project type:

| Project | File | Meaning |
|---|---|---|
| Java / Maven | `pom.xml` | Project Object Model. Project info, dependencies, version stored here. |
| Python | `requirements.txt` | Python dependencies list. |
| Node.js | `package.json` | Node dependencies and project info. |

**Dependency means:** files/libraries mandatory for application to run. Without dependencies, application will not run.

`pom.xml` contains:
- groupId
- artifactId
- version
- dependencies and their versions
- project description

Even Maven is dependent on `pom.xml`. Maven reads dependencies from pom.xml, installs them, and creates WAR file with version mentioned in pom.xml.

## 6. Jenkins Installation - Recap

```bash
yum install java-17-amazon-corretto -y   # install Java for Jenkins, -y means yes automatically
java -version                            # check Java version
# paste Jenkins repo from jenkins.io -> RedHat
yum install jenkins -y                   # install Jenkins
systemctl start jenkins                  # start Jenkins service
systemctl status jenkins                 # check Jenkins running or not
yum install git -y                       # install Git, Jenkins needs Git to pull code
```

Open Jenkins:
```text
http://<Jenkins-IP>:8080
```
- Copy initial admin password path shown on screen
- `cat <path>` # shows password, copy output and paste in screen
- Install suggested plugins
- Create user: name, password, details -> Save

## 7. Create First Jenkins Job

1. New Item -> name with **no space** -> Freestyle Project -> OK
2. Source Code Management -> Git -> Repository URL -> branch `*/master`
3. Check `pom.xml` is present in repo or not
4. No credentials for public repo
5. Save
6. Manage Jenkins -> Tools -> Maven -> Add -> name -> Save
7. Job -> Configure -> Build Steps -> Add -> Invoke top-level Maven targets
8. Maven version select -> Goals: `clean install`
   - Generally we use `mvn clean install`
   - But Jenkins already integrated Maven, so no need to write `mvn` again in Goals. Only `clean install`.
9. Save -> Build Now
10. Unit test, package, dependencies all performed here
11. Go to Workspace -> `target` -> WAR file came

## 8. Deploy to Tomcat

Now deploy WAR on application server.

1. Create another EC2 instance for Tomcat, same security group
2. Connect with PuTTY -> `sudo -i` # become root user
3. Install Tomcat, start it
4. Open `http://<Tomcat-IP>:8080` -> Manager App -> user/password
5. Jenkins -> Manage Jenkins -> Plugins -> Available -> **Deploy to container** -> Install
6. Job -> Configure -> Post-build Actions -> Add -> **Deploy war/ear to a container**
7. Fill:
   - WAR/EAR files: `target/*.war` # WAR file location in workspace
   - Context path: `e-comer` # app opens at /e-comer
   - Container: Tomcat 9.x Remote
   - Tomcat URL: `http://<Tomcat-IP>:8080/` # only up to port, no /manager
   - Credentials: Add -> username `tomcat`, password `****`, ID, description -> select credential
8. Save -> Build Now

### Troubleshooting I Faced - Very Important
- **403 Access Denied**: Tomcat user had both `manager-gui, manager-script`. Jenkins needs only `manager-script`. Browser Manager needs `manager-gui`. Never give both to same user. Create 2 users.
  ```xml
  <user username="tomcat" password="****" roles="manager-script"/>
  <user username="admin" password="****" roles="manager-gui"/>
  ```
  File: `conf/tomcat-users.xml`
- **403 from outside IP**: Remove/comment `RemoteAddrValve allow="127..."` line in `webapps/manager/META-INF/context.xml`
- **401 Unauthorized**: Password in Jenkins Credentials is different from password in `tomcat-users.xml`. Both must match exactly.
- After changing Tomcat files, restart Tomcat compulsory:
  ```bash
  /root/apache-tomcat-9.0.124/bin/shutdown.sh  # stop Tomcat
  sleep 5                                       # wait
  /root/apache-tomcat-9.0.124/bin/startup.sh   # start Tomcat
  ```
- Test: `curl -u tomcat:**** http://localhost:8080/manager/text/list` # should show OK - Listed applications

## 9. Nexus Integration - Why One More Server?

Now integrate artifacts to our CI/CD process using Nexus.
Take one more server for Nexus.

1. Launch one more EC2 instance, minimum **20 GB volume**
2. Same security group, later open port **8081**
3. Connect with PuTTY
4. First install Java:
   ```bash
   yum install java-21-amazon-corretto -y  # new Nexus needs Java 21, Java 17 will fail
   java -version                           # check version
   ```
   Note: My class notes had Java 11/17, but Nexus 3.99.3 log said: `Nexus requires Java 21 or higher`. Always check log file.
5. Search in Chrome: install Nexus on Amazon Linux -> Download -> copy link address

## 10. Install Nexus

```bash
wget <link-address>              # web get, downloads file from internet
tar -zxvf <filename>             # unzip/extract tar file
useradd nexus                    # create nexus user, we cannot run Nexus as root user
chown -R nexus:nexus <filename>  # change owner to nexus user, -R means all files inside
cp -r nexus* sonatype-work /opt/ # copy extracted folders to /opt, default directory
su - nexus                       # switch to nexus user
cd /opt/                         # go to opt folder
ll                               # list files, check directories present
cd nexus-3.99.3-02/bin           # go inside Nexus bin folder to start service
./nexus start                    # start Nexus
./nexus status                   # check Nexus status
```

Open Nexus:
```text
http://<Nexus-IP>:8081
```

### Security Group for Nexus
If 8081 not added, page will not open.
EC2 -> Security -> click security group ID -> Edit inbound rules -> change port range to `8080-8081` -> Save. No need extra rule, modify existing one better.

### Nexus Not Loading - Troubleshooting I Faced
- `ERR_CONNECTION_REFUSED` means security group may be open, but Nexus inside is not running.
- Check: `ps -ef | grep nexus` # is Nexus process running?
- Check: `ss -tlnp | grep 8081` # is port 8081 listening?
- Check log: `tail -50 /opt/sonatype-work/nexus3/log/nexus.log` # diary of Nexus, real error here
- Error 1: Java 17 present, Nexus needs Java 21.
- Error 2: `nexus.vmoptions` asking `-Xms2703m -Xmx2703m` RAM. Small instance cannot give that much RAM, Nexus dies. Check `free -h` # shows total RAM.

## 11. Nexus First Login Setup

1. Open `http://<Nexus-IP>:8081`
2. Sign in -> username `admin`
3. It shows admin password file path. In terminal:
   ```bash
   cat /opt/sonatype-work/nexus3/admin.password  # shows first-time password
   ```
4. Paste password -> Get Started
5. Set new password -> Next
6. Restart after changing password if asked: `./nexus restart` # restart Nexus
7. Disable anonymous access -> Next -> Finish
8. Nexus dashboard opens

## 12. Create Repository in Nexus to Store Artifact

1. Settings (gear icon) -> Repository -> Repositories -> Create repository
2. Select **maven2 (hosted)** # we will host/upload our artifacts here
3. Name: `my-repo`
4. Deployment policy: **Allow redeploy** # same version can upload again, useful for learning
5. Create repository
6. Click `my-repo` -> Browse repository -> now empty, no files yet

## 13. Integrate Nexus with Jenkins

Jenkins and Nexus are separate tools, need plugin to integrate.

1. Jenkins -> Manage Jenkins -> Plugins -> Available -> **Nexus Artifact Uploader** -> Install
2. Job -> Configure -> Build Steps -> Add build step -> **Nexus artifact uploader**
3. Fill:
   - Nexus version: Nexus3
   - Protocol: HTTP
   - Nexus URL: `<Nexus-IP>:8081` # only IP and port, no http:// here
   - Credentials: Add -> username `admin`, password `****`, ID `nexus`, description `Nexus credentials` -> select
   - Group ID: from `pom.xml`, example `in.javahome`
   - Version: from `pom.xml`, example `8.8.8`
   - Repository: Nexus repo name, `my-repo`
   - Artifact ID: from `pom.xml`, example `myweb`
   - Type: `war` # we generated WAR file
   - File: `target/myweb.war` # exact name in target folder
4. Save -> Build Now
5. Refresh Nexus `my-repo` -> artifact stored there

## 14. Version Update Learning

In future, developer writes new code and pushes. That new WAR should store in Nexus as new version.

Practice done:
- Asked to add new service in application, pushed code to master branch
- Changed version in `pom.xml` from `8.8.6` to `8.8.7`
- Checked in GitHub branch
- Manually updated version in Jenkins Nexus uploader step also to `8.8.7`
- Build manually -> success, both versions updated/stored in Nexus

Learning: Every time version changes in `pom.xml`, update same version in Jenkins Nexus step also, otherwise confusion / redeploy issue. Later we will automate this.

## 15. Final Flow I Learned

```text
Developer Code (GitHub)
        |
     Jenkins
        |
Maven: clean -> compile -> test -> package (WAR)
        |
Artifact Upload to Nexus (my-repo)  <-- rollback safety
        |
Deploy WAR to Tomcat
        |
Application: http://<Tomcat-IP>:8080/e-comer
```

## Key Interview Points
- Artifact = built output like WAR/JAR
- Nexus = artifact repository manager
- Rollback = go back to previous working version
- `pom.xml` = Project Object Model for Maven Java project
- `mvn clean install` = delete old target + fresh build + test + package + install
- Jenkins deploy needs `manager-script`, browser manager needs `manager-gui`
- 403 = permission problem, 401 = password problem, Connection Refused = service not running

---
*Notes prepared from my handwritten class notes + practical troubleshooting. Passwords removed for GitHub safety.*
