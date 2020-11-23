## Installing the SonarQube service
Installing a local instance of the SonarQube service.

* See https://docs.sonarqube.org/latest/setup/get-started-2-minutes/

## Getting a new SonarQube project token

* Open http://localhost:9000/
* Create a new project, select _Java_, _Gradle_
* Generate YOUR_SONARQUBE_PROJECT_TOKEN

## Adding SonarQube to your Android project

* Open your Android project
* Open the _build.gradle_ file
* After the _buildscript { ... }_ block, add

      plugins {
          id "org.sonarqube" version "2.7"
      }

## Running SonarQube with your token

* Open a terminal, type:

      $ cd YOUR_ANDROID_PROJECT_PATH
      $ chmod +x gradlew
      $ ./gradlew sonarqube \
        -Dsonar.projectKey=blinky \
        -Dsonar.host.url=http://localhost:9000 \
        -Dsonar.login=YOUR_SONARQUBE_PROJECT_TOKEN


* Access the result on http://localhost:9000/