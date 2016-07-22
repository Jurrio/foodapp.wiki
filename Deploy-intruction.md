This manual is for users of windows XP, Windows 7, Windows 8.1, Windows 10, Windows Server 2008 and Windows Server 2012. If you execute the command shown here in other operating systems, we do not accept any liability.

If you want to deploy project on your computer you have the following next components must be installed:

- Java 1.7 version or higher. If you do not have Java - download now on https://java.com/ru/download/;
- Apache Maven. Link to download - https://maven.apache.org/download.cgi;
- Apache Tomcat 7. Link to download - https://tomcat.apache.org/download-70.cgi;
- Git. Link to download - https://git-scm.com/downloads;

For example, you will be clone project in D:/Project/foodapp/, and Tomcat server located on D:/Apache/Tomcat7. You will have other paths to folders, so enter the correct path.
First, clone project from git. For this open the git and type next commands:
```
cd D:
cd Project
git clone https://github.com/Jurrio/foodapp.git
```
Next, open the command line (Win+R and type _cmd_) and type next commands:
```
D:
cd Project\foodapp_ 
mvn package_
copy target\candylife-0.0.1-SNAPSHOT.war D:\Apache\Tomcat7\webapps
```

If you have message Access Denied in this step - run command line by administrator.

If one of path have a space symbols - you must take the entire path in quotation marks. For example, if you have Tomcat in C:\Program Files\Apache Tomcat 7.0\ you should use this command:
```
copy target\candylife-0.0.1-SNAPSHOT.war "C:\Program Files\Apache Tomcat 7.0\"
```
After open your browser and go to next page:
```
http://localhost:8080/candylife-0.0.1-SNAPSHOT/
```