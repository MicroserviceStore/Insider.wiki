Microservice Store allows developers to build and manage the entire lifecycle of devices in the field. You can deploy a device with Hardware and a minimal Microservice Store Runtime to the field, and then install all the services/middleware and user applications later in the field.

Microservice Store provides a (remote) Test Environment for Insiders where the Insiders can download and run their Microservices and Microservice Test Application on real Hardware.

> "Embedded Microservices for Microcontrollers" provided by Microservice Store are platform-agnostic, and supported for almost all architectures, from application-level processors to minimal Microcontrollers/MCUs; even on Arm Cortex-M0!

## 1. The Remote Test Board

> [STM32-IoTNode](https://www.st.com/en/evaluation-tools/b-l475e-iot01a.html) - STMicro STM32L4 - Arm Cortex-M4 | WIFI Connectivity
<br>
<img width="500" alt="image" src="https://github.com/user-attachments/assets/99c092f2-6dcd-4bc4-aaeb-320704f323e6" />

> _**Why did we choose this board?**_

> We want to show how Microservice Store would transform even minimal Microcontrollers, such as ARMv7-M Cortex-M Cores, into,
>  - _**Modern & Rich**_ (Containerisation & Microservices for Microcontrollers; virtual environments as independent executables, independent deployment)
>  - _**Secure**_ (isolated, access-controlled spaces, fully authenticated, confidential, PSA/SESIP Compliant with fully automated lifecycle)
>  - _**High Performance**_ (No heavy interpreters, Native Machine Binaries with no overhead)
> products.

## 2. Test Product Creation

### i. Log in to "Product Vendor Account"
The remote board tests will be running through the test products, so please log in first. [NewEmbeddedEraIP]/Account/Device/Login

### ii. Create a Test Product

Please define a product for test purposes, and the local testing board will be utilised with the product definition you created.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/6f91e7ef-eeb2-4b4d-968c-ab3c377a9213" />

Please set a name for your test product.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/f35f1fe9-4941-4b29-b954-f6797d338e25" />

Save and create a new product.

> It will configure the product for the remote test setups.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/fed44377-edf5-4b34-ba18-db5d2649d6b3" />

## 3. Adding Microservices and Applications 

Embedded devices need to run "Microservice Runtime" & "Lifecycle Microservice" to access the Microservice Store. Herein, these images are automatically downloaded to the test board.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/9d109114-cc35-4cd0-89d1-932f1e74f7ff" />

Herein, the developer can add all required Microservices and user applications to the product definitions, where the field devices (herein, the test boards) could get all the Microservices one by one (remember, Microservices are independent executables which can be deployed individually).

### i. Adding An AI-Generated Microservice to the Test Product.

AI makes Microservice Generation easy for developers. All you need to generate custom Microservices that implement only what you need. No configuration, no compile switch; optimised for your product.

Just click the "Generate A Microservice by AI" button.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/5824a878-2781-45b4-9f30-3e1926280c68" />

In the opened prompt, just give a name for your Microservice and enter the Microservice functionalities for AI to generate.

Also, to use a remote hardware setup to run/test your Microservices, please check the "Book a test slot" checkbox.

<img width="800"  alt="image" src="https://github.com/user-attachments/assets/f9cbec93-7094-4be7-8dca-2bdbaf522f75" />

Then, AI Code Generator (Third-Party AI Code Generation Partners) will generate A Microservice, and a simple test Application to test the generated Microservice. 
> Code generation can take a while, depending on the code generation partner's processing time.

<img width="1221" height="549" alt="image" src="https://github.com/user-attachments/assets/361da688-a265-436d-a4ad-19162d605e89" />

Please wait until it says "AI Generation Completed" (or, the "In Progress" message disappears.)



## 5. Running the Test Device

Once you finish the product configuration, you are ready to run your Microservices in the test environment.

> **[IMPORTANT]**: You'll need to book a slot to access the testing environment and wait for your slot. Please visit the link for the booking: https://calendly.com/microservicestore-info

Go to the end of the page, and click the "[INSIDER] Test Device Console" button.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/08eaa342-4b28-41e3-93da-00dd6c914b96" />
