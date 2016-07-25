If you want to deploy project on your computer you should have installed the following next components:

- Java 1.7 version or higher. If you do not have Java - download now on https://java.com/ru/download/;
- Apache Maven. Link to download - https://maven.apache.org/download.
- Apache Tomcat 7. Link to download - https://tomcat.apache.org/download-70.
- Git (be a plus). Link to download - https://git-scm.com/downloads;

**Step zero.** For example, you will be clone project to D:/Project/foodapp/ (Possibly, you will have other path to work directory. Change this path if necessary). First, clone project from git. Open the Git and type next commands:
```
cd D:
cd Project
git clone https://github.com/Jurrio/foodapp.git
```

So, now you should configured maven and tomcat to tomcat-maven-plugin. If you have already configured tomcat-users.xml and maven's settings.xml - you go to step three. 

**Step one.** In the directory where you installed Tomcat you have file _conf/tomcat-users.xml_. Open this file in your text editor. In this file you can find next tag:
```
<tomcat-users>
...
</tomcat-users>
```

Inside this tag you will add next lines:
```
<role rolename="manager-script"/>
<user username="maven" password="maven" roles="manager-script"/>
```

After it save this file and go to next step.

**Step two.** In the directory where you installed maven you have file _conf/settings.xml_. Open this file in text editor. In this file you can find next tag:
```
<servers>
...
</servers>
```
Inside this tag you will add next lines:
```
<server>
  <id>local-tomcat-7</id>
  <username>maven</username>
  <password>maven</password>
</server>
```

After it save this file. You have configured tomcat and maven. 

Step one and step two you are doing once. Don't repeat these steps again!

**Step three**. Open the command line and move to project's directory. For example, you cloned project in D:/Project/foodapp/. You should input next commands:
```
D:
cd Project\foodapp
```
Next step is deploy this project. We will do it with a single command. Input in command line:
```
mvn tomcat7:deploy
```
After open your browser and go to next page:

http://localhost:8080/candylife-0.0.1-SNAPSHOT/

If you changed anything or you downloaded new version app - repeat step three and input in command line:
```
mvn tomcat7:redeploy
```
If you want undeployed app input in command line:
```
mnv tomcat7:undeploy
```
If something is not working as it should be - connect with me. Thank you!