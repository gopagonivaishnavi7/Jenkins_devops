# Jenkins CI/CD with Maven, Nexus and Tomcat

> My DevOps learning notes, in simple language, step by step.
> Repository: https://github.com/gopagonivaishnavi7/Jenkins_devops.git

**Contents:** [Big picture](#1-big-picture) · [Maven](#2-maven) · [Jenkins](#3-jenkins-setup) · [Tomcat](#4-tomcat-setup-and-deploy) · [Nexus](#5-nexus-setup) · [Jenkins + Nexus](#6-connect-jenkins-to-nexus) · [Rollback](#7-rollback) · [Troubleshooting](#8-troubleshooting) · [Interview](#9-interview-revision)

---

## 1. Big picture

```text
GitHub (code)
   |
Jenkins (automates everything below)
   |
Maven: compile -> test -> package (WAR)
   |
Nexus: store every version
   |
Tomcat: run the application
```

| Server | Purpose | Port |
|---|---|---|
| Jenkins | Automation | 8080 |
| Tomcat | Application server | 8080 |
| Nexus | Artifact repository | 8081 |

- **Artifact:** the built output, such as a WAR or JAR file.
- **Why Nexus?** Git stores source code, not built files. Nexus keeps every WAR so we can go back.
- Other options: JFrog Artifactory, Amazon S3.

---

## 2. Maven

`pom.xml` (Project Object Model) holds the groupId, artifactId, version and dependencies.
**Dependencies** are libraries the application needs.

| Command | What it does |
|---|---|
| `mvn clean` | Deletes the `target` folder |
| `mvn compile` | Compiles the code |
| `mvn test` | Compiles and runs unit tests |
| `mvn package` | Compiles, tests and creates the WAR in `target` |
| `mvn install` | Does `package`, then copies the artifact to the local Maven repo (`~/.m2`) |
| `mvn clean install` | Fresh build from the start |

Identify the project type: `pom.xml` = Java (Maven), `requirements.txt` = Python, `package.json` = Node.js.

---

## 3. Jenkins setup

```bash
sudo -i
yum install java-21-amazon-corretto -y   # recent Jenkins needs Java 21
# add the Jenkins repo from jenkins.io (Red Hat section)
yum install jenkins git -y
systemctl enable --now jenkins           # start now and after every reboot
systemctl status jenkins
```

1. Open `http://<Jenkins-IP>:8080`.
2. `cat` the password file shown on screen and paste the password.
3. Install suggested plugins and create your user.
4. **Manage Jenkins → Tools → Maven → Add**.

### First job
1. **New Item** → name without spaces → **Freestyle project**.
2. **Source Code Management → Git** → repo URL → branch `*/master`.
3. **Build Steps → Invoke top-level Maven targets** → Goals: `clean install` (no `mvn`).
4. **Save → Build Now**.
5. Check **Workspace → target** for the WAR file.

---

## 4. Tomcat setup and deploy

1. Launch a second EC2 instance, install Java and Tomcat, and start it.
2. Create **two** users in `conf/tomcat-users.xml`:

```xml
<user username="tomcat" password="****" roles="manager-script"/>  <!-- Jenkins -->
<user username="admin"  password="****" roles="manager-gui"/>     <!-- browser -->
```

3. In `webapps/manager/META-INF/context.xml`, comment out `RemoteAddrValve` (practice only, as it allows outside access).
4. Restart Tomcat:

```bash
/root/apache-tomcat-9.0.124/bin/shutdown.sh
sleep 5
/root/apache-tomcat-9.0.124/bin/startup.sh
```

5. In Jenkins, install the **Deploy to container** plugin.
6. **Post-build Actions → Deploy war/ear to a container:**

| Field | Value |
|---|---|
| WAR/EAR files | `target/*.war` |
| Context path | `e-comer` |
| Container | Tomcat 9.x Remote |
| Tomcat URL | `http://<Tomcat-IP>:8080/` (no `/manager`) |
| Credentials | the `tomcat` user |

App URL: `http://<Tomcat-IP>:8080/e-comer`

---

## 5. Nexus setup

**Server:** 8 GB RAM worked for me, with at least a 20 GB disk. A small server can freeze.

```bash
sudo -i
yum install java-21-amazon-corretto -y
wget <nexus-download-link>
tar -zxvf <downloaded-file>.tar.gz
useradd nexus                                        # never run Nexus as root
chown -R nexus:nexus nexus-3.99.3-02 sonatype-work
mv nexus-3.99.3-02 sonatype-work /opt/
su - nexus
cd /opt/nexus-3.99.3-02/bin
./nexus start
./nexus status
```

**Security group:** allow port `8081`. Opening ports to `0.0.0.0/0` is for practice only; restrict to your IP when possible.

### First login
1. Open `http://<Nexus-IP>:8081` and wait a few minutes if needed.
2. User `admin`, password from:
   ```bash
   cat /opt/sonatype-work/nexus3/admin.password
   ```
3. Set a new password and disable anonymous access.

### Create a repository
**Settings → Repositories → Create repository → maven2 (hosted)**

- Name: `myrepo`
- Version policy: **Release**
- Deployment policy: **Allow redeploy** (for learning)

---

## 6. Connect Jenkins to Nexus

1. Install the **Nexus Artifact Uploader** plugin.
2. Add the build step **below** the Maven step.

| Field | Value |
|---|---|
| Nexus version | Nexus3 |
| Protocol | HTTP |
| Nexus URL | `<Nexus-IP>:8081` (no `http://`) |
| Credentials | Nexus `admin` user |
| GroupId | `in.javahome` |
| Version | `8.8.8` (same as `pom.xml`) |
| Repository | `myrepo` (exact spelling) |
| ArtifactId | `myweb` |
| Type | `war` |
| File | `target/myweb.war` |

3. **Save → Build Now**, then browse `myrepo` for `in/javahome/myweb/8.8.8`.

**New release:** change the version in `pom.xml`, push, and change the same version in Jenkins.

---

## 7. Rollback

**Rollback = go back to the previous working version.** When production fails, restore service first and investigate afterwards.

Example: go back to 8.8.7 (if it is stored in Nexus). Each command asks for a password.

```bash
curl -u admin -o myweb.war \
  http://<Nexus-IP>:8081/repository/myrepo/in/javahome/myweb/8.8.7/myweb-8.8.7.war

curl -u tomcat -T myweb.war \
  "http://<Tomcat-IP>:8080/manager/text/deploy?path=/e-comer&update=true"
```

---

## 8. Troubleshooting

| Problem | Likely cause | Fix |
|---|---|---|
| Server or PuTTY freezes | Not enough RAM | `free -h`, use a bigger instance |
| Page fails after stop/start | Public IP changed | Use the new IP, also in Jenkins |
| `ERR_CONNECTION_REFUSED` | Service not running | Check process, port and log |
| Page keeps loading | Wrong IP, port blocked or server stuck | Check IP, security group, RAM |
| `Nexus requires Java 21` | Old Java | Install Java 21 |
| `./nexus: No such file` | You are in `/bin` | `cd /opt/nexus-3.99.3-02/bin` |
| `war file doesn't exist` | Wrong File path | `target/myweb.war` |
| `Could not find artifact ... in mrepo` | Repository name typo | Use the exact name, `myrepo` |
| Tomcat `401` | Wrong password | Match `tomcat-users.xml` |
| Tomcat `403` | Role or IP restriction | Check roles and `context.xml` |

Useful checks:

```bash
ps -ef | grep nexus
ss -tlnp | grep 8081
tail -50 /opt/sonatype-work/nexus3/log/nexus.log
curl -I http://localhost:8081
```

**Habit:** read the console output from the first error, then change one thing at a time.

---

## 9. Interview revision

**What is an artifact?** The built output of the code, such as a WAR or JAR.

**Why use Nexus?** To store versioned artifacts, so any version can be deployed again.

**`package` vs `install`?** `install` also copies the artifact to the local Maven repo.

**What does `clean` do?** Deletes `target`, so old files don't mix with new ones.

**How do you handle a failed deployment?** Roll back to the last working version, then find the cause.

---
*Passwords are removed for safety.*
