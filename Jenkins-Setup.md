# Pre-req: Oracle JDK 8
# Download latest Jenkins war from the below location:
http://mirrors.jenkins-ci.org/war/latest/jenkins.war
# Setup Jenkins to Run as Service:
1. Create system Environment variable named JENKINS_HOME and setup its value, say C:\MySoftwares\Jenkins\.jenkins
2. Run from command line **java -jar jenkins.war**. This runs the Jenkins on the default port 8080. we can use the below command to run jenkins on other port
**java -jar jenkins.war --httpPort=8088**
3. Open in browser localhost:8080
4. Click on "**Manage Jenkins**" link and then click on "**Install as Windows Service**" and setup the installation directory as **C:\MySoftwares\Jenkins** and click on **Yes** button to restart the Jenkins as service

