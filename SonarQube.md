## Installing the SonarQube service
Installing a local instance of the SonarQube service.

* Download [sonarqube-8.5.1.38104.zip](https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-8.5.1.38104.zip)
* Unzip _sonarqube-8.5.1.38104.zip_ as a non-root user.
* On Windows, run _sonarqube\bin\windows-x86-64\StartSonar.bat_
* On MacOS or Linux, run _sonar.sh_ as a non-root user, e.g.

      $ cd sonarqube-8.5.1.38104/bin/macosx-universal-64
      $ ./sonar.sh console

For details, see https://docs.sonarqube.org/latest/setup/get-started-2-minutes/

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

## Running SonarQube with your project token

* Open a terminal, type:

      $ cd YOUR_ANDROID_PROJECT_PATH
      $ ./gradlew sonarqube \
        -Dsonar.projectKey=YOUR_SONARQUBE_PROJECT_NAME \
        -Dsonar.host.url=http://localhost:9000 \
        -Dsonar.login=YOUR_SONARQUBE_PROJECT_TOKEN


* Access the result on http://localhost:9000/

## Troubleshooting
* If _permission denied: ./gradlew_ try:

      $ chmod +x gradlew
