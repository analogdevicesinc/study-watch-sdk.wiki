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