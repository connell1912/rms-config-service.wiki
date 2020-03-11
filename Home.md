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

## See Others: 
* [RMS - Meta](https://github.com/connell1912/rms-meta/wiki)
* [RMS - UI](https://github.com/connell1912/rms-ui/wiki)
* [RMS - Discovery - Service](https://github.com/connell1912/rms-discovery-service/wiki)
* [RMS - Gateway - Service](https://github.com/connell1912/rms-gateway-service/wiki)
* [RMS - Mail - Service](https://github.com/connell1912/rms-mail-service/wiki)
* [RMS - Employee - Service](https://github.com/connell1912/rms-employee-service/wiki)
* [RMS - Batch - Service](https://github.com/connell1912/rms-batch-service/wiki)
* [RMS - Work - Order - Service](https://github.com/connell1912/rms-work-order-service/wiki)
* [RMS - Campus - Service](https://github.com/connell1912/rms-campus-service/wiki)