You’re just a few steps away from entering the embedded economy. Let’s walk through how to create and manage your first Microservice in the Store.

***

1. 📂 **Navigate to Microservices**

    * Go to the “Microservices” section in your dashboard

    * Click “➕ Add New Microservice”

    <img width="750" height="185" alt="image" src="https://github.com/user-attachments/assets/64135b99-cc1f-4a4e-909d-4257b008187e" />

***

2. 📝 **Fill in Microservice Details**

    You’ll be asked to provide:

    * A unique Microservice ID (ASCII, up to 15 characters)

    * A name, description, and other metadata

    ![image](https://github.com/user-attachments/assets/cf0b556f-0dec-49bd-a8fd-19f8f9fdcee4)

    Ensure that you are concise and clear; this is how vendors will recognise and understand your Microservice.

    > 📍 **Important**: This is a Developer & Contributor-Driven platform, and if you think the Microservice Categories&SubCategories do not include your Microservice Category, please request new Category definitions here [New Microservice Category Request](https://github.com/MicroserviceStore/Insider/discussions/1)

***

3. 📤 **Submit Your Form**

    Click Submit, and your Microservice definition will be created.

    ![image](https://github.com/user-attachments/assets/66803fb9-dc87-404e-95b3-675504f8efc1)

***

4. [Optional] 🔗 **Declare Resource Dependencies**

    Microservices can either be:

    🧱 Self-contained, handling all functionality internally

    🔌 Or, Resource-dependent, using external system resources (e.g., IP stack, TLS, Hashing)

    To declare dependencies, you can select from a list of Universal Resources defined by the Microservice Runtime. These will be automatically provided to your Microservice during execution.

    ![image](https://github.com/user-attachments/assets/fb44b680-dc34-4432-95ce-a60f31992df3)

    > 📍 **Important**: This is a Developer & Contributor-Driven platform, and if you think the Universal Resources do not include the resource you need, please request new Universal Resource definitions here [New Universal Resource Request](https://github.com/MicroserviceStore/Insider/discussions/2)
***

5. 📦 Add Microservice Versions and Deployment Packages

    Each Microservice can support multiple versions, and each version can have CPU-specific packages. (See the [Getting Started with Microservice Development](https://github.com/MicroserviceStore/us-Template/wiki/Getting-Started-with-Microservice-Development) for details)

    Here’s how to add them:

    i. ➕ Add New Version
    From your Microservice view, click “Add New Version”; provide version number, release notes, and compatibility.
    
    ![image](https://github.com/user-attachments/assets/f5d80c1f-242f-421b-ad7c-a3d84191a220)

    ii. 📁 Add CPU Packages
    Each version can support packages for different CPU architectures like Arm Cortex-M0, Arm Cortex-M33, RISC-V, etc.

    Click “Add Package” under the version you just created.

    ![image](https://github.com/user-attachments/assets/440c74d8-2c77-4452-a245-ea6b0e6045c6)

    iii. 📥 Upload Microservice Binary
    Fill in the details, and upload your signed Microservice binary.

    ![image](https://github.com/user-attachments/assets/a8260adf-4039-49b5-b81d-68dbd2dd4f9d)

***

6. 🎉 You’re Done!

    Your Microservice is now live in the Store. Please leave the rest with us.

    ✅ Product vendors can integrate it with a single click

    🔄 Updates are delivered automatically when you publish new versions

    💰 You earn licensing revenue, without having to handle sales or marketing

    Welcome to the embedded software economy.

    You’re not just a developer anymore, you’re an embedded entrepreneur.

