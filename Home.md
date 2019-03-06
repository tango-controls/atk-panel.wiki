
# How to release

To perform release you must have write permission on tango-controls/REPO and your ssh key uploaded to github (profile->settings->ssh and gpg keys).

First create a clean local copy of the repository: `git clone . release`. Go inside (`cd release`). Execute `mvn release:prepare`, it will ask for the release version (default is current version without __-SNAPSHOT__); tag name for the remote repository; next development version (default is release verion +1 -SNAPSHOT). In many cases  just press enter for each question.

Next command will deploy the built artifacts (pom.xml, .jar, -sources.jar) to the Tango bintray maven repository. But before doing that make sure you have the following code snippet in your settings.xml (`$HOME/.m2/settings.xml`):

```xml
<servers>
  <server>
      <id>bintray-tango-controls</id>
      <username>YOUR_BINTRAY_USERNAME</username>
      <password>YOUR_BINTRAY_API_KEY</password>
  </server>
</servers>
```

This allows maven to upload artifacts onto bintray. For this you must be in the tango-controls organization on bintray. Api key can be found in profile->Edit Profile->API Key.

Make sure you have set your environment variable MAVEN_OPTS=-Dhttps.protocols=TLSv1,TLSv1.1,TLSv1.2. Otherwise the connection to bintray will fail.
  
If it is the first release, i.e. a new project has been added. A new package has to be added to tango-controls/maven repository (there is a big green button on the right - add package).

Quote from bintray's [documentation](https://blog.bintray.com/2015/09/17/publishing-your-maven-project-to-bintray/):

>  "Under the Maven repository create a new package for your project. The package is merely a logical container 
> that   holds metadata about your project and annotates your files to allow Bintray to collect package and 
> version   level statistics.
> A good name for your package would be your main artifactId, but any name that logically identifies your project 
> will do just as well".

Without publishing the artifacts on the bintray, external users won't be able to build your projects.

Once this is checked execute `mvn release:perform`. This builds the jars and uploads them to bintray. The resulting jars can be found in `target/checkout/{module}/target`.

Go up `cd ..` and synchronize your local git repo with the origin: `git pull` or the upstream in case of fork (`git pull --rebase upstream master`)