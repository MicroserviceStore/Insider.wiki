Create Your First Microservice in Microservice Store

1. Go to the "Microservices" Page.
2. Select "Add New Microservice"

![image](https://github.com/user-attachments/assets/1f463470-76d9-426e-bd25-df6faf7a2001)

3. Fill in the details about your Microservice

![image](https://github.com/user-attachments/assets/cf0b556f-0dec-49bd-a8fd-19f8f9fdcee4)

Herein, each Microservice needs a Unique ID in ASCII, up to 15 characters.

4. Submit Your Form

![image](https://github.com/user-attachments/assets/66803fb9-dc87-404e-95b3-675504f8efc1)

5. [OPTIONAL] Resource Dependency
A Microservice can be self-contained and implement all its own functionality.
However, A Microservice may also use or need a resource from the target. For example, a Connectivity Microservice may need IP or TLS, or a Crypto Microservice may need a Hash functionality. 

Herein, the Microservice Runtime defines "Universal Resources" that Microservices can use to build their implementations.

The Microservice developer can associate Universal Resources with the Microservice. Then, Microservice Runtime is responsible to provide these resources and functionalities to the Microservice.

![image](https://github.com/user-attachments/assets/fb44b680-dc34-4432-95ce-a60f31992df3)

6. Microservice Versions and Deployment Packages