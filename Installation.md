## Prerequisites
* All the plugins are based on >XNAT 1.7. Ideally you will use a vanilla XNAT and simply deploy the plugins on top for customization. For documentation about how to install XNAT itself, click [here](https://wiki.xnat.org/documentation/getting-started-with-xnat-1-7/installing-xnat-1-7)

* Consider using Ansible and [this repo](https://github.com/BioMedIA/ansible-xnat) to provision an environment with necessary dependencies.

* Install Gradle. [SDKMAN](http://sdkman.io/) recommended.

## Deployment
* Clone the whole repo and change directories to any of the plugins. In there run
`gradle jar`
in order to build the plugin. The resulting .jar files will be located under ./build/libs

* Simply copy the plugin (not the _beans_ file) .jar into your XNAT plugins directory, most likely under /data/xnat/home/plugins.

* Restart _tomcat7_

## Troubleshooting

* If tomcat fails to restart => reinstall it (`apt reinstall tomcat7`)