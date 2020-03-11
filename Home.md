![Revature Logo](https://revature.com/wp-content/uploads/2017/12/revature-logo-600x219.png)
1. [What is RMS Config Service?](#What-is-RMS-Config-Service)
2. [How it works](#How-it-works)

# What is RMS Config Service
The config server privides a set of configurations from a Git repository to client applications. One advantage of a config server is there is no reconfiguration downtime meaning the services do not need to be rebuilt because configuration on the server are automatically reloaded after each change is committed in the Git repository.

# How it works
## 1. Setting Up Depedencies
A Maven project relying on the spring-cloud-config-server, spring-boot-starter-security, and spring-boot-starter-web module shall be set up for the service.
## 2. Implementation
Two annotation are used for the config class @SpringBootApplication and @EnableConfigServer to set the required setup through auto-configure annotation. 

