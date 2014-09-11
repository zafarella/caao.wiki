Welcome to the caao wiki

The project consists of the following structure

## Back-end
   The osgi based server. Original implementation were using knopflerfish for the runtime, however the runtime was lacking maven support, this is why the project migrated to Felix from Apache.

## Front-end
  Android

## Building instruction

## Using maven
Check out the project using 
`
git clone git@github.com:zafarella/caao.git
`

and do
`
mvn install -T2C
`
See more at release.sh

##IDE

## IDEA
* Just import maven project, the rest should work. Idea has a bug on Linux - it does not reads the env variables -- workaround: 
```bash -l /opt/idea/bin/idea.sh```

## Eclipse
You will need:
* Maven plugin
* git client (if wanna commit for eclipse)