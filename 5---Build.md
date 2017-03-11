Each release of the plugin includes the final hpi installer, but if you'd like to build from the source code you have to follow these steps:  
* Clone the master branch of this repo.  
* Download [Maven](https://maven.apache.org/)  
* Set up Maven to work locally with Jenkins plugins as described in the this [post](http://googlielmo.blogspot.ie/2015/07/implementing-jenkins-plugin-from.html) of my personal blog.  
* Move to the root directory of the plugin (that containing the *pom.xml* file) and execute the following command:  
*$MAVEN_HOME/bin/mvn install*  
  
At the end of this process the hpi file can be found in the *target* directory.