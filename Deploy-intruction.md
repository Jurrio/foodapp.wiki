If you want to deploy project on your computer you have the following next components must be installed:

- Java (1.7 version or higher);
- Apache Maven;
- Apache Tomcat 7;
- Git;

For example, you will be clone project in D:/Project/foodapp/, and Tomcat server located on D:/Apache/Tomcat7. You will have other paths to folders, so enter the correct path. \\ 
First, clone project from git. For this open the git and type next commands: \\ 
> _cd D:_ \\ 
> _cd Project_ \\ 
> _git clone https://github.com/Jurrio/foodapp.git_ \\
Next, open the command line (Win+R and type _cmd_) and type next commands: \\ 
> _D:_ \\ 
> _cd Project\foodapp_ \\ 
> _mvn package_ \\ 
> _copy target\candylife-0.0.1-SNAPSHOT.war D:\Apache\Tomcat7\webapps_ \\ 
If you have message Access Denied in this step - run command line by administrator. \\ 
If either of path have a spice symbols - you must take the entire path in quotation marks. For example, if you have Tomcat in C:\Program Files\Apache Tomcat 7.0\ you should use this command as \\ 
> _copy target\candylife-0.0.1-SNAPSHOT.war "C:\Program Files\Apache Tomcat 7.0\"_ \\ 
After open your browser and go to next page: \\ 
> _http://localhost:8080/candylife-0.0.1-SNAPSHOT/_ \\ 
