Microservice Store allows developers to build and manage the entire lifecycle of devices in the field. You can deploy a device with Hardware and a minimal Microservice Store Runtime to the field, and then install all the services/middleware and user applications later.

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

<img width="800" alt="image" src="https://github.com/user-attachments/assets/86085c13-804a-40dc-8870-5f8d041d2de2" />

### iii. Set the Test Product Attributes

<img width="600" alt="image" src="https://github.com/user-attachments/assets/da30eb1f-8d6f-4088-aba0-996abd38a608" />

Here, please select "STM32L475VGTx" from the device list, which is the Microcontroller used in the test board (STM32-IoTNode).

It will also be added to the Product List.

<img width="722" height="280" alt="image" src="https://github.com/user-attachments/assets/8e27a343-7d71-401e-9af4-964f52efad4d" />

## 3. Test Product Configuration

### i. Define the Product Resources.
The test board defines two resources for Microservices: 
> - "BSP: A Logical Resource, to access BSP over a SW API"
> - "Internet: A Universal Resource, to access the Internet"

Please add BSP as a Logical Resource first, 

<img width="800" alt="image" src="https://github.com/user-attachments/assets/e2ff1a82-8056-4e60-abc7-fc33f910a140" />

and the Internet as a Universal Resource

<img width="800" alt="image" src="https://github.com/user-attachments/assets/249222c6-6511-4245-8b44-77738e8ce45c" />

Then, you should have the resource list as follows.

<img width="671" alt="image" src="https://github.com/user-attachments/assets/3294e964-868e-48dc-a113-bde62b9c5cca" />

### ii. Configure the Device (Setting Root Params)
The device needs to connect to the Internet, and we need to set the STM32-IoT-Node EVAL WIFI SSID and Pass values in the Root Params.

Please enter
> * SSID: MSStoreWIFI
> * Pass: m2St0reW1F1Pass

The Microservice Runtime running on the Test Board will connect to the Wi-Fi router in the test lab using the following credentials.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/6eb9a5cf-b160-4b17-9fce-a9d496beee80" />

## 4. Adding Microservices and Applications 

Embedded devices need to run "Microservice Runtime" & "Lifecycle Microservice" to access the Microservice Store. Herein, these images are automatically downloaded to the test board.

<img width="709" alt="image" src="https://github.com/user-attachments/assets/dbf672a3-db38-408e-9e7f-443bd0c6f2a8" />

Herein, the developer can add all required Microservices and user applications to the product definitions, where the field devices (herein, the test boards) could get all the Microservices one-by-one (remember, Microservices are independent executables which can be deployed individually.)

### i. Adding A Microservice to the Product.

If you created a Microservice and added it to the Microservice Store, you are now ready to use this Microservice in the Product.

> If you haven't created a Microservice yet, please see [Create Your First Microservice in Microservice Store](https://github.com/MicroserviceStore/Insider/wiki/Create-Your-First-Microservice-in-the-Microservice-Store) and [Developing a Microservice Using C and GNU-GCC](https://github.com/MicroserviceStore/Insider/wiki/Example:-Developing-a-Microservice-Using-C-and-GNU-GCC)

Please click the "Add Microservice" button to see the available Microservices.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/81f21722-8e9b-4a2c-94e3-e32ea136c010" />

Please find your Microservice and add/license it to the product.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/5cdbe9f7-d11d-42a6-9304-065b7f3f8240" />

> **IMPORTANT**: That's how Product Vendors license your Microservices, and you get payment for your Microservices.

### ii. Adding a User Application to Test/Use your Microservice.

Typically, Microservice Developers provide an API that Product Vendors use to call the Microservices..

Product Vendors download the Microservice API below and develop their user applications.

<img width="700" alt="image" src="https://github.com/user-attachments/assets/cbb23951-77cb-4029-80af-36d4aa86f14f" />

However, for a quick test, you can use the Microservice SDK to create a quick User Application that calls your Microservice : [Step-6 Testing The Microservice With User Application](https://github.com/MicroserviceStore/Insider/wiki/Example:-Developing-a-Microservice-Using-C-and-GNU-GCC#6--step-6-testing-the-microservice-with-user-application)

Once you build your test application, click "Add Vendor Image" and enter the following details
> Name: Give a name for your user application.
> Image Type: "Vendor Application". (Insiders can add only user applications; "Runtime" or "Vendor Microservice" are disabled.)
> RAM Size: Please use the "RAM Capacity" value from the Microservice Test App Build Output (make testapp CONFIG=<CONFIG_NAME>)
>           For example, for the "Minimal Microservice"

<img width="715" height="146" alt="image" src="https://github.com/user-attachments/assets/b1697f3e-ef80-4b44-bff5-d86d58a192b4" />

> And upload the test application binary

<img width="738" height="227" alt="image" src="https://github.com/user-attachments/assets/4d38a0e0-19da-416b-a724-da9702c4bec9" />

<img width="607" height="509" alt="image" src="https://github.com/user-attachments/assets/639d5352-0b65-4db5-b7d7-98c4704bbf16" />

## 5. Running the Test Device

Once you finish the product configuration, you are ready to run your Microservices in the test environment.

> **[IMPORTANT]**: You'll need to book a slot to access the testing environment and wait for your slot. Please visit the link for the booking: https://calendly.com/microservicestore-info

Go to the end of the page, and click the "[INSIDER] Test Device Console" button.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/08eaa342-4b28-41e3-93da-00dd6c914b96" />
