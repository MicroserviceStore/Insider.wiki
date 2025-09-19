Microservice development is toolchain-agnostic; you’re free to use any language or environment. That said, here’s a simple, concrete example using the C Programming Language and the GNU GCC compiler.

***

1. 🧱 **Step 1: Create a Repository using the Template Repository**

    You can use the following template C repository to create your Microservice repository.

    🔗 https://github.com/MicroserviceStore/us-Template-C


    <img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/91467a64-3409-48ac-9665-bca9f27f858a" />


***

2. 🧠 Step 2: Download CPU-Specific Development Files

    Microservices must target specific CPU architectures (e.g., Arm Cortex-M0, M33, RISC-V).

    📥 Follow this guide to download architecture-specific SDKs:

    [📚 Create Your First Microservice](https://github.com/MicroserviceStore/us-Template/wiki/Create-Your-First-Microservice-in-the-Microservice-Store)

***

3. ✍️ Step 3: Implement Your Microservice

    Open the template project and follow the instructions in:

    📄 [us-Template-C/README.md](https://github.com/MicroserviceStore/us-Template-C/blob/main/README.md)

    This file walks you through creating and customising your Microservice logic.

    Please see a minimal example as step-by-step commits; https://github.com/MicroserviceStore/us-Minimal/commits/main/
    <img width="1092" height="569" alt="image" src="https://github.com/user-attachments/assets/7caa9878-e13f-4153-882d-4bb0f052576e" />

***

4. 📦 Step 4: Package Your Microservice

    When ready, use the following command to generate the final Microservice package:

    > make package CONFIG=<CONFIG_NAME>

    📌 This creates a ZIP file at:
    > Output\ \<CPUCORE>\GCC\MSStore_<MICROSERVICE_UNIQUENAME>_<VERSION_STR>.zip

    More details in the template's README.MD.

***

5. 🚀 Step 5: Submit to Microservice Store
    Login to your Microservice Store dashboard and upload your Microservice Package.

    📘 Reference:
    [Create Your First Microservice in the Store](https://github.com/MicroserviceStore/us-Template/wiki/Create-Your-First-Microservice-in-the-Microservice-Store)


***

6. 🎉 Congratulations — you’ve just taken your first step into the new embedded era!

    ✅ You’ve created and packaged a 🔒 fully isolated, 📦 deployable Microservice, ready for 🌐 secure distribution and 💰 monetisation.

