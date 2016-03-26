# Architecture

Project structure follows

```
├── android
│   └── caao-android-app  --> the android client (uses gradle)
├── databases             --> database related files       
│   ├── caao_mysql
│   └── cassandra
├── front-end             --> the front-end
│   └── caao-vaadin-front-end
└── osgi                  --> the OSGi bundle and test project for it
    ├── CAAOOSGiBundle
    └── OSGiBundleTest
```

## Back-end
   The osgi based server. Original implementation were using knopflerfish for the runtime, but later have been migrated to 
   Felix from Apache.

## Front-end
   System has two client/front-ends 
   * Android
   * Web based UI
The purpose of android app is to serve as main client application. The web front-end assumed to be used from the tablet or desktop browser to provide more rich functionality.

## Building instruction

You can build the project via whatever works for you. From build tools it uses [maven](maven.apache.org) and [gradle](www.gradle.org) (implementing).

## Using maven
Check out the project using 
`
git clone git@github.com:zafarella/caao.git
`
and do
`
mvn install -T2C
`
or see more at release.sh

### IDEA
* Just import maven project, the rest should work. Idea has a bug on Linux - it does not reads the env variables -- workaround: 
```bash -l /opt/idea/bin/idea.sh```

### Eclipse
You will need:
* Maven plugin
* git client (if wanna commit from eclipse)

### Continuous integration

Project uses the free CI server from [Travis CI GmbH](https://travis-ci.org). For open-source project it is free of charge. Documentation of the CI server [follows](http://docs.travis-ci.com/).
