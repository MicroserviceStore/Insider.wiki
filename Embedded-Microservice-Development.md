Once the Microservice is created in the Microservice Store, the developer begins microservice development, which will run on the embedded device.


***

1. **Download a Template Repository**: Microservices development is environment-agnostic, and the developer can use any programming language, toolchain and development environment. Microservice Store offers several template repositories for developers to get started with their development.
Please visit https://github.com/orgs/MicroserviceStore/repositories and locate the template projects, such as us-Template-C, which is a template project designed for C Programmers.

    Clone the repository and follow the ReadMe(README.MD) files for the SDK-specific instructions.

***

2. **Download CPU-Specific Libraries**: The microservice shall be built according to the CPU Core Instruction Set, such as Armv7-m, TrustZone for Armv8-m, RISC-V, and CHERI. The developer may develop different images of the Microservice for various CPU architectures.

    Herein, the developer shall download the "Microservice SDK" for a specific CPU Architecture to begin development.

    i. Go to the Dashboard

    ii. Go to "Developer Zone" and click "Download Microservice SDK"

    iii. In the opened Popup, select the CPU Architecture to download the CPU-specific SDK to [Microservice-Template-Project]\Environment\CPU

    ![image](https://github.com/user-attachments/assets/34cd74c8-67fe-4a13-8b03-3797cda464c7)

    iv. And follow the Template Repository-specific instructions to generate the "Microservice Package" to submit to the Microservice Store. 
    Please see [An-Example-Microservice-using-C-and-GNU-GCC](https://github.com/MicroserviceStore/us-Template/wiki/An-Example-Microservice-using-C-Programming-Language-and-GNU-GCC) for an example.

    v. And submit your Microservice to the Microservice Store.

***