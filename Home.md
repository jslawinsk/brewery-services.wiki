# Brewery-Services-spring-rest-api and Web UI Interface

Brewery Services Spring REST API Project and Web UI interface. Allows to retrieve data from various types of sensors and present data. Measurement data may also be entered manually. The API also provide for restful calls to receive data. Optionally the bluetooth interface may be used to automatically log sensor data.

# Architecture Design
The Brewery Services application is a Java Spring Boot Application. In the below diagram the encapsulated green boxes indicate environments where the Spring Boot Application may be deployed. All deployments are optional and designed based on need.

![Architecture Diagram](https://github.com/jslawinsk/brewery-services/blob/master/documentation/BrewTechDiagSpringApp.png)

Environments include the following:

*Local Server or PC, Mac OS, Linux or Windows
*Raspberry PI, Any OS which supports Java
*Cloud Instance, For this option a local instance may be used to curate and relay data. Data may also be entered in the cloud deployment manually.
