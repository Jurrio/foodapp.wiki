If you want to deploy project on your computer you have the following next components must be installed:

- Java 1.7 version or higher. If you do not have Java - download now on https://java.com/ru/download/;
- Apache Maven. Link to download - https://maven.apache.org/download.
- Apache Tomcat 7. Link to download - https://tomcat.apache.org/download-70.
- Git. Link to download - https://git-scm.com/downloads;

We used tomcat7-maven-plugin for fast deploy on server. If you would prefer go a long way - please follow the instruction on this page - https://github.com/Jurrio/foodapp/wiki/Deploy-intruction

You can make change in two files. In the directory where you installed Tomcat you have file conf/tomcat-users.xml. Open this file in your favorite text editor. (I recommend notepad++ :+1: ) In this file you can find next tag:
'''
<tomcat-users>
<!--
  NOTE:  By default, no user is included in the "manager-gui" role required
...
bla-bla-bla
...
</tomcat-users>
'''