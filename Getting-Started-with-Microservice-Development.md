Once your Microservice is created in the Microservice Store, you're ready to start developing the embedded-side code that will run on the embedded devices.

***

1. 🧱 **Start from a Template Repository**

    Microservice development is toolchain-agnostic — you can use any programming language, IDE, or build system.

    🔗 Visit 👉 [MicroserviceStore GitHub Repositories](https://github.com/orgs/MicroserviceStore/repositories) and look for template projects, such as: **us-Template-C** – for C programmers, us-Template-Rust, us-Template-Python, etc. (based on language)

    📥 Create your repository using these templates.
    <img width="1109" height="318" alt="image" src="https://github.com/user-attachments/assets/198f1f38-6c16-4929-ab79-5011c59966eb" />


***

2. 📦 **Download CPU-Specific SDKs**

    To compile your Microservice correctly, you need the SDK that matches your target CPU architecture (e.g., Armv7-M, TrustZone for Armv8-M, RISC-V, or CHERI).

    To download:

    i. 🔧 Go to the Dashboard

    ii. 🧑‍💻 Open Developer Zone → click "Download Microservice SDK"

    iii. 🧭 In the popup, select CPU Architecture, and download to \Microservice-Template-\<Toolchain\>\Environment\CPU

    ![image](https://github.com/user-attachments/assets/34cd74c8-67fe-4a13-8b03-3797cda464c7)

    iv. 📚 Follow your template’s README.md to build your Microservice package.

    📘 Example guide 👉 [An Example Microservice using C and GNU GCC](https://github.com/MicroserviceStore/us-Template/wiki/Example:-Developing-a-Microservice-Using-C-and-GNU-GCC)


***

3. 📤 **Submit Your Microservice**

    Once you’ve built your Microservice package:

    ✅ Go back to the Developer Dashboard

    📤 Upload the package to the Store

    🛡️ (Optional) Request certification from a Security Lab

    📈 Your Microservice will now be available for vendors to install and monetise

***
