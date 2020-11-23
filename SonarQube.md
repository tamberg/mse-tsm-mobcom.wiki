## Installing SonarQube
Installing a local instance of SonarQube

* https://docs.sonarqube.org/latest/setup/get-started-2-minutes/

## Adding SonarQube to an Android project

* Open your Android project
* Open the _build.gradle_ file
* After the _buildscript {}_ block, add
    plugins {
        id "org.sonarqube" version "2.7"
    }
