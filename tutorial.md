# _∽build your own safeguard watch~_
## Introduction
Imagine a small device which monitors your balance, position, and take note of bumps and hits. If it detects a frightful circumstance it calls for help!

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936095078/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4450/23936095078_2f8e3c8f05_z.jpg" width="640" height="480" alt="InPe&#x27; tutorial pictures"></a>

You can build this awesome futuristic guardian by yourself, following this simple guide.
### BOM
Here is a list of the material you need for this project. Then you’ll find instructions to create your own watch case with a 3D printer.

* Xadow GSM+BLE w/ antenna [[http://wiki.seeed.cc/Xadow_GSMPlusBLE/]]
* Xadow 1.54” Touchscreen [[http://wiki.seeed.cc/Xadow_1.54_inch_Touchscreen/]]
* Xadow Audio [[http://wiki.seeed.cc/Xadow_Audio/]]
* Xadow GPSv2 [[http://wiki.seeed.cc/Xadow_GPS_V2/]]
* Xadow Basic Sensors [[http://wiki.seeed.cc/Xadow_Basic_Sensors/]]
* LiPo battery 520mAh (or higher...)

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37789081001/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4467/37789081001_55f4fe5743_z.jpg" width="640" height="427" alt="InPe&#x27; tutorial pictures">

## Install Arduino
Install last version of Arduino from Arduino website www.arduino.cc. An old version should work too.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506144/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4477/37079506144_8b1638a0ab_z.jpg" width="640" height="445" alt="InPe&#x27; tutorial pictures"></a>

## Install the board
After installing Arduino open it, go in the “Preferences” window, copy this link: “https://raw.githubusercontent.com/Seeed-Studio/Seeed_Platform/master/package_seeeduino_boards_index.json” and paste it in the “Additional Boards Manager URL” form in Arduino settings.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506114/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4480/37079506114_ba9e5168ba_z.jpg" width="640" height="586" alt="InPe&#x27; tutorial pictures">

Then go on Tools->Board->Boards Manager... and select 
“RePhone MT2502”

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506044/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4507/37079506044_918ed9e015_z.jpg" width="640" height="452" alt="InPe&#x27; tutorial pictures">

Type “rephone” And choose the one with MT2502 chip, which is the same of your rephone (you should read it on the IC).

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37740373966/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4451/37740373966_2ecee71f60_q.jpg" width="150" height="150" alt="InPe&#x27; tutorial pictures">

Go back on Tools->Boards and now choose the Rephone board from the last positions of the list

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506044/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4507/37079506044_918ed9e015_q.jpg" width="150" height="150" alt="InPe&#x27; tutorial pictures">

## Install MTK driver
Install the MTK Driver attached in the .ZIP file. Then connect the battery to your rephone, turn it on, and connect it to your computer with the USB cable. You should see COM ports in device manager of your Windows.
If something doesn’t work, look for the solution following the steps on this Seeed page: [[http://wiki.seeed.cc/Arduino_IDE_for_RePhone_Kit/]]

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936094418/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4509/23936094418_746788e41b_q.jpg" width="150" height="150" alt="InPe&#x27; tutorial pictures">

## Flash the firmware 
You need now to install the firmware on your RePhone, so to use the Arduino IDE. 
Disconnect your RePhone from the PC and turn it off (press and hold the power button).
Extract the .ZIP file and run FirmwareUpdater.exe, be sure the selected platform is “RePhone” (if not, click “Others” and locate firmware\LinkIt_Device\RePhone\W15.19.p2-uart\SEEED02A_DEMO_BB.cfg ) then click the big green button (which is for “downoad”).

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505714/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4510/37079505714_88c1772275_q.jpg" width="150" height="150" alt="InPe&#x27; tutorial pictures">

Now you will be asked to connect your RePhone to PC via USB cable, make sure your RePhone has been turned OFF and a functional battery is powering the device.
Wait until the downloading finishes. This might take about one minute, so it may remain stuck at 50% for quite a while, please be patient.
In the Complete page click OK to finish the firmware update.
If something goes wrong or if you need more details follow instructions on [[http://wiki.seeed.cc/Arduino_IDE_for_RePhone_Kit/]]

## Test your Rephone
It’s time to test your RePhone with the usual “Hello World!” code. Press and hold the power key for 2 seconds to turn on the device (LED indicator shows GREEN). In the Windows Device Manager you see the COM ports as before,  MTK USB Debug Port is used for uploading code, MTK USB Modem Port is used for logs, like printing messages in the serial monitor with Serial.println().

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505554/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4503/37079505554_e5d6e9484e_q.jpg" width="150" height="150" alt="InPe&#x27; tutorial pictures">

On the Arduino IDE window, click Tool => Port, select MTK USB Debug Port, which is in our case number 13, but you could have a different port. 

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936094418/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4509/23936094418_746788e41b_q.jpg" width="150" height="150" alt="InPe&#x27; tutorial pictures">

Now copy the following code to your Arduino IDE:


// hello world for test RePhone
// loovee@10-18-2015
void setup() {
    Serial.begin(115200);
}
void loop() {
    // put your main code here, to run repeatedly:
    Serial.println("Hello World, Hello RePhone!");
    delay(100);
}

Now press the Upload button to upload the code to your RePhone. You will see the Done uploading when the code is successfully uploaded.

RePhone uses different COM ports for uploading and logs, so we need now to switch the selected COM Port to MTK USB Modem Port (number 14 in this case). Then open the Serial Monitor, you should read the greeting message from RePhone.

## Other examples
You can play with other examples, which have already been uploaded in Arduino with the driver. You can find them under File->Examples

Anyway you can download them from: http://wiki.seeed.cc/Arduino_IDE_for_RePhone_Kit/
Copy the folder in ...\Documents\Arduino to let Arduino find them.
Other libraries
Libraries for RePhone are already installled, anyway you find them in:
C:\Users\”user_name”\AppData\Local\Arduino15\packages\Seeeduino\hardware\Rephone_core_2G_MT2502\1.0.0\libraries
Note that AppData is an hidden folder. You can move the libraries in ...\Documents\Arduino\libraries if Arduino doesn’t see them.
From the Arduino Menu path sketch->include library -> add zip library add also the  LCFileExt.zip attached here. You can also add it in existing library folder.


## Sketch di InPe ~DA RISOLVERE~
...

## 3D printed case
You need certainly a watch case to use the InPe device. So you have different choices, you can choose between a 3D printed case or a simpler fabric one.
Let’s start with the 3D printed case. It’s made by six different parts, overlapped to form a small box, which is inserted in a rubber container shaped to rest on your wrist or on a belt.
Here you can see the six parts, for eachone is pointed out the front and the rear face.
 
Then you can see a 3D view of the stacking order.

To understand how to insert the RePhone parts inside the 3D printed layers, and how to connect them look the following scheme.

The rubber external case is made with a special material.

## Fabric wrist case ~ DA COMPLETARE ~
...

## Set up InPe
If you have already uploaded the software, you only need to connect the USb cable to charge battery.

To set up the paramenters and the telephone number you can use the InPe touchscreen.
