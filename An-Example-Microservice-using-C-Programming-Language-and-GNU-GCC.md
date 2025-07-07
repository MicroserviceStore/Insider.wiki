Microservices development is environment-agnostic, and the developer is free to use any programming language or toolchain. However, we will show an example of Microservice development using the C Programming Language and the GNU GCC compiler.

1. Please clone the us-Template-C template repository to create a new Microservice: https://github.com/MicroserviceStore/us-Template-C
2. Select a CPU Core and download the CPU core-specific microservice development material. Please see ["Create Your First Microservice in Microservice Store"](https://github.com/MicroserviceStore/us-Template/wiki/Create-Your-First-Microservice-in-Microservice-Store) for details.
3. Please follow the instructions in us-Template-C/README.MD, to implement a Microservice.
4. Run the following command to get a package to submit your Microservice material to the Microservice Store.
    > make package CONFIG=<CONFIG_NAME>

    (See us-Template-C/README.MD for the command details)

    "make package" command will generate the Microservice Package under Output\<CPUCORE>\GCC, named MSStore_<MICROSERVICE_UNIQUENAME>_<VERSION_STR>.zip

5. Login your Microservice Store dashboard, and submit your Microservice Package. Please see ["Create Your First Microservice in Microservice Store"](https://github.com/MicroserviceStore/us-Template/wiki/Create-Your-First-Microservice-in-Microservice-Store) for details.