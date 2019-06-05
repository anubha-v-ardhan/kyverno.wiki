The project uses Travis CI to build the project.
# Project Build
* Build the project using make target 'build'
* Builds are restricted to 'master' branch
* Skip runtime dependency install and use checked in 'vendor' folder
# Publish Images
* After a successful build, build and publish image using make target 'docker-publish'.
* Publish docker image with the following tags:
  * git version
  * latest