To build the project you will need following tools installed on your machine:

* [JDK 7/8]() 8 is better
* [maven](https://maven.apache.org/)
* [gradle] (https://gradle.org/)
* [android SDK](https://developer.android.com/sdk/index.html)

### Linux
```bash
sudo apt-get install openjdk-8-jdk
sudo apt-get install maven
sudo add-apt-repository ppa:cwchien/gradle
sudo apt-get update
sudo apt-get install gradle-2.5
sudo add-apt-repository ppa:paolorotolo/android-studio
sudo apt-get update
sudo apt-get install android-studio
```

###OS-X

```bash
brew cask install java
brew install mvn
brew install gradle
brew install android-sdk
```

### Windows
```batch
#TODO
```

Make sure you have them installed before proceeding. You clone the repo now with
```
git@github.com:zafarella/caao.git
```
and build the project:
```
cd caao
mvn clean install -T2C
```

This will give you all artifacts:
* OSGi bundle
* android APK