Before we start this tutorial, it could take between 20-30 minutes to complete all the steps depending on your skills and hardware. Sit down, relax and enjoy the journey!

1. Launch your Windows XP/Vista/7/8/8.1 operating system (or virtual machine)
1. Follow the instructions on [http://wiki.seeed.cc/Arduino_IDE_for_RePhone_Kit/](http://wiki.seeed.cc/Arduino_IDE_for_RePhone_Kit/) to:
    * Download the Arduino IDE for RePhone Kit
    * Install the driver
    * Update/Flash the firmware
    * PLEASE NOTE THAT YOU WON’T BE ABLE TO UPLOAD ANY SKETCHES TO YOUR REPHONE UNLESS YOU HAVE SUCCESSFULLY COMPLETED THE ACTIONS ABOVE
1. Extract the content of the InPe’ repository ZIP and copy the content of the **"software"** folder inside the **"Arduino"** folder in your Windows user's **"Documents"** folder  
    * If there’s no Arduino folder inside your Windows user's Documents folder, please create one and call it “Arduino”
1. Be sure your Xadow GSM+BLE module is connected to your computer via the micro USB cable and to the LiPo battery, it's turned on and NOT in storage mode [[http://wiki.seeed.cc/Xadow_GSMPlusBLE/#operating-mode](http://wiki.seeed.cc/Xadow_GSMPlusBLE/#operating-mode)]
![Operating Mode / Mass storage Mode](https://raw.githubusercontent.com/SeeedDocument/Xadow_GSM-BLE/master/image/Operating_mode.png)
1. Open the Arduino IDE for RePhone, click on the Tools menu and select:
    * RePhone under the Board sub-menu
    * COM5 under the Port sub-menu
        * If you can’t see a COM5 please open Device Manager (under Control Panel) and check the number of your ports as shown in
![Flash/Debug Mode](https://raw.githubusercontent.com/SeeedDocument/Xadow_GSM-BLE/master/image/Check_ports.png)
[http://wiki.seeed.cc/Xadow_GSMPlusBLE/#flashdebug-mode](http://wiki.seeed.cc/Xadow_GSMPlusBLE/#flashdebug-mode)
            * Always select MTK USB Modem Port to upload the code
            * Select MTK USB Debug Port to read from the Serial Monitor