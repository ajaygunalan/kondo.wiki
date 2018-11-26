# Welcome to the Kondo Servo Series - Wiki!

### To control the [Kondo Servo Series](https://github.com/ajaygunalan/kondo/blob/master/docs/KRS-series_manual_Download_a4-En-V2.pdf):

**From Arduino:** 
1. You need [ICS conversion board
](https://kondo-robot.com/product/03121)   
2. Install the Kondo [arduino library](https://kondo-robot.com/faq/ics-library-a2) and all the necessary instructions are [here.](https://github.com/ajaygunalan/kondo/blob/master/docs/IcsLibrary_forArduino_2_0.ja.en.pdf) 
3. If you want to control **without using their library**, you can use [this code](https://github.com/ajaygunalan/kondo/blob/master/kondo.ino) as a reference to control from another controller board.
4. Initially [open loop daisy chain testing (video)](https://www.youtube.com/watch?v=KiTWcHhEI2o)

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


### Default position's for the Leg

**Maximum Join Limit**

1. Individually: (When Hip & Knee are not connected) 
* Hip  => ID: 1; Min: 5000; Max: 11500;
* Knee => ID: 0; Min: 3500; Max: 8600; 

2. Coupled: (When Hip & Knee are connected)
* Hip  => ID: 1; Min: 6500; Max: 11500;  
* Knee => ID: 0; Min: 3500; Max: 8400;
 
These macros are used to enforce the joint limit constarint:

```
#define HIP_ID 1
#define HIP_MIN 6500
#define HIP_MAX 11500

#define KNEE_ID 0
#define KNEE_MIN 3500
#define KNEE_MAX 8400
```

**Sit**

* Hip = 9800 (ID: 1)
* Knee =5600 (ID: 0)

```
#define SIT_HIP 9800
#define SIT_KNEE 5600 
```

**Stand**

* Hip = 8100 (ID: 1)
* Knee =5600 (ID: 0)

```
#define SIT_HIP 9800
#define SIT_KNEE 5600
```
