# Welcome to the Kondo Servo Series - Wiki!

**Reference values for assembly of Stoch 2.0**

| 3500 Knee    | 11500 Hip        | 6100 Abduction | 
|:----------   |:-------------    | :------        |
| 01           |02                |03              |
| 04           |05                |06              |
| 07           |08                |09              |  
| 10           |11                |12              | 


ID  = 13; Baudrate = 625000; Attached to the base of the board;

ID  = 14; Baudrate = 1250000; Attached to the top of the board


### To control the [Kondo Servo Series](https://github.com/ajaygunalan/kondo/blob/master/docs/KRS-series_manual_Download_a4-En-V2.pdf):

**From Arduino:** 
1. You need [ICS conversion board
](https://kondo-robot.com/product/03121)   
2. Install the Kondo [arduino library](https://kondo-robot.com/faq/ics-library-a2) and all the necessary instructions are [here.](https://github.com/ajaygunalan/kondo/blob/master/docs/IcsLibrary_forArduino_2_0.ja.en.pdf) 
3. If you want to control **without using their library**, you can use [this code](https://github.com/ajaygunalan/kondo/blob/master/kondo.ino) as a reference to control from another controller board.
4. Initially [open loop daisy chain testing (video)](https://www.youtube.com/watch?v=KiTWcHhEI2o)
5. Away from Battery dumping of code, see [here](https://github.com/ajaygunalan/kondo/blob/master/docs/write.png)
6. Towards Battery for execution the code in arduino, opposite to previous one

**To Do**
1. **Test the Leg**
2. Daisy Chain with the closed loop.
3. Measuring delay
4. Changing the **speed** and other factors such as **retention** of the servo.

**From your PC(Windows Only):** 
1. You need a [Dual USB adapter HS](https://kondo-robot.com/product/02116)
2. Install the [Firmware](https://kondo-robot.com/faq/dual-usb-adapter-hs-manual) for Dual USB adapter HS.
3. Install the [ICS 3.5 Serial Manager Software](https://kondo-robot.com/faq/ics3-5-serial-manager-software)
4. ICS 3.5 Serial Manager Software is in the Japanese Language, I roughly translated it [here.](https://github.com/ajaygunalan/kondo/blob/master/docs/ics_software_translated.JPG)
5. Detailed translated instructions are [here.](https://github.com/ajaygunalan/kondo/blob/master/docs/ICS3.5ManagerSoftwareManualV112.ja.en.pdf) 
6. Make sure that the USB HS Adapter is in ICS mode.(Red Light)


Next Servos: **KRS6003R2JV ICS** & **B3M-SC-1170-A**

[Default code](https://gist.github.com/ajaygunalan/0b4b4da98a8bf89d219a899da5ad6d3e) for the Stoch 2.0 Leg Test

