## Description
Some project like `geronimo-javamail_1.6_spec` `pom.xml` were configured to perform releases for Tomitribe nexus.

## Prepare
`mvn release:prepare -Darguments="-Dmaven.javadoc.skip=true" -DreleaseVersion=0.0.1-TT.M1 -DdevelopmentVersion=0.0.1-TT.M2-SNAPSHOT`


## Perform
`mvn release:perform -Darguments="-Dmaven.javadoc.skip=true"`
