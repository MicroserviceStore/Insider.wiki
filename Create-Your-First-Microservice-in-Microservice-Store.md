Create Your First Microservice in the Microservice Store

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
    A Microservice can have different versions and each version can also have different packages for different CPU Architectures (Arm CortexM0, Arm Cortex M33, RISC-V etc)

    Once you create your Microservice Package (see the [Link](https://github.com/MicroserviceStore/us-Template/wiki/Embedded-Microservice-Development) for details), you can submit it to the Microservice Store.

    i. Go to the Microservice and click "Add New Version", and in the popup, enter the details of the new Version
    
    ![image](https://github.com/user-attachments/assets/f5d80c1f-242f-421b-ad7c-a3d84191a220)

    ii. And, the new version will be added to the list. Here, you can add the deployment packages for the list of different CPU Architectures. On the Actions column, click the "Add Package" button. 

    ![image](https://github.com/user-attachments/assets/440c74d8-2c77-4452-a245-ea6b0e6045c6)

    iii. Fill in the details and upload the Microservice Package

    ![image](https://github.com/user-attachments/assets/a8260adf-4039-49b5-b81d-68dbd2dd4f9d)


***

Congratulations! You have submitted your first Microservice. Please leave the rest with us. The product vendors will use your Microservice to build their devices, and they will receive updates automatically when you submit a new version. As a result, you will enjoy monetisation of your Microservice without requiring go-to-market steps(sales and marketing).

Welcome to the world of entrepreneurship.
