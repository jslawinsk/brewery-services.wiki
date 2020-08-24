# Architecture Design
The Brewery Services application is a Java Spring Boot Application. In the below diagram the encapsulated green boxes indicate environments where the Spring Boot Application may be deployed. All deployments are optional and designed based on need.

![Architecture Diagram](https://github.com/jslawinsk/brewery-services/blob/master/documentation/BrewTechDiagSpringApp.png)


Environments include the following:

Local Server or PC, Mac OS, Linux or Windows
Raspberry PI, Any OS which supports Java
Cloud Instance, For this option a local instance should be used to curate and relay data
DB will be enabled to reside locally, cloud or both. Options will be added to automatically clean up excess data.
