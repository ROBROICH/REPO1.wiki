# Introduction 

Earlier this year [Microsoft and SAP announced an extended partnership to Internet of Things ](https://azure.microsoft.com/en-us/blog/microsoft-and-sap-extend-partnership-to-internet-of-things/)

In parallel to this announcement basic demo scenarios leveraging Azure IoT and SAP Gateway system were already available. 

The intention is to have a public repeatable setup of the demo based on:

-Public Azure Raspberry emulator

-Azure IoT Hub and Logic App

-Public SAP demo system 


Summarized this demo is a basic extension of an existing Azure IoT tutorial to demonstrate SAP connectivity leveraging a public SAP Gateway demo system. 

![Demo high level overview](https://github.com/ROBROICH/REPO1/blob/master/images/DEMO_ARCHITECTURE.jpg)

# Demo scenario and basic story line 

-Imagine the Raspberry Emulator as IoT device used in shipping of heat-sensitive vaccines

-If the temperature is measured above 30°, the vaccine is damaged and must be replaced  

-To replace the vaccine, a sales order is automatically created in SAP ECC in case the measured temperature is above 30° 

-For excel users the current sales order SAP ECC will be displayed in Excel 

# Demo implementation

The following steps are required to implement the demo:
-Raspberry PI emulator

-Notifications with Azure Logic Apps

-Get access to public SAP system

-Adjust Logic-App

-Show sales order in Excel

![Demo flow](https://github.com/ROBROICH/REPO1/blob/master/images/DEMO_FLOW.jpg)

# Raspberry PI emulator & Notifications with Azure Logic Apps

* Implement Raspberry PI emulator tutorial ([Link](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-raspberry-pi-web-simulator-get-started))

* Implement IoT remote monitoring and notifications with Azure Logic Apps connecting your IoT hub and mailbox tutorial ([Link](https://docs.microsoft.com/en-us/azure/iot-hub/iot-hub-monitoring-notifications-with-azure-logic-apps)) _ Stop at the paragraph “Configure the logic app trigger”_


