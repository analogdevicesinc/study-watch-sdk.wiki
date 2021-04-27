## **Watch Usage**

### 1. What are the steps to be followed when a connection failure to the watch is observed?
> <p align="justify">
> The watch can be connected to a tool using either BLE or USB cable connection. 

> **BLE connection:**
> Once the watch is reset, the tool tries to scan for BLE devices and gives a list of the MAC ID of various watches in the vicinity. The user must select the right MAC ID of their watch to complete the connection. If the user is not sure of the MAC ID, then the watch can be reset when one of the MAC IDs from the list will be removed. Once the watch comes of reset, its MAC ID will be displayed. The user can see the MAC ID of the Watch from LCD Display, by going to Settings page MAC Address page. The user can then connect to this MAC ID.

> **USB connection:**
> The user must connect the USB micro cable to establish an USB connection to the watch. Check the COM port that is identified with this connection using a   HyperTerminal such as Tera Term or by observing the new COM port displayed in Device Manager-->Ports (COM &   LPT) of the host machine. The user must select this COM port from the list of COM ports displayed by the Application Wavetool. </p>

### 2. If the log file is corrupted while streaming, then what should be done? 

> Try to retrieve the file again but ensure that the host machine is not doing any other task during streaming. 

### 3. How can the watch be shut down using the buttons?

> From LCD Display, navigate to Settings page -> Power Off page, press Select button and then navigate to Yes or No for confirming. Press Select button once more.

***
## **Battery**

### 1. How long the watch must be charged?

> Before using the watch for the first time, it   must be charged for approximately 1 hour for the battery to get fully charged.

## **NAND Flash**

### 1. What is the maximum size allowed to store in NAND flash?
> <p align="justify">
> The NAND Flash has a storage capacity of 512MB. The maximum effective size for data files storage is 511MB. The initial 1MB is used for storing certain system level parameters and information. </p>

### 2. How long can we log the data into flash?

> The amount of time that data can be logged to flash depends on the application(s). The table below shows the time for few of the applications (assuming the battery is being charged).
