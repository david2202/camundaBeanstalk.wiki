# Camunda Elastic Beanstalk Deployment

This project assembles a deployment package that can be deployed onto AWS Elastic Beanstalk.  The deployment will automatically configure the Elastic Beanstalk vanilla Tomcat to be a Camunda server.

All required components are pulled in as dependencies.  Unfortunately the Camunda distribution which contains the required additional tomcat libraries is not available in any repositories.  You will need to download and install it locally:

    mvn install:install-file -Dfile=camunda-bpm-tomcat-7.5.0.zip -DgroupId=org.camunda.bpm -DartifactId=camunda-distro -Dversion=7.5.0 -Dpackaging=zip

A maven assembly is then used to construct a zip file containing the following:

* .ebextensions directory with required Elastic Beanstalk scripts and configuration
* camunda.war
* engine-rest.war
* Any process applications that have been included as a dependency

