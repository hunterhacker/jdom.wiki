The objective is to make the JDOM 1.1.2 jar available on maven-central so that other projects can just suck in the jdom jars by setting the appropriate dependencies in their project configurations.

# Objectives

* There must be a 1.1.2 jar in maven-central
* There must be the appropriate 'header' information so that others can easily access the jar.
* There must be a clear/documented procedure to follow for publishing subsequent 1.1.x jar versions

# Anti-Objectives

... yes, an 'invented' word, but, in a different sense: "What we don't want!"

* convert the 1.1.x branch in to a 'mavenized' build structure (though that may be considered for jdom2.x ). That being said, having a maven 'wrapper' around the current ant build process would be a possibility.

# Constraints

* there must be the smallest possible code change in the 1.1.2 branch.
* the jdom 1.1.2 and subsequent official release will still be published on www.jdom.org.

# Considerations

* One option is to do the whole process 'manually', like this 'unofficial' jdom jar in maven-central http://search.maven.org/#browse|100982423   - in fact, the 'owner' of this should be contacted... how to find that out?
* The procedure established for setting up 1.1.2 Maven publishing will likely establish the 'pattern' for JDOM2 publising as well, so it should take in to consideration the fact that when JDOM2 finally gets published in maven-central, there will be users who want to remain on the 1.1.x series of maven releases, and other users who will pull from the 2.x releases.