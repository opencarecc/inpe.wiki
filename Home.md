# _∽build your own safeguard watch~_
# Introduction
Imagine a small device which monitors your balance, position, and take note of bumps and hits. If it detects a frightful circumstance it calls for help!

<kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936095078/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4450/23936095078_2f8e3c8f05_z.jpg" width="640" height="480" alt="InPe&#x27; tutorial pictures"></a></kbd>

You can build this awesome futuristic guardian by yourself, following this simple guide.
# BOM
Here is a list of the material you need for this project. Then you’ll find instructions to create your own watch case with a 3D printer.

* Xadow GSM+BLE w/ antenna [[http://wiki.seeed.cc/Xadow_GSMPlusBLE/]]
* Xadow 1.54” Touchscreen [[http://wiki.seeed.cc/Xadow_1.54_inch_Touchscreen/]]
* Xadow Audio [[http://wiki.seeed.cc/Xadow_Audio/]]
* Xadow GPSv2 [[http://wiki.seeed.cc/Xadow_GPS_V2/]]
* Xadow Basic Sensors [[http://wiki.seeed.cc/Xadow_Basic_Sensors/]]
* LiPo battery 520mAh (or higher...) [[https://www.sparkfun.com/products/13854]]

<kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37789081001/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4467/37789081001_55f4fe5743_z.jpg" width="640" height="427" alt="InPe&#x27; tutorial pictures"></kbd>

<kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37740374546/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4462/37740374546_7e22f14f7b_z.jpg" width="640" height="487" alt="InPe&#x27; tutorial pictures"></kbd>

# Install Arduino
Install last version of Arduino from Arduino website www.arduino.cc. An old version should work too.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506144/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4477/37079506144_8b1638a0ab_z.jpg" width="640" height="445" alt="InPe&#x27; tutorial pictures"></a>

# Install the board
After installing Arduino open it, go in the “Preferences” window, copy this link: “https://raw.githubusercontent.com/Seeed-Studio/Seeed_Platform/master/package_seeeduino_boards_index.json” and paste it in the “Additional Boards Manager URL” form in Arduino settings.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506114/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4480/37079506114_ba9e5168ba_z.jpg" width="640" height="586" alt="InPe&#x27; tutorial pictures">

Then go on Tools->Board->Boards Manager... and select 
“RePhone MT2502”

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506044/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4507/37079506044_918ed9e015_z.jpg" width="640" height="452" alt="InPe&#x27; tutorial pictures">

Type “rephone” And choose the one with MT2502 chip, which is the same of your rephone (you should read it on the IC).

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37740373966/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4451/37740373966_87a8688058_o.png" width="441" height="411" alt="InPe&#x27; tutorial pictures">

Go back on Tools->Boards and now choose the Rephone board from the last positions of the list

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506044/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4507/37079506044_b1bd0c0a22_o.png" width="712" height="503" alt="InPe&#x27; tutorial pictures">

# Install MTK driver
Install the MTK Driver attached in the .ZIP file. Then connect the battery to your rephone, turn it on, and connect it to your computer with the USB cable. You should see COM ports in device manager of your Windows.
If something doesn’t work, look for the solution following the steps on this Seeed page: [[http://wiki.seeed.cc/Arduino_IDE_for_RePhone_Kit/]]

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505894/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4479/37079505894_322149984e_o.png" width="446" height="466" alt="InPe&#x27; tutorial pictures">

# Flash the firmware 
You need now to install the firmware on your RePhone, so to use the Arduino IDE. 
Disconnect your RePhone from the PC and turn it off (press and hold the power button).
Extract the .ZIP file and run FirmwareUpdater.exe, be sure the selected platform is “RePhone” (if not, click “Others” and locate firmware\LinkIt_Device\RePhone\W15.19.p2-uart\SEEED02A_DEMO_BB.cfg ) then click the big green button (which is for “downoad”).

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505714/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4510/37079505714_a5427d5ebc_o.png" width="600" alt="InPe&#x27; tutorial pictures">

Now you will be asked to connect your RePhone to PC via USB cable, make sure your RePhone has been turned OFF and a functional battery is powering the device.
Wait until the downloading finishes. This might take about one minute, so it may remain stuck at 50% for quite a while, please be patient.
In the Complete page click OK to finish the firmware update.
If something goes wrong or if you need more details follow instructions on [[http://wiki.seeed.cc/Arduino_IDE_for_RePhone_Kit/]]

# Test your Rephone
It’s time to test your RePhone with the usual “Hello World!” code. Press and hold the power key for 2 seconds to turn on the device (LED indicator shows GREEN). In the Windows Device Manager you see the COM ports as before,  MTK USB Debug Port is used for uploading code, MTK USB Modem Port is used for logs, like printing messages in the serial monitor with Serial.println().

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505554/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4503/37079505554_e5d63c55b6_o.png" width="588" height="467" alt="InPe&#x27; tutorial pictures">

On the Arduino IDE window, click Tool => Port, select MTK USB Debug Port, which is in our case number 13, but you could have a different port. 

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936094418/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4509/23936094418_68ddc05552_o.png" width="733" height="443" alt="InPe&#x27; tutorial pictures">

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

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505484/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4473/37079505484_66112b4e30_o.png" width="603" height="494" alt="InPe&#x27; tutorial pictures">

RePhone uses different COM ports for uploading and logs, so we need now to switch the selected COM Port to MTK USB Modem Port (number 14 in this case). Then open the Serial Monitor, you should read the greeting message from RePhone.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505454/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4449/37079505454_14324d02a7_o.png" width="721" height="510" alt="InPe&#x27; tutorial pictures">

## Other examples
You can play with other examples, which have already been uploaded in Arduino with the driver. You can find them under File->Examples

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936094358/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4508/23936094358_4cd1178162_o.png" width="651" height="542" alt="InPe&#x27; tutorial pictures">

Anyway you can download them from: [[http://wiki.seeed.cc/Arduino_IDE_for_RePhone_Kit/]]
Copy the folder in ...\Documents\Arduino to let Arduino find them.
Other libraries
Libraries for RePhone are already installled, anyway you find them in:
C:\Users\”user_name”\AppData\Local\Arduino15\packages\Seeeduino\hardware\Rephone_core_2G_MT2502\1.0.0\libraries
Note that AppData is an hidden folder. You can move the libraries in ...\Documents\Arduino\libraries if Arduino doesn’t see them.
From the Arduino Menu path sketch->include library -> add zip library add also the  LCFileExt.zip attached here. You can also add it in existing library folder.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505334/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4490/37079505334_12958394ce_o.png" width="616" height="482" alt="InPe&#x27; tutorial pictures">

# Sketch di InPe (WIP)
...

# A watch-case
You need certainly a watch case to use the InPe device. So you have different choices, you can choose between a 3D printed case or a simpler fabric one.

## 3D printed case
Let’s start with the 3D printed case. The modules are kept inside six different hard layers overlapped to form a small box, which is inserted in a rubber container shaped to rest on your wrist or on a belt. This type of case is very though so it's suitable for children making sports and other similar circumstances.

### Inner robust parts
You can download here the six 3D parts to be printed.

<table border="0">
<tr> <td>
<a data-flickr-embed="true"  href="https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2001.stl" title="InPe&#x27; tutorial pictures"><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/InPe%20Layer%2001.png" height="200" t="InPe&#x27; tutorial pictures"> <td>
<a data-flickr-embed="true"  href="https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2002.stl" title="InPe&#x27; tutorial pictures"><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/InPe%20Layer%2002.png" height="200" alt="InPe&#x27; tutorial pictures">
</tr> 
</table>
<table border="0">
<tr> <td>
<a data-flickr-embed="true"  href="https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2003.stl" title="InPe&#x27; tutorial pictures"><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/InPe%20Layer%2003.png" height="200" t="InPe&#x27; tutorial pictures">  <td>
<a data-flickr-embed="true"  href="https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2004.stl" title="InPe&#x27; tutorial pictures"><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/InPe%20Layer%2004.png" height="200" alt="InPe&#x27; tutorial pictures"> 
</tr> 
</table>
<table border="0">
<tr> <td>
<a data-flickr-embed="true"  href="https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2005.stl" title="InPe&#x27; tutorial pictures"><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/InPe%20Layer%2005.png" height="200" t="InPe&#x27; tutorial pictures"> <td>
<a data-flickr-embed="true"  href="https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2006.stl" title="InPe&#x27; tutorial pictures"><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/InPe%20Layer%2006.png" height="200" alt="InPe&#x27; tutorial pictures">
</tr>
</table>

* Inner Robust Layer 01: [[https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2001.stl]]
* Inner Robust Layer 02: [[https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2002.stl]]
* Inner Robust Layer 03: [[https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2003.stl]]
* Inner Robust Layer 04: [[https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2004.stl]]
* Inner Robust Layer 05: [[https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2005.stl]]
* Inner Robust Layer 06: [[https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20inner%20case%2006.stl]]

Look at this image to have a full visual of the six layers, for each one is pointed out the front and the rear face.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37740374076/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4475/37740374076_2ea7636cd6_c.jpg" width="600" alt="InPe&#x27; tutorial pictures">

You can see here a 3D view of the stacking order. Note also the name of the modules which have to be placed in each layer.

<a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37789079731/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4502/37789079731_4f4d9c0bbf_c.jpg" width="600" alt="InPe&#x27; tutorial pictures">

To better understand how to insert the RePhone parts inside the six 3D printed layers, and how to connect them, look at the following schematics. Note that schematic is made by two parts, one for each side of the case.

<table border="0">
<tr> <td> <a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506214/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4450/37079506214_7d3af1d201_m.jpg" height="280" t="InPe&#x27; tutorial pictures"> <td> <a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079506194/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4486/37079506194_41bef13245_m.jpg" height="280" alt="InPe&#x27; tutorial pictures">
 </tr>
</table>

Indeed from the main module two different set of cables exit, and to each cable you have to connect some modules. These modules can be housed in the layers' recesses, with cables which pass through holes.

<table border="0">
<tr> <td> 
<kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37789080031/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4446/37789080031_11a7cd6ea3.jpg"   height="260" alt="InPe&#x27; tutorial pictures"></kbd> <kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37789080661/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4509/37789080661_40702af873.jpg" height="260" alt="InPe&#x27; tutorial pictures"></kbd>
</tr>
</table>

<table border="0">
<tr> <td> <kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936095418/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4466/23936095418_21cca23271.jpg" height="280" alt="InPe&#x27; tutorial pictures"></kbd> <kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936095528/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4476/23936095528_70439016f6.jpg" height="280" alt="InPe&#x27; tutorial pictures"></kbd>
</tr>
</table>

here is the prototype printed with red filament, of course you can choose a different material and color.

<table border="0">
<tr> <td> <kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37789080221/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4473/37789080221_0b30e9c467.jpg"  height="280" alt="InPe&#x27; tutorial pictures"></kbd> <kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37789080421/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4461/37789080421_98690f451d.jpg"  height="280" alt="InPe&#x27; tutorial pictures"></kbd>
</tr>
</table>

### External rubber case
The external case is made with a special material. It's a rubber 3D printer filament, and you need some special skill to use it to make this 3D model, ask to someone for advices if it's your first time. You can choose between two similar cases, one more suitable for coupling with wrist, other more appropriate for flat surfaces. Click on images to download correspondent 3D Model.

<table border="0">
<tr> <td> 
<kbd><a href="https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20outer%20case%2001.stl" title="InPe&#x27; tutorial pictures"><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/2017-11-20_143149.png" height="220" alt="3D Model 1"></kbd>
<kbd><a href="https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20outer%20case%2002.stl" title="InPe&#x27; tutorial pictures"><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/2017-11-20_143255.png" height="220" alt="3D Model 2"></kbd>
</tr>
</table>

Links to 3D models are also here:
* Outer case 01: [[https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20outer%20case%2001.stl]]
* Outer case 02: [[https://github.com/opencarecc/inpe/blob/master/3Dmodels/inpe_%20outer%20case%2002.stl]]

Print the piece in your 3D printer or go to your nearest Makerspace.

<kbd><img src="https://github.com/opencarecc/inpe/blob/master/pictures/_MG_9356.jpg" width="550"></kbd>

Once you insert parts inside, your device should appear like this picture.

<kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/37079505194/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4495/37079505194_6d5459f47a.jpg" width="550" height="498" alt="InPe&#x27; tutorial pictures"></kbd>

Use a simple fabric band as bracelet, maybe a fabric wristband from a wristwatch.

# Rubber and leather wrist case (WIP)
The soft wrist case is made from the same rubber filament of the shell you saw before, and housed on a leather layer.
Download here the 3D model and the dxf file of the leather piece. Here is an image of the model.

<kbd><img src="https://github.com/opencarecc/inpe/blob/master/pictures/Screen%20Shot%202017-11-15%20at%2020.33.19.png" width="600"></kbd>

Hereafter the parts attached together and some main components inserted.

<kbd><img src="https://github.com/opencarecc/inpe/blob/master/pictures/Screen%20Shot%202017-11-15%20at%2020.32.24.png" width="600"></kbd>

In the picture below a 3D printer is making the model.

<kbd><img src="https://github.com/opencarecc/inpe/blob/master/pictures/IMG_20171115_184903.jpeg" width="600"></kbd>

To attach shells together you can use both a simple stitching or some studs.

<kbd><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/IMG_20171116_113700.jpeg" width="600"></kbd>

Then you need a wristband to contain the rubber shell with modules inside. Wristband is made froma leather sheet, cut with laser machine. Here is the .dxf file with the shape and holes to sewing: [[https://raw.githubusercontent.com/opencarecc/inpe/master/3Dmodels/IpEWristwatch.dxf]].

<kbd><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/IMG_20171116_195911.jpeg" width="600"></kbd>

The cut leather out of the laser machine is like this:

<kbd><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/Inpe_Leather1.jpg" width="600"></kbd>

And sewing it to the rubber parts,

<kbd><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/Inpe_confezione.jpg" width="600"></kbd>

You obtain so a good solution to keep your device on wrist or arm.

<kbd><img src="https://raw.githubusercontent.com/opencarecc/inpe/master/pictures/Inpetest2.jpg" width="600"></kbd>

Now insert modules and connect the battery.

# Set up InPe (WIP)
If you have already uploaded the software, you only need to connect the USB cable to charge battery.

<kbd><a data-flickr-embed="true"  href="https://www.flickr.com/photos/wemake_cc/23936093218/in/album-72157688208301973/" title="InPe&#x27; tutorial pictures"><img src="https://farm5.staticflickr.com/4507/23936093218_976c900d54.jpg" width="500" height="393" alt="InPe&#x27; tutorial pictures"></kbd>

To set up parameters and telephone number you can use the InPe touchscreen. Follow the simple instructions on the screen, then feel free to start your day with InPe protection.

