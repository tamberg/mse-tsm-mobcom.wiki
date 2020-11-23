## Installing the SonarQube service
Installing a local instance of the SonarQube service.

* See https://docs.sonarqube.org/latest/setup/get-started-2-minutes/

## Creating a new SonarQube project

* ...

## Adding SonarQube to your Android project

* Open your Android project
* Open the _build.gradle_ file
* After the _buildscript {}_ block, add

      plugins {
          id "org.sonarqube" version "2.7"
      }

## Running a SonarQube analysis

* ...
* Access the result on 