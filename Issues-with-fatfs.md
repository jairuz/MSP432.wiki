My journey to learning MSP432 begins with a blinky code for the MSP432 Launchpad board. This will be the template to 
be used for my embedded systems course using MSP432. Unfortunately, the linker settings from a previous version 
(where the Blinky code was adapted from) has changed with my latest Code Compose Studio version (Version: 8.3.0.00009).

As I **build** ![build](https://github.com/jairuz/MSP432/blob/master/images/hammer.png) the main program, 
I was presented with an error about the location of **fatfs.aem4f** file.

![fatfs error](https://github.com/jairuz/MSP432/blob/master/images/fatfserr.png)

It turns out, the new **fatfs** file location has changed, and apparently with a new file extension too.

![new location](https://github.com/jairuz/MSP432/blob/master/images/fatfs_new.png)

This is confirmed when I imported a demo code, **blinkled_msp432p401r_MSP_EXP432P401R_nortos_ccs**, from the 
**SimpleLink SDK** and checked the Project Settings’ File Search Path for the ARM Linker.

![New Project Settings](https://github.com/jairuz/MSP432/blob/master/images/proj_settings.png)

Blinky’s **Project Settings** has to be updated with the new fatfs filename and location to:
`"${COM_TI_SIMPLELINK_MSP432_SDK_INSTALL_DIR}/source/third_party/fatfs/lib/ccs/m4f/fatfs.a"`


**Before:**

![before](https://github.com/jairuz/MSP432/blob/master/images/before.png)

**After:**

![after](https://github.com/jairuz/MSP432/blob/master/images/after.png)